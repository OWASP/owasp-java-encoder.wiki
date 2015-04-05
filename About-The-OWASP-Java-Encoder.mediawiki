= Executive Overview =

The OWASP Java Encoder provides:

* Output Encoding functions to help stop XSS
* Java 1.5+ standalone library

= Introduction =

The OWASP Java Encoder is a Java 1.5+ simple-to-use drop-in high-performance encoder class with no dependencies and little baggage. This project will help Java web developers defend against Cross Site Scripting!

Cross-Site Scripting (XSS) attacks are a type of injection, in which malicious scripts (primarily JavaScript) are injected into otherwise trusted web sites. You can read more about Cross Site Scripting here: [[Cross-site_Scripting_%28XSS%29]]. One of the primary defenses to stop Cross Site Scripting is a technique called <i>Contextual Output Encoding</i>. You can read more about Cross Site Scripting prevention here: [[XSS_(Cross_Site_Scripting)_Prevention_Cheat_Sheet]].

= Contextual Output Encoding =

<i>Contextual Output Encoding</i> is a computer programming technique necessary to stop [https://www.owasp.org/index.php/XSS_Prevention_Cheat_Sheet Cross Site Scripting]. This project is a Java 1.5+ simple-to-use drop-in high-performance encoder class with no dependencies and little baggage. It provides numerous encoding functions to help defend against XSS in a variety of different HTML, JavaScript, XML and CSS contexts.

= Getting Started = 

The OWASP Java Encoder library is intended for quick contextual encoding with very little overhead, either in performance or usage. To get started, simply add the encoder-1.1.1.jar, import org.owasp.encoder.Encode and start encoding.

Please look at the [http://owasp-java-encoder.googlecode.com/svn/tags/1.1/core/apidocs/org/owasp/encoder/Encode.html javadoc for Encode] to see the variety of contexts for which you can encode. Tag libraries and JSP EL functions can be found in the encoder-jsp-1.1.1.jar.

= Licensing =

The OWASP Java Encoder is free to use under the [http://opensource.org/licenses/BSD-3-Clause New BSD License].

= Mailing List =

[https://lists.owasp.org/mailman/listinfo/owasp-java-encoder-project Java Encoder Mailing List]

= Project Leaders =
Lead Author:  Jeff Ichnowski [mailto:jeff.ichnowski@gmail.com @]<br/>
[https://www.owasp.org/index.php/User:Jmanico Jim Manico] [mailto:jim.manico@owasp.org @]<br/>
[https://www.owasp.org/index.php/User:Jeremy_Long Jeremy Long] [mailto:jeremy.long@owasp.org @]

= Quick Download =

* [http://search.maven.org/remotecontent?filepath=org/owasp/encoder/encoder/1.1.1/encoder-1.1.1.jar encoder-1.1.1.jar]
* [http://search.maven.org/remotecontent?filepath=org/owasp/encoder/encoder-jsp/1.1.1/encoder-jsp-1.1.1.jar encoder-jsp-1.1.1.jar]

= News and Events =
* [Apr 2015] Moved to GitHub
* [Feb 2015] Removed ThreadLocal use from trunk
* [20 Mar 2014] Doc additions
* [5 Feb 2014] New Wiki
* [4 Feb 2014] 1.1.1 Released

= Deploy the Java Encoder Project =

The OWASP Java Encoder version 1.1.1 is now available in central!

[http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.owasp.encoder%22 OWASP Encoder at Maven Central].

== Core ==
Direct Download: [http://search.maven.org/remotecontent?filepath=org/owasp/encoder/encoder/1.1.1/encoder-1.1.1.jar encoder-1.1.1.jar]

== Maven for Core Encoder == 
 <dependency>
    <groupId>org.owasp.encoder</groupId>
    <artifactId>encoder</artifactId>
    <version>1.1.1</version>
 </dependency>

== JSP Tag Library ==
Direct Download: [http://search.maven.org/remotecontent?filepath=org/owasp/encoder/encoder-jsp/1.1.1/encoder-jsp-1.1.1.jar encoder-jsp-1.1.1.jar]

=== Maven for JSP Tag Library ===
 <dependency>
    <groupId>org.owasp.encoder</groupId>
    <artifactId>encoder-jsp</artifactId>
    <version>1.1.1</version>
 </dependency>

= Grave Accent Issue = 

The following describes the Grave Accent XSS issue with unpatched versions of Internet Explorer. Thank you to <b>Rafay Baloch</b> for bringing this to our attention and to <b>Jeff Ichnowski</b> for the workaround.

== Introduction ==

The grave accent (`), ASCII 96, hex 60 ([http://en.wikipedia.org/wiki/Grave_accent wikipedia]) is subject to a critical flaw in unpatched Internet Explorer.  There is no possible encoding of the character that can avoid the issue. For a more in depth presentation on the issue discussed herein, please see [http://www.slideshare.net/x00mario/the-innerhtml-apocalypse Mario Heidrech's presentation].

== Background ==

In Internet Explorer, the grave accent is usable as an HTML attribute quotation character, equivalent to single and double quotes.  Specifically, IE treats the following as equivalent:

 <body><b><%= Encode.forHtml(textValue) %>" /></b></body>

 <input value="this is the value">
 <input value=`this is the value`>

It is an IE extension, is not in HTML specifications ([http://www.w3.org/TR/REC-html40/intro/sgmltut.html#h-3.2.2 HTML4], [http://www.w3.org/TR/html5/syntax.html#attributes-0 HTML5]), and is probably not well supported in other browsers.

== The Issue ==

The following HTML snippet, demonstrates the cross-site scripting vulnerability related to grave accents on unpatched Internet Explorer:

 <div id=a><input value="``onmouseover=alert(1)"></div> 
 <div id=b></div>
 <script>b.innerHTML=a.innerHTML</script>

When this snippet is run in Internet Explorer the following steps happen:

# Two div elements are created with id's "a" and "b"
# The script executes "a.innerHTML" which returns:

 <input value=``onmouseover=alert(1)>

# The script sets "b.innerHTML" to the value from (2) and is converted to the DOM equivalent of

 <input value="" onmouseover="alert(1)">

The XSS issue arises from IE returning a value from innerHTML that it does not parse back into the original DOM.  Patched version of IE fix this issue by returning the XSS value as a double-quoted attribute. The issue is complicated by the fact that no possible encoding of the grave accent can avoid this issue.  

When...

 <input value="&#96;&#96;onmouseover=alert(1)">

...is the input, "a.innerHTML" returns the same XSS vector as it does without the encoding.

== Recommend Solution ==

Our recommended workaround is to update any JavaScript based innerHTML read to replace the accent grave with a numeric entity encoded form: "&#96;".  As an example, the following change to the XSS vulnerable code above fixes the issue:

 <script>a.innerHTML=b.innerHTML.replace(/`/g, "&#96;");</script>

This can be done in any library code that reads the innerHTML.  To follow how this addresses the issue, the innerHTML from step 2 of the issue is converted to:

 <input value=&#x26;#96;&#x26;#96;onmouseover=alert(1)>

Since the browser will no longer see the grave accents as an empty attribute, it will convert the input back to a copy of its original DOM.

== Other Possible Solutions ==

As there is no encoding option available, the following options are available to web application authors:

# Do not use innerHTML copies
# Filter out the accent grave from any user input
# Clean up grave accents when using an innerHTML copy

== OWASP Java Encoder Library Related Changes ==

The OWASP Java Encoder Library at its core is intended to be a XSS safe _encoding_ library.  The grave accent is a legitimate and frequently used character, that cannot be encoded to avoid this bug in unpatched versions of IE.  With enough user feedback, we may update the library to include one of the following options: (1) alternate, drop-in build that filters grave accents, with unchanged API, (2) new filtering methods.