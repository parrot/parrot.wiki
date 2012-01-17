## Parrot-Based Implementations of Programming Languages


There are many languages that have been built using the Parrot Compiler Tools (PCT) all of which are in various stages of development. This page tracks the status of these projects and provides information on where to find them.

Some of these languages live in the Parrot repository. Two demo languages - abc and Squaak - can be found in the examples/languages directory. Also, nqp-rx and winxed are included in the ext directory as they are frequently used during Parrot development. However, the other languages are developed outside the Parrot repository.

Note that several languages that used to live in the Parrot repository have been moved to  https://github.com/parrot. To get a copy of the source code for one of these languages (e.g. lolcode), use the following git command:

    git clone git://github.com/parrot/lolcode lolcode

However, we strongly encourage you to instead use Parrot's package manager: Plumage. See the [Plumage wiki](http://trac.parrot.org/parrot/wiki/GettingStartedWithPlumage) for how to use it.

## Actively Maintained Languages


<table>
  <tr>
    <td>Name</td>
    <td>Language</td>
    <td>Written in</td>
    <td>Builds against</td>
    <td>Passing tests</td>
    <td>Completeness</td>
    <td>Development</td>
  </tr>

  <tr>
    <td><a href="https://github.com/parrot/parrot/tree/master/examples/pir/befunge">befunge</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Befunge">Befunge-93</a></td>
    <td>PIR/td>
    <td>Parrot 3.3.0</td>
    <td>1/1 (100%)</td>
    <td>Semistable</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/jnthn/blizkost/">Blizkost</a></td>
    <td><a href="http://www.perl.org/">Perl 5</a> on Parrot</td>
    <td>PIR</td>
    <td>Parrot 3.3.0</td>
    <td>102</td>
    <td>Prototype</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="https://github.com/parrot/cardinal/">cardinal</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Ruby_(programming_language)">Ruby</a> 1.9</td>
    <td>Perl6Grammar</td>
    <td>Parrot 3.3.0</td>
    <td><a href="http://smolder.parrot.org/app/projects/smoke_reports/10">Smoke reports</a></td>
    <td>Development?</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://code.google.com/p/close">Close</a></td>
    <td><a href="http://en.wikipedia.org/wiki/C_(programming_language)">C</a>-like language</td>
    <td>Perl6Grammar</td>
    <td>Parrot 1.3.0</td>
    <td>?</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="https://github.com/TiMBuS/fun">Fun</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Joy_(programming_language)">Joy</a></td>
    <td>Perl6Grammar</td>
    <td>Parrot 2.3.0</td>
    <td>25/25 (100%)</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://bschmalhofer.github.com/hq9plus/">hq9plus</a></td>
    <td><a href="http://www.esolangs.org/wiki/HQ9_Plus">HQ9 Plus</a></td>
    <td>Perl6Grammar</td>
    <td>Parrot 3.3.0</td>
    <td>13/13 (100%)</td>
    <td>Stable</td>
    <td>Maintainance</td>
  </tr>

  <tr>
    <td><a href="http://code.google.com/p/parrot-jvm/">jvm</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Java_vm">Java VM</a> bytecode translator</td>
    <td>C, Perl, PIR</td>
    <td>Parrot 0.8.2-devel</td>
    <td>-</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/leto/kea">Kea</a></td>
    <td><a href="http://www.factorcode.org/">Factor</a></td>
    <td>PIR/NQP</td>
    <td>Parrot 2.0.0</td>
    <td>1/1</td>
    <td>Prototype</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/fperrad/lua">lua</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Lua_(programming_language)">Lua</a> 5.1</td>
    <td>Perl6Grammar</td>
    <td>Parrot 3.3.0</td>
    <td><a href="http://smolder.parrot.org/app/projects/smoke_reports/7">Smoke reports</a></td>
    <td>Development?</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/fperrad/markdown/">markdown</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Markdown">Markdown</a></td>
    <td>Perl6Grammar</td>
    <td>Parrot 3.3.0</td>
    <td>56/56 (100%)</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/leto/nqptap">nqpTAP</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Test_Anything_Protocol">TAP</a> harness for NQP</td>
    <td>NQP</td>
    <td>trunk</td>
    <td></td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/perl6/nqp-rx">NQP-rx</a></td>
    <td>Not Quite Perl 6, with <a href="http://en.wikipedia.org/wiki/Regular_expressions">regular
    expressions</a></td>
    <td>Perl6Grammar</td>
    <td>Parrot 2.4.0</td>
    <td><a href="http://smolder.parrot.org/app/projects/smoke_reports/8">Smoke reports</a></td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/partcl/partcl">partcl</a></td>
    <td><a href="http://tcl.tk/">Tcl</a></td>
    <td>PIR, C(PMC)</td>
    <td><a href="http://code.google.com/p/partcl/wiki/PartclSource">Version</a></td>
    <td>Failing several tests against latest parrot</td>
    <td>Development</td>
    <td>inactive</td>
  </tr>

  <tr>
    <td><a href="http://github.com/partcl/partcl-nqp">partcl-nqp</a></td>
    <td><a href="http://tcl.tk/">Tcl</a></td>
    <td>NQP-rx/PIR</td>
    <td>Parrot 2.3.0</td>
    <td>Failing several tests against latest parrot</td>
    <td>Development</td>
    <td>inactive</td>
  </tr>

  <tr>
    <td><a href="http://github.com/chrisdolan/perk/tree/master">Perk</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Java_(programming_language)">Java</a></td>
    <td>Perl6Grammar</td>
    <td>Parrot 0.9.0-devel</td>
    <td>?</td>
    <td>Prototype</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="https://github.com/bschmalhofer/pipp">Pipp</a></td>
    <td><a href="http://en.wikipedia.org/wiki/PHP">PHP</a></td>
    <td>Perl6Grammar</td>
    <td>Parrot 1.4.0</td>
    <td><a href="http://smolder.plusthree.com/app/public_projects/smoke_reports/10">Smoke reports</a></td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="https://github.com/parrot/pir">PIR</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Parrot_intermediate_representation">Parrot Intermediate Representation</a></td>
    <td>Perl6Grammar</td>
    <td>Parrot 0.8.1-devel</td>
    <td>? (1)</td>
    <td>Semistable</td>
    <td>Maintenance</td>
  </tr>

  <tr>
    <td><a href="http://github.com/parrot/pir">PIRATE</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Parrot_intermediate_representation">Parrot Intermediate Representation</a></td>
    <td>NQP-rx</td>
    <td>Parrot 2.4.0</td>
    <td>? (1)</td>
    <td>Active</td>
    <td>Development</td>
  </tr>

  <tr>
    <td><a href="http://github.com/leto/plparrot">PL/Parrot</a></td>
    <td>Parrot embedded in <a href="http://en.wikipedia.org/wiki/PostgreSQL">PostgreSQL</a></td>
    <td>C/Perl 5</td>
    <td>Parrot 1.7.0</td>
    <td>? (1)</td>
    <td>Alpha</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/stefano/primitivearc/">primitivearc</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Arc_(programming_language)">Arc</a></td>
    <td>PIR</td>
    <td>Parrot 1.4.0</td>
    <td>?/230</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://code.google.com/p/porcupinepascal/">Porcupine</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Pascal_(programming_language)">Pascal</a></td>
    <td>Perl6Grammar</td>
    <td>Parrot 1.4.0</td>
    <td>115/116</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://bitbucket.org/allison/pynie">pynie</a></td>
    <td><a href="http://python.org/">Python</a></td>
    <td>Perl6Grammar</td>
    <td>Parrot 2.3.0</td>
    <td>175/175 (100%)</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/rakudo/rakudo">Rakudo Perl 6</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Perl_6">Perl 6</a></td>
    <td>Perl6Grammar, Perl</td>
    <td>Parrot 3.3.0</td>
    <td>236/236 (100%) (3)</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://bitbucket.org/riffraff/shakespeare-parrot/">shakespeare-parrot</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Shakespeare_(programming_language)">Shakespeare</a></td>
    <td>Perl6Grammar</td>
    <td>Parrot 3.3.0</td>
    <td>61/64</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/leto/tapir">Tapir</a></td>
    <td><a href="http://en.wikipedia.org/wiki/Test_Anything_Protocol">TAP</a> Harness for Parrot</td>
    <td>PIR</td>
    <td>Parrot 2.0.0</td>
    <td>100/100</td>
    <td>Prototype</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/NotFound/winxed">Winxed</a></td>
    <td><a href="http://winxed.org">A JavaScript-alike language</a></td>
    <td>C++</td>
    <td>Parrot 2.3.0</td>
    <td>114/114</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/fperrad/wmlscript/">WMLScript</a></td>
    <td><a href="http://en.wikipedia.org/wiki/WMLScript">WMLScript</a></td>
    <td>PIR</td>
    <td>Parrot 3.3.0</td>
    <td>?/417</td>
    <td>Development</td>
    <td>Semi-active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/fperrad/xml/">XML</a></td>
    <td><a href="http://en.wikipedia.org/wiki/XML">XML</a> and <a href="http://en.wikipedia.org/wiki/Simple_API_for_XML">SAX</a>-like parser</td>
    <td>Perl6Grammar</td>
    <td>Parrot 3.3.0</td>
    <td>30/30</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/ekiru/squaak-tutorial">Squaak</a></td>
    <td><a href="http://en.wikibooks.org/wiki/Parrot_Virtual_Machine/Squaak_Tutorial">Demo language for PCT</a></td>
    <td>NQP-rx/PIR</td>
    <td>HEAD</td>
    <td>?</td>
    <td>Development</td>
    <td>Active</td>
  </tr>

  <tr>
    <td><a href="http://github.com/perl6/roast">roast</a></td>
    <td><a href="http://perlcabal.org/syn/">Perl 6 spec</a> tests</td>
    <td>Perl 6</td>
    <td>HEAD</td>
    <td>?</td>
    <td>Development</td>
    <td>Active</td>
  </tr>
</table>

* (1) I couldn't get one or more tests to run on my system.
* (2) As per README/documentation.
* (3) Basic tests only.

### Status

So it's easy to tell what's going on with a project, I'll categorize statuses on the basis of two criteria:

* Completeness: stable, semistable, development, prototype, unknown
  * Stable: Claims to be version 1.0, 2.0, etc.; tests appear to cover a usable subset of functionality.
  * Semistable: Stable to a deprecated or old standard; can be extended to the latest standard.
  * Development: Claims to be version 0.1, 0.2, etc.; large functionality missing.
  * Prototype: Claims to be development, prototype or no version number; only basic functionality is in.
* Development: active, maintenance, dormant, inactive
  * Active: Major changes in the last month.
  * Maintenance: Minor changes in the last month; only really applicable to stable/semistable languages.
  * Dormant: No major changes in the last month; bugfixes and occasional commits are still being made.
  * Inactive: No changes in the last three months.
  * Retired: No plans to maintain or continue development, open for adoption