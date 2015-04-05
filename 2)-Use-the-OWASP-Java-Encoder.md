= Use the Java Encoder Project =

The general API pattern is to utilize the Java Encoder Project in your user interface code and wrap all variables added dynamically to HTML with a proper encoding function. The encoding pattern is <b>"Encode.forContextName(untrustedData)"</b>, where "ContextName" is the name of the target context and "untrustedData" is untrusted output.

== Basic HTML Context ==

 <body><%= <b>Encode.forHtml(UNTRUSTED)</b> %></body>

== HTML Content Context ==

 <textarea name="text"><%= <b>Encode.forHtmlContent(UNTRUSTED)</b> %></textarea>

== HTML Attribute context ==

 <input type="text" name="address" value="<%= <b>Encode.forHtmlAttribute(UNTRUSTED)</b> %>" />

Generally <b>Encode.forHtml(UNTRUSTED)</b> is also safe but slightly less efficient for the above two contexts (for textarea content and input value text) since it encodes more characters than necessary but might be easier for developers to use.

== CSS contexts ==

 <div style="width:<= <b>Encode.forCssString(UNTRUSTED)</b> %>">
 <div style="background:<= <b>Encode.forCssUrl(UNTRUSTED)</b> %>">

== Javascript Block context ==

  <script type="text/javascript">
  var msg = "<%= <b>Encode.forJavaScriptBlock(UNTRUSTED)</b> %>";
  alert(msg);
  </script>

== Javascript Variable context ==

  <button 
  onclick="alert('<%= <b>Encode.forJavaScriptAttribute(UNTRUSTED)</b> %>');">
  click me</button>

JavaScript Content Notes: <b>Encode.forJavaScript(UNTRUSTED)</b> is safe for the above two contexts, but encodes more characters and is less efficient.

== Encode URL parameter values ==
 <a href="/search?value=<%= <b>Encode.forUriComponent(UNTRUSTED)</b> %>&order=1#top">

== Encode REST URL parameters ==
 <a href="/page/<%= <b>Encode.forUriComponent(UNTRUSTED)</b> %>">

== Handling an Full Untrusted URL ==

When handling a full url with the OWASP Java encoder, first verify the URL is a legal URL.

 String url = validateURL(untrustedInput);

Then encode the URL as an HTML attribute when outputting to the page. Note the linkable text needs to be encoded in a different context.

  <a href="<%= <b>Encode.forHtmlAttribute(untrustedUrl)</b> %>">
  <%= <b>Encode.forHtmlContent(untrustedLinkName)</b> %>
  </a>

== To use in a JSP with EL ==

 <%@page contentType="text/html" pageEncoding="UTF-8"%>
 <!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN"
    "<nowiki>http://www.w3.org/TR/html4/loose.dtd</nowiki>">
 <%@taglib prefix="e" uri="<nowiki>https://www.owasp.org/index.php/OWASP_Java_Encoder_Project</nowiki>" %>
 <html>
    <head>
        <title><b><e:forHtml value="${param.title}" /></b></title>
    </head>
    <body>
        &lt;h1&gt;<b>${e:forHtml(param.data)}</b>&lt;/h1&gt;
    </body>
 </html>

Other contexts can be found in the org.owasp.Encode class methods, including CSS strings, CSS urls, XML contexts, URIs and URI components.