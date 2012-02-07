Add your project here. If you have lots of ideas, please create a separate page for your project and link it here. Adding more design and guidance information will improve the chances of the project actually getting completed.

## Core Development Projects

Project sizes:

* Small: suitable for a small branch or a Bachelor's research project.
* Medium: suitable for a GSoC project, Bachelor's research project, or a moderately-sized grant proposal.
* Large: suitable for a Master's thesis, Ph.D dissertation, etc.

<table>
<tr>
<td><b>Name</b></td>
<td><b>Size</b></td>
<td><b>Synopsis</b></td>
</tr>

<tr>
<td><a href="https://github.com/parrot/parrot/wiki/Copying-Garbage-Collector">Copying garbage collector</a></td>
<td>Large</td>
</tr>

<tr>
<td>Concurrent garbage collector</td>
<td>Medium</td>
</tr>

<tr>
<td><a href="https://github.com/parrot/parrot/wiki/TreeUnit">TreeUnit</a></td>
<td>Small</td>
<td>Create a tree unit test language for PAST and POST.</td>
</tr>

<tr>
<td>Context-threaded runcore</td>
<td>Medium</td>
</tr>

<tr>
<td>Polymorphic inline cache</td>
<td>Medium</td>
</tr>

<tr>
<td><a href="https://github.com/parrot/parrot/wiki/IMCC-Tasklist">IMCC improvements</a></td>
<td>Medium</td>
</tr>

<tr>
<td>NFG</td>
<td>Medium</td>
<td>Add NFG string normalization form (partially completed in a GSoC 2010 project).</td>
</tr>

<tr>
<td>GObject metamodel</td>
<td>Medium</td>
<td>Create an object metamodel for Parrot based on GObject.</td>
</tr>

<tr>
<td>Prototype-based metamodel</td>
<td>Medium</td>
<td>Create a prototype-based object metamodel suitable for languages like JavaScript.</td>
</tr>

<tr>
<td>Green threads</td>
<td>Small</td>
<td>Implement green threads in Parrot (partially done in a GSoC 2010 project).</td>
</tr>

<tr>
<td><a href="https://github.com/parrot/parrot/wiki/IO-Subsystem-Tasklist">I/O improvements</a></td>
<td>Large</td>
<td>Implement asynchronous I/O operations. May require threading improvements first.</td>
</tr>

<tr>
<td>D-BUS interface</td>
<td>Medium</td>
<td>Implement a D-BUS wrapper library for Parrot.</td>
</tr>

<tr>
<td>I18N support</td>
<td>Medium</td>
<td>Implement an I18N translation system so that all internal system messages can be translated into other languages.</td>
</tr>

<tr>
<td>CUDA bindings</td>
<td>Medium</td>
<td>Implement CUDA bindings for Parrot so applications can take advantage of GPU processing power.</td>
</tr>

<tr>
<td>Memory caching system</td>
<td>Small</td>
<td>Create an interface to 'memcached' on Parrot. The interface should allow storage and lookup of serialized PMC's, STRING's, and other arbitrary data.</td>
</tr>

<tr>
<td>LALR parser generator</td>
<td>Large</td>
<td>Create a LALR parser generator (similar to YACC/Bison) that runs on Parrot and generates pure PIR/PBC parsers.</td>
</tr>

<tr>
<td>Parrot Documentation Revision</td>
<td>Medium</td>
<td>Complete revision of Parrot's Documentation Set.</td>
</tr>

<tr>
<td>Web Services</td>
<td>Medium/Large</td>
<td>
This is actually a series of medium/large projects. <br />
Step 1: Create a <a href="http://tools.ietf.org/html/rfc3875">CGI</a>, <a href="http://python.ca/scgi/protocol.txt">SCGI</a>, and/or <a href="http://fastcgi.com">FastCGI</a> library for Parrot.<br />
Step 2: On top of that, create an easier interface like <a href="http://www.python.org/dev/peps/pep-3333/">WSGI</a>, <a href="http://rack.rubyforge.org/doc/SPEC.html">Rack</a>, or <a href="http://plackperl.org/">Plack</a> <br />
Step 3: On top of that, create a dead simple framework like <a href="http://perldancer.org/">Dancer</a>, <a href="http://www.sinatrarb.com/">Sinatra</a>, or even <a href="http://rubyonrails.com">Rails</a> or <a href="http://www.catalystframework.org/">Catalyst</a><br />
Step 4: World Domination
</td>

<tr>
<td>Sandboxing</td>
<td>Large</td>
<td>Create a system to protect the system from untrusted scripts</td>
</tr>

</table>

## Compiler Projects

Project sizes:

* Small: a toy language; based heavily on another language for which we have an existing compiler project.
* Medium: most general-purpose programming languages that don't have a large runtime libraries.
* Large: a particularly large language; a language with a particularly large and elaborate runtime library.

<table>
<tr>
<td><b>Language</b></td>
<td><b>Size</b></td>
<td><b>Website</b></td>
</tr>

<tr>
<td>Clojure</td>
<td>Medium</td>
<td><a href="http://http://clojure.org/">http://http://clojure.org/</a></td>
</tr>

<tr>
<td>Common Lisp</td>
<td>Large</td>
<td><a href="http://www.lispworks.com/documentation/HyperSpec/Front/index.htm">http://www.lispworks.com/documentation/HyperSpec/Front/index.htm</a></td>
</tr>

<tr>
<td>E</td>
<td>Medium</td>
<td><a href="http://erights.org">http://erights.org</a></td>
</tr>

<tr>
<td>ECMAScript</td>
<td>Medium</td>
<td><a href="http://www.ecma-international.org/publications/standards/Ecma-262.htm">http://www.ecma-international.org/publications/standards/Ecma-262.htm</a></td>
</tr>

<tr>
<td>Fantom</td>
<td>Medium</td>
<td><a href="http://fantom.org">http://fantom.org</a></td>
</tr>

<tr>
<td>Go</td>
<td>Large</td>
<td><a href="http://golang.org">http://golang.org</a></td>
</tr>

<tr>
<td>Groovy</td>
<td>Medium</td>
<td><a href="http://groovy.codehaus.org">http://groovy.codehaus.org</a></td>
</tr>

<tr>
<td>Java</td>
<td>Large</td>
<td><a href="http://www.oracle.com/technetwork/java/index.html">http://www.oracle.com/technetwork/java/index.html</a></td>
</tr>

<tr>
<td>MATLAB</td>
<td>Large</td>
<td><a href="http://www.mathworks.com/products/matlab/index.html">http://www.mathworks.com/products/matlab/index.html</a></td>
</tr>

<tr>
<td>PHP</td>
<td>Medium</td>
<td><a href="http://www.php.net">http://www.php.net</a></td>
</tr>

<tr>
<td>Pike</td>
<td>Medium</td>
<td><a href="http://pike.ida.liu.se">http://pike.ida.liu.se</a></td>
</tr>

<tr>
<td>Python 2 and 3</td>
<td>Large</td>
<td><a href="http://python.org">http://python.org</a></td>
</tr>

<tr>
<td>Scala</td>
<td>Medium</td>
<td><a href="http://www.scala-lang.org">http://www.scala-lang.org</a></td>
</tr>

<tr>
<td>Vala</td>
<td>Medium</td>
<td><a href="https://live.gnome.org/Vala">https://live.gnome.org/Vala</a></td>
</tr>
</table>