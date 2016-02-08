## Items

- [ ] Update README page with projects using Bisect_ppx.
- [ ] Post on OCaml mailing
- [ ] Post to Show HN.
- [ ] "OCaml+Bisect_ppx+ocveralls" example on https://coveralls.zendesk.com/hc/en-us
- [ ] Respond to https://twitter.com/hammer_lab/status/572934491280314368 and drop a note to https://codecov.io *Should probably only be done after we investigate and/or test submitting to Codecov*
- [ ] Links changed
  - [ ] https://mirage.io/wiki/coverage
  - [ ] https://github.com/sagotch/ocveralls/pull/13
  - [ ] https://github.com/simonjbeaumont/ocaml-travis-coveralls
- [ ] See if we can request an update blog post http://simonjbeaumont.com/posts/coverage-docgen/
- [ ] http://www.hammerlab.org/2015/03/04/creating-ocaml-code-coverage-reports-for-ketrew/ maybe with an update as to why it was forked. 
- [ ] test integration with 
  - [ ] ppx_inline_test 
  - [ ] qtest inline tests.

## Mailing list announcement draft

```
Hello,

We would like to announce the release of Bisect_ppx 1.0.0, a coverage tool for
OCaml:

  https://github.com/rleonid/bisect_ppx


You can see a live example of a coverage report here:

  http://rleonid.github.io/bisect_ppx/coverage/

Reports can also be submitted to Coveralls.io using ocveralls [1]. See an
example here [2].


Bisect_ppx is a fork of the original Bisect by Xavier Clerc, with extensive
further development. Differences from Bisect, and from earlier versions of
Bisect_ppx, include:

- nicer and more legible HTML reports,
- more thorough instrumentation, now including nested functions and or-patterns,
- improved compatibility with other PPX rewriters,
- an Ocamlbuild plugin, and
- many bugfixes, usage, performance, and documentation improvements.


Bisect_ppx was originally forked to update and maintain Bisect's PPX mode, with
the OCaml community moving to PPX. Bisect_ppx does not have Bisect's Camlp4
dependency. We do not believe that the original Bisect is being actively
maintained.


Regards,
Anton & Leonid


[1]: https://github.com/sagotch/ocveralls
[2]: https://coveralls.io/builds/4913198/source?filename=src%2Fsyntax%2FinstrumentPpx.ml
```