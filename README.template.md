<% it.projectApiUrl = "https://codeberg.org/api/v1/repos/juke/" + it.name %><% it.project = await fetch(it.projectApiUrl).then(r => r.json()) %><%~ await include("HEADER.template.md", {...it}) %>

<%= it.readme %>

<%~ await include("FOOTER.template.md", {...it}) %>
