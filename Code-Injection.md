
    1. Load the code to inject. Most of the answers posted here use what I consider the best approach -- call dlopen() in the inferior process to link in a shared library containing the injected code. In the article you linked to the author instead loaded a relocatable object file and hand-linked it against the inferior. This is quite frankly insane -- relocatable objects are not "ready-to-run" and include relocations even for internal references. And hand-linking is tedious and error-prone -- far simpler to let the real runtime dynamic linker do the work. This does mean getting libdl into the process in the first place, but there are many options for doing that.
    2. Create a detour. Most of the answers posted here so far have involved locating the PLT entry for the function of interest, using that to find the matching GOT entry, then modifying the GOT entry to point to your injected function. This is fine up to a point, but certain linker features -- e.g., use of dlsym -- can circumvent the GOT and provide direct access to the function of interest. The only way to be certain of intercepting all calls to a particular function is overwrite the initial instructions of that function's code in-memory to create a "detour" redirecting execution to your injected function.
    3. Create a trampoline (optional). Frequently when doing this sort of injection you'll want to call the original function whose invocation you are intercepting. The way to allow this with a function detour is to create a small code "trampoline" which includes the overwritten instructions of the original function then a jump to the remainder of the original. This can be complex, because any IP-relative instructions in the copied set need to be modified to account for their new addresses.
    4. Automate it all. These steps can be tedious, even if doing some of the simpler solutions posted in other answers. The best way to ensure that the steps are done correctly every time with variable parameters (injecting different functions, etc) is to automate their execution. Starting with the 7.0 series, gdb has included the ability to write new commands in Python. This support can be used to implement a turn-key solution for injecting and detouring code in/to the inferior process.

