# Notes

## bytecode compression

OcaPIC can apparently compress a bytecode program.  This would seem a useful idea especially in a multicore setting where it would reduce the memory bandwidth for program data.

It is possible because the bytecodes are actually stored as 32 bit words.  2 complexities would seem to arise; the arguments to certain byte codes really are 32 bit, and jump target offsets are 32 bit aligned.

## Monadic interpreter

I have implemented the byte instructions in a monadic style within a functor that allows the instructions to either be executed or to generate an AST.

The plan is to use the executable version to debug the implementation and the AST version to generate the hardware statemachine.

This is the `restart` instruction

```
  let restart =
    read_reg `env >>= header >>= fun hdr ->
    let num_args = size hdr in
    modify_reg `sp (fun sp -> sp -: num_args) >>
    read_reg `env >>= fun env ->
    for_dn (num_args -: one) zero 
      (fun i -> field env (i +: (const 2)) >>= push_stack) >>
    field env one >>= write_reg `env  >>
    modify_reg `extra_args (fun earg -> earg +: num_args)
```

and it's corresponding AST

```
 State_poly.print @@ snd @@ M'.(run O'.(restart));;
_0 = env;                                                                                                                                                                                                           _1 = mem[((_0-(1<<3))>>3)];                                                                                                                                                                                         _2 = sp;                                                                                                                                                                                                            
sp = (_2-(_1>>10));
_3 = env;
for _4=[((_1>>10)-1) downto 0] do
  _5 = mem[((_3+((_4+2)<<3))>>3)];
  _6 = sp;
  sp = (_6-8);
  _7 = sp;
  stack[((_7+0)>>3)] = _5;
done
_8 = mem[((_3+(1<<3))>>3)];
env = _8;
_9 = extra_args;
extra_args = (_9+(_1>>10));
```

Quite a few of these assignments are fairly transient; assignments of the form `_x = sp` or (accu, env etc) are largely artefacts of how the monad processes stuff.  A bit of substitution yields;

```
_1 = mem[((env-(1<<3))>>3)];                                                                                                                                                                                         sp = (sp-(_1>>10));
for i=[((_1>>10)-1) downto 0] do
  _2 = mem[((env+((i+2)<<3))>>3)];
  sp = (sp-8);
  stack[((sp+0)>>3)] = _2;
done
env = mem[((env+(1<<3))>>3)];
extra_args = (extra_args+(_1>>10));
```

A little bit of care is needed here as the assignments can carry old values across an update and that might be what's intended.

I think an interesting analysis would be to find a sequence of operations that could cover a `large enough` set of instruction where operations could be guarded (or rather states skipped in the statemachine).  This could help to dramatically reduce the statemachine size or, tantalisingly, perhaps even generate a pipelined design (the usefulness of which would very much depend on the number of and frequency of the instructions it covers - some instruction simply wont fit this model and will need a sequential implementation ie the for loop in the restart instruction above).