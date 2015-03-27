Open Questions
==============

- When should a method throw, when should it decay to a NOOP instead?
- Add MucAlreadyJoinedException and MucNotJoinedException
- Should leave() be a NOOP if !joined? Wouldn't it be better if it would send the leave presence and perform the state changes no matter what?
- How to restore consistent state if MUC got desynced?

Decided changes
===============

(nothing yet)