Here is an example code:


    import os
    import struct
    import re
    import mmap
    import gdb

    NULL = 0

    class Error(Exception):
    pass

    class dlopen(object):
    # True on Linux and Mac OS X
    RTLD_LAZY = 1
    RTLD_NOW = 2

    _DLOPEN_FORMAT = '((void *(*)())dlopen)((char *)%s, (int)%d)'
    _DLSYM_FORMAT = '((void *(*)())dlsym)((void *)0x%x, (char *)%s)'
    _DLCLOSE_FORMAT = '((int (*)())dlclose)((void *)0x%x)'

    def __init__(self, path, flags=None):
        self.handle = None
        if flags is None:
            flags = self.RTLD_LAZY
        if path != NULL:
            if os.path.isfile(path):
                path = os.path.abspath(path)
            path = '"%s"' % (path,)
        expr = self._DLOPEN_FORMAT % (str(path), int(flags))
        handle = gdb.parse_and_eval(expr)
        if not handle:
            raise Error(self._dlerror())
        self.handle = handle

    def dlsym(self, symbol):
        symbol = '"%s"' % (symbol,)
        expr = self._DLSYM_FORMAT % (long(self.handle), symbol)
        result = gdb.parse_and_eval(expr)
        if not result:
            raise Error(self._dlerror())
        return result

    def _dlerror(self):
        msg = gdb.parse_and_eval("((char *(*)())dlerror)()")
        if not msg:
            return None
        return msg.string()

    class Detour(gdb.Command):
    """Redirect all invocations of one function to another."""
    
    _ADDR_RE = re.compile(r'^(?:[=][>])? *(0x[0-9a-fA-F]+)')
    _MMAP_FORMAT = '((void *(*)())mmap)((void *)0x%x, (size_t)0x%x, ' \
                                       '(int)%d, (int)%d, (int)%d, ' \
                                       '(off_t)0x%x)'

    _JMP_INSN = {4: "\x68%s\xc3", 8: "\xff%%\x00\x00\x00\x00%s"}
    _REL_INSNS = {4: ["\xff\x25", "\xe8"], 8: ["\xff\x25", "\xe8"]}
    _ADDR_MAX = {4: 0xffffffff, 8: 0xffffffffffffffff}

    def __init__(self):
        super(Detour, self).__init__(
            "detour", gdb.COMMAND_RUNNING, gdb.COMPLETE_NONE)

    def _absjmp(self, daddr):
        format = "@Q" if self._width == 8 else "@I"
        daddr = struct.pack(format, long(daddr))
        return self._JMP_INSN[self._width] % (daddr,)

    def _mmap(self, addr, length, prot, flags, fd, offset):
        expr = self._MMAP_FORMAT % (addr, length, prot, flags, fd, offset)
        result = gdb.parse_and_eval(expr)
        if not result:
            raise Error('failed to map memory for trampoline')
        return result

    def _fixup_insn(self, saddr, taddr, bytes, aoff):
        saddr, taddr = saddr + aoff, taddr + aoff
        reloff, = struct.unpack("@i", bytes[aoff:aoff+4])
        daddr = (saddr + reloff) & self._ADDR_MAX[self._width]
        reloff = (daddr - taddr) & 0xffffffff
        reloff = struct.pack("@I", reloff)
        bytes[aoff:aoff+4] = reloff

    def _fixup_insns(self, saddr, taddr, bytes, offsets):
        for offset in offsets:
            for insn in self._REL_INSNS[self._width]:
                aoff = offset + len(insn)
                if bytes[offset:aoff] == insn:
                    self._fixup_insn(saddr, taddr, bytes, aoff)

    def _create_tramp(self, inferior, saddr, nbytes):
        saddr = long(saddr)
        endjmp = saddr + nbytes
        expr = 'x/%di 0x%x' % (nbytes, long(saddr))
        disass = gdb.execute(expr, to_string=True)
        nexti = None
        offsets = []
        for line in disass.split('\n'):
            match = self._ADDR_RE.match(line)
            if match is None:
                continue
            addr = long(match.group(1), 0)
            if addr >= endjmp:
                nexti = addr
                break
            offsets.append(addr - saddr)
        else:
            raise Error('could not determine next insn for trampoline')
        nbytes = nexti - saddr
        bytes = inferior.read_memory(saddr, nbytes)
        prot = mmap.PROT_EXEC | mmap.PROT_READ | mmap.PROT_WRITE
        flags = mmap.MAP_PRIVATE | mmap.MAP_ANONYMOUS
        taddr = self._mmap(NULL, len(bytes), prot, flags, -1, 0)
        self._fixup_insns(saddr, long(taddr), bytes, offsets)
        bytes += self._absjmp(saddr + nbytes)
        inferior.write_memory(taddr, bytes)
        return taddr

    def _detour(self, saddr, daddr, taddrp):
        inferior = gdb.inferiors()[0]
        bytes = self._absjmp(daddr)
        if taddrp:
            tramp = self._create_tramp(inferior, saddr, len(bytes))
            expr = "set *(void **)0x%x = (void *)0x%x" % (taddrp, tramp)
            gdb.execute(expr)
        inferior.write_memory(saddr, bytes)

    def _lookup(self, arg):
        if ':' in arg:
            path, symbol = arg.split(':', 1)
        else:
            path, symbol = NULL, arg
        return dlopen(path).dlsym(symbol)

    def _invoke(self, args, from_tty):
        self.dont_repeat()
        args = gdb.string_to_argv(args)
        if len(args) == 2:
            src, dst = args
            tramp = None
        elif len(args) == 3:
            src, dst, tramp = args
        else:
            raise Error("incorrect number of arguments")
        self._width = int(gdb.parse_and_eval('sizeof(void *)'))
        saddr = self._lookup(src)
        daddr = self._lookup(dst)
        taddrp = self._lookup(tramp) if tramp else None
        self._detour(saddr, daddr, taddrp)

    def invoke(self, args, from_tty):
        try:
            return self._invoke(args, from_tty)
        except (Error,), e:
            print "error: %s" % (str(e),)

    Detour()


Links:  
http://stackoverflow.com/a/3730651  
http://pastie.org/1163586


