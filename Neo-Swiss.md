```css

html {
  background: #F2F1EC !important;
  background-image: none !important;
}

html body {
  margin: 0 !important;
  padding: 0 !important;
  background: #F2F1EC !important;
  background-image: none !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 15px !important;
  line-height: 1.45 !important;
}

html body input,
html body select,
html body textarea,
html body button {
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif;
}

::selection {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer a,
#outer a:link,
#outer a:visited {
  color: #111111;
  text-decoration: none;
  border-bottom: 0;
}

#outer a:hover,
#outer a:focus {
  color: #111111;
  background: #D7FF3A;
}

#outer a:focus-visible,
#outer button:focus-visible,
#outer input:focus-visible,
#outer select:focus-visible,
#outer textarea:focus-visible,
#outer summary:focus-visible,
#outer [tabindex]:focus-visible {
  outline: 2px solid #1238FF !important;
  outline-offset: 2px !important;
}

#outer #header a:focus-visible,
#outer #header button:focus-visible,
#outer #header input:focus-visible,
#outer #footer a:focus-visible,
#outer #footer button:focus-visible {
  outline-color: #D7FF3A !important;
}

#outer #header *,
#outer #header *:before,
#outer #header *:after,
#outer #dashboard *,
#outer #footer *,
#modal,
#modal *,
#outer #tos_prompt,
#outer #tos_prompt *,
.autocomplete .dropdown,
.autocomplete .dropdown * {
  border-radius: 0 !important;
  text-shadow: none !important;
  box-shadow: none !important;
}

#outer .landmark,
#outer h2.landmark,
#outer h3.landmark,
#outer h4.landmark,
#outer h5.landmark,
#outer h6.landmark,
#outer .landmark.heading,
#outer #main .landmark,
#outer #main li.blurb > .landmark,
#outer #main .userstuff .landmark,
#outer #main .actions .landmark,
#outer #main form .landmark,
#outer #main label.landmark,
#outer #main dt.landmark,
#outer #main ul.landmark.skip,
#outer #header p.landmark.skip {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  min-height: 0 !important;
  margin: -1px !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  white-space: nowrap !important;
  float: none !important;
  opacity: 0 !important;
}

#outer #skiplinks,
#skiplinks {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  z-index: 999 !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #skiplinks li,
#skiplinks li {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #skiplinks a,
#skiplinks a {
  position: absolute !important;
  top: 8px !important;
  left: -999em !important;
  display: block !important;
  padding: 10px 14px !important;
  background: #D7FF3A !important;
  color: #111111 !important;
  border: 1px solid #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 12px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #skiplinks a:focus,
#skiplinks a:focus {
  left: 8px !important;
}

#outer #main img {
  max-width: 100% !important;
}

#outer #main pre {
  overflow-x: auto !important;
}

#outer #main .news,
#outer #main.home .news,
#outer #main ul.news,
#outer #main .news.module,
#outer #main .social,
#outer #main .social.module,
#outer #main .follow,
#outer #main.home .social,
#outer #main.home .follow,
#outer #main .splash .news,
#outer #main .splash .social,
#outer #main .splash .follow,
#outer #main p.muted.notice,
#outer #main .notice.muted,
#outer p.muted.notice {
  display: none !important;
}

#outer #main .own,
#outer #main .draft,
#outer #main .unread,
#outer #main .child,
#outer #main .unwrangled,
#outer #main .unreviewed,
#outer #dashboard.own {
  opacity: 1 !important;
}

#outer,
#outer.wrapper {
  float: none !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
  overflow-x: clip !important;
}

#outer #inner,
#outer #inner.wrapper,
#inner {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  column-gap: 40px !important;
  float: none !important;
  width: auto !important;
  max-width: none !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 4vw 88px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #inner > * {
  box-sizing: border-box !important;
  min-width: 0 !important;
}

#outer #inner > .clear,
#outer #inner > div.clear {
  display: none !important;
}

#outer #main,
#outer #main.region,
#outer #inner > #main,
#outer #main.dashboard,
#outer #dashboard ~ #main {
  display: flow-root;
  flex: 999 1 560px !important;
  float: none !important;
  clear: none !important;
  position: relative !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 44px 0 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main .wrapper,
#outer #main div.wrapper {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main .region,
#outer #main .group,
#outer #main .module,
#outer #main .index,
#outer #main .toggled,
#outer #main .dynamic,
#outer #main .system,
#outer #main .thread,
#outer #main .even,
#outer #main .odd {
  background-image: none !important;
  box-shadow: none !important;
}

#outer #main .index li:nth-of-type(odd):not(.blurb),
#outer #main .index li:nth-of-type(even):not(.blurb),
#outer #main dl.index dd:nth-of-type(even),
#outer #main dl.index dd:nth-of-type(odd),
#outer #main .statistics .index li:nth-of-type(even),
#outer #main .splash li:nth-of-type(even),
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd,
#outer #main ul.thread li.even,
#outer #main ul.thread li.odd {
  background: transparent !important;
  background-image: none !important;
}

#outer #header,
#outer #header.region,
#header {
  position: relative !important;
  z-index: 50 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  float: none !important;
  width: auto !important;
  max-width: none !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 4vw !important;
  background: #1238FF !important;
  background-image: none !important;
  color: #FFFFFF !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #header > * {
  box-sizing: border-box !important;
  min-width: 0 !important;
}

#outer #header .clear,
#outer #header div.clear {
  display: none !important;
}

#outer #header .primary,
#outer #header .user,
#outer #header .actions,
#outer #header .navigation,
#outer #header li,
#outer #header p,
#outer #header fieldset,
#outer #header form,
#outer #header .dropdown {
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
}

#outer #header #greeting,
#outer #header #login {
  order: 1 !important;
  flex: 1 1 100% !important;
  position: relative !important;
  z-index: 60 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  min-height: 40px !important;
  margin: 0 -4vw !important;
  padding: 0 4vw !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #7189FF !important;
}

#outer #header ul.user,
#outer #header #greeting ul.user,
#outer #header #login ul.user {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  float: none !important;
  position: relative !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
  opacity: 1 !important;
}

#outer #header ul.user > li,
#outer #header #login p.user,
#outer #header #login p.user.actions {
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-right: 1px solid #7189FF !important;
}

#outer #header ul.user > li > a,
#outer #header ul.user > li > form button,
#outer #header ul.user > li > form input[type="submit"],
#outer #header ul.user > li > button,
#outer #header #login p.user a,
#outer #header #login > p a {
  appearance: none !important;
  display: flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  height: 40px !important;
  margin: 0 !important;
  padding: 0 16px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  color: #FFFFFF !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  line-height: 1 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  white-space: nowrap !important;
  cursor: pointer !important;
}

#outer #header ul.user > li:first-child > a,
#outer #header #login p.user a {
  padding-left: 0 !important;
}

#outer #header ul.user > li.dropdown > a:after {
  content: "\2193" !important;
  margin-left: 7px !important;
}

#outer #header ul.user > li > a:hover,
#outer #header ul.user > li > a:focus,
#outer #header ul.user > li.dropdown:hover > a,
#outer #header ul.user > li.open > a,
#outer #header ul.user > li > form button:hover,
#outer #header #login p.user a:hover,
#outer #header #login p.user a:focus {
  background: transparent !important;
  color: #D7FF3A !important;
}

#outer #header #greeting p.icon,
#outer #header #greeting .icon,
#outer #header .user p.icon,
#outer #header p.icon,
#outer #header img.icon {
  display: none !important;
}

#outer #header h1.heading {
  order: 2 !important;
  flex: 1 1 100% !important;
  position: relative !important;
  z-index: 1 !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 3.4vw 0 2.6vw !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  text-align: left !important;
  white-space: nowrap !important;
  overflow: visible !important;
}

#outer #header h1.heading a,
#outer #header h1.heading a:link,
#outer #header h1.heading a:visited {
  display: inline-block !important;
  position: relative !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 10.6vw !important;
  font-weight: 700 !important;
  line-height: 0.8 !important;
  letter-spacing: -0.055em !important;
  text-indent: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
  white-space: nowrap !important;
}

#outer #header h1.heading a span {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  clip: auto !important;
  overflow: visible !important;
  color: inherit !important;
  font: inherit !important;
  letter-spacing: inherit !important;
}

#outer #header h1.heading a img,
#outer #header img.logo,
#outer #header .logo {
  display: none !important;
}

#outer #header h1.heading sup,
#outer #header .heading sup {
  display: inline-block !important;
  position: relative !important;
  top: 0 !important;
  vertical-align: top !important;
  margin: 0.7vw 0 0 1.4vw !important;
  padding: 5px 9px 4px !important;
  background: #D7FF3A !important;
  color: #111111 !important;
  border-radius: 999px !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #header h1.heading a:hover,
#outer #header h1.heading a:focus {
  background: transparent !important;
  color: #D7FF3A !important;
}

#outer #header nav,
#outer #header > ul.primary {
  order: 3 !important;
  flex: 1 1 100% !important;
  position: relative !important;
  z-index: 55 !important;
  float: none !important;
  width: auto !important;
  margin: 0 -4vw !important;
  padding: 0 4vw !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #7189FF !important;
}

#outer #header nav {
  display: block !important;
}

#outer #header nav > ul.primary {
  margin: 0 !important;
  padding: 0 !important;
  border-top: 0 !important;
}

#outer #header ul.primary {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  float: none !important;
  clear: none !important;
  height: auto !important;
  min-height: 0 !important;
  list-style: none !important;
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
}

#outer #header ul.primary > li {
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  margin: 0 -1px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-left: 1px solid #7189FF !important;
  border-right: 1px solid #7189FF !important;
}

#outer #header ul.primary > li + li:before {
  content: none !important;
}

#outer #header ul.primary > li > a,
#outer #header .primary > li > a {
  display: flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  height: 48px !important;
  margin: 0 !important;
  padding: 0 22px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  color: #FFFFFF !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 12px !important;
  font-weight: 700 !important;
  line-height: 1 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  white-space: nowrap !important;
}

#outer #header ul.primary > li.dropdown > a:after {
  content: "\2193" !important;
  margin-left: 10px !important;
  font-weight: 400 !important;
}

#outer #header ul.primary > li > a:hover,
#outer #header ul.primary > li > a:focus,
#outer #header ul.primary > li.dropdown:hover > a,
#outer #header ul.primary > li.open > a,
#outer #header .primary .dropdown:hover > a,
#outer #header .primary .open > a {
  background: #D7FF3A !important;
  color: #111111 !important;
  text-decoration: none !important;
}

#outer #header ul.primary > li.search,
#outer #header li.search {
  display: flex !important;
  align-items: center !important;
  flex: 0 1 440px !important;
  margin-left: auto !important;
  margin-right: 0 !important;
  padding: 7px 0 7px 18px !important;
  border-right: 0 !important;
  border-left: 1px solid #7189FF !important;
}

#outer #header ul.primary > li.search ~ li {
  margin-left: 0 !important;
}

#outer #header li.search form,
#outer #header li.search fieldset,
#outer #header li.search p,
#outer #header li.search form.search {
  display: flex !important;
  align-items: center !important;
  flex: 1 1 auto !important;
  float: none !important;
  width: 100% !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #header .search label.landmark,
#outer #header li.search label {
  position: static !important;
  display: block !important;
  flex: 0 0 auto !important;
  width: auto !important;
  height: auto !important;
  margin: 0 12px 0 0 !important;
  padding: 0 !important;
  clip: auto !important;
  overflow: visible !important;
  opacity: 1 !important;
  color: #FFFFFF !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #header .search input[type="text"],
#outer #header .search input[type="search"],
#outer #header .search input.text,
#outer #header #site_search,
#outer #header input#site_search {
  flex: 1 1 auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  height: 34px !important;
  margin: 0 !important;
  padding: 0 10px !important;
  background: #FFFFFF !important;
  background-image: none !important;
  color: #111111 !important;
  border: 0 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 13px !important;
  line-height: 34px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-align: left !important;
}

#outer #header .search input[type="text"]:focus,
#outer #header #site_search:focus {
  outline: 2px solid #D7FF3A !important;
  outline-offset: 0 !important;
}

#outer #header .search .submit,
#outer #header .search span.submit,
#outer #header .search span.submit.actions,
#outer #header .search span.actions,
#outer #header #search .submit {
  display: flex !important;
  align-items: stretch !important;
  flex: 0 0 auto !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #header .search input[type="submit"],
#outer #header .search input.button,
#outer #header .search .button,
#outer #header #search .button,
#outer #header input.button[type="submit"] {
  appearance: none !important;
  display: block !important;
  position: static !important;
  top: auto !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: 34px !important;
  margin: 0 !important;
  padding: 0 16px !important;
  background: #D7FF3A !important;
  background-image: none !important;
  color: #111111 !important;
  border: 0 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 34px !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #header .search input[type="submit"]:hover,
#outer #header .search .button:hover,
#outer #header input.button[type="submit"]:hover {
  background: #FFFFFF !important;
  color: #111111 !important;
}

#outer #header .search .tip,
#outer #header .search [role="tooltip"],
#outer #header #site_search_tooltip {
  display: none !important;
}

#outer #header .menu,
#outer #header ul.menu,
#outer #header .dropdown .menu,
#outer #header #user_nav .menu {
  position: absolute !important;
  top: 100% !important;
  left: -1px !important;
  right: auto !important;
  bottom: auto !important;
  z-index: 200 !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 230px !important;
  max-width: 320px !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  list-style: none !important;
  background: #F2F1EC !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  box-shadow: 6px 6px 0 #111111 !important;
  text-align: left !important;
}

#outer #header ul.user > li.dropdown > .menu,
#outer #header #greeting li.dropdown > .menu {
  left: 0 !important;
}

#outer #header .menu li,
#outer #header ul.menu li {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
}

#outer #header .menu li:last-child,
#outer #header ul.menu li:last-child {
  border-bottom: 0 !important;
}

#outer #header .menu a,
#outer #header ul.menu a,
#outer #header .menu button,
#outer #header .menu input[type="submit"] {
  appearance: none !important;
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: auto !important;
  margin: 0 !important;
  padding: 11px 14px 10px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  line-height: 1.3 !important;
  letter-spacing: 0.05em !important;
  text-align: left !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  white-space: nowrap !important;
  cursor: pointer !important;
}

#outer #header .menu form,
#outer #header .menu form.button_to {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header .menu a:hover,
#outer #header .menu a:focus,
#outer #header ul.menu a:hover,
#outer #header ul.menu a:focus,
#outer #header .menu button:hover,
#outer #header .menu input[type="submit"]:hover {
  background: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #header #small_login,
#outer #small_login {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  z-index: 200 !important;
  box-sizing: border-box !important;
  width: 320px !important;
  max-width: 92vw !important;
  margin: 0 !important;
  padding: 20px !important;
  background: #F2F1EC !important;
  color: #111111 !important;
  border: 1px solid #111111 !important;
  box-shadow: 8px 8px 0 #111111 !important;
  text-align: left !important;
}

#outer #header #small_login form,
#outer #header #small_login fieldset,
#outer #header #small_login dl,
#outer #header #small_login dt,
#outer #header #small_login dd,
#outer #header #small_login p,
#outer #header #small_login ul,
#outer #header #small_login li {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  list-style: none !important;
}

#outer #header #small_login label,
#outer #header #small_login dt {
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1.5 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
}

#outer #header #small_login input[type="text"],
#outer #header #small_login input[type="password"],
#outer #header #small_login input[type="email"] {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: 40px !important;
  margin: 0 !important;
  padding: 0 10px !important;
  background: #FFFFFF !important;
  color: #111111 !important;
  border: 1px solid #111111 !important;
  font-size: 14px !important;
}

#outer #header #small_login input[type="checkbox"] {
  appearance: none !important;
  display: inline-block !important;
  width: 16px !important;
  height: 16px !important;
  margin: 0 8px 0 0 !important;
  vertical-align: -3px !important;
  background: #FFFFFF !important;
  border: 1px solid #111111 !important;
}

#outer #header #small_login input[type="checkbox"]:checked {
  background: #1238FF !important;
  box-shadow: inset 0 0 0 3px #FFFFFF !important;
}

#outer #header #small_login input[type="submit"] {
  appearance: none !important;
  display: inline-block !important;
  width: auto !important;
  height: auto !important;
  margin: 6px 0 0 !important;
  padding: 11px 20px 10px !important;
  background: #111111 !important;
  color: #F2F1EC !important;
  border: 0 !important;
  border-radius: 999px !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #header #small_login input[type="submit"]:hover {
  background: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #header #small_login a {
  display: inline !important;
  height: auto !important;
  padding: 0 !important;
  color: #111111 !important;
  font-size: 13px !important;
  text-decoration: underline !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
}

#outer #header #small_login a:hover {
  background: #D7FF3A !important;
}

#outer #header h2.collections,
#outer #header .collections.heading {
  order: 4 !important;
  flex: 1 1 100% !important;
  display: block !important;
  margin: 0 !important;
  padding: 16px 0 18px !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #7189FF !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 24px !important;
  font-weight: 700 !important;
  line-height: 1.05 !important;
  letter-spacing: -0.03em !important;
  text-align: left !important;
  text-transform: none !important;
}

#outer #header h2.collections a {
  color: #D7FF3A !important;
}

#outer #header .donate,
#outer #header .banner,
#outer #header #admin-banner,
#outer #header .admin-banner {
  order: 5 !important;
  flex: 1 1 100% !important;
  margin: 0 -4vw !important;
}

#outer #admin-banner,
#outer .admin-banner,
#outer #header .donate,
#outer #header .banner {
  position: relative !important;
  z-index: 1 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 20px !important;
  box-sizing: border-box !important;
  margin: 0 !important;
  padding: 12px 4vw !important;
  background: #D7FF3A !important;
  background-image: none !important;
  color: #111111 !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
  font-size: 14px !important;
  line-height: 1.5 !important;
}

#outer #admin-banner blockquote,
#outer #admin-banner .userstuff,
#outer .admin-banner blockquote {
  flex: 1 1 320px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-size: 14px !important;
  font-style: normal !important;
}

#outer #admin-banner blockquote p,
#outer #admin-banner .userstuff p {
  margin: 0 !important;
}

#outer #admin-banner a,
#outer .admin-banner a,
#outer #header .banner a {
  color: #111111 !important;
  text-decoration: underline !important;
}

#outer #admin-banner form,
#outer #admin-banner p.submit,
#outer #admin-banner .submit {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #admin-banner input[type="submit"],
#outer #admin-banner button {
  appearance: none !important;
  padding: 7px 13px 6px !important;
  background: #111111 !important;
  color: #D7FF3A !important;
  border: 0 !important;
  border-radius: 999px !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region,
#outer #dashboard.region.own,
#outer #dashboard.module,
#dashboard {
  flex: 1 1 200px !important;
  position: relative !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-height: 0 !important;
  margin: 44px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  content: none !important;
  display: none !important;
}

#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.actions,
#outer #dashboard > ul.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 0 20px !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #111111 !important;
  border-left: 1px solid #111111 !important;
  text-align: left !important;
}

#outer #dashboard > ul > li,
#outer #dashboard ul.navigation > li,
#outer #dashboard ul.navigation.actions > li {
  flex: 1 1 150px !important;
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-right: 1px solid #111111 !important;
  border-bottom: 1px solid #111111 !important;
}

#outer #dashboard a,
#outer #dashboard li a,
#outer #dashboard .actions a,
#outer #dashboard span.current,
#outer #dashboard li > .current {
  display: block !important;
  box-sizing: border-box !important;
  height: auto !important;
  margin: 0 !important;
  padding: 10px 12px 9px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  line-height: 1.3 !important;
  letter-spacing: 0.05em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  white-space: normal !important;
  overflow-wrap: anywhere !important;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #dashboard li.current,
#outer #dashboard span.current,
#outer #dashboard li > .current,
#outer #dashboard li.current > a,
#outer #dashboard li.current > span {
  background: #1238FF !important;
  color: #FFFFFF !important;
  font-weight: 700 !important;
}

#outer #dashboard span.current:before,
#outer #dashboard li.current > a:before,
#outer #dashboard li.current > span:before {
  content: "\2192\00A0" !important;
}

#outer #dashboard li ul,
#outer #dashboard ul.secondary,
#outer #dashboard ul.expandable.secondary {
  display: block !important;
  position: static !important;
  width: auto !important;
  margin: 0 0 8px 12px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
}

#outer #dashboard li ul li {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
}

#outer #dashboard li ul a {
  padding: 6px 10px !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
  font-size: 12px !important;
}

#outer #dashboard .heading,
#outer #dashboard h3.heading:not(.landmark),
#outer #dashboard h4.heading:not(.landmark) {
  margin: 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10px !important;
  font-weight: 700 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark),
#outer #main > div.header > h2.heading:not(.landmark) {
  position: relative !important;
  clear: both !important;
  display: block !important;
  max-width: 17em !important;
  margin: 0 0 32px !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 3.9vmax !important;
  font-weight: 700 !important;
  line-height: 1 !important;
  letter-spacing: -0.045em !important;
  text-align: left !important;
  text-transform: none !important;
  overflow-wrap: break-word !important;
}

#outer #main > h2.heading:not(.landmark):before,
#outer #main > h2.heading:not(.landmark):after {
  content: none !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  display: inline !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  color: #1238FF !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
}

#outer #main h2.heading a:hover,
#outer #main h2.heading a:focus {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main > h3.heading:not(.landmark),
#outer #main > .wrapper > h3.heading:not(.landmark),
#outer #main > h4.heading:not(.landmark),
#outer #main > div > h3.heading:not(.landmark):not(.byline) {
  display: block !important;
  clear: both !important;
  margin: 48px 0 18px !important;
  padding: 14px 0 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-top: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 24px !important;
  font-weight: 700 !important;
  line-height: 1.05 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
}

#outer #main h5.heading:not(.landmark):not(.fandoms):not(.byline),
#outer #main h6.heading:not(.landmark):not(.meta) {
  margin: 20px 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.07em !important;
  text-transform: uppercase !important;
}

#outer #main h4,
#outer #main h5,
#outer #main h6,
#outer #main .heading {
  color: #111111;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  display: flow-root !important;
  position: relative !important;
  float: none !important;
  width: auto !important;
  min-height: 96px !important;
  margin: 0 0 32px !important;
  padding: 0 0 24px 120px !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
}

#outer #main .primary.header p.icon,
#outer #main .primary.header div.icon,
#outer #main .primary.header .icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 96px !important;
  height: 96px !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: #FFFFFF !important;
  border: 1px solid #111111 !important;
}

#outer #main .primary.header .icon a {
  display: block !important;
  width: 100% !important;
  height: 100% !important;
  padding: 0 !important;
  background: transparent !important;
}

#outer #main .primary.header .icon img {
  display: block !important;
  width: 100% !important;
  height: 100% !important;
  max-width: none !important;
  border: 0 !important;
}

#outer #main .primary.header .heading,
#outer #main .primary.header h2.heading {
  max-width: none !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 3.4vmax !important;
  font-weight: 700 !important;
  line-height: 0.96 !important;
  letter-spacing: -0.045em !important;
  text-transform: none !important;
  overflow-wrap: anywhere !important;
}

#outer #main .primary.header h3.heading,
#outer #main .primary.header .heading + .heading {
  margin: 10px 0 0 !important;
  padding: 0 !important;
  border: 0 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.06em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
}

#outer #main .primary.header blockquote,
#outer #main .primary.header .userstuff {
  margin: 12px 0 0 !important;
  padding: 0 !important;
  max-width: 44em !important;
  background: transparent !important;
  border: 0 !important;
  font-size: 15px !important;
  font-style: normal !important;
  line-height: 1.55 !important;
}

#outer #main .icon,
#outer #main p.icon,
#outer #main div.icon {
  background: transparent !important;
  border-radius: 0 !important;
}

#outer #main .icon img {
  border-radius: 0 !important;
}

#outer #main ul.actions:not(.narrow-shown),
#outer #main ol.actions:not(.narrow-shown),
#outer #main p.actions:not(.narrow-shown),
#outer #main ul.navigation.actions:not(.narrow-shown) {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 8px !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 20px !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
  text-align: left !important;
}

#outer #main ul.actions > li:not(.narrow-shown),
#outer #main ol.actions > li:not(.narrow-shown),
#outer #main ul.navigation.actions > li:not(.narrow-shown) {
  display: block !important;
  position: relative !important;
  float: none !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  list-style: none !important;
}

#outer #main p.actions > a,
#outer #main p.actions > input,
#outer #main p.actions > form {
  margin: 0 0 8px !important;
}

#outer #main fieldset.actions,
#outer #main dd.actions,
#outer #main li.actions,
#outer #main .submit.actions,
#outer #main p.submit {
  float: none !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
  text-align: left !important;
}

#outer #main .actions li form,
#outer #main ul.actions li form,
#outer #main .actions form.button_to {
  display: inline-block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  max-width: none !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main ul.actions input[type="submit"],
#outer #main ol.actions input[type="submit"],
#outer #main ul.actions button,
#outer #main ol.actions button,
#outer #main .navigation.actions input[type="submit"],
#outer #main .navigation.actions button,
#outer #main p.narrow-shown a,
#outer #main .narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter,
#outer #main .heading .action {
  appearance: none !important;
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-height: 34px !important;
  max-height: none !important;
  margin: 0 !important;
  padding: 8px 15px 7px !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  letter-spacing: 0.06em !important;
  text-align: center !important;
  text-decoration: none !important;
  text-shadow: none !important;
  text-transform: uppercase !important;
  white-space: normal !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transform: none !important;
  transition: background-color 0.12s ease, color 0.12s ease !important;
}

#outer #main .heading .action {
  min-height: 26px !important;
  margin-left: 12px !important;
  padding: 5px 11px 4px !important;
  font-size: 10px !important;
  letter-spacing: 0.06em !important;
  vertical-align: middle !important;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .action:hover,
#outer #main .action:focus,
#outer #main ul.actions input[type="submit"]:hover,
#outer #main ol.actions input[type="submit"]:hover,
#outer #main ul.actions button:hover,
#outer #main ol.actions button:hover,
#outer #main .navigation.actions input[type="submit"]:hover,
#outer #main .navigation.actions button:hover,
#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover {
  background: #D7FF3A !important;
  border-color: #111111 !important;
  color: #111111 !important;
  text-decoration: none !important;
}

#outer #main .actions a:active,
#outer #main .action:active,
#outer #main ul.actions button:active,
#outer #main ul.actions input[type="submit"]:active {
  background: #111111 !important;
  color: #F2F1EC !important;
}

#outer #main .actions .current,
#outer #main .actions span.current,
#outer #main .actions li.current > a,
#outer #main .actions .selected,
#outer #main .actions li.selected > a,
#outer #main .navigation .current,
#outer #main ul.navigation.actions > li.current > a,
#outer #main ul.actions > li.current > span {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  min-height: 34px !important;
  margin: 0 !important;
  padding: 8px 15px 7px !important;
  background: #111111 !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: #F2F1EC !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
}

#outer #main .actions .current a,
#outer #main .actions .selected a {
  display: inline !important;
  min-height: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: inherit !important;
  font: inherit !important;
  letter-spacing: inherit !important;
}

#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main button,
#outer #main button[type="submit"],
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main .submit.actions button,
#outer #main dd.submit input,
#outer #main a.button,
#outer #main span.button {
  appearance: none !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-height: 38px !important;
  margin: 0 !important;
  padding: 10px 19px 9px !important;
  background: #111111 !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: #F2F1EC !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  letter-spacing: 0.06em !important;
  text-align: center !important;
  text-decoration: none !important;
  text-shadow: none !important;
  text-transform: uppercase !important;
  white-space: normal !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transform: none !important;
  transition: background-color 0.12s ease, border-color 0.12s ease, color 0.12s ease !important;
}

#outer #main input[type="submit"]:hover,
#outer #main input[type="submit"]:focus,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main button:hover,
#outer #main button:focus,
#outer #main p.submit input:hover,
#outer #main .submit.actions input:hover,
#outer #main a.button:hover {
  background: #1238FF !important;
  border-color: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #main ul.actions:not(.submit) input[type="submit"],
#outer #main ol.actions:not(.submit) input[type="submit"],
#outer #main ul.actions:not(.submit) button,
#outer #main ol.actions:not(.submit) button,
#outer #main .navigation.actions button,
#outer #main .navigation.actions input[type="submit"] {
  min-height: 34px !important;
  padding: 8px 15px 7px !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
  color: #111111 !important;
}

#outer #main ul.actions:not(.submit) input[type="submit"]:hover,
#outer #main ol.actions:not(.submit) input[type="submit"]:hover,
#outer #main ul.actions:not(.submit) button:hover,
#outer #main ol.actions:not(.submit) button:hover,
#outer #main .navigation.actions button:hover,
#outer #main .navigation.actions input[type="submit"]:hover {
  background: #D7FF3A !important;
  border-color: #111111 !important;
  color: #111111 !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions .disabled,
#outer #main .actions span.disabled {
  cursor: default !important;
  opacity: 0.4 !important;
}

#outer #main button:disabled:hover,
#outer #main input[type="submit"]:disabled:hover {
  background: #111111 !important;
  border-color: #111111 !important;
  color: #F2F1EC !important;
}

#outer #main .actions .disabled,
#outer #main .actions span.disabled {
  display: inline-flex !important;
  align-items: center !important;
  min-height: 34px !important;
  padding: 8px 15px 7px !important;
  background: transparent !important;
  border: 1px dashed #111111 !important;
  border-radius: 999px !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
}

#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  clear: both !important;
  margin: 0 0 16px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  text-align: left !important;
}

#outer #main #leave_filters,
#outer #main a#leave_filters {
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main ul.pagination,
#outer #main ol.pagination.actions,
#outer #main ol.pagination.actions.pagy {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  justify-content: flex-start !important;
  column-gap: 0 !important;
  clear: both !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 28px 0 !important;
  padding: 0 1px 1px 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main .pagination li,
#outer #main ol.pagination > li,
#outer #main ol.pagination.actions > li,
#outer #main ol.pagination.actions > li:not(.narrow-shown) {
  display: flex !important;
  align-items: stretch !important;
  justify-content: center !important;
  float: none !important;
  box-sizing: border-box !important;
  min-width: 46px !important;
  min-height: 46px !important;
  margin: 0 -1px -1px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 13px !important;
  font-weight: 700 !important;
}

#outer #main .pagination li.gap,
#outer #main ol.pagination > li.gap {
  align-items: center !important;
  padding: 0 12px !important;
}

#outer #main .pagination li > a,
#outer #main .pagination li > span,
#outer #main .pagination li > em,
#outer #main ol.pagination.actions li > a,
#outer #main ol.pagination.actions li > span {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  flex: 1 1 auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 44px !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 14px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 13px !important;
  font-style: normal !important;
  font-weight: 700 !important;
  line-height: 1 !important;
  letter-spacing: 0.02em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  white-space: nowrap !important;
  opacity: 1 !important;
}

#outer #main .pagination li.gap > span {
  padding: 0 !important;
  min-width: 0 !important;
}

#outer #main .pagination li.previous > a,
#outer #main .pagination li.next > a,
#outer #main .pagination li.previous > span,
#outer #main .pagination li.next > span {
  font-size: 11px !important;
  letter-spacing: 0.06em !important;
}

#outer #main .pagination li > a:hover,
#outer #main .pagination li > a:focus,
#outer #main ol.pagination.actions li > a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main .pagination li.current,
#outer #main .pagination li:has(> .current),
#outer #main ol.pagination.actions li > span.current,
#outer #main .pagination li > span.current,
#outer #main .pagination li > em.current,
#outer #main .pagination li.current > a,
#outer #main .pagination li.current > span {
  background: #1238FF !important;
  border-color: #111111 !important;
  color: #FFFFFF !important;
}

#outer #main .pagination li > span.disabled,
#outer #main .pagination li.previous > span.disabled,
#outer #main .pagination li.next > span.disabled {
  color: rgba(17, 17, 17, 0.32) !important;
  cursor: default !important;
}

#outer #main ol.index,
#outer #main ul.index,
#outer #main ol.work.index,
#outer #main ol.bookmark.index,
#outer #main ul.bookmark.index,
#outer #main ul.series.index,
#outer #main ol.reading.index {
  float: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 0 24px !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even) {
  display: flex;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  position: relative !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: #F2F1EC !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #111111 !important;
  font-size: 15px !important;
  list-style: none !important;
}

#outer #main li.blurb + li.blurb,
#outer #main ol.index > li.blurb + li.blurb,
#outer #main ul.index > li.blurb + li.blurb {
  margin-top: -1px !important;
}

#outer #main li.blurb > *:not(.landmark) {
  order: 20 !important;
  flex: 1 1 100% !important;
  position: relative !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  min-height: 0 !important;
  margin: -1px 0 0 -1px !important;
  padding: 14px 18px !important;
  background-color: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-align: left !important;
}

#outer #main li.blurb > div.dynamic:not(:has(*)),
#outer #main li.blurb > div.new:not(:has(*)) {
  display: none !important;
}

#outer #main li.blurb:before {
  content: none !important;
  display: none !important;
}

#outer #main li.blurb:has(ul.required-tags):before {
  content: "\00B7" !important;
  display: block !important;
  order: 0 !important;
  flex: 0 0 76px !important;
  align-self: stretch !important;
  position: relative !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-height: 100px !important;
  margin: -1px 0 0 -1px !important;
  padding: 38px 0 12px 13px !important;
  background: #F2F1EC !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 3.3vmax !important;
  font-weight: 700 !important;
  line-height: 0.85 !important;
  letter-spacing: -0.04em !important;
  text-align: left !important;
  visibility: visible !important;
  clear: none !important;
}

#outer #main li.blurb:has(span.rating-general-audience):before {
  content: "G" !important;
  background: #F2F1EC !important;
  color: #111111 !important;
}

#outer #main li.blurb:has(span.rating-teen):before {
  content: "T" !important;
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main li.blurb:has(span.rating-mature):before {
  content: "M" !important;
  background: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #main li.blurb:has(span.rating-explicit):before {
  content: "E" !important;
  background: #FF4A1C !important;
  color: #111111 !important;
}

#outer #main li.blurb:has(span.rating-notrated):before,
#outer #main li.blurb:has(span.rating-none):before {
  content: "NR" !important;
  font-size: 2.1vmax !important;
  background: #F2F1EC repeating-linear-gradient(135deg, rgba(17, 17, 17, 0.3) 0px, rgba(17, 17, 17, 0.3) 1px, transparent 1px, transparent 8px) !important;
  color: #111111 !important;
}

#outer #main li.blurb:after {
  content: none !important;
  display: none !important;
}

#outer #main li.blurb:nth-of-type(1):after { content: "01" !important; }
#outer #main li.blurb:nth-of-type(2):after { content: "02" !important; }
#outer #main li.blurb:nth-of-type(3):after { content: "03" !important; }
#outer #main li.blurb:nth-of-type(4):after { content: "04" !important; }
#outer #main li.blurb:nth-of-type(5):after { content: "05" !important; }
#outer #main li.blurb:nth-of-type(6):after { content: "06" !important; }
#outer #main li.blurb:nth-of-type(7):after { content: "07" !important; }
#outer #main li.blurb:nth-of-type(8):after { content: "08" !important; }
#outer #main li.blurb:nth-of-type(9):after { content: "09" !important; }
#outer #main li.blurb:nth-of-type(10):after { content: "10" !important; }
#outer #main li.blurb:nth-of-type(11):after { content: "11" !important; }
#outer #main li.blurb:nth-of-type(12):after { content: "12" !important; }
#outer #main li.blurb:nth-of-type(13):after { content: "13" !important; }
#outer #main li.blurb:nth-of-type(14):after { content: "14" !important; }
#outer #main li.blurb:nth-of-type(15):after { content: "15" !important; }
#outer #main li.blurb:nth-of-type(16):after { content: "16" !important; }
#outer #main li.blurb:nth-of-type(17):after { content: "17" !important; }
#outer #main li.blurb:nth-of-type(18):after { content: "18" !important; }
#outer #main li.blurb:nth-of-type(19):after { content: "19" !important; }
#outer #main li.blurb:nth-of-type(20):after { content: "20" !important; }

#outer #main li.blurb:has(ul.required-tags):after {
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  z-index: 2 !important;
  box-sizing: border-box !important;
  width: 76px !important;
  height: auto !important;
  margin: 0 !important;
  padding: 13px 0 0 13px !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  line-height: 1 !important;
  letter-spacing: 0.08em !important;
  visibility: visible !important;
  clear: none !important;
}

#outer #main li.blurb:has(span.rating-mature):after {
  color: #FFFFFF !important;
}

#outer #main li.blurb > div.header,
#outer #main li.blurb > div.header.module,
#outer #main li.work.blurb > div.header,
#outer #main li.bookmark.blurb > div.header,
#outer #main li.series.blurb > div.header {
  order: 1 !important;
  flex: 5 1 280px !important;
  display: flex !important;
  flex-direction: column !important;
  align-items: flex-start !important;
  padding: 14px 18px 18px !important;
}

#outer #main li.draft > div.header,
#outer #main li.blurb.draft > div.header {
  background: repeating-linear-gradient(135deg, rgba(17, 17, 17, 0.07) 0px, rgba(17, 17, 17, 0.07) 1px, transparent 1px, transparent 9px) !important;
}

#outer #main .blurb .required-tags,
#outer #main .blurb .required-tags * {
  position: static !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  float: none !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  transform: none !important;
}

#outer #main li.blurb .header ul.required-tags,
#outer #main .blurb ul.required-tags {
  order: 1 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  width: auto !important;
  height: auto !important;
  margin: 0 104px 2px 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: none !important;
  border: 0 !important;
  overflow: visible !important;
  line-height: 1 !important;
}

#outer #main .blurb ul.required-tags li {
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 6px !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  line-height: 1 !important;
}

#outer #main .blurb ul.required-tags li:has(span.rating),
#outer #main .blurb ul.required-tags li:has(span.warning-no),
#outer #main .blurb ul.required-tags li:has(span.category-none),
#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}

#outer #main .blurb ul.required-tags li a,
#outer #main .blurb ul.required-tags li a.symbol,
#outer #main .blurb ul.required-tags li a.question {
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  text-decoration: none !important;
}

#outer #main .blurb .required-tags .rating,
#outer #main .blurb .required-tags .warnings,
#outer #main .blurb .required-tags .category,
#outer #main .blurb .required-tags .iswip,
#outer #main .blurb .required-tags .external-work {
  display: inline-flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: 22px !important;
  margin: 0 !important;
  padding: 0 8px !important;
  overflow: visible !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  color: #111111 !important;
  font-size: 0 !important;
  line-height: 1 !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags .text {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before,
#outer #main .blurb .required-tags .external-work:before {
  display: inline !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10px !important;
  font-style: normal !important;
  font-weight: 700 !important;
  line-height: 1 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  color: inherit !important;
  margin: 0 !important;
}

#outer #main .blurb .required-tags .rating:after,
#outer #main .blurb .required-tags .warnings:after,
#outer #main .blurb .required-tags .category:after,
#outer #main .blurb .required-tags .iswip:after {
  content: none !important;
}

#outer #main .blurb .required-tags .warning-yes {
  background: #FF4A1C !important;
  border-color: #FF4A1C !important;
}

#outer #main .blurb .required-tags .warning-yes:before { content: "! Warnings" !important; }
#outer #main .blurb .required-tags .warning-choosenotto { border-style: dashed !important; }
#outer #main .blurb .required-tags .warning-choosenotto:before { content: "CNTW" !important; }
#outer #main .blurb .required-tags .external-work:before { content: "External" !important; }
#outer #main .blurb .required-tags .category-gen:before { content: "Gen" !important; }
#outer #main .blurb .required-tags .category-het:before { content: "F/M" !important; }
#outer #main .blurb .required-tags .category-slash:before { content: "M/M" !important; }
#outer #main .blurb .required-tags .category-femslash:before { content: "F/F" !important; }
#outer #main .blurb .required-tags .category-multi:before { content: "Multi" !important; }
#outer #main .blurb .required-tags .category-other:before { content: "Other" !important; }
#outer #main .blurb .required-tags .complete-no:before { content: "\25D0  WIP" !important; }
#outer #main .blurb .required-tags .complete-yes:before { content: "\25CF  Complete" !important; }
#outer #main .blurb .required-tags .rating-general-audience:before { content: "G" !important; }
#outer #main .blurb .required-tags .rating-teen:before { content: "T" !important; }
#outer #main .blurb .required-tags .rating-mature:before { content: "M" !important; }
#outer #main .blurb .required-tags .rating-explicit:before { content: "E" !important; }
#outer #main .blurb .required-tags .rating-notrated:before { content: "NR" !important; }

#outer #main .blurb .required-tags .complete-yes {
  background: #111111 !important;
  color: #F2F1EC !important;
}

#outer #main .blurb .required-tags li a:hover span.warnings,
#outer #main .blurb .required-tags li a:hover span.category,
#outer #main .blurb .required-tags li a:hover span.iswip,
#outer #main .blurb .required-tags li a:focus span.category {
  background: #D7FF3A !important;
  border-color: #111111 !important;
  color: #111111 !important;
}

#outer #main li.blurb > .header > p.datetime,
#outer #main li.blurb .header .datetime,
#outer #main li.work.blurb > .header .datetime,
#outer #main li.bookmark.blurb > .header .datetime,
#outer #main li.series.blurb > .header .datetime {
  position: absolute !important;
  top: 15px !important;
  right: 18px !important;
  left: auto !important;
  bottom: auto !important;
  display: block !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  line-height: 1.3 !important;
  letter-spacing: 0.06em !important;
  text-align: right !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main li.blurb .header h4.heading,
#outer #main li.blurb > .header h4.heading:not(.viewed),
#outer #main li.blurb > .header.module h4.heading:not(.viewed) {
  order: 2 !important;
  align-self: stretch !important;
  display: block !important;
  margin: 6px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 20px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
  overflow-wrap: anywhere !important;
}

#outer #main li.blurb:has(ul.required-tags) .header h4.heading,
#outer #main li.blurb:has(ul.required-tags) > .header h4.heading:not(.viewed) {
  order: 2 !important;
  align-self: stretch !important;
  display: block !important;
  margin: 10px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  line-height: 1.95 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  overflow-wrap: anywhere !important;
}

#outer #main li.blurb:has(ul.required-tags) .header h4.heading a:first-of-type,
#outer #main li.blurb:has(ul.required-tags) .header h4.heading a:first-of-type:visited {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent;
  border: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 26px !important;
  font-weight: 700 !important;
  line-height: 1.04 !important;
  letter-spacing: -0.035em !important;
  text-transform: none !important;
  text-decoration: none !important;
  overflow-wrap: break-word !important;
  word-break: normal !important;
  hyphens: none !important;
}

#outer #main li.blurb:has(ul.required-tags) .header h4.heading a:first-of-type:after {
  content: "\A" !important;
  white-space: pre !important;
}

#outer #main li.blurb:has(ul.required-tags) .header h4.heading a:first-of-type:hover,
#outer #main li.blurb:has(ul.required-tags) .header h4.heading a:first-of-type:focus {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main li.blurb .header h4.heading a[rel="author"],
#outer #main li.blurb:has(ul.required-tags) .header h4.heading a:not(:first-of-type) {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  color: #1238FF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

#outer #main li.blurb .header h4.heading a[rel="author"]:hover,
#outer #main li.blurb:has(ul.required-tags) .header h4.heading a:not(:first-of-type):hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main li.blurb .header h4.heading img {
  display: inline-block !important;
  width: 14px !important;
  height: 14px !important;
  margin: 0 6px 0 0 !important;
  overflow: hidden !important;
  vertical-align: middle !important;
}

#outer #main li.blurb .header h5.fandoms,
#outer #main .blurb h5.fandoms,
#outer #main .blurb h5.fandoms.heading {
  order: 3 !important;
  align-self: stretch !important;
  display: block !important;
  margin: 12px 0 0 !important;
  padding: 0 0 0 16px !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  line-height: 1.6 !important;
  letter-spacing: 0.04em !important;
  text-indent: -16px !important;
  text-transform: uppercase !important;
}

#outer #main .blurb h5.fandoms:before {
  content: "" !important;
  display: inline-block !important;
  width: 8px !important;
  height: 8px !important;
  margin: 0 8px 0 0 !important;
  background: #1238FF !important;
  vertical-align: 0 !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: inherit !important;
  font-size: inherit !important;
  font-weight: 700 !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
}

#outer #main .blurb h5.fandoms a:hover,
#outer #main .blurb h5.fandoms a:focus {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main li.blurb .header h5:not(.fandoms):not(.landmark),
#outer #main li.blurb .header h6:not(.landmark) {
  order: 4 !important;
  margin: 8px 0 0 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.05em !important;
  text-transform: uppercase !important;
}

#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > blockquote.userstuff.summary,
#outer #main li.blurb > .summary {
  order: 2 !important;
  flex: 4 1 280px !important;
  display: block !important;
  padding: 14px 18px 18px !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 15px !important;
  font-style: normal !important;
  line-height: 1.52 !important;
  quotes: none !important;
}

#outer #main li.blurb > blockquote.summary p,
#outer #main li.blurb > .summary p,
#outer #main li.blurb > blockquote.summary li {
  max-width: 40em !important;
  margin: 0 0 0.75em !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: inherit !important;
  font-size: 15px !important;
  font-style: normal !important;
  line-height: 1.52 !important;
  text-align: left !important;
}

#outer #main li.blurb > blockquote.summary p:last-child,
#outer #main li.blurb > .summary p:last-child {
  margin-bottom: 0 !important;
}

#outer #main li.blurb > blockquote.summary a {
  text-decoration: underline !important;
  text-decoration-thickness: 1px !important;
  text-underline-offset: 3px !important;
}

#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.tags.commas,
#outer #main li.blurb > ul.meta.tags {
  order: 3 !important;
  flex: 3 1 220px !important;
  display: block !important;
  padding: 14px 18px 18px !important;
  list-style: none !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 13px !important;
  line-height: 1.62 !important;
  overflow-wrap: anywhere !important;
}

#outer #main li.blurb > ul.tags li {
  display: inline !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  list-style: none !important;
}

#outer #main li.blurb > ul.tags li:after {
  content: ", " !important;
  white-space: normal !important;
}

#outer #main li.blurb > ul.tags li:last-child:after {
  content: none !important;
}

#outer #main li.blurb > ul.tags li.warnings:has(+ li:not(.warnings)):after,
#outer #main li.blurb > ul.tags li.relationships:has(+ li:not(.relationships)):after,
#outer #main li.blurb > ul.tags li.characters:has(+ li:not(.characters)):after {
  content: "\A" !important;
  white-space: pre !important;
}

#outer #main li.blurb > ul.tags li.warnings:first-child:before,
#outer #main li.blurb > ul.tags li:not(.relationships) + li.relationships:before,
#outer #main li.blurb > ul.tags li.relationships:first-child:before,
#outer #main li.blurb > ul.tags li:not(.characters) + li.characters:before,
#outer #main li.blurb > ul.tags li.characters:first-child:before,
#outer #main li.blurb > ul.tags li:not(.freeforms) + li.freeforms:before,
#outer #main li.blurb > ul.tags li.freeforms:first-child:before {
  display: inline-block !important;
  margin: 8px 7px 0 0 !important;
  padding: 2px 4px 1px !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 9px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
  vertical-align: 1px !important;
}

#outer #main li.blurb > ul.tags li.warnings:first-child:before { content: "Warn" !important; margin-top: 0 !important; }
#outer #main li.blurb > ul.tags li:not(.relationships) + li.relationships:before,
#outer #main li.blurb > ul.tags li.relationships:first-child:before { content: "Rel" !important; }
#outer #main li.blurb > ul.tags li:not(.characters) + li.characters:before,
#outer #main li.blurb > ul.tags li.characters:first-child:before { content: "Char" !important; }
#outer #main li.blurb > ul.tags li:not(.freeforms) + li.freeforms:before,
#outer #main li.blurb > ul.tags li.freeforms:first-child:before { content: "Tags" !important; }

#outer #main li.blurb > ul.tags li.relationships:first-child:before,
#outer #main li.blurb > ul.tags li.characters:first-child:before,
#outer #main li.blurb > ul.tags li.freeforms:first-child:before {
  margin-top: 0 !important;
}

#outer #main li.blurb > ul.tags a,
#outer #main li.blurb > ul.tags a.tag,
#outer #main li.blurb > ul.tags li.warnings strong {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 13px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
}

#outer #main li.blurb > ul.tags li.relationships a {
  font-weight: 700 !important;
}

#outer #main li.blurb > ul.tags li.warnings strong {
  font-weight: 400 !important;
  text-decoration: none !important;
}

#outer #main li.blurb > ul.tags li.warnings a {
  font-weight: 700 !important;
  text-decoration: underline !important;
  text-decoration-color: #FF4A1C !important;
  text-decoration-thickness: 3px !important;
  text-underline-offset: 3px !important;
}

#outer #main li.blurb > ul.tags li.warnings a[href*="Apply"] {
  font-weight: 400 !important;
  text-decoration: none !important;
}

#outer #main li.blurb > ul.tags a:hover,
#outer #main li.blurb > ul.tags a:focus {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main li.blurb > ul.series {
  order: 4 !important;
  flex: 1 1 100% !important;
  display: block !important;
  padding: 10px 18px !important;
  list-style: none !important;
  background-color: #E8E7E1 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  letter-spacing: 0.04em !important;
  text-transform: uppercase !important;
}

#outer #main li.blurb > ul.series:before {
  content: "\21B3\00A0" !important;
}

#outer #main li.blurb > ul.series li {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main li.blurb > ul.series li + li:before {
  content: "  ·  " !important;
  white-space: pre !important;
}

#outer #main li.blurb > ul.series a {
  color: #1238FF !important;
  font-weight: 700 !important;
}

#outer #main li.blurb > ul.series a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main li.blurb > dl.stats,
#outer #main .blurb > dl.stats {
  order: 5 !important;
  flex: 1 1 100% !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  column-gap: 0 !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  overflow: hidden !important;
  padding: 0 !important;
  background-color: transparent !important;
  text-align: left !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dt.kudos {
  display: none !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos {
  display: block !important;
  flex: 1 0 auto !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  min-width: 84px !important;
  margin: -1px 0 0 -1px !important;
  padding: 9px 16px 10px !important;
  background: transparent !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 16px !important;
  font-weight: 700 !important;
  line-height: 1.1 !important;
  letter-spacing: -0.01em !important;
  font-variant-numeric: tabular-nums !important;
  text-align: left !important;
  text-transform: none !important;
  white-space: nowrap !important;
  vertical-align: baseline !important;
}

#outer #main .blurb dl.stats dd:before,
#outer #main .blurb dl.stats dd.kudos:before {
  content: "" !important;
  display: block !important;
  margin: 0 0 5px !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  color: #55544E !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 9.5px !important;
  font-weight: 400 !important;
  line-height: 1 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #main .blurb dl.stats dd.language:before { content: "Language" !important; }
#outer #main .blurb dl.stats dd.words:before { content: "Words" !important; }
#outer #main .blurb dl.stats dd.chapters:before { content: "Chapters" !important; }
#outer #main .blurb dl.stats dd.collections:before { content: "Collections" !important; }
#outer #main .blurb dl.stats dd.comments:before { content: "Comments" !important; }
#outer #main .blurb dl.stats dd.kudos:before { content: "Kudos" !important; }
#outer #main .blurb dl.stats dd.bookmarks:before { content: "Bookmarks" !important; }
#outer #main .blurb dl.stats dd.hits:before { content: "Hits" !important; }
#outer #main .blurb dl.stats dd.published:before { content: "Published" !important; }
#outer #main .blurb dl.stats dd.status:before { content: "Updated" !important; }
#outer #main .blurb dl.stats dd.works:before { content: "Works" !important; }

#outer #main .blurb dl.stats dd a,
#outer #main .blurb dl.stats dd a:link,
#outer #main .blurb dl.stats dd a:visited {
  padding: 0 !important;
  border: 0 !important;
  color: #1238FF !important;
  font: inherit !important;
  letter-spacing: inherit !important;
}

#outer #main .blurb dl.stats dd a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main li.blurb > div.user,
#outer #main li.blurb > .user.module,
#outer #main li.bookmark.blurb > div.user.module {
  order: 6 !important;
  flex: 1 1 100% !important;
  display: block !important;
  padding: 16px 18px 18px !important;
  background-color: #E8E7E1 !important;
}

#outer #main li.blurb .user.module h5.byline,
#outer #main li.blurb .user.module .byline.heading,
#outer #main .bookmark .user .byline {
  margin: 0 120px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  line-height: 1.6 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
}

#outer #main li.blurb .user.module h5.byline a,
#outer #main .bookmark .user .byline a {
  color: #1238FF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb .user.module p.datetime,
#outer #main .bookmark div.user .datetime {
  position: absolute !important;
  top: 17px !important;
  right: 18px !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main li.blurb h6.meta.heading {
  display: block !important;
  margin: 12px 0 4px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10px !important;
  font-weight: 700 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #main li.blurb .user.module ul.meta,
#outer #main li.blurb .user.module ul.meta.tags,
#outer #main .bookmark .user ul.meta {
  display: block !important;
  margin: 8px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
  font-size: 13px !important;
  line-height: 1.6 !important;
  overflow-wrap: anywhere !important;
}

#outer #main li.blurb .user.module ul.meta li {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main li.blurb .user.module ul.meta li:not(:last-child):after {
  content: ", " !important;
}

#outer #main li.blurb .user.module ul.meta:after,
#outer #main .bookmark .user ul.meta:after {
  content: none !important;
  display: none !important;
}

#outer #main li.blurb .user.module ul.meta a:hover {
  background: #D7FF3A !important;
}

#outer #main li.blurb .user.module blockquote.userstuff,
#outer #main .bookmark .user blockquote.userstuff {
  max-width: 44em !important;
  margin: 12px 0 0 !important;
  padding: 0 0 0 14px !important;
  background: transparent !important;
  border: 0 !important;
  border-left: 2px solid #1238FF !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 15px !important;
  font-style: normal !important;
  line-height: 1.5 !important;
  text-align: left !important;
}

#outer #main li.blurb .user.module blockquote.userstuff p,
#outer #main .bookmark .user blockquote.userstuff p {
  margin: 0 0 0.7em !important;
  padding: 0 !important;
  font-size: 15px !important;
  line-height: 1.5 !important;
}

#outer #main li.blurb .user.module blockquote.userstuff p:last-child {
  margin-bottom: 0 !important;
}

#outer #main li.blurb .user.module ul.actions,
#outer #main .bookmark .user ul.actions {
  margin: 14px 0 0 !important;
}

#outer #main p.status,
#outer #main .bookmark p.status,
#outer #main li.blurb p.status {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 6px !important;
  position: static !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  text-indent: 0 !important;
  overflow: visible !important;
}

#outer #main p.status a,
#outer #main p.status > span:not(.count) {
  display: inline-flex !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  font-size: 0 !important;
  text-indent: 0 !important;
  overflow: visible !important;
}

#outer #main p.status a span,
#outer #main p.status > span > span {
  display: inline-flex !important;
  align-items: center !important;
  position: static !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  text-indent: 0 !important;
  overflow: visible !important;
  clip: auto !important;
}

#outer #main p.status .text {
  display: inline-flex !important;
  align-items: center !important;
  height: 22px !important;
  padding: 0 8px !important;
  border: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main p.status .rec .text {
  background: #1238FF !important;
  border-color: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #main p.status span.count,
#outer #main .bookmark p.status span.count,
#outer #main li.blurb p.status span.count {
  display: none !important;
}

#outer #main li.bookmark.blurb > p.status,
#outer #main li.blurb > p.status {
  order: 6 !important;
  margin: -1px 0 0 -1px !important;
  padding: 10px 18px !important;
}

#outer #main li.blurb > h4.viewed,
#outer #main .reading h4.viewed,
#outer #main h4.viewed {
  order: 6 !important;
  flex: 1 1 100% !important;
  display: block !important;
  box-sizing: border-box !important;
  margin: -1px 0 0 -1px !important;
  padding: 10px 18px !important;
  background-color: #E8E7E1 !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  line-height: 2.4 !important;
  letter-spacing: 0.06em !important;
  text-align: left !important;
  text-transform: uppercase !important;
  overflow: visible !important;
}

#outer #main h4.viewed .actions,
#outer #main h4.viewed span.actions {
  display: inline-flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  margin: 0 0 0 10px !important;
  padding: 0 !important;
  vertical-align: middle !important;
}

#outer #main h4.viewed a,
#outer #main h4.viewed .actions a,
#outer #main h4.viewed input[type="submit"] {
  min-height: 26px !important;
  padding: 5px 11px 4px !important;
  font-size: 10px !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions,
#outer #main li.blurb > div.actions {
  order: 7 !important;
  flex: 1 1 100% !important;
  margin: -1px 0 0 -1px !important;
  padding: 12px 18px 4px !important;
}

#outer #main li.blurb > p.notice,
#outer #main li.blurb > p.caution,
#outer #main li.blurb > p.caution.notice,
#outer #main li.blurb > div.notice {
  order: 1 !important;
  margin: -1px 0 0 -1px !important;
  padding: 12px 18px !important;
  background-color: #E8E7E1 !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
  font-size: 13px !important;
}

#outer #main li.blurb > div.new.dynamic:has(*),
#outer #main li.blurb > div.dynamic:has(*),
#outer #main #dynamic-bookmark:has(*) {
  order: 8 !important;
  background-color: #E8E7E1 !important;
}

#outer #main li.user.blurb > .header,
#outer #main li.pseud.blurb > .header,
#outer #main li.collection.blurb > .header {
  position: relative !important;
  min-height: 96px !important;
  padding-left: 96px !important;
}

#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon {
  position: absolute !important;
  top: 15px !important;
  left: 18px !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 62px !important;
  height: 62px !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: #FFFFFF !important;
  border: 1px solid #111111 !important;
}

#outer #main li.user.blurb .header .icon a,
#outer #main li.pseud.blurb .header .icon a,
#outer #main li.collection.blurb .header .icon a {
  display: block !important;
  width: 100% !important;
  height: 100% !important;
  padding: 0 !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img {
  display: block !important;
  width: 100% !important;
  height: 100% !important;
  max-width: none !important;
  border: 0 !important;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading,
#outer #main li.tag.blurb .header .heading,
#outer #main li.skin.blurb .header .heading {
  margin: 0 !important;
  padding: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 22px !important;
  font-weight: 700 !important;
  line-height: 1.1 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
}

#outer #main li.user.blurb .header .heading a,
#outer #main li.pseud.blurb .header .heading a,
#outer #main li.collection.blurb .header .heading a,
#outer #main li.tag.blurb .header .heading a,
#outer #main li.skin.blurb .header .heading a {
  font-family: inherit !important;
  font-size: inherit !important;
  letter-spacing: inherit !important;
  text-transform: none !important;
  color: #111111 !important;
}

#outer #main li.skin.blurb .header .icon,
#outer #main li.skin.blurb .header p.icon,
#outer #main .skins .icon,
#outer #main .skins p.icon {
  display: block !important;
  position: static !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
  overflow: visible !important;
}

#outer #main li.skin.blurb .header .icon img,
#outer #main .skins .icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: none !important;
  border: 0 !important;
}

#outer #main.works-show > *,
#outer #main.chapters-show > *,
#outer #main.works-show > .work,
#outer #main.chapters-show > .work,
#outer #main.works-show > #feedback,
#outer #main.chapters-show > #feedback,
#outer #main.works-show > .feedback,
#outer #main.chapters-show > .feedback {
  box-sizing: border-box !important;
  max-width: 920px !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main .work {
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main ul.work.navigation.actions,
#outer #main .work > ul.work.navigation.actions,
#outer #main.works-show > ul.work.navigation.actions,
#outer #main.chapters-show > ul.work.navigation.actions {
  margin: 0 0 28px !important;
  padding: 0 0 12px !important;
  border-bottom: 1px solid #111111 !important;
}

#outer #main .work.navigation li,
#outer #main ul.work.navigation.actions > li,
#outer #main .work.navigation li.download,
#outer #main .work.navigation .download {
  position: relative !important;
}

#outer #main .work.navigation li.chapter.previous a:before {
  content: "" !important;
}

#outer #main .work.navigation li.download > a:after,
#outer #main .work.navigation li.chapter[aria-haspopup] > a:after,
#outer #main .work.navigation li.chapter > a.collapsed:after,
#outer #main .work.navigation li.chapter > a.expanded:after {
  content: "\00A0\2193" !important;
}

#outer #main .work.navigation .secondary,
#outer #main .work.navigation ul.expandable.secondary,
#outer #main .work.navigation .expanded + .secondary,
#outer #main ul#chapter_index,
#outer #main #chapter_index {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  z-index: 40 !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 230px !important;
  max-width: 340px !important;
  height: auto !important;
  margin: 6px 0 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  list-style: none !important;
  background: #F2F1EC !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: 6px 6px 0 #111111 !important;
  text-align: left !important;
}

#outer #main .work.navigation li.download .secondary,
#outer #main .work.navigation li.download ul.expandable.secondary {
  left: auto !important;
  right: 0 !important;
}

#outer #main ul#chapter_index,
#outer #main .work.navigation li.chapter ul.expandable.secondary {
  width: 300px !important;
  max-width: 86vw !important;
}

#outer #main .work.navigation .secondary li,
#outer #main #chapter_index li,
#outer #main ul.expandable.secondary > li {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
}

#outer #main .work.navigation .secondary li:last-child,
#outer #main #chapter_index li:last-child,
#outer #main ul.expandable.secondary > li:last-child {
  border-bottom: 0 !important;
}

#outer #main .work.navigation .secondary a,
#outer #main #chapter_index a,
#outer #main ul.expandable.secondary li a,
#outer #main .actions .expandable a,
#outer #main li.download ul li a {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 11px 14px 10px !important;
  background: transparent !important;
  border: 0 !important;
  border-radius: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  line-height: 1.3 !important;
  letter-spacing: 0.05em !important;
  text-align: left !important;
  text-transform: uppercase !important;
  white-space: normal !important;
}

#outer #main .work.navigation .secondary a:hover,
#outer #main #chapter_index a:hover,
#outer #main ul.expandable.secondary li a:hover,
#outer #main .actions .expandable a:hover,
#outer #main li.download ul li a:hover {
  background: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #main #chapter_index form,
#outer #main #chapter_index fieldset,
#outer #main #chapter_index p,
#outer #main #chapter_index div,
#outer #main #chapter_index dl,
#outer #main #chapter_index dd,
#outer #main li.chapter ul form,
#outer #main li.chapter form,
#outer #main li.chapter fieldset,
#outer #main li.chapter p,
#outer #main li.chapter dl,
#outer #main li.chapter dd,
#outer #main .navigation.actions .secondary .submit,
#outer #main #chapter_index .submit {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main #chapter_index form p,
#outer #main li.chapter ul form p {
  padding: 12px !important;
}

#outer #main #chapter_index select,
#outer #main li.chapter ul select {
  display: block !important;
  width: 100% !important;
  margin: 0 0 10px !important;
}

#outer #main #chapter_index input[type="submit"],
#outer #main li.chapter ul input[type="submit"] {
  display: block !important;
  width: 100% !important;
  background: #111111 !important;
  color: #F2F1EC !important;
}

#outer #main #chapter_index input[type="submit"]:hover,
#outer #main li.chapter ul input[type="submit"]:hover {
  background: #1238FF !important;
  border-color: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #main #chapter_index label.landmark,
#outer #main .actions .expandable label.landmark {
  display: none !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta,
#outer #main .wrapper > dl.meta,
#outer #main dl.meta.group {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 68em !important;
  margin: 0 0 56px !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: #F2F1EC !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt,
#outer #main dl.series.meta > dt,
#outer #main dl.bookmark.meta > dt {
  flex: 1 1 190px !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  margin: -1px 0 0 -1px !important;
  padding: 15px 16px 13px !important;
  background: #E8E7E1 !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 700 !important;
  line-height: 1.5 !important;
  letter-spacing: 0.07em !important;
  text-align: left !important;
  text-transform: uppercase !important;
  overflow-wrap: normal !important;
}

#outer #main dl.meta > dt a {
  color: inherit !important;
  border: 0 !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd,
#outer #main dl.series.meta > dd,
#outer #main dl.bookmark.meta > dd {
  flex: 999 1 0px !important;
  min-width: 68% !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: -1px 0 0 -1px !important;
  padding: 13px 18px !important;
  background: transparent !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 15px !important;
  line-height: 1.55 !important;
  text-align: left !important;
  overflow-wrap: break-word !important;
}

#outer #main dl.meta > dd:before,
#outer #main dl.meta > dd:after {
  content: none !important;
}

#outer #main dl.meta dd ul,
#outer #main dl.meta dd ul.commas {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main dl.meta dd ul li,
#outer #main dl.meta dd ul.commas li {
  display: inline !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main dl.meta dd ul.commas li:after {
  content: ", " !important;
}

#outer #main dl.meta dd ul.commas li:last-child:after {
  content: none !important;
}

#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag {
  display: inline !important;
  padding: 0 !important;
  background: transparent;
  border: 0 !important;
  color: #111111 !important;
  font-weight: 400 !important;
  text-decoration: none !important;
}

#outer #main dl.meta dd.fandom a.tag,
#outer #main dl.meta dd.relationship a.tag {
  font-weight: 700 !important;
}

#outer #main dl.meta dd a:hover,
#outer #main dl.meta dd a:focus,
#outer #main dl.meta dd a.tag:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  font-weight: 700 !important;
  text-decoration: underline !important;
  text-decoration-color: #FF4A1C !important;
  text-decoration-thickness: 3px !important;
  text-underline-offset: 3px !important;
}

#outer #main dl.meta dd.warning a[href*="Apply"] {
  font-weight: 400 !important;
  text-decoration: none !important;
}

#outer #main dl.meta dd.rating a,
#outer #main dl.meta dd.rating a.tag {
  display: inline-block !important;
  padding: 4px 10px 3px !important;
  background: #F2F1EC !important;
  border: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  line-height: 1.3 !important;
  text-transform: uppercase !important;
}

#outer #main dl.meta dd.rating a[href*="Teen"] {
  background: #D7FF3A !important;
}

#outer #main dl.meta dd.rating a[href*="Mature"] {
  background: #1238FF !important;
  border-color: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #main dl.meta dd.rating a[href*="Explicit"] {
  background: #FF4A1C !important;
  border-color: #FF4A1C !important;
  color: #111111 !important;
}

#outer #main dl.meta dd.rating a[href*="Not"] {
  background: #F2F1EC repeating-linear-gradient(135deg, rgba(17, 17, 17, 0.25) 0px, rgba(17, 17, 17, 0.25) 1px, transparent 1px, transparent 6px) !important;
}

#outer #main dl.meta dd.rating a:hover {
  background: #111111 !important;
  border-color: #111111 !important;
  color: #D7FF3A !important;
}

#outer #main dl.meta dd.series span.series {
  display: block !important;
  margin: 0 0 4px !important;
}

#outer #main dl.meta dd.series span.series:last-child {
  margin-bottom: 0 !important;
}

#outer #main dl.meta dd.series span.series .position a {
  color: #1238FF !important;
  font-weight: 700 !important;
}

#outer #main dl.meta dd.series span.series .divider {
  display: inline-block !important;
  width: 12px !important;
}

#outer #main dl.meta dd.series span.series .divider:before,
#outer #main dl.meta dd.series span.series .divider:after {
  content: none !important;
}

#outer #main dl.meta dd.series a.previous,
#outer #main dl.meta dd.series a.next {
  margin: 0 0 0 10px !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main dl.meta > dd.stats,
#outer #main dl.work.meta > dd.stats {
  padding: 0 !important;
}

#outer #main dl.meta dl.stats,
#outer #main dl.work.meta dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  column-gap: 0 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: transparent !important;
  border: 0 !important;
  text-align: left !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dt {
  display: none !important;
}

#outer #main dl.meta dl.stats dd,
#outer #main dl.work.meta dl.stats dd {
  display: block !important;
  flex: 1 0 auto !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  min-width: 112px !important;
  margin: -1px 0 0 -1px !important;
  padding: 12px 16px 15px !important;
  background: transparent !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 26px !important;
  font-weight: 700 !important;
  line-height: 1 !important;
  letter-spacing: -0.03em !important;
  font-variant-numeric: tabular-nums !important;
  text-transform: none !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dl.stats dd:before {
  content: "" !important;
  display: block !important;
  margin: 0 0 9px !important;
  color: #55544E !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  line-height: 1 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #main dl.meta dl.stats dd.published:before { content: "Published" !important; }
#outer #main dl.meta dl.stats dd.status:before { content: "Updated" !important; }
#outer #main dl.meta dl.stats dd.words:before { content: "Words" !important; }
#outer #main dl.meta dl.stats dd.chapters:before { content: "Chapters" !important; }
#outer #main dl.meta dl.stats dd.comments:before { content: "Comments" !important; }
#outer #main dl.meta dl.stats dd.kudos:before { content: "Kudos" !important; }
#outer #main dl.meta dl.stats dd.bookmarks:before { content: "Bookmarks" !important; }
#outer #main dl.meta dl.stats dd.hits:before { content: "Hits" !important; }
#outer #main dl.meta dl.stats dd.collections:before { content: "Collections" !important; }
#outer #main dl.meta dl.stats dd.works:before { content: "Works" !important; }
#outer #main dl.meta dl.stats dd.complete:before { content: "Complete" !important; }
#outer #main dl.meta dl.stats dd.language:before { content: "Language" !important; }

#outer #main dl.meta dl.stats dd.kudos {
  color: #1238FF !important;
}

#outer #main dl.meta dl.stats dd.published,
#outer #main dl.meta dl.stats dd.status {
  font-size: 19px !important;
  letter-spacing: -0.01em !important;
}

#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd a:visited {
  padding: 0 !important;
  border: 0 !important;
  color: #1238FF !important;
  font: inherit !important;
  letter-spacing: inherit !important;
}

#outer #main dl.meta dl.stats dd a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main .profile .meta,
#outer #main .user.home dl.meta {
  max-width: 68em !important;
}

#outer #main #workskin {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main #workskin:before,
#outer #main #workskin:after {
  content: none !important;
}

#outer #main #workskin .preface,
#outer #main #workskin .afterword,
#outer #main div.preface,
#outer #main div.afterword,
#outer #main .chapter .preface {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main #workskin > .preface:first-child,
#outer #main #workskin > .preface.group:first-of-type {
  margin: 0 0 8px !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading {
  max-width: 13em !important;
  margin: 0 0 22px !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 4.9vmax !important;
  font-weight: 700 !important;
  line-height: 0.95 !important;
  letter-spacing: -0.05em !important;
  text-align: left !important;
  text-transform: none !important;
  overflow-wrap: break-word !important;
}

#outer #main #workskin > .preface > .byline,
#outer #main #workskin .preface h3.byline {
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  line-height: 1.8 !important;
  letter-spacing: 0.06em !important;
  text-align: left !important;
  text-transform: uppercase !important;
}

#outer #main #workskin > .preface > .byline:before,
#outer #main #workskin .preface h3.byline:before {
  content: "By\00A0\00A0" !important;
}

#outer #main #workskin > .preface > .byline a,
#outer #main #workskin .preface h3.byline a {
  color: #1238FF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 17px !important;
  font-weight: 700 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

#outer #main #workskin > .preface > .byline a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .preface .module,
#outer #main #workskin .afterword .module,
#outer #main #workskin .children.module,
#outer #main #workskin .series.module {
  display: block !important;
  float: none !important;
  width: auto !important;
  min-height: 0 !important;
  margin: 34px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main #workskin .summary.module h3.heading,
#outer #main #workskin .notes.module h3.heading,
#outer #main #workskin .preface .module h3.heading,
#outer #main #workskin .afterword h3.heading,
#outer #main #workskin .children.module h3.heading,
#outer #main #workskin .series.module h3.heading {
  display: flex !important;
  align-items: center !important;
  column-gap: 14px !important;
  margin: 0 0 14px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #main #workskin .summary.module h3.heading:after,
#outer #main #workskin .notes.module h3.heading:after,
#outer #main #workskin .preface .module h3.heading:after,
#outer #main #workskin .afterword h3.heading:after,
#outer #main #workskin .children.module h3.heading:after,
#outer #main #workskin .series.module h3.heading:after {
  content: "" !important;
  display: block !important;
  flex: 1 1 auto !important;
  height: 0 !important;
  border-top: 1px solid #111111 !important;
}

#outer #main #workskin .module blockquote.userstuff,
#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote {
  box-sizing: border-box !important;
  max-width: 40em !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  font-style: normal !important;
  quotes: none !important;
}

#workskin .module blockquote.userstuff {
  color: #111111;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif;
  font-size: 17px;
  line-height: 1.55;
}

#outer #main #workskin .notes.module p.jump,
#outer #main #workskin .preface .module > p,
#outer #main #workskin .afterword .module > p,
#outer #main #workskin .children.module > ul,
#outer #main #workskin .series.module > ul,
#outer #main #workskin .afterword .module > ul {
  max-width: 44em !important;
  margin: 12px 0 0 !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  line-height: 1.6 !important;
  letter-spacing: 0.04em !important;
  text-transform: uppercase !important;
  list-style: none !important;
}

#outer #main #workskin .children.module > ul li,
#outer #main #workskin .series.module > ul li,
#outer #main #workskin .afterword .module > ul li {
  margin: 0 0 4px !important;
  padding: 0 !important;
}

#outer #main #workskin .children.module > ul a,
#outer #main #workskin .series.module > ul a,
#outer #main #workskin .afterword .module > ul a,
#outer #main #workskin .preface .module > p a,
#outer #main #workskin .afterword .module > p a {
  color: #1238FF !important;
  font-weight: 700 !important;
}

#outer #main #chapters {
  margin: 56px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main #chapters > .chapter,
#outer #main #chapters .chapter {
  float: none !important;
  margin: 0 0 72px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main #chapters .chapter .chapter {
  margin: 0 !important;
}

#outer #main #chapters .chapter > .preface.group {
  margin: 0 0 36px !important;
}

#outer #main #chapters .chapter > .preface.group:last-child,
#outer #main #chapters .chapter .end.notes {
  margin: 40px 0 0 !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter h3.title {
  display: block !important;
  box-sizing: border-box !important;
  max-width: none !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
  border-top: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 2.9vmax !important;
  font-weight: 700 !important;
  line-height: 1.02 !important;
  letter-spacing: -0.04em !important;
  text-align: left !important;
  text-transform: none !important;
  overflow-wrap: break-word !important;
}

#outer #main .chapter .title:before,
#outer #main #workskin .chapter h3.title:before {
  content: "" !important;
  display: block !important;
  width: 72px !important;
  height: 8px !important;
  margin: 0 0 22px !important;
  background: #1238FF !important;
}

#outer #main .chapter .title:after {
  content: none !important;
}

#outer #main .chapter .title a,
#outer #main #workskin .chapter .title a {
  padding: 0 !important;
  border: 0 !important;
  color: #1238FF !important;
}

#outer #main .chapter .title a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main #chapters .userstuff,
#outer #main #chapters div.userstuff.module,
#outer #main #chapters > .userstuff {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  max-width: 40em !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#chapters .userstuff {
  color: #111111;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif;
  font-size: 18px;
  line-height: 1.62;
  text-align: left;
}

.userstuff p {
  margin: 0 0 1.05em;
}

.userstuff a,
.userstuff a:link,
.userstuff a:visited {
  color: inherit;
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-underline-offset: 3px;
}

.userstuff a:hover,
.userstuff a:focus {
  background: #D7FF3A;
  color: #111111;
}

.userstuff blockquote {
  margin: 1.4em 0;
  padding: 0 0 0 1.2em;
  border: 0;
  border-left: 2px solid #111111;
  background: transparent;
}

.userstuff hr {
  width: 64px;
  height: 0;
  margin: 2.8em 0;
  background: none;
  border: 0;
  border-top: 6px solid #1238FF;
}

.userstuff h1,
.userstuff h2,
.userstuff h3,
.userstuff h4,
.userstuff h5,
.userstuff h6 {
  margin: 1.6em 0 0.6em;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif;
  font-weight: 700;
  line-height: 1.1;
  letter-spacing: -0.02em;
  text-transform: none;
  border: 0;
}

.userstuff img {
  max-width: 100%;
  height: auto;
}

.userstuff pre,
.userstuff code,
.userstuff kbd,
.userstuff samp,
.userstuff tt {
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace;
  font-size: 0.88em;
  background: #E8E7E1;
}

.userstuff pre {
  padding: 1em 1.2em;
  white-space: pre-wrap;
  overflow-wrap: break-word;
}

.userstuff table {
  max-width: 100%;
  border-collapse: collapse;
}

.userstuff th,
.userstuff td {
  padding: 0.4em 0.7em;
  border: 1px solid #111111;
}

#outer #main #workskin div.userstuff blockquote p:first-of-type:first-letter,
#outer #main #workskin div.userstuff li p:first-of-type:first-letter,
#outer #main #workskin div.userstuff td p:first-of-type:first-letter {
  float: none;
}

#outer #main #workskin .afterword,
#outer #main #workskin .afterword.preface {
  margin: 0 0 24px !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  justify-content: flex-start !important;
  max-width: none !important;
  margin: 0 0 20px !important;
  padding: 0 !important;
  border: 0 !important;
}

#outer #main #feedback,
#outer #main .feedback {
  clear: both !important;
  margin-top: 72px !important;
  padding: 24px 0 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #111111 !important;
}

#outer #main #feedback > ul.actions,
#outer #main .feedback ul.actions,
#outer #main .feedback .actions {
  align-items: center !important;
  justify-content: flex-start !important;
}

#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button,
#outer #main form#new_kudo input[type="submit"] {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: 8vmax !important;
  height: 8vmax !important;
  min-height: 0 !important;
  margin: 0 4px !important;
  padding: 0 14px !important;
  background: #1238FF !important;
  border: 0 !important;
  border-radius: 50% !important;
  color: #FFFFFF !important;
  font-size: 12px !important;
  line-height: 1.2 !important;
  white-space: normal !important;
  transition: transform 0.18s ease, background-color 0.12s ease, color 0.12s ease !important;
}

#outer #main #kudo_submit:hover,
#outer #main #kudo_submit:focus,
#outer #main input#kudo_submit:hover,
#outer #main .kudos_button:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
  transform: rotate(-10deg) !important;
}

#outer #main #kudos,
#outer #main div#kudos {
  margin: 28px 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main p.kudos,
#outer #main #kudos p.kudos,
#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  box-sizing: border-box !important;
  max-width: 44em !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 14px !important;
  line-height: 1.65 !important;
}

#outer #main p.kudos:before,
#outer #main #kudos p.kudos:before {
  content: "Kudos \2198" !important;
  display: block !important;
  margin: 0 0 8px !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander {
  padding: 0 !important;
  background: none;
  border: 0 !important;
  color: #111111 !important;
  font-weight: 700 !important;
  text-decoration: none !important;
  text-transform: none !important;
  cursor: pointer !important;
}

#outer #main p.kudos a:hover,
#outer #main p.kudos a:focus,
#outer #main .kudos_expander:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main #feedback,
#outer #main .feedback,
#outer #main #comments_placeholder,
#outer #main #add_comment,
#outer #main #add_comment_placeholder,
#outer #main .comment_form,
#outer #main .commentbox,
#outer #main .dynamic form,
#outer #main .toggled form,
#outer #main form.comment,
#outer #main form.new_comment,
#outer #main .comment.form {
  background-image: none !important;
  box-shadow: none !important;
}

#outer #main ol.thread,
#outer #main ul.thread,
#outer #main .thread {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  margin: 0 0 0 28px !important;
  padding: 0 0 0 0 !important;
  border-left: 1px solid #111111 !important;
}

#outer #main li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment,
#outer #main ol.thread li.comment,
#outer #main ul.thread li.comment {
  display: flow-root;
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  min-height: 98px !important;
  margin: 0 !important;
  padding: 20px 0 20px 80px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-top: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  overflow: visible !important;
}

#outer #main ol.thread ol.thread li.comment,
#outer #main ul.thread ul.thread li.comment {
  padding-left: 98px !important;
}

#outer #main li.comment:before,
#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  position: absolute !important;
  top: 20px !important;
  left: 0 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 60px !important;
  height: 60px !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: #FFFFFF !important;
  border: 1px solid #111111 !important;
}

#outer #main ol.thread ol.thread li.comment .icon {
  left: 18px !important;
}

#outer #main li.comment .icon a,
#outer #main div.comment .icon a {
  display: block !important;
  width: 100% !important;
  height: 100% !important;
  padding: 0 !important;
  background: transparent !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 100% !important;
  height: 100% !important;
  max-width: none !important;
  max-height: none !important;
  border: 0 !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment h4.heading.byline,
#outer #main li.comment .byline {
  clear: none !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 15px !important;
  font-weight: 700 !important;
  line-height: 1.35 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: #1238FF !important;
  font-family: inherit !important;
  font-size: inherit !important;
}

#outer #main li.comment .byline a:hover,
#outer #main li.comment h4.heading a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main li.comment h4.heading .parent,
#outer #main li.comment .byline .parent {
  margin: 0 0 0 6px !important;
  color: #55544E !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main .comment h4.byline .posted {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 4px 0 0 !important;
  padding: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.06em !important;
  text-align: left !important;
  text-transform: uppercase !important;
}

#outer #main li.comment .posted abbr,
#outer #main li.comment .datetime abbr {
  border: 0 !important;
  text-decoration: none !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff {
  max-width: 44em !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 15px !important;
  font-style: normal !important;
  line-height: 1.58 !important;
  quotes: none !important;
}

#outer #main li.comment .userstuff p {
  margin: 0 0 0.75em !important;
  font-size: 15px !important;
  line-height: 1.58 !important;
}

#outer #main li.comment > ul.actions,
#outer #main li.comment ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  clear: both !important;
  margin: 14px 0 0 !important;
}

#outer #main li.comment ul.actions a,
#outer #main li.comment ul.actions input[type="submit"],
#outer #main li.comment ul.actions button,
#outer #main li.comment ul.actions label {
  min-height: 28px !important;
  padding: 6px 12px 5px !important;
  font-size: 10px !important;
}

#outer #main li.comment ul.actions label,
#outer #main .inbox ul.actions label {
  display: inline-flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  margin: 0 !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
  border-radius: 999px !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #main li.comment ul.actions label:hover,
#outer #main .inbox ul.actions label:hover {
  background: #D7FF3A !important;
}

#outer #main li.comment ul.actions label input[type="checkbox"],
#outer #main .inbox ul.actions label input[type="checkbox"] {
  width: 12px !important;
  height: 12px !important;
  min-width: 12px !important;
  min-height: 12px !important;
  margin: 0 8px 0 0 !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main .comment .actions .frozen,
#outer #main li.comment .unread,
#outer #main li.comment .replied,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions span.defaulted {
  display: inline-flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  min-height: 28px !important;
  margin: 0 !important;
  padding: 6px 12px 5px !important;
  background: #111111 !important;
  border: 1px solid #111111 !important;
  border-radius: 999px !important;
  color: #D7FF3A !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
}

#outer #main .comment .actions .replied,
#outer #main li.comment .replied,
#outer #main span.replied {
  background: #1238FF !important;
  border-color: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #main li.comment.unread,
#outer #main .inbox li.unread {
  background: rgba(215, 255, 58, 0.18) !important;
}

#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main #add_comment_placeholder .post.comment {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 28px 0 !important;
  padding: 20px 22px 22px !important;
  background: #E8E7E1 !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main .post.comment form,
#outer #main .post.comment fieldset,
#outer #main form.new_comment fieldset,
#outer #main .comment_form fieldset,
#outer #main .post.comment dl,
#outer #main .post.comment dd,
#outer #main .post.comment dt {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
}

#outer #main .post.comment dd {
  margin: 0 0 12px !important;
}

#outer #main .post.comment legend,
#outer #main form.new_comment legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #main .post.comment h4.heading,
#outer #main .post.comment > form > fieldset > h4.heading {
  display: block !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.07em !important;
  text-transform: uppercase !important;
}

#outer #main .post.comment h4.heading .byline {
  color: #1238FF !important;
}

#outer #main .post.comment p,
#outer #main .post.comment p.footnote {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main .post.comment textarea,
#outer #main .comment_form textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-height: 10em !important;
  margin: 8px 0 0 !important;
}

#outer #main .post.comment input[type="text"],
#outer #main .post.comment input[type="email"] {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 26em !important;
}

#outer #main .post.comment p.submit,
#outer #main .post.comment p.submit.actions,
#outer #main form.new_comment p.submit,
#outer #main .comment_form p.submit {
  display: flex !important;
  justify-content: flex-start !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 14px 0 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment p.character_counter,
#outer #main .comment_form p.character_counter {
  display: block !important;
  clear: both !important;
  margin: 6px 0 0 !important;
  text-align: right !important;
}

#outer #main #comments_placeholder ol.pagination {
  margin: 20px 0 !important;
}

#outer #main #bookmark_form_placement:has(*),
#outer #main #collection_item_form_placement:has(*) {
  box-sizing: border-box !important;
  margin: 0 0 32px !important;
  padding: 20px 22px 6px !important;
  background: #E8E7E1 !important;
  border: 1px solid #111111 !important;
}

#outer #main #bookmark_form_placement fieldset,
#outer #main #collection_item_form_placement fieldset {
  border-top: 0 !important;
  padding-top: 0 !important;
}

#outer #main fieldset,
#outer #main form dl,
#outer #main fieldset fieldset,
#outer #main fieldset dl dl,
#outer #main form dl dt,
#outer #main form dl dd,
#outer #main dd.hideme,
#outer #main form blockquote.userstuff {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main > form,
#outer #main > .wrapper > form,
#outer #main form.post,
#outer #main form.verbose,
#outer #main form.search,
#outer #main form.simple,
#outer #main #work-form,
#outer #main #bookmark-form,
#outer #main #work-search-form,
#outer #main #bookmark-search-form,
#outer #main #tag-search-form,
#outer #main #people-search-form {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  max-width: 999px !important;
  margin: 0 !important;
}

#outer #main fieldset {
  margin: 0 0 36px !important;
  padding: 22px 0 0 !important;
  border-top: 1px solid #111111 !important;
}

#outer #main fieldset fieldset {
  margin: 14px 0 !important;
  padding: 10px 0 2px 18px !important;
  border-top: 0 !important;
  border-left: 1px solid #111111 !important;
}

#outer #main fieldset legend,
#outer #main form legend {
  display: block !important;
  float: left !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 0 14px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 24px !important;
  font-weight: 700 !important;
  line-height: 1.1 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
}

#outer #main fieldset legend + *,
#outer #main form legend + * {
  clear: left !important;
}

#outer #main fieldset fieldset legend {
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.07em !important;
  text-transform: uppercase !important;
}

#outer #main fieldset legend .action {
  margin-left: 12px !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dt {
  flex: 1 1 200px !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 12px 18px 6px 0 !important;
  text-align: left !important;
  overflow-wrap: normal !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dd {
  flex: 999 1 0px !important;
  min-width: 66% !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 6px 0 16px !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1.6 !important;
  letter-spacing: 0.07em !important;
  text-transform: uppercase !important;
}

#outer #main form dl dd label,
#outer #main form dl dd li,
#outer #main form dl dd p,
#outer #main form dl dd span {
  color: #111111 !important;
}

#outer #main fieldset > ul > li,
#outer #main .post .meta dd ul li,
#outer #main dd.warning ul li,
#outer #main dd.category ul li,
#outer #main dd.permissions ul li,
#outer #main dd fieldset ul li,
#outer #main form dd ul.options li {
  display: block !important;
  margin: 0 0 6px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  list-style: none !important;
}

#outer #main fieldset > ul,
#outer #main fieldset > ol,
#outer #main form dd ul,
#outer #main form dd ol {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main input[type="text"],
#outer #main input[type="password"],
#outer #main input[type="email"],
#outer #main input[type="url"],
#outer #main input[type="search"],
#outer #main input[type="tel"],
#outer #main input[type="number"],
#outer #main input[type="date"],
#outer #main input[type="datetime-local"],
#outer #main textarea,
#outer #main select,
#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  min-height: 40px !important;
  margin: 0 !important;
  padding: 9px 11px !important;
  background: #FFFFFF !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 15px !important;
  line-height: 1.4 !important;
}

#outer #main textarea {
  min-height: 8em !important;
  line-height: 1.6 !important;
}

#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus {
  background: #FFFFFF !important;
  border-color: #1238FF !important;
  box-shadow: 0 0 0 1px #1238FF !important;
  outline: none !important;
}

#outer #main input::placeholder,
#outer #main textarea::placeholder {
  color: #55544E !important;
  opacity: 1 !important;
}

#outer #main input.number {
  width: 6em !important;
}

#outer #main select,
#outer #main .filters select,
#outer #main #work-filters select,
#outer #main #bookmark-filters select,
#outer #main select#work_search_sort_column,
#outer #main select#bookmark_search_sort_column,
#outer #main select#selected_id {
  appearance: none !important;
  padding-right: 34px !important;
  background-color: #FFFFFF !important;
  background-image: linear-gradient(45deg, transparent 50%, #111111 50%), linear-gradient(135deg, #111111 50%, transparent 50%) !important;
  background-position: right 16px top 50%, right 11px top 50% !important;
  background-size: 5px 5px, 5px 5px !important;
  background-repeat: no-repeat !important;
  cursor: pointer !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #FFFFFF !important;
  color: #111111 !important;
}

#outer #main input[type="file"] {
  padding: 6px !important;
  font-size: 13px !important;
}

#outer #main input[type="file"]::file-selector-button {
  appearance: none !important;
  margin: 0 12px 0 0 !important;
  padding: 7px 13px 6px !important;
  background: #111111 !important;
  border: 0 !important;
  border-radius: 999px !important;
  color: #F2F1EC !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"] {
  appearance: none !important;
  position: relative !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  flex: 0 0 auto !important;
  width: 18px !important;
  height: 18px !important;
  min-width: 18px !important;
  min-height: 18px !important;
  max-width: 18px !important;
  max-height: 18px !important;
  margin: 0 9px 0 0 !important;
  padding: 0 !important;
  background: #FFFFFF !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  vertical-align: -4px !important;
  cursor: pointer !important;
  opacity: 1 !important;
  clip: auto !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #1238FF !important;
  border-color: #111111 !important;
  box-shadow: inset 0 0 0 3px #FFFFFF !important;
}

#outer #main input[type="checkbox"]:focus,
#outer #main input[type="radio"]:focus {
  box-shadow: 0 0 0 2px #D7FF3A !important;
}

#outer #main input[type="checkbox"]:checked:focus,
#outer #main input[type="radio"]:checked:focus {
  box-shadow: inset 0 0 0 3px #FFFFFF, 0 0 0 2px #D7FF3A !important;
}

#outer #main input[type="checkbox"]:checked:after,
#outer #main input[type="radio"]:checked:after {
  content: none !important;
}

#outer #main fieldset .submit,
#outer #main fieldset p.submit,
#outer #main p.submit.actions {
  margin: 10px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main fieldset.actions,
#outer #main form.inbox fieldset.actions {
  margin: 20px 0 !important;
  padding: 16px 0 0 !important;
  border-top: 1px solid #111111 !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 8px !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
}

#outer #main fieldset.actions legend {
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.07em !important;
  text-transform: uppercase !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required,
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading) label {
  color: #111111 !important;
}

#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading):after,
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading) label:after {
  content: none !important;
}

#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading):before {
  content: "" !important;
  display: inline-block !important;
  width: 7px !important;
  height: 7px !important;
  margin: 0 8px 1px 0 !important;
  background: #FF4A1C !important;
  border-radius: 50% !important;
  vertical-align: middle !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete {
  color: #111111 !important;
  font-weight: 400 !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0 0 20px !important;
  padding: 8px 12px !important;
  background: #FF4A1C !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
}

#outer #main form p.note,
#outer #main form p.footnote,
#outer #main form p.important.footnote,
#outer #main form .rtf-html-instructions,
#outer #main form dd p.informational,
#outer #main p.footnote {
  max-width: 48em !important;
  margin: 8px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #55544E !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 13px !important;
  font-weight: 400 !important;
  line-height: 1.55 !important;
}

#outer #main p.character_counter,
#outer #main .character_counter,
#outer #main .character_counter .value {
  margin: 6px 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  letter-spacing: 0.06em !important;
  text-align: right !important;
  text-transform: uppercase !important;
}

#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error,
#outer #main .LV_invalid {
  color: #111111 !important;
  background: transparent !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #FF4A1C !important;
  box-shadow: 0 0 0 1px #FF4A1C !important;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer span.LV_validation_message,
#outer .LV_validation_message.LV_valid,
#outer .LV_valid {
  display: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer .LV_validation_message.LV_invalid,
#outer #main .LV_validation_message.LV_invalid {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 6px 0 0 !important;
  padding: 7px 11px !important;
  background: #FF4A1C !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 700 !important;
  line-height: 1.5 !important;
  letter-spacing: 0.06em !important;
  text-align: left !important;
  text-transform: uppercase !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after {
  content: none !important;
  display: none !important;
}

#outer .LV_validation_message:empty {
  display: none !important;
}

#outer #main .symbol.question,
#outer #main span.symbol.question,
#outer #main a.question,
#outer #main a.help.symbol.question {
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
  text-decoration: none !important;
}

#outer #main span.symbol.question > span {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: 18px !important;
  height: 18px !important;
  margin: 0 0 0 6px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
  border-radius: 50% !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10px !important;
  font-weight: 700 !important;
  line-height: 1 !important;
  vertical-align: 1px !important;
}

#outer #main a:hover > span.symbol.question > span,
#outer #main span.symbol.question:hover > span {
  background: #1238FF !important;
  border-color: #1238FF !important;
  color: #FFFFFF !important;
}

#outer .symbol img,
#outer span.question img,
img[src*="lockblue"] {
  filter: none !important;
}

#outer #main ul.autocomplete {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main .autocomplete li.added,
#outer #main .autocomplete li.added.tag,
#outer #main li.added.tag {
  display: inline-flex !important;
  align-items: center !important;
  float: none !important;
  margin: 0 6px 6px 0 !important;
  padding: 5px 12px 4px !important;
  background: #FFFFFF !important;
  border: 1px solid #111111 !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 13px !important;
  line-height: 1.4 !important;
}

#outer #main .autocomplete li.added .delete,
#outer #main .autocomplete li.added span.delete,
#outer #main .autocomplete li.added .delete a {
  display: inline !important;
  margin: 0 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #FF4A1C !important;
  font-weight: 700 !important;
  text-decoration: none !important;
}

#outer #main .autocomplete li.input {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main .autocomplete input,
#outer #main .autocomplete li.input input {
  min-width: 12em !important;
}

.autocomplete .dropdown,
.autocomplete div.dropdown,
div.autocomplete.dropdown,
#outer #main .autocomplete .dropdown {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #F2F1EC !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: 6px 6px 0 #111111 !important;
  overflow: hidden !important;
}

.autocomplete .dropdown ul,
.autocomplete div.dropdown ul,
.autocomplete.dropdown ul,
div.autocomplete.dropdown ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
}

.autocomplete .dropdown ul li,
.autocomplete div.dropdown ul li.odd,
.autocomplete div.dropdown ul li.even,
.autocomplete.dropdown ul li,
div.autocomplete.dropdown ul li.odd,
div.autocomplete.dropdown ul li.even {
  display: block !important;
  margin: 0 !important;
  padding: 8px 12px !important;
  background: transparent !important;
  border-bottom: 1px solid rgba(17, 17, 17, 0.15) !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 13px !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
}

.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
.autocomplete.dropdown ul li:hover,
.autocomplete.dropdown ul li.selected,
div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown ul li.selected {
  background: #1238FF !important;
  background-image: none !important;
  color: #FFFFFF !important;
}

.autocomplete .dropdown p.notice,
.autocomplete div.dropdown .notice,
.autocomplete.dropdown p.notice,
.autocomplete .notice {
  margin: 0 !important;
  padding: 8px 12px !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
}

#outer #main .tox-tinymce {
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
}

#outer #main .tox .tox-toolbar,
#outer #main .tox .tox-toolbar__overflow,
#outer #main .tox .tox-toolbar__primary,
#outer #main .tox .tox-toolbar-overlord,
#outer #main .tox .tox-menubar,
#outer #main .tox .tox-statusbar,
#outer #main .tox .tox-edit-area,
#outer #main .tox:not([dir="rtl"]) {
  background: #F2F1EC !important;
  background-image: none !important;
  border-color: #111111 !important;
}

#outer #main .tox .tox-tbtn,
#outer #main .tox button.tox-tbtn {
  min-height: 0 !important;
  width: 32px !important;
  height: 32px !important;
  margin: 2px 0 3px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-radius: 0 !important;
  color: #111111 !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover,
#outer #main .tox .tox-tbtn:active {
  background: #D7FF3A !important;
  box-shadow: inset 0 0 0 1px #111111 !important;
  color: #111111 !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: #111111 !important;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar,
#outer .mce-edit-area {
  background: #F2F1EC !important;
  background-image: none !important;
  border-color: #111111 !important;
}

#outer .mce-btn button,
#outer .mce-btn:hover,
#outer .mce-menubtn button {
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
}

#outer #main.filtered,
#outer #inner > #main.filtered {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  column-gap: 32px !important;
}

#outer #main.filtered > * {
  order: 1 !important;
  flex: 1 1 100% !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index {
  order: 2 !important;
  flex: 999 1 560px !important;
  float: none !important;
  width: auto !important;
}

#outer #main.filtered > .index ~ * {
  order: 4 !important;
}

#outer #main.filtered > form.filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters {
  order: 3 !important;
  flex: 1 1 270px !important;
  position: sticky !important;
  top: 16px !important;
  float: none !important;
  width: auto !important;
  max-height: 96vh !important;
  margin: 0 0 32px !important;
  overflow-y: auto !important;
}

#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters {
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 0 0 32px !important;
  padding: 0 !important;
  background: #F2F1EC !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #111111 !important;
}

#outer #main .filters #work-filters,
#outer #main .filters #bookmark-filters,
#outer #main .filters form,
#outer #main.filtered .filters form {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main .filters fieldset,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main .filters legend,
#outer #main #work-filters legend,
#outer #main #bookmark-filters legend {
  display: block !important;
  float: left !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 13px 14px 12px !important;
  background: #111111 !important;
  color: #F2F1EC !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #main .filters dl,
#outer #main #work-filters dl,
#outer #main #bookmark-filters dl,
#outer #main #inbox-filters dl {
  display: block !important;
  clear: both !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters h3,
#outer #main .filters h4,
#outer #main .filters h5,
#outer #main .filters p,
#outer #main .filters li,
#outer #main .filters ul,
#outer #main #work-filters dt,
#outer #main #work-filters dd,
#outer #main #work-filters li,
#outer #main #work-filters ul,
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd,
#outer #main #bookmark-filters li,
#outer #main #bookmark-filters ul {
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  color: #111111 !important;
  text-align: left !important;
}

#outer #main .filters dl dt,
#outer #main .filters dl dd,
#outer #main #work-filters dl dt,
#outer #main #work-filters dl dd,
#outer #main #bookmark-filters dl dt,
#outer #main #bookmark-filters dl dd {
  margin: 0 !important;
  padding: 0 14px !important;
}

#outer #main .filters dl dd,
#outer #main #work-filters dl dd,
#outer #main #bookmark-filters dl dd {
  padding-bottom: 12px !important;
}

#outer #main .filters dd:has(> dl),
#outer #main .filters dd.expandable:has(> dl),
#outer #main #work-filters dd:has(> dl),
#outer #main #work-filters dd.expandable:has(> dl),
#outer #main #bookmark-filters dd:has(> dl),
#outer #main #bookmark-filters dd.expandable:has(> dl) {
  padding: 0 !important;
}

#outer #main .filters fieldset > dl,
#outer #main #work-filters fieldset > dl,
#outer #main #bookmark-filters fieldset > dl {
  padding-top: 4px !important;
}

#outer #main .filters dt.heading,
#outer #main #work-filters dt.heading,
#outer #main #bookmark-filters dt.heading {
  margin: 0 !important;
  padding: 11px 14px 10px !important;
  background: #E8E7E1 !important;
  border-top: 1px solid #111111 !important;
  border-bottom: 0 !important;
}

#outer #main .filters dt.heading h4.heading,
#outer #main .filters .heading,
#outer #main #work-filters dt.heading h4.heading,
#outer #main #bookmark-filters dt.heading h4.heading {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main .filters button.expander,
#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle,
#outer #main #bookmark-filters dt.filter-toggle {
  appearance: none !important;
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 10px 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1.3 !important;
  letter-spacing: 0.06em !important;
  text-align: left !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle,
#outer #main #bookmark-filters dt.filter-toggle {
  padding: 0 14px !important;
  border-top: 1px solid #111111 !important;
}

#outer #main .filters dt.filter-toggle .expander {
  padding: 11px 0 10px !important;
}

#outer #main .filters .expander:after,
#outer #main .filters dt.filter-toggle > .expander:after {
  content: "+" !important;
  float: right !important;
  font-weight: 400 !important;
}

#outer #main .filters .expanded:after,
#outer #main .filters .expander[aria-expanded="true"]:after,
#outer #main .filters dt.filter-toggle.expanded > .expander:after {
  content: "\2013" !important;
}

#outer #main .filters dt.filter-toggle:after {
  content: none !important;
}

#outer #main .filters .expander:hover,
#outer #main .filters dt.filter-toggle:hover,
#outer #main .filters dt.filter-toggle:hover .expander {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main .filters dd.expandable,
#outer #main #work-filters dd.expandable,
#outer #main #bookmark-filters dd.expandable {
  margin: 0 !important;
  padding: 2px 14px 12px !important;
}

#outer #main .filters dd.expandable ul,
#outer #main #work-filters dd.expandable ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .filters dd.expandable li,
#outer #main #work-filters dd.expandable li,
#outer #main #bookmark-filters dd.expandable li {
  display: block !important;
  margin: 0 0 5px !important;
  padding: 0 !important;
  font-size: 13px !important;
  line-height: 1.4 !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label,
#outer #main #work-filters label,
#outer #main #bookmark-filters label {
  display: inline !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 13px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
}

#outer #main .filters input[type="radio"],
#outer #main .filters input[type="checkbox"],
#outer #main #inbox-filters input[type="radio"],
#outer #main #inbox-filters input[type="checkbox"] {
  position: relative !important;
  left: auto !important;
  width: 16px !important;
  height: 16px !important;
  min-width: 16px !important;
  min-height: 16px !important;
  max-width: 16px !important;
  max-height: 16px !important;
  margin: 0 8px 0 0 !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
  vertical-align: -3px !important;
}

#outer #main .filters .indicator,
#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count,
#outer #main span.count {
  color: #55544E !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
}

#outer #main .filters dt.autocomplete.search label,
#outer #main .filters dt.search label,
#outer #main .filters dt.sort label,
#outer #main .filters dt.language label,
#outer #main .filters dl dt label,
#outer #main #work-filters dl dt label,
#outer #main #bookmark-filters dl dt label,
#outer #main .filters dl.range dt label {
  display: block !important;
  margin: 12px 0 6px !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 700 !important;
  letter-spacing: 0.07em !important;
  text-transform: uppercase !important;
}

#outer #main .filters input[type="text"],
#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters select,
#outer #main #work-filters select,
#outer #main #bookmark-filters select {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  min-height: 36px !important;
  font-size: 13px !important;
}

#outer #main .filters dl.range,
#outer #main #work-filters dl.range,
#outer #main #bookmark-filters dl.range {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 8px !important;
  padding: 0 14px !important;
}

#outer #main .filters dl.range dt,
#outer #main #work-filters dl.range dt,
#outer #main #bookmark-filters dl.range dt {
  flex: 0 0 auto !important;
  padding: 0 !important;
}

#outer #main .filters dl.range dd,
#outer #main #work-filters dl.range dd,
#outer #main #bookmark-filters dl.range dd {
  flex: 1 1 60px !important;
  padding: 0 !important;
}

#outer #main .filters dl.range dt label,
#outer #main #work-filters dl.range dt label {
  margin: 0 !important;
}

#outer #main .filters dd.submit,
#outer #main .filters dd.submit.actions,
#outer #main .filters .submit.actions,
#outer #main #work-filters .submit.actions {
  display: block !important;
  margin: 0 !important;
  padding: 14px !important;
  border: 0 !important;
  border-top: 1px solid #111111 !important;
}

#outer #main .filters dd.submit.actions input[type="submit"],
#outer #main .filters dd.submit input[type="submit"],
#outer #main #work-filters dd.submit input[type="submit"],
#outer #main .filters .submit.actions input[type="submit"] {
  display: block !important;
  width: 100% !important;
  margin: 0 !important;
  background: #1238FF !important;
  border-color: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #main .filters dd.submit.actions input[type="submit"]:hover,
#outer #main .filters .submit.actions input[type="submit"]:hover {
  background: #111111 !important;
  border-color: #111111 !important;
  color: #D7FF3A !important;
}

#outer #main .filters a,
#outer #main .filters a:link,
#outer #main .filters a:visited,
#outer #main #work-filters a,
#outer #main #bookmark-filters a,
#outer #main #inbox-filters a {
  color: #111111 !important;
}

#outer #main .filters a:hover,
#outer #main #work-filters a:hover,
#outer #main #bookmark-filters a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main .filters p.footnote,
#outer #main #work-filters p.footnote {
  margin: 0 !important;
  padding: 0 14px 14px !important;
}

#outer #main .filters p.footnote a,
#outer #main #work-filters p.footnote a,
#outer #main .filters dd a.action,
#outer #main .filters dd > a {
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 700 !important;
  letter-spacing: 0.07em !important;
  text-decoration: underline !important;
  text-transform: uppercase !important;
}

#outer #main #inbox-filters,
#outer #main .inbox .filters {
  margin: 0 0 24px !important;
  padding: 0 0 16px !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
}

#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox,
#outer #main li.listbox,
#outer #main .listbox.group {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 24px !important;
  padding: 0 !important;
  background: #F2F1EC !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox .heading:where(:not(.blurb):not(.blurb *)),
#outer #main .listbox > h3.heading,
#outer #main .listbox > h4.heading {
  display: block !important;
  margin: 0 !important;
  padding: 12px 16px 11px !important;
  background: #111111 !important;
  background-image: none !important;
  border: 0 !important;
  color: #F2F1EC !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 18px !important;
  font-weight: 700 !important;
  line-height: 1.15 !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

#outer #main .listbox .heading:where(:not(.blurb):not(.blurb *)) a,
#outer #main .listbox .heading:where(:not(.blurb):not(.blurb *)) a:visited {
  color: #F2F1EC !important;
}

#outer #main .listbox .heading:where(:not(.blurb):not(.blurb *)) a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main .listbox .index:where(:not(.blurb):not(.blurb *)),
#outer #main .listbox ul:where(:not(.blurb):not(.blurb *)),
#outer #main .listbox ol:where(:not(.blurb):not(.blurb *)) {
  margin: 0 !important;
  padding: 12px 16px 14px !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main .listbox .index li:where(:not(.blurb):not(.blurb *)),
#outer #main .listbox ul li:where(:not(.blurb):not(.blurb *)) {
  display: block !important;
  margin: 0 !important;
  padding: 3px 0 !important;
  background: transparent !important;
  border: 0 !important;
  font-size: 14px !important;
  line-height: 1.45 !important;
}

#outer #main .listbox .index li:where(:not(.blurb):not(.blurb *)) a:hover {
  background: #D7FF3A !important;
}

#outer #main .listbox .actions:where(:not(.blurb):not(.blurb *)),
#outer #main .listbox p.actions:where(:not(.blurb):not(.blurb *)),
#outer #main .listbox ul.actions:where(:not(.blurb):not(.blurb *)) {
  margin: 0 !important;
  padding: 0 16px 14px !important;
}

#outer #main ul.media.fandom.index,
#outer #main ol.alphabet.fandom.index,
#outer #main ul.fandom.index {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  column-gap: 16px !important;
}

#outer #main ul.media.fandom.index li.medium.listbox,
#outer #main ol.alphabet.fandom.index li.letter.listbox,
#outer #main ul.fandom.index > li.listbox {
  flex: 1 1 260px !important;
  min-width: 0 !important;
  margin: 0 0 16px !important;
}

#outer #main ol.alphabet.fandom.index li.letter.listbox > .heading,
#outer #main ol.alphabet .letter > h3.heading {
  padding: 14px 16px 6px !important;
  background: transparent !important;
  color: #1238FF !important;
  font-size: 4.4vmax !important;
  line-height: 0.9 !important;
  letter-spacing: -0.05em !important;
}

#outer #main ol.alphabet .letter > h3.heading a {
  color: #1238FF !important;
}

#outer #main ol.alphabet.fandom.index li.letter.listbox > .heading + * {
  border-top: 1px solid #111111 !important;
}

#outer #main dl.index {
  margin: 0 0 24px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #111111 !important;
}

#outer #main dl.index dt {
  margin: 0 !important;
  padding: 12px 0 4px !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.07em !important;
  text-transform: uppercase !important;
}

#outer #main dl.index dd {
  margin: 0 !important;
  padding: 0 0 12px !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
}

#outer #main ul.tags.cloud,
#outer #main .cloud {
  line-height: 1.9 !important;
}

#outer a.tag,
#outer a.tag:visited,
#outer #main dl.meta .tags a,
#outer #main ul.tags a.tag {
  background-image: none !important;
  border: 0 !important;
  text-decoration: none !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  column-gap: 24px !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main .splash > * {
  flex: 1 1 100% !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
}

#outer #main .splash > .module,
#outer #main .splash > .favorite,
#outer #main .splash > .latest,
#outer #main .splash > .messages,
#outer #main .splash > .readings,
#outer #main .splash > .random,
#outer #main .splash > .browse,
#outer #main .splash > .account,
#outer #main .splash > .intro {
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 0 24px !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-top: 1px solid #111111 !important;
  box-shadow: none !important;
}

#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite {
  order: 1 !important;
  flex: 1 1 340px !important;
}

#outer #main .splash > .latest,
#outer #main .splash > .latest.messages,
#outer #main .splash > .messages,
#outer #main .splash > .module.messages,
#outer #main .splash > .inbox,
#outer #main .splash > .unread {
  order: 2 !important;
  flex: 1 1 340px !important;
}

#outer #main .splash > .random,
#outer #main .splash > .random.readings,
#outer #main .splash > .readings,
#outer #main .splash > .browse,
#outer #main .splash > .module.browse {
  order: 3 !important;
}

#outer #main .splash .heading,
#outer #main .splash h2.heading,
#outer #main .splash h3.heading,
#outer #main .splash h4.heading,
#outer #main.home .heading,
#outer #main.home h3.heading,
#outer #main.home h4.heading {
  display: flex !important;
  align-items: center !important;
  column-gap: 12px !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 14px 0 16px !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #main .splash .heading:before,
#outer #main.home .module > .heading:before {
  content: "" !important;
  display: inline-block !important;
  width: 10px !important;
  height: 10px !important;
  background: #1238FF !important;
}

#outer #main .splash .favorite ul,
#outer #main .splash .favorite ol {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 8px !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .splash .favorite li {
  margin: 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main .splash .favorite li a,
#outer #main .splash .favorite a.tag,
#outer #main .favorite.module a.tag {
  display: inline-flex !important;
  align-items: center !important;
  padding: 7px 14px 6px !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
  border-radius: 999px !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

#outer #main .splash .favorite li a:hover,
#outer #main .splash .favorite a.tag:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #main.home .browse p,
#outer #main .splash .intro p,
#outer #main .splash .account p {
  max-width: 40em !important;
  margin: 0 0 20px !important;
  color: #111111 !important;
  font-size: 18px !important;
  line-height: 1.5 !important;
}

#outer #main.home .browse ul,
#outer #main .splash .browse ul {
  display: flex !important;
  flex-wrap: wrap !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #111111 !important;
  border-left: 1px solid #111111 !important;
}

#outer #main.home .browse li,
#outer #main .splash .browse li {
  flex: 1 1 220px !important;
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-right: 1px solid #111111 !important;
  border-bottom: 1px solid #111111 !important;
}

#outer #main.home .browse li a,
#outer #main .splash .browse li a {
  display: block !important;
  padding: 22px 18px 20px !important;
  background: none !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 23px !important;
  font-weight: 700 !important;
  line-height: 1.05 !important;
  letter-spacing: -0.03em !important;
  text-decoration: none !important;
  text-transform: none !important;
}

#outer #main.home .browse li a:after,
#outer #main .splash .browse li a:after {
  content: "\00A0\2197" !important;
  font-weight: 400 !important;
}

#outer #main.home .browse li a:hover,
#outer #main .splash .browse li a:hover {
  background: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #main .splash li a {
  color: #111111 !important;
}

#outer #main table:not(#workskin table),
#outer #main table.index {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 0 32px !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
  border-collapse: collapse !important;
  color: #111111 !important;
}

#outer #main caption {
  padding: 0 0 10px !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.07em !important;
  text-align: left !important;
  text-transform: uppercase !important;
}

#outer #main table:not(#workskin table) th,
#outer #main table:not(#workskin table) thead td {
  padding: 10px 12px !important;
  background: #111111 !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  color: #F2F1EC !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 700 !important;
  letter-spacing: 0.07em !important;
  text-align: left !important;
  text-transform: uppercase !important;
}

#outer #main table:not(#workskin table) th a {
  color: #F2F1EC !important;
}

#outer #main table:not(#workskin table) td {
  padding: 10px 12px !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
  font-size: 14px !important;
  font-variant-numeric: tabular-nums !important;
}

#outer #main table:not(#workskin table) tbody tr:hover td {
  background: rgba(215, 255, 58, 0.45) !important;
}

#outer #main.stats-index > h3.heading,
#outer #main.stats-index > h4.heading,
#outer #main.stats-index > form h3.heading,
#outer #main.stats-index > p label,
#outer #main.stats-index form label,
#outer #main.stats-index legend,
#outer #main.stats-index .sorting .heading {
  margin: 28px 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index > form,
#outer #main.stats-index > p {
  margin: 0 0 20px !important;
}

#outer #main.stats-index dl.statistics,
#outer #main.stats-index dl.statistics.meta,
#outer #main dl.statistics.meta.group {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  margin: 24px 0 40px !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
}

#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dt.kudos,
#outer #main dl.statistics.meta dt {
  display: flex !important;
  align-items: center !important;
  flex: 1 1 58% !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  margin: -1px 0 0 -1px !important;
  padding: 16px 18px !important;
  background: #E8E7E1 !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  line-height: 1.3 !important;
  letter-spacing: 0.08em !important;
  text-align: left !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index dl.statistics dd,
#outer #main.stats-index dl.statistics dd.kudos,
#outer #main dl.statistics.meta dd {
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  flex: 1 1 auto !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: -1px 0 0 -1px !important;
  padding: 12px 18px !important;
  background: transparent !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
  color: #1238FF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 2.8vmax !important;
  font-weight: 700 !important;
  line-height: 1 !important;
  letter-spacing: -0.04em !important;
  font-variant-numeric: tabular-nums !important;
  text-align: right !important;
}

#outer #main.stats-index dl.statistics dt:before,
#outer #main.stats-index dl.statistics dd:before,
#outer #main dl.statistics .kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main.stats-index .index,
#outer #main.stats-index ul.statistics,
#outer #main.stats-index ul {
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main.stats-index .index li,
#outer #main.stats-index ul ul > li {
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 12px 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
  color: #111111 !important;
  font-size: 15px !important;
  line-height: 1.55 !important;
  text-align: left !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  margin: 36px 0 8px !important;
  padding: 0 0 8px !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 26px !important;
  font-weight: 700 !important;
  line-height: 1.1 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
}

#outer #main.stats-index .index li > dl:not(.stats) {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  column-gap: 24px !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index .index li > dl:not(.stats) > dt {
  flex: 1 1 16em !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  font-weight: 700 !important;
  text-align: left !important;
}

#outer #main.stats-index .index li > dl:not(.stats) > dd {
  flex: 0 1 auto !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats dt,
#outer #main.stats-index .index dl.stats dt {
  display: inline !important;
  float: none !important;
  margin: 0 6px 0 16px !important;
  padding: 0 !important;
  border: 0 !important;
  color: #55544E !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.07em !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index .index dl.stats dd {
  display: inline !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 15px !important;
  font-weight: 700 !important;
  font-variant-numeric: tabular-nums !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom,
#outer #main.stats-index ul.statistics.index > li.listbox,
#outer #main ul.statistics.index > li.fandom.listbox {
  margin: 0 0 20px !important;
  padding: 0 18px 8px !important;
  background: #F2F1EC !important;
  border: 1px solid #111111 !important;
  box-shadow: none !important;
}

#outer #main.stats-index li.fandom ul.index > li,
#outer #main.stats-index .listbox ul.index > li {
  padding: 10px 0 !important;
  font-size: 15px !important;
}

#outer #main.stats-index li.fandom ul.index > li:last-child {
  border-bottom: 0 !important;
}

#outer #stat_chart,
#outer #main #stat_chart,
#outer #main.stats-index #stat_chart {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 24px 0 40px !important;
  padding: 16px !important;
  background: #FFFFFF !important;
  background-image: none !important;
  border: 1px solid #111111 !important;
}

#outer #main #stat_chart svg,
#outer #main.stats-index #stat_chart svg {
  max-width: 100% !important;
  height: auto !important;
}

#outer #stat_chart svg rect[fill="#993333"],
#outer #main #stat_chart svg rect[fill="#993333"] {
  filter: brightness(0) saturate(100%) invert(13%) sepia(95%) saturate(999%) saturate(731%) hue-rotate(239deg) brightness(101%) contrast(101%) !important;
}

#outer #main.subscriptions-index > ul.navigation.actions {
  margin-bottom: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 20px 0 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt,
#outer #main.subscriptions-index dl.subscription.index dd {
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: -1px 0 0 -1px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
  border-top: 1px solid #111111 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  flex: 1 1 62% !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 10px !important;
  padding: 14px 18px !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  letter-spacing: 0.04em !important;
  text-align: left !important;
  text-transform: uppercase !important;
  overflow-wrap: anywhere !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 18px !important;
  font-weight: 700 !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #1238FF !important;
  font-size: 14px !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  flex: 1 1 auto !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  position: relative !important;
  padding: 14px 18px !important;
}

#outer #main.subscriptions-index dl.subscription.index dd:after {
  content: "Unsubscribe" !important;
  display: inline-flex !important;
  align-items: center !important;
  visibility: visible !important;
  height: auto !important;
  padding: 7px 13px 6px !important;
  border: 1px solid #111111 !important;
  border-radius: 999px !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main.subscriptions-index dl.subscription.index dd:hover:after,
#outer #main.subscriptions-index dl.subscription.index dd:focus-within:after {
  background: #FF4A1C !important;
  border-color: #FF4A1C !important;
}

#outer #main.subscriptions-index form.edit_subscription {
  position: static !important;
  display: block !important;
  width: 0 !important;
  height: 0 !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  position: absolute !important;
  top: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  left: 0 !important;
  width: 100% !important;
  height: 100% !important;
  max-width: none !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  opacity: 0 !important;
  background: transparent !important;
  border: 0 !important;
  font-size: 0 !important;
  cursor: pointer !important;
}

#outer #main.works-navigate ol.chapter.index {
  margin: 20px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #111111 !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  column-gap: 16px !important;
  margin: 0 !important;
  padding: 14px 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 20px !important;
  font-weight: 700 !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  background: #D7FF3A !important;
}

#outer #main.works-navigate .datetime {
  margin: 0 !important;
  color: #55544E !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
}

#outer #main .collection .header,
#outer #main .collection .wrapper,
#outer #main .collection .module,
#outer #main .user.home .module:where(:not(.blurb *)),
#outer #main .profile .module,
#outer #main .reading .user.module {
  float: none !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
}

#outer #main .prompt .blurb,
#outer #main .signup .blurb,
#outer #main dl.prompt {
  background: transparent !important;
}

#outer #main dl.prompt dt,
#outer #main dl.prompt dd {
  border: 0 !important;
}

#outer #main ul.notes {
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 0 0 24px !important;
  padding: 14px 18px 14px 22px !important;
  list-style: none !important;
  background: #E8E7E1 !important;
  background-image: none !important;
  border: 0 !important;
  border-left: 6px solid #111111 !important;
  box-shadow: none !important;
  color: #111111 !important;
}

#outer #main ul.notes li {
  margin: 0 0 4px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #111111 !important;
  font-size: 14px !important;
  line-height: 1.6 !important;
}

#outer #main ul.notes li a {
  text-decoration: underline !important;
}

#outer .flash,
#outer #main .notice,
#outer #main .caution,
#outer #main .error,
#outer #main .comment_notice,
#outer #main .kudos_notice,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main form .notice,
#outer .system.messages {
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 0 0 24px !important;
  padding: 14px 18px !important;
  background: #E8E7E1 !important;
  background-image: none !important;
  border: 0 !important;
  border-left: 6px solid #111111 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 15px !important;
  line-height: 1.55 !important;
}

#outer .flash,
#outer #main .flash,
#outer #main .flash.notice,
#outer #main .comment_notice,
#outer #main .kudos_notice,
#outer #main .alert.flash {
  background: #D7FF3A !important;
  border: 1px solid #111111 !important;
  border-left: 6px solid #111111 !important;
}

#outer #main .caution,
#outer #main .flash.caution,
#outer #main p.caution {
  border-left-color: #FF4A1C !important;
}

#outer .flash.error,
#outer .flash.alert,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main .alert.flash {
  background: #FF4A1C !important;
  border: 1px solid #111111 !important;
  border-left: 6px solid #111111 !important;
  color: #111111 !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #111111 !important;
  font-weight: 700 !important;
  text-decoration: underline !important;
}

#outer #main .error ul,
#outer #main .error li,
#outer .flash ul,
#outer .flash li {
  background: transparent !important;
  border: 0 !important;
  color: inherit !important;
}

#outer .flash:empty,
#outer #main .notice:empty,
#outer #main .caution:empty,
#outer #main .error:empty {
  display: none !important;
  padding: 0 !important;
  border: 0 !important;
}

#modal,
#outer #modal,
#modal .content {
  background: #F2F1EC !important;
  background-image: none !important;
  color: #111111 !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
}

#modal {
  box-shadow: 10px 10px 0 #111111 !important;
}

#modal .content {
  border: 0 !important;
  box-shadow: none !important;
}

#modal .heading,
#modal h2,
#modal h3 {
  margin: 0 0 16px !important;
  padding: 0 0 12px !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 26px !important;
  font-weight: 700 !important;
  line-height: 1.05 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
}

#modal a {
  color: #1238FF !important;
  text-decoration: underline !important;
}

#modal .action,
#modal a.action,
#modal .actions a,
#modal .footer a,
#modal button {
  display: inline-flex !important;
  align-items: center !important;
  padding: 7px 13px 6px !important;
  background: transparent !important;
  border: 1px solid #111111 !important;
  border-radius: 999px !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-decoration: none !important;
  text-transform: uppercase !important;
}

#modal .action:hover,
#modal .actions a:hover,
#modal button:hover {
  background: #D7FF3A !important;
}

#modal-bg,
#outer #modal-bg {
  background: rgba(17, 17, 17, 0.7) !important;
}

#outer #tos_prompt,
#outer .tos_prompt,
#tos_prompt {
  background: #F2F1EC !important;
  background-image: none !important;
  color: #111111 !important;
  border: 1px solid #111111 !important;
  box-shadow: 10px 10px 0 #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
}

#outer #tos_prompt .heading,
#tos_prompt .heading {
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
  border-bottom: 1px solid #111111 !important;
  color: #111111 !important;
}

#outer #tos_prompt a,
#tos_prompt a {
  color: #1238FF !important;
  text-decoration: underline !important;
}

#outer #tos_prompt input[type="submit"],
#outer #tos_prompt button,
#tos_prompt input[type="submit"],
#tos_prompt button {
  padding: 10px 18px 9px !important;
  background: #111111 !important;
  border: 0 !important;
  border-radius: 999px !important;
  color: #F2F1EC !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #tos_prompt input[type="submit"]:hover,
#tos_prompt button:hover {
  background: #1238FF !important;
  color: #FFFFFF !important;
}

#outer #footer,
#outer #footer.region,
#footer,
#footer.region {
  position: relative !important;
  display: block !important;
  clear: both !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 44px 4vw 0 !important;
  overflow: hidden !important;
  background: #111111 !important;
  background-image: none !important;
  border: 0 !important;
  box-shadow: none !important;
  color: #F2F1EC !important;
  opacity: 1 !important;
}

#outer #footer:before {
  content: none !important;
  display: none !important;
}

#outer #footer:after,
#footer:after {
  content: "Archive of Our Own" !important;
  display: block !important;
  position: static !important;
  clear: both !important;
  visibility: visible !important;
  height: auto !important;
  margin: 28px 0 -1.1vw !important;
  padding: 0 !important;
  color: #1238FF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 10.6vw !important;
  font-weight: 700 !important;
  line-height: 0.8 !important;
  letter-spacing: -0.055em !important;
  white-space: nowrap !important;
}

#outer #footer > ul,
#outer #footer ul.navigation,
#outer #footer > ul.module {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 32px !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #footer li.module,
#outer #footer ul.navigation > li {
  flex: 1 1 200px !important;
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  margin: 0 0 28px !important;
  padding: 14px 0 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid rgba(242, 241, 236, 0.35) !important;
}

#outer #footer .heading,
#outer #footer h3.heading:not(.landmark),
#outer #footer h4.heading:not(.landmark),
#footer h4.heading:not(.landmark) {
  margin: 0 0 12px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #D7FF3A !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}

#outer #footer ul.menu {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #footer li,
#outer #footer ul.menu li,
#footer li {
  display: block !important;
  float: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
}

#outer #footer li.module {
  border-top: 1px solid rgba(242, 241, 236, 0.35) !important;
  padding-top: 14px !important;
  margin-bottom: 28px !important;
}

#outer #footer a,
#outer #footer a:link,
#outer #footer a:visited,
#outer #footer .menu a,
#footer a,
#footer .menu a,
#outer #footer .menu li button,
#outer #footer ul li form.button_to button,
#outer #footer button {
  appearance: none !important;
  display: inline-block !important;
  margin: 0 !important;
  padding: 3px 0 !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  color: #F2F1EC !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 14px !important;
  font-weight: 400 !important;
  line-height: 1.55 !important;
  letter-spacing: 0 !important;
  text-align: left !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#outer #footer a:hover,
#outer #footer a:focus,
#footer a:hover,
#outer #footer .menu li button:hover,
#outer #footer button:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

#outer #footer .menu li form.button_to,
#outer #footer ul li form.button_to,
#outer #footer form {
  display: inline !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: 0 !important;
}

#outer #footer select {
  margin: 6px 6px 0 0 !important;
  padding: 6px 28px 6px 8px !important;
  background: #111111 !important;
  border: 1px solid #F2F1EC !important;
  color: #F2F1EC !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.05em !important;
  text-transform: uppercase !important;
}

#outer #footer input[type="submit"] {
  appearance: none !important;
  margin: 6px 0 0 !important;
  padding: 7px 13px 6px !important;
  background: #D7FF3A !important;
  border: 0 !important;
  border-radius: 999px !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 10.5px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #footer input[type="submit"]:hover {
  background: #FFFFFF !important;
}

#outer #footer p,
#outer #footer .footnote {
  color: rgba(242, 241, 236, 0.7) !important;
  font-size: 12px !important;
}

html body #outer #inner {
  padding-bottom: 5vmax !important;
}

html body #outer #inner > #main {
  padding-top: 3vmax !important;
}

html body #outer #inner > #dashboard {
  margin-top: 3vmax !important;
}

html body #outer #inner > #main:after {
  content: none !important;
  display: none !important;
}

html body #outer #header ul.primary {
  column-gap: 16px !important;
}

html body #outer #header ul.primary > li {
  flex: 1 1 auto !important;
  margin: -1px -17px 0 0 !important;
  border-top: 1px solid #7189FF !important;
}

html body #outer #header ul.primary > li:nth-child(4) {
  margin-right: 0 !important;
}

html body #outer #header ul.primary > li > a {
  justify-content: center !important;
  padding: 0 1.5vw !important;
}

html body #outer #header ul.primary > li.dropdown > a:after {
  margin-left: 0.8vw !important;
}

html body #outer #header ul.primary > li.search {
  flex: 999 1 290px !important;
  justify-content: flex-end !important;
  margin: -1px 0 0 0 !important;
  padding: 7px 0 !important;
  border-left: 0 !important;
  border-right: 0 !important;
}

html body #outer #header li.search form.search {
  flex: 0 1 460px !important;
}

html body #outer #header li.search fieldset,
html body #outer #header li.search p {
  min-width: 0 !important;
}

html body #outer #header li.search #site_search {
  width: 60px !important;
  height: 36px !important;
  font-size: 16px !important;
}

html body #outer #header #search span.submit input.button[type="submit"] {
  height: 36px !important;
}

html body #outer #header ul.user > li > a {
  padding: 0 14px !important;
}

html body #outer #header ul.user > li:first-child > a {
  padding-left: 0 !important;
}

html body #outer #header ul.menu {
  min-width: 190px !important;
  max-width: 84vw !important;
}

html body #outer #header ul.menu a {
  white-space: normal !important;
}

html body #outer #header ul.primary > li:nth-child(3) > ul.menu,
html body #outer #header ul.primary > li:nth-child(4) > ul.menu {
  left: auto !important;
  right: 0 !important;
}

html body #outer #header #small_login input[type="text"],
html body #outer #header #small_login input[type="password"],
html body #outer #header #small_login input[type="email"] {
  font-size: 16px !important;
}

html body #outer #header #small_login {
  left: 4vw !important;
}

html body #outer #header #small_login label {
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
}

html body #outer #inner #main input[type="text"],
html body #outer #inner #main input[type="password"],
html body #outer #inner #main input[type="email"],
html body #outer #inner #main input[type="url"],
html body #outer #inner #main input[type="search"],
html body #outer #inner #main input[type="number"],
html body #outer #inner #main textarea,
html body #outer #inner #main select {
  font-size: 16px !important;
}

html body #outer #inner #main ul.actions > li.narrow-shown {
  order: -1 !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
}

html body #outer #inner #main a#go_to_filters {
  margin: 0 !important;
  background: #1238FF !important;
  border-color: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer.filtering #inner #main form.filters {
  position: fixed !important;
  top: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  left: auto !important;
  z-index: 300 !important;
  width: 86vw !important;
  max-width: 420px !important;
  height: auto !important;
  max-height: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow-x: hidden !important;
  overflow-y: auto !important;
  background: #F2F1EC !important;
  border: 0 !important;
  border-left: 1px solid #111111 !important;
}

html body #outer.filtering #inner #main form.filters fieldset {
  position: relative !important;
  z-index: 2 !important;
  min-height: 100vh !important;
  background: #F2F1EC !important;
}

html body #outer.filtering #inner #main form.filters p.narrow-shown {
  position: static !important;
  margin: 0 !important;
  padding: 0 !important;
}

html body #outer.filtering #inner #main form.filters #leave_filters {
  position: fixed !important;
  top: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  left: 0 !important;
  z-index: 1 !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: rgba(17, 17, 17, 0.6) !important;
  border: 0 !important;
  border-radius: 0 !important;
  font-size: 0 !important;
}

html body #outer.filtering #inner #main form.filters #leave_filters:before {
  content: "\00D7" !important;
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  width: 14vw !important;
  height: 52px !important;
  background: #D7FF3A !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 30px !important;
  font-weight: 700 !important;
  line-height: 52px !important;
  letter-spacing: 0 !important;
  text-align: center !important;
}

html body #outer #inner #main.filtered > ol.index,
html body #outer #inner #main.filtered > ul.index {
  flex: 999 1 420px !important;
}

html body #outer #inner #main.filtered > form.filters {
  flex: 1 1 232px !important;
}

html body #outer #inner #main form.filters fieldset > dl {
  padding-top: 0 !important;
}

html body #outer #inner #main form.filters fieldset > dl > dd.submit {
  padding: 14px !important;
}

html body #outer #inner #main form.filters dt.landmark:first-child + dd.submit {
  border-top: 0 !important;
}

html body #outer #inner #main form.filters fieldset > dl > dt.heading {
  display: flex !important;
  align-items: center !important;
}

html body #outer #inner #main li.blurb:has(ul.required-tags):before {
  flex: 0 0 5.3vmax !important;
  min-width: 56px !important;
}

html body #outer #inner #main li.blurb:has(ul.required-tags):after {
  width: 56px !important;
}

html body #outer #inner #main li.blurb:has(ul.required-tags) > div.header {
  flex: 5 1 230px !important;
}

html body #outer #inner #main li.blurb > p.status {
  border-top: 1px solid #111111 !important;
}

html body #outer #inner #main li.blurb .user.module ul.meta,
html body #outer #inner #main li.blurb .user.module ul.meta a {
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
}

html body #outer #inner #main ol.pagination > li {
  align-items: center !important;
}

html body #outer #inner #main ol.pagination > li > a,
html body #outer #inner #main ol.pagination > li > span {
  align-self: stretch !important;
}

html body #outer #inner #main ul.work.navigation.actions {
  position: relative !important;
}

html body #outer #inner #main ul.work.navigation.actions > li {
  position: static !important;
}

html body #outer #inner #main ul.work.navigation.actions ul.expandable.secondary {
  top: 100% !important;
  right: auto !important;
  left: 0 !important;
  width: 320px !important;
  max-width: 96% !important;
  margin: 8px 0 0 !important;
}

html body #outer #inner #main ul.work.navigation.actions button.expanded {
  background: #111111 !important;
  color: #D7FF3A !important;
}

html body #outer #inner #main button.expanded:after,
html body #outer #inner #main button.collapsed:after {
  margin-left: 8px !important;
}

html body #outer #inner #main #chapter_index select {
  text-overflow: ellipsis !important;
}

html body #outer #inner #main dl.meta:not(.statistics) > dt {
  flex: 1 1 20% !important;
  min-width: 112px !important;
  padding: 15px 8px 13px 12px !important;
  font-size: 10px !important;
  overflow-wrap: break-word !important;
}

html body #outer #inner #main dl.meta:not(.statistics) > dd {
  min-width: 64% !important;
  padding: 13px 14px !important;
}

html body #outer #inner #main dl.meta:not(.statistics) > dt.stats {
  flex: 1 1 100% !important;
  padding: 11px 12px 10px !important;
}

html body #outer #inner #main dl.meta:not(.statistics) > dd.stats {
  flex: 1 1 100% !important;
  padding: 0 !important;
}

html body #outer #inner #main dl.meta dd.series a.previous,
html body #outer #inner #main dl.meta dd.series a.next {
  margin: 0 8px 0 0 !important;
}

html body #outer #inner #main .work dl.meta {
  max-width: none !important;
}

html body #outer #inner #main dl.meta dl.stats dd {
  min-width: 90px !important;
  padding: 12px 11px 14px 12px !important;
  font-size: 23px !important;
}

html body #outer #inner #main dl.meta dl.stats dd.published,
html body #outer #inner #main dl.meta dl.stats dd.status {
  font-size: 18px !important;
}

html body #outer #inner #main #workskin {
  overflow-x: auto !important;
  overflow-y: hidden !important;
}

html body #outer #inner #main #chapters {
  margin-top: 4vmax !important;
}

html body #outer #inner #main #chapters > .chapter {
  margin-bottom: 4vmax !important;
}

html body #outer #inner #main #feedback {
  margin-top: 4vmax !important;
}

html body #outer #inner #main #kudo_submit {
  min-width: 96px !important;
  min-height: 96px !important;
}

html body #outer #inner #main ol.thread ol.thread {
  margin-left: 1.9vw !important;
}

html body #outer #inner #main li.comment {
  min-height: 88px !important;
  padding-left: 64px !important;
}

html body #outer #inner #main ol.thread ol.thread li.comment {
  padding-left: 76px !important;
}

html body #outer #inner #main li.comment div.icon {
  width: 50px !important;
  height: 50px !important;
}

html body #outer #inner #main ol.thread ol.thread li.comment div.icon {
  left: 14px !important;
}

html body #outer #inner #main .icon img,
html body #outer #inner #main .icon img.icon,
html body #outer #inner #main .icon a img.icon {
  position: static !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main .icon span.icon {
  top: 0 !important;
  left: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main li.comment h4.byline {
  display: block !important;
  overflow-wrap: anywhere !important;
}

html body #outer #inner #main .post.comment {
  padding: 18px 16px 20px !important;
}

html body #outer #inner #main fieldset > legend {
  height: auto !important;
  box-shadow: none !important;
  opacity: 1 !important;
}

html body #outer #inner #main fieldset > legend ~ *:not(.landmark) {
  clear: left !important;
}

html body #outer #inner #main fieldset > legend ~ dl {
  width: 100% !important;
}

html body #outer #inner #main fieldset ul > li > label {
  margin: 0 !important;
  padding: 0 !important;
  font-size: 15px !important;
  line-height: 1.5 !important;
}

html body #outer #inner #main dd p.footnote {
  float: none !important;
  margin: 8px 0 0 !important;
  text-align: left !important;
}

html body #outer #inner #main form.filters ul > li > label {
  font-size: 13px !important;
}

html body #outer #inner #main li.added span.delete,
html body #outer #inner #main li.added span.delete a {
  box-shadow: none !important;
}

html body #outer #inner #main p.submit input[type="submit"],
html body #outer #inner #main fieldset .submit input[type="submit"] {
  margin: 0 6px 8px 0 !important;
}

html body #outer #inner #main form.filters dd.submit input[type="submit"],
html body #outer #inner #main #chapter_index input[type="submit"] {
  margin: 0 !important;
}

html body #outer #inner #main .primary.header {
  min-height: 72px !important;
  padding-left: 92px !important;
}

html body #outer #inner #main .primary.header .icon {
  width: 72px !important;
  height: 72px !important;
}

html body #outer #inner #main dl.subscription.index dt {
  flex: 1 1 0px !important;
  min-width: 55% !important;
}

html body #outer #inner #main dl.subscription.index dd {
  flex: 0 0 auto !important;
}

html body #outer #inner #main dl.statistics.meta > dt {
  flex: 1 1 44% !important;
  min-width: 0 !important;
}

html body #outer #inner #main dl.statistics.meta > dd {
  flex: 1 1 50% !important;
  min-width: 0 !important;
}

html body #outer #inner #main.stats-index li.listbox ul.index {
  padding: 0 !important;
}

html body #outer #inner #main.stats-index li.listbox h5.heading {
  padding: 14px 0 12px !important;
  background: transparent !important;
  color: #111111 !important;
}

html body #outer #inner #main.stats-index .index li > dl:not(.stats) > dt,
html body #outer #inner #main.stats-index .index li > dl:not(.stats) > dd {
  flex: 1 1 100% !important;
  text-align: left !important;
}

html body #outer #inner #main.stats-index dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  padding: 6px 0 0 !important;
  text-align: left !important;
}

html body #outer #inner #main.stats-index dl.stats dt {
  margin: 0 6px 0 0 !important;
}

html body #outer #inner #main.stats-index dl.stats dd {
  margin: 0 18px 0 0 !important;
}

html body #outer #inner #main table:not(#workskin table) td,
html body #outer #inner #main table:not(#workskin table) th {
  overflow-wrap: anywhere !important;
}

html body #outer #inner #main .splash li.comment .heading:before,
html body #outer #inner #main .splash li.blurb h4.heading:before,
html body #outer #inner #main .splash .browse li:before,
html body #outer #inner #main .splash .browse li a:before {
  content: none !important;
}

html body #outer #inner #main .splash li.comment h4.heading {
  padding: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 15px !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

html body #outer #inner #main .splash .module > .heading .link {
  margin-left: auto !important;
  font-size: 11px !important;
}

html body #outer #inner #main .splash .module > .heading .link a {
  padding: 0 !important;
  background: transparent !important;
  border: 0 !important;
  color: #1238FF !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-size: 11px !important;
}

html body #outer #inner #main .splash .intro > h2.heading {
  display: block !important;
  max-width: 17em !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-size: 3.4vmax !important;
  line-height: 1 !important;
  letter-spacing: -0.04em !important;
  text-transform: none !important;
}

html body #outer #inner #main .splash .intro > h2.heading:before {
  content: none !important;
}

html body #outer #inner #main .splash .intro p {
  text-align: left !important;
}

html body #outer #inner #main .splash .account li {
  font-size: 15px !important;
}

html body #outer #footer {
  padding-top: 3vmax !important;
}

html body #outer #footer > ul.navigation {
  column-gap: 24px !important;
}

html body #outer #footer > ul.navigation > li.module {
  flex: 1 1 140px !important;
}

html body #outer #footer ul.menu li {
  color: #F2F1EC !important;
  font-size: 14px !important;
  line-height: 1.55 !important;
}

html body #outer #inner #main > h2.heading:not(.landmark) {
  margin-bottom: 22px !important;
  padding: 11px 16px 13px !important;
  border: 0 !important;
  background: #111111 !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 27px !important;
  line-height: 1.05 !important;
  letter-spacing: -0.045em !important;
  text-transform: none !important;
}

html body #outer #inner #main > h2.heading:not(.landmark) a,
html body #outer #inner #main > h2.heading:not(.landmark) a.tag {
  color: #D7FF3A !important;
}

html body #outer #inner #main > h2.heading:not(.landmark) a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main .splash h3.heading .title {
  color: #FFFFFF !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: none !important;
}

html body #outer #inner #main .splash h3.heading:before {
  display: none !important;
}

html body #outer #inner #main .splash > .module {
  border-top: 0 !important;
  padding-top: 0 !important;
}

html body #outer #inner #main .splash .favorite ul {
  margin-top: 12px !important;
}

html body #outer #inner #main .splash .module > .heading .link a {
  color: #D7FF3A !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main .splash p.note {
  margin: 0 !important;
  padding: 9px 0 !important;
  font-size: 14px !important;
}

html body #outer #inner #main .splash h3.heading:not(.landmark) {
  display: flex !important;
  align-items: center !important;
  justify-content: space-between !important;
  margin-bottom: 0 !important;
  padding: 9px 14px 10px !important;
  border: 0 !important;
  background: #111111 !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 18px !important;
  line-height: 1.1 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
}

html body #outer #inner #main > h3.heading:not(.landmark) {
  position: relative !important;
  margin-bottom: 0 !important;
  padding: 9px 44px 10px 14px !important;
  border: 0 !important;
  background: #111111 !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 18px !important;
  line-height: 1.1 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
}

html body #outer #inner #main > h3.heading:not(.landmark) a {
  color: #D7FF3A !important;
}

html body #outer #inner #main > h3.heading:not(.landmark) a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main > h3.heading:not(.landmark):after {
  content: "\2193\FE0E" !important;
  position: absolute !important;
  top: 9px !important;
  right: 14px !important;
  bottom: auto !important;
  left: auto !important;
  color: #D7FF3A !important;
}

html body #outer #inner #main > h3.heading:not(.landmark) + * {
  margin-top: 14px !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta {
  margin-top: 0 !important;
}

html body #outer #inner #main > h2.heading:not(.landmark),
html body #outer #inner #main > h3.heading:not(.landmark) {
  max-width: none !important;
}

html body #outer #inner #main .listbox:has(> .index > li.blurb) {
  border: 0 !important;
  background: transparent !important;
}

html body #outer #inner #main .listbox:has(> .index > li.blurb) > .index {
  padding: 12px 0 0 !important;
}

html body #outer #inner #main .listbox:has(> .index > li.blurb) > ul.actions {
  padding: 12px 0 0 !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta {
  display: flex !important;
  flex-wrap: wrap !important;
  margin: 0 0 40px !important;
  border: 0 !important;
  background: #111111 !important;
  overflow: hidden !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dt {
  display: none !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd {
  display: flex !important;
  flex-direction: column !important;
  justify-content: space-between !important;
  align-items: flex-start !important;
  position: relative !important;
  box-sizing: border-box !important;
  flex: 1 1 16vmax !important;
  min-width: 130px !important;
  max-width: none !important;
  min-height: 78px !important;
  margin: 0 !important;
  padding: 11px 14px 8px !important;
  border: 0 !important;
  background: #E8E7E1 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 2vmax !important;
  line-height: 1.1 !important;
  letter-spacing: -0.05em !important;
  text-align: left !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd:before {
  content: "" !important;
  display: block !important;
  margin: 0 0 12px !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1.1 !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.hits {
  order: 1 !important;
  flex: 1 1 100% !important;
  min-height: 104px !important;
  background: #1238FF !important;
  color: #FFFFFF !important;
  font-size: 4.4vmax !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.hits:after {
  content: "\2197\FE0E" !important;
  position: absolute !important;
  top: 14px !important;
  right: 14px !important;
  bottom: auto !important;
  left: auto !important;
  color: #D7FF3A !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 3.8vmax !important;
  line-height: 0.8 !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.kudos {
  order: 2 !important;
  flex: 2 1 24vmax !important;
  min-height: 88px !important;
  background: #FF4A1C !important;
  font-size: 3vmax !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.words {
  order: 3 !important;
  flex: 3 1 32vmax !important;
  min-height: 88px !important;
  background: #111111 !important;
  color: #D7FF3A !important;
  font-size: 3vmax !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.bookmarks {
  order: 4 !important;
  background: #D7FF3A !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.comment {
  order: 5 !important;
  background: #FFFFFF !important;
  color: #1238FF !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.subscriptions {
  order: 6 !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.user {
  order: 7 !important;
  background: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.hits:before {
  content: "Hits" !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.kudos:before {
  content: "Kudos" !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.comment:before {
  content: "Comment threads" !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.bookmarks:before {
  content: "Bookmarks" !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.subscriptions:before {
  content: "Work subscribers" !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.user:before {
  content: "User subscribers" !important;
}

html body #outer #inner #main.stats-index dl.statistics.meta > dd.words:before {
  content: "Words" !important;
}

html body #outer #inner #main.stats-index #stat_chart {
  padding: 10px 0 !important;
  border: 0 !important;
  background: #D7FF3A !important;
}

html body #outer #inner #main.stats-index #stat_chart svg > rect,
html body #outer #inner #main.stats-index #stat_chart svg g rect[fill="#ebebeb"] {
  fill: transparent !important;
}

html body #outer #inner #main.stats-index #stat_chart svg g rect[fill="#cccccc"] {
  fill: rgba(17,17,17,0.3) !important;
}

html body #outer #inner #main.stats-index #stat_chart svg g rect[fill="#333333"] {
  fill: #111111 !important;
}

html body #outer #inner #main.stats-index #stat_chart svg g rect[fill="#993333"] {
  filter: none !important;
  fill: #111111 !important;
}

html body #outer #inner #main.stats-index #stat_chart svg g[clip-path] rect[fill="#993333"] {
  transform-box: fill-box !important;
  transform-origin: 50% 100% !important;
  transform: scaleX(1.59) !important;
}

html body #outer #inner #main.stats-index #stat_chart svg g[clip-path] rect[fill="#993333"]:first-child {
  fill: #1238FF !important;
}

html body #outer #inner #main.stats-index #stat_chart svg text {
  fill: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
}

html body #outer #inner #main.stats-index #stat_chart svg text[font-weight="bold"] {
  font-size: 18px !important;
  letter-spacing: -0.03em !important;
}

html body #outer #inner #main.stats-index ul.statistics > li.fandom.listbox {
  margin: 0 !important;
  padding: 16px 16px 6px !important;
  border: 0 !important;
  background: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main.stats-index ul.statistics > li.fandom.listbox:nth-child(4n+2) {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main.stats-index ul.statistics > li.fandom.listbox:nth-child(4n+3) {
  background: #FF4A1C !important;
  color: #111111 !important;
}

html body #outer #inner #main.stats-index ul.statistics > li.fandom.listbox:nth-child(4n+4) {
  background: #111111 !important;
  color: #D7FF3A !important;
}

html body #outer #inner #main.stats-index ul.statistics > li.fandom > h5.heading {
  margin: 0 0 12px !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 26px !important;
  line-height: 1.05 !important;
  letter-spacing: -0.045em !important;
  text-transform: none !important;
}

html body #outer #inner #main.stats-index li.fandom ul.index,
html body #outer #inner #main.stats-index li.fandom ul.index > li > dl {
  color: inherit !important;
}

html body #outer #inner #main.stats-index li.fandom ul.index > li {
  color: inherit !important;
  padding: 9px 0 8px !important;
  border: 0 !important;
  border-top: 2px solid !important;
  background: transparent !important;
}

html body #outer #inner #main.stats-index li.fandom ul.index > li > dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  column-gap: 22px !important;
}

html body #outer #inner #main.stats-index li.fandom ul.index > li > dl > dt {
  flex: 1 1 280px !important;
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 17px !important;
  line-height: 1.2 !important;
  letter-spacing: -0.02em !important;
}

html body #outer #inner #main.stats-index li.fandom ul.index > li > dl > dt a {
  color: inherit !important;
  border: 0 !important;
}

html body #outer #inner #main.stats-index li.fandom ul.index > li > dl > dt .words {
  display: block !important;
  margin: 2px 0 0 !important;
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 13px !important;
  line-height: 1.3 !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main.stats-index li.fandom ul.index > li > dl > dd {
  flex: 1 1 430px !important;
  color: inherit !important;
}

html body #outer #inner #main.stats-index li.fandom dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  column-gap: 16px !important;
}

html body #outer #inner #main.stats-index li.fandom dl.stats dt {
  display: none !important;
}

html body #outer #inner #main.stats-index li.fandom dl.stats dd {
  display: block !important;
  order: 2 !important;
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main.stats-index li.fandom dl.stats dd.hits {
  order: 1 !important;
  flex: 1 1 100% !important;
  margin: 0 0 2px !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 22px !important;
  line-height: 1.05 !important;
  letter-spacing: -0.04em !important;
}

html body #outer #inner #main.stats-index li.fandom dl.stats dd.subscriptions {
  order: 3 !important;
}

html body #outer #inner #main.stats-index li.fandom dl.stats dd.hits:after {
  content: " hits" !important;
  font-size: 14px !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main.stats-index li.fandom dl.stats dd.kudos:after {
  content: " kudos" !important;
  font-weight: 400 !important;
}

html body #outer #inner #main.stats-index li.fandom dl.stats dd.comments:after {
  content: " threads" !important;
  font-weight: 400 !important;
}

html body #outer #inner #main.stats-index li.fandom dl.stats dd.bookmarks:after {
  content: " bookmarks" !important;
  font-weight: 400 !important;
}

html body #outer #inner #main.stats-index li.fandom dl.stats dd.subscriptions:after {
  content: " subs" !important;
  font-weight: 400 !important;
}

html body #outer #inner #main .splash .favorite ul {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 0 !important;
  margin-top: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main .splash .favorite li {
  display: flex !important;
  flex: 1 1 auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main .splash .favorite li a.tag {
  display: flex !important;
  flex: 1 1 auto !important;
  align-items: center !important;
  justify-content: space-between !important;
  width: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 10px 14px 11px !important;
  border: 0 !important;
  border-radius: 0 !important;
  background: #1238FF !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 17px !important;
  line-height: 1.1 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
  text-align: left !important;
}

html body #outer #inner #main .splash .favorite li a.tag:after {
  content: "\2192\FE0E" !important;
  margin: 0 0 0 14px !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main .splash .favorite li:nth-child(5n+2) a.tag {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main .splash .favorite li:nth-child(5n+3) a.tag {
  background: #111111 !important;
  color: #D7FF3A !important;
}

html body #outer #inner #main .splash .favorite li:nth-child(5n+4) a.tag {
  background: #FF4A1C !important;
  color: #111111 !important;
}

html body #outer #inner #main .splash .favorite li:nth-child(5n+5) a.tag {
  background: #FFFFFF !important;
  color: #1238FF !important;
}

html body #outer #inner #main .splash .favorite li a.tag:hover {
  background: #111111 !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main .splash .messages ul.abbreviated {
  border-top: 1px solid #111111 !important;
}

html body #outer #inner #main .splash .messages li.comment {
  display: flex ;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  column-gap: 18px !important;
  min-height: 0 !important;
  padding: 13px 0 8px 78px !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
  background: transparent linear-gradient(#D7FF3A,#D7FF3A) no-repeat !important;
  background-size: 10px 100% !important;
}

html body #outer #inner #main .splash .messages li.comment div.icon {
  position: absolute !important;
  top: 14px !important;
  right: auto !important;
  bottom: auto !important;
  left: 22px !important;
  width: 40px !important;
  height: 40px !important;
}

html body #outer #inner #main .splash .messages li.comment h4.heading.byline {
  order: 2 !important;
  flex: 1 1 170px !important;
  margin: 0 !important;
  padding: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1.3 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main .splash .messages li.comment .posted {
  display: block !important;
  margin: 5px 0 0 !important;
}

html body #outer #inner #main .splash .messages li.comment blockquote.userstuff {
  order: 3 !important;
  flex: 3 1 280px !important;
  max-width: none !important;
}

html body #outer #inner #main .splash .messages li.comment blockquote.userstuff p {
  margin: 0 !important;
  font-size: 15px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main .splash .messages li.comment ul.actions {
  order: 4 !important;
  flex: 1 1 100% !important;
  margin: 8px 0 0 !important;
}

html body #outer #inner #main .splash .messages li.comment {
  position: relative !important;
}

html body #outer #inner #main .splash .messages li.comment blockquote.userstuff {
  min-height: 0 !important;
}

html body #outer #inner #main .splash .messages li.comment div.icon {
  box-shadow: 5px 5px 0 0 #D7FF3A !important;
}

html body #outer #inner #main .splash .messages li.comment blockquote.userstuff {
  margin-top: 2px !important;
}

html body #outer #inner #main .splash .readings {
  padding: 0 !important;
  border: 0 !important;
  background: #111111 !important;
  color: #F2F1EC !important;
}

html body #outer #inner #main .splash .readings > h3.heading {
  display: block !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 14px 16px 0 !important;
  border: 0 !important;
  background: #111111 !important;
  color: #D7FF3A !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 2.7vmax !important;
  line-height: 1 !important;
  letter-spacing: -0.05em !important;
  text-transform: none !important;
}

html body #outer #inner #main .splash .readings > h3.heading,
html body #outer #inner #main .splash .readings > h3.heading .title {
  overflow-wrap: normal !important;
  word-break: normal !important;
}

html body #outer #inner #main .splash .readings > h3.heading .title {
  color: #D7FF3A !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: none !important;
}

html body #outer #inner #main .splash .readings > h3.heading:before {
  content: "" !important;
  display: block !important;
  float: right !important;
  width: 5.22vmax !important;
  height: 5.22vmax !important;
  margin: 0 0 0.36vmax 0.36vmax !important;
  border-radius: 50% !important;
  background-color: #D7FF3A !important;
  background-image: radial-gradient(circle at 50% 50%,transparent 0px,transparent 2.34vmax,#D7FF3A 2.358vmax),radial-gradient(circle at 50% 50%,#111111 0px,#111111 0.288vmax,transparent 0.306vmax),linear-gradient(#111111,#111111),linear-gradient(#111111,#111111),radial-gradient(circle at 50% 50%,#D7FF3A 0px,#D7FF3A 1.872vmax,transparent 1.89vmax),conic-gradient(#111111 0deg,#111111 4deg,transparent 4deg,transparent 26deg,#111111 26deg,#111111 34deg,transparent 34deg,transparent 56deg,#111111 56deg,#111111 64deg,transparent 64deg,transparent 86deg,#111111 86deg,#111111 94deg,transparent 94deg,transparent 116deg,#111111 116deg,#111111 124deg,transparent 124deg,transparent 146deg,#111111 146deg,#111111 154deg,transparent 154deg,transparent 176deg,#111111 176deg,#111111 184deg,transparent 184deg,transparent 206deg,#111111 206deg,#111111 214deg,transparent 214deg,transparent 236deg,#111111 236deg,#111111 244deg,transparent 244deg,transparent 266deg,#111111 266deg,#111111 274deg,transparent 274deg,transparent 296deg,#111111 296deg,#111111 304deg,transparent 304deg,transparent 326deg,#111111 326deg,#111111 334deg,transparent 334deg,transparent 356deg,#111111 356deg) !important;
  background-size: 100% 100%,100% 100%,0.36vmax 2.088vmax,1.44vmax 0.36vmax,100% 100%,100% 100% !important;
  background-position: 0 0,0 0,50% 0.54vmax,2.592vmax 50%,0 0,0 0 !important;
  background-repeat: no-repeat !important;
  transform: rotate(-24deg) !important;
}

html body #outer #inner #main .splash .readings > h3.heading .link {
  display: block !important;
  float: none !important;
  clear: none !important;
  margin: 6px 0 0 !important;
  font-size: 14px !important;
  line-height: 1.3 !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main .splash .readings > h3.heading .link a {
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1.3 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main .splash .readings > p.note {
  margin: 0 !important;
  padding: 2px 16px 14px !important;
  color: #F2F1EC !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 14px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main .splash .readings ol.reading {
  margin: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main .splash .readings ol.reading {
  padding: 0 !important;
}

html body #outer #inner #main .splash .readings li.blurb > div.user.module {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: space-between !important;
  column-gap: 16px !important;
  padding: 8px 18px !important;
}

html body #outer #inner #main .splash .readings li.blurb > div.user.module > h4.viewed {
  order: 1 !important;
  flex: 0 1 auto !important;
  margin: 0 !important;
  padding: 4px 0 !important;
}

html body #outer #inner #main .splash .readings li.blurb > div.user.module > ul.actions {
  order: 2 !important;
  flex: 0 0 auto !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
}

html body #outer #inner #main ol.pagination {
  align-items: flex-end !important;
  margin: 16px 0 18px !important;
  padding: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main ol.pagination > li {
  display: flex !important;
  flex: 0 0 auto !important;
  align-items: flex-end !important;
  min-width: 0 !important;
  min-height: 0 !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
}

html body #outer #inner #main ol.pagination > li > a,
html body #outer #inner #main ol.pagination > li > span,
html body #outer #inner #main ol.pagination > li.gap {
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  padding: 8px 9px 8px !important;
  background: transparent !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 15px !important;
  line-height: 1 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

html body #outer #inner #main ol.pagination > li > a:hover {
  background: #D7FF3A !important;
}

html body #outer #inner #main ol.pagination > li > span.current {
  padding: 0 0.07em 0 0.03em !important;
  background: transparent !important;
  color: #1238FF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 46px !important;
  line-height: 0.8 !important;
  letter-spacing: -0.07em !important;
}

html body #outer #inner #main ol.pagination > li.previous > a,
html body #outer #inner #main ol.pagination > li.next > a {
  padding: 10px 13px 10px !important;
  background: #111111 !important;
  color: #D7FF3A !important;
  font-size: 14px !important;
  letter-spacing: -0.01em !important;
}

html body #outer #inner #main ol.pagination > li.next > a {
  background: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main ol.pagination > li.previous > span.disabled {
  padding: 10px 13px 10px !important;
  background: #E8E7E1 !important;
  color: #55544E !important;
  font-size: 14px !important;
  letter-spacing: -0.01em !important;
}

html body #outer #inner #main form.inbox {
  max-width: none !important;
}

html body #outer #inner #main fieldset.comments {
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main form.inbox fieldset > legend {
  position: absolute !important;
  height: 1px !important;
  width: 1px !important;
  margin: 0 !important;
  overflow: hidden !important;
  opacity: 0 !important;
}

html body #outer #inner #main form.inbox fieldset.actions {
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: #111111 !important;
}

html body #outer #inner #main form.inbox fieldset.actions ul {
  column-gap: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

html body #outer #inner #main form.inbox fieldset.actions ul li {
  margin: 0 !important;
}

html body #outer #inner #main form.inbox fieldset.actions ul li a,
html body #outer #inner #main form.inbox fieldset.actions ul li input[type="submit"] {
  height: 42px !important;
  min-height: 42px !important;
  margin: 0 !important;
  padding: 0 14px !important;
  border: 0 !important;
  border-radius: 0 !important;
  background: transparent !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main form.inbox fieldset.actions ul li input[type="submit"] {
  color: #D7FF3A !important;
}

html body #outer #inner #main form.inbox fieldset.actions ul li a:hover,
html body #outer #inner #main form.inbox fieldset.actions ul li input[type="submit"]:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main form.inbox ol.comment > li.comment {
  min-height: 68px !important;
  margin: 0 !important;
  padding: 13px 16px 9px 74px !important;
  border: 0 !important;
  border-bottom: 3px solid #F2F1EC !important;
  background: #E8E7E1 !important;
}

html body #outer #inner #main form.inbox ol.comment > li.comment div.icon {
  top: 14px !important;
  left: 16px !important;
  width: 44px !important;
  height: 44px !important;
  border: 0 !important;
}

html body #outer #inner #main form.inbox ol.comment > li.comment h4.byline {
  margin: 0 0 6px !important;
  font-size: 15px !important;
}

html body #outer #inner #main form.inbox ol.comment > li.comment .userstuff p {
  margin: 0 !important;
  font-size: 15px !important;
}

html body #outer #inner #main form.inbox ol.comment > li.comment ul.actions {
  align-items: center !important;
  margin: 8px 0 0 !important;
}

html body #outer #inner #main form.inbox ol.comment > li.unread {
  padding: 16px 18px 11px 92px !important;
  background: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main form.inbox ol.comment > li.unread div.icon {
  top: 17px !important;
  left: 18px !important;
  width: 54px !important;
  height: 54px !important;
}

html body #outer #inner #main form.inbox ol.comment > li.unread h4.byline,
html body #outer #inner #main form.inbox ol.comment > li.unread h4.byline a,
html body #outer #inner #main form.inbox ol.comment > li.unread .posted {
  color: #FFFFFF !important;
}

html body #outer #inner #main form.inbox ol.comment > li.unread .userstuff p {
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 19px !important;
  line-height: 1.2 !important;
  letter-spacing: -0.025em !important;
}

html body #outer #inner #main form.inbox ol.comment > li.comment ul.actions > li > a,
html body #outer #inner #main form.inbox ol.comment > li.comment ul.actions label {
  border: 0 !important;
  border-radius: 0 !important;
  background: #111111 !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main form.inbox ol.comment > li.comment ul.actions label {
  width: auto !important;
  padding: 0 14px 0 10px !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main form.inbox ol.comment > li.unread ul.actions > li > span.unread {
  border: 0 !important;
  border-radius: 0 !important;
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main form.inbox ol.comment > li.comment ul.actions > li > span.replied {
  border-radius: 0 !important;
}

html body #outer #inner #main li.bookmark.blurb {
  margin: 0 0 26px !important;
  border: 0 !important;
  background: #FFFFFF !important;
}

html body #outer #inner #main li.bookmark.blurb:after {
  display: none !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module {
  order: -2 !important;
  flex: 1 1 100% !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 14px !important;
  position: relative !important;
  box-sizing: border-box !important;
  padding: 14px 16px 12px !important;
  border: 0 !important;
  background: #E8E7E1 !important;
  color: #111111 !important;
}

html body #outer #inner #main li.bookmark.blurb:has(p.status span.rec) > div.user.module {
  background: #D7FF3A !important;
}

html body #outer #inner #main li.bookmark.blurb:has(p.status span.private) > div.user.module {
  background: #111111 !important;
  color: #D7FF3A !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module > *:not(.landmark) {
  position: static !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  color: inherit !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module > blockquote.notes {
  order: -1 !important;
  flex: 1 1 100% !important;
  max-width: none !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module > blockquote.notes p {
  margin: 0 !important;
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 22px !important;
  line-height: 1.15 !important;
  letter-spacing: -0.035em !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module > h5.byline {
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 14px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module > h5.byline a {
  color: inherit !important;
  font-weight: 700 !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module > p.datetime {
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 14px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module > h6.meta {
  display: none !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module > ul.meta,
html body #outer #inner #main li.bookmark.blurb > div.user.module > ul.meta a {
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module > ul.actions {
  flex: 1 1 100% !important;
  margin: 10px 0 0 !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module > ul.actions a {
  border: 0 !important;
  border-radius: 0 !important;
  background: #111111 !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main li.bookmark.blurb:has(p.status span.private) > div.user.module > ul.actions a {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main li.bookmark.blurb > p.status {
  display: none !important;
}

html body #outer #inner #main li.bookmark.blurb > div.user.module:before {
  content: "Public" !important;
  display: block !important;
  flex: 0 0 auto !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 5px 9px 5px !important;
  border: 1px solid #111111 !important;
  background: #FFFFFF !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  line-height: 1 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main li.bookmark.blurb:has(p.status span.rec) > div.user.module:before {
  content: "Rec" !important;
  background: #111111 !important;
  color: #D7FF3A !important;
}

html body #outer #inner #main li.bookmark.blurb:has(p.status span.private) > div.user.module:before {
  content: "Private" !important;
  border-color: #D7FF3A !important;
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main li.bookmark.blurb:has(p.status span.hidden) > div.user.module:before {
  content: "Hidden by AO3" !important;
  border-color: #FF4A1C !important;
  background: #FF4A1C !important;
  color: #111111 !important;
}

html body #outer #inner #main ol.bookmark.index:has(> li.user.short) {
  display: block !important;
  columns: 3 260px !important;
  column-gap: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main ol.bookmark.index:has(> li.user.short) > li.work.blurb {
  column-span: all !important;
  margin: 0 0 24px !important;
  border: 1px solid #111111 !important;
}

html body #outer #inner #main li.user.short.blurb {
  display: block ;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 14px 14px 12px !important;
  border: 0 !important;
  background: #E8E7E1 !important;
  page-break-inside: avoid !important;
}

html body #outer #inner #main li.user.short.blurb > h6.meta {
  display: none !important;
}

html body #outer #inner #main li.user.short.blurb > div.header {
  display: block !important;
  flex: 0 0 auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
}

html body #outer #inner #main li.user.short.blurb h5.byline {
  color: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
  line-height: 1 !important;
}

html body #outer #inner #main li.user.short.blurb h5.byline a {
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 15px !important;
  line-height: 1.2 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

html body #outer #inner #main li.user.short.blurb p.datetime {
  position: static !important;
  margin: 2px 0 0 !important;
  text-align: left !important;
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 13px !important;
  line-height: 1.3 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main li.user.short.blurb p.status {
  display: none !important;
}

html body #outer #inner #main li.user.short.blurb > ul.meta {
  display: block !important;
  flex: 0 0 auto !important;
  margin: 10px 0 0 !important;
  padding: 0 !important;
  border: 0 !important;
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 14px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main li.user.short.blurb > ul.meta a {
  color: inherit !important;
  font-family: inherit !important;
  font-size: 14px !important;
}

html body #outer #inner #main li.user.short.blurb:has(blockquote.summary) {
  display: flex ;
  flex-direction: column !important;
  min-height: 120px !important;
  background: #FFFFFF !important;
  color: #1238FF !important;
}

html body #outer #inner #main li.user.short.blurb:has(blockquote.summary):nth-child(3n+2) {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main li.user.short.blurb:has(blockquote.summary):nth-child(3n+1) {
  background: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main li.user.short.blurb:has(blockquote.summary):nth-child(5n+2):not(:nth-child(2)) {
  background: #FF4A1C !important;
  color: #111111 !important;
}

html body #outer #inner #main li.user.short.blurb > blockquote.summary {
  order: -1 !important;
  flex: 1 1 auto !important;
  margin: 0 0 14px !important;
  padding: 0 !important;
  border: 0 !important;
  color: inherit !important;
}

html body #outer #inner #main li.user.short.blurb > blockquote.summary p {
  margin: 0 !important;
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 19px !important;
  line-height: 1.2 !important;
  letter-spacing: -0.03em !important;
}

html body #outer #inner #main li.user.short.blurb:has(p.status span.rec):before,
html body #outer #inner #main li.user.short.blurb:has(p.status span.private):before {
  content: "Rec" !important;
  display: block !important;
  flex: 0 0 auto !important;
  align-self: flex-start !important;
  box-sizing: border-box !important;
  width: max-content !important;
  height: auto !important;
  margin: 0 0 8px !important;
  padding: 5px 9px !important;
  background: #111111 !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  line-height: 1 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main li.user.short.blurb:has(p.status span.private):before {
  content: "Private" !important;
}

html body #outer #inner #main #bookmark_form_placement {
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) {
  position: relative !important;
  margin: 0 !important;
  border: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  width: auto !important;
  max-width: none !important;
  padding: 20px 20px 18px !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) form,
html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) fieldset,
html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) fieldset fieldset,
html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) dl {
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  width: auto !important;
  max-width: none !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) p.required.notice {
  display: none !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  opacity: 0 !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) p.close {
  position: absolute !important;
  top: 0 !important;
  right: 0 !important;
  bottom: auto !important;
  left: auto !important;
  margin: 0 !important;
  z-index: 2 !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) p.close a {
  width: 46px !important;
  height: 46px !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  border-radius: 0 !important;
  background: #111111 !important;
  color: #D7FF3A !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 26px !important;
  line-height: 1 !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) form > fieldset > h4.heading {
  margin: 0 0 16px !important;
  padding: 0 50px 0 0 !important;
  border: 0 !important;
  color: #D7FF3A !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 30px !important;
  line-height: 1 !important;
  letter-spacing: -0.05em !important;
  text-transform: none !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) h4.heading .byline {
  display: block !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) dl > dt {
  flex: 1 1 100% !important;
  margin: 0 0 6px !important;
  padding: 0 !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 16px !important;
  line-height: 1.2 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) dl > dd {
  flex: 1 1 100% !important;
  margin: 0 0 22px !important;
  padding: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) dl > dd p.footnote,
html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) dl > dd p.character_counter {
  color: #FFFFFF !important;
  opacity: 1 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 14px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) dl > dd textarea,
html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) dl > dd input[type="text"],
html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) dl > dd ul.autocomplete {
  border: 0 !important;
  border-radius: 0 !important;
  background: #FFFFFF !important;
  color: #111111 !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) li.added.tag {
  border: 0 !important;
  border-radius: 0 !important;
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) dl > dt label,
html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) .value {
  color: inherit !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: none !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) input[type="checkbox"] {
  border: 0 !important;
  background: #FFFFFF !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) input[type="checkbox"]:checked {
  background: #111111 !important;
  box-shadow: inset 0 0 0 5px #111111,inset 0 0 0 9px #D7FF3A !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) fieldset fieldset > p {
  margin: 0 0 18px !important;
  padding: 0 !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 15px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) p.submit {
  display: flex !important;
  margin: 0 !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) p.submit input[type="submit"] {
  min-height: 46px !important;
  margin: 0 !important;
  padding: 0 24px !important;
  border: 0 !important;
  border-radius: 0 !important;
  background: #D7FF3A !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 18px !important;
  line-height: 1 !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) p.submit a {
  min-height: 46px !important;
  margin: 0 !important;
  padding: 0 24px !important;
  border: 0 !important;
  border-radius: 0 !important;
  background: #111111 !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 15px !important;
  line-height: 1 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) p.submit input[type="submit"]:hover,
html body #outer #inner #main #bookmark_form_placement #bookmark-form:not(#x) p.submit a:hover {
  background: #FFFFFF !important;
  color: #111111 !important;
}

html body #outer #inner #main #work-skin {
  padding: 0 !important;
  background: #111111 !important;
  color: #F2F1EC !important;
}

#workskin {
  background: #111111 ;
  color: #F2F1EC ;
}

html body #outer #inner #main #workskin {
  padding: 0 !important;
}

html body #outer #inner #main #workskin > .preface {
  margin: 0 !important;
  padding: 4vw 5vw 3.4vw !important;
  border: 0 !important;
  background: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main #workskin > .preface h2.title.heading {
  color: #FFFFFF !important;
}

html body #outer #inner #main #workskin .preface h3.heading,
html body #outer #inner #main #workskin .preface h3.byline,
html body #outer #inner #main #workskin .preface h4.byline,
html body #outer #inner #main #workskin .preface a {
  color: #D7FF3A !important;
}

html body #outer #inner #main #workskin .preface a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main #workskin .preface .module h3.heading:after {
  border-color: #D7FF3A !important;
}

html body #outer #inner #main #workskin .preface .module,
html body #outer #inner #main #workskin .preface .module > p,
html body #outer #inner #main #workskin .preface .module > ul,
html body #outer #inner #main #workskin .preface .module > ul li,
html body #outer #inner #main #workskin .preface p.jump {
  color: #F2F1EC !important;
}

#workskin .preface.group .module blockquote.userstuff {
  color: #F2F1EC ;
}

html body #outer #inner #main #workskin > .preface h3.byline {
  padding-bottom: 0 !important;
}

html body #outer #inner #main #workskin #chapters {
  margin: 0 !important;
  padding: 3.4vw 5vw 5vw !important;
}

html body #outer #inner #main #workskin #chapters > .chapter:last-child {
  margin-bottom: 0 !important;
}

html body #outer #inner #main #workskin #chapters .chapter.preface,
html body #outer #inner #main #workskin #chapters .chapter h3.title {
  border: 0 !important;
  background: transparent !important;
}

html body #outer #inner #main #workskin #chapters h3.title,
html body #outer #inner #main #workskin #chapters h3.title a {
  color: #D7FF3A !important;
}

#chapters > .userstuff,
#chapters .userstuff.module {
  color: inherit ;
}

#outer #main #chapters .userstuff h4,
#outer #main #chapters .userstuff h5,
#outer #main #chapters .userstuff h6,
#outer #main #workskin .preface .userstuff h4 {
  color: inherit ;
}

#workskin .userstuff.module a,
#workskin #chapters > .userstuff a {
  color: #D7FF3A ;
}

#workskin .userstuff a:hover,
#workskin .userstuff a:focus {
  background: #D7FF3A ;
  color: #111111 ;
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp,
#workskin .userstuff tt {
  background: rgba(140,140,140,0.28) ;
}

#workskin .userstuff th,
#workskin .userstuff td {
  border-color: currentColor ;
}

#workskin .userstuff.module blockquote a,
#workskin #chapters > .userstuff blockquote a {
  color: #1238FF ;
}

#workskin .preface .userstuff blockquote {
  border-color: #D7FF3A ;
}

html body #outer #inner #main ol.chapter.index {
  margin: 20px 0 0 !important;
  border: 0 !important;
}

html body #outer #inner #main ol.chapter.index > li {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  column-gap: 16px !important;
  padding: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main ol.chapter.index > li > a {
  flex: 0 1 auto !important;
  padding: 7px 12px 8px 0 !important;
  border: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 24px !important;
  line-height: 1.05 !important;
  letter-spacing: -0.04em !important;
  text-transform: none !important;
}

html body #outer #inner #main ol.chapter.index > li:nth-child(odd) > a {
  color: #1238FF !important;
}

html body #outer #inner #main ol.chapter.index > li > a:hover {
  padding-left: 12px !important;
  background: #111111 !important;
  color: #D7FF3A !important;
}

html body #outer #inner #main ol.chapter.index > li > .datetime {
  flex: 0 0 auto !important;
  margin: 0 !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 13px !important;
  line-height: 1.2 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main ol.chapter.index > li:last-child {
  margin: 8px 0 0 !important;
  background: #D7FF3A !important;
}

html body #outer #inner #main ol.chapter.index > li:last-child > a {
  padding: 10px 14px 11px !important;
  color: #111111 !important;
}

html body #outer #inner #main ol.chapter.index > li:last-child > .datetime {
  padding-left: 14px !important;
  font-weight: 700 !important;
}

html body #outer #inner #main .icon:has(> a > img) {
  overflow: visible !important;
  padding: 0 !important;
  border: 0 !important;
  background: #D7FF3A !important;
  box-shadow: 9px 9px 0 0 #D7FF3A !important;
}

html body #outer #inner #main .icon > a {
  display: block !important;
  position: relative !important;
  width: 100% !important;
  height: 100% !important;
  background: #1238FF !important;
}

html body #outer #inner #main .icon > a > img.icon {
  filter: grayscale(100%) contrast(145%) brightness(112%) !important;
}

html body #outer #inner #main .icon > a:after {
  content: "" !important;
  position: absolute !important;
  top: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  left: 0 !important;
  background: rgba(18,56,255,0.62) !important;
}

html body #outer #inner #main .icon > a:hover > img.icon {
  filter: none !important;
}

html body #outer #inner #main .icon > a:hover:after {
  background: transparent !important;
}

html body #outer #inner #main li.comment div.icon {
  width: 60px !important;
  height: 60px !important;
}

html body #outer #inner #main li.comment {
  padding-left: 88px !important;
}

html body #outer #inner #main ol.thread ol.thread li.comment {
  padding-left: 104px !important;
}

html body #outer #inner #main .primary.header.module {
  min-height: 84px !important;
  padding: 0 0 18px 108px !important;
  border: 0 !important;
}

html body #outer #inner #main .primary.header p.icon,
html body #outer #inner #main .primary.header div.icon {
  width: 84px !important;
  height: 84px !important;
  box-shadow: 6px 6px 0 0 #D7FF3A !important;
}

html body #outer #inner #main .primary.header .icon img {
  width: 100% !important;
  height: 100% !important;
}

html body #outer #inner #main .primary.header h2.heading {
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  text-align: left !important;
  font-size: 32px !important;
  line-height: 1.05 !important;
  letter-spacing: -0.065em !important;
}

html body #outer #inner #main li.pseud.blurb > div.header,
html body #outer #inner #main li.user.picture.blurb > div.header,
html body #outer #inner #main li.collection.blurb > div.header {
  box-sizing: border-box !important;
  display: flex !important;
  flex-direction: column !important;
  align-items: flex-start !important;
  justify-content: center !important;
  min-height: 88px !important;
  padding: 14px 18px 14px 100px !important;
}

html body #outer #inner #main li.pseud.blurb > div.header div.icon,
html body #outer #inner #main li.user.picture.blurb > div.header div.icon,
html body #outer #inner #main li.collection.blurb > div.header div.icon {
  position: absolute !important;
  top: 16px !important;
  right: auto !important;
  bottom: auto !important;
  left: 18px !important;
  width: 56px !important;
  height: 56px !important;
  margin: 0 !important;
  box-shadow: 5px 5px 0 0 #D7FF3A !important;
}

html body #outer #inner #main li.pseud.blurb > div.header .icon a,
html body #outer #inner #main li.user.picture.blurb > div.header .icon a,
html body #outer #inner #main li.collection.blurb > div.header .icon a {
  position: relative !important;
  margin: 0 !important;
  padding: 0 !important;
}

html body #outer #inner #main li.pseud.blurb > div.header .icon img,
html body #outer #inner #main li.user.picture.blurb > div.header .icon img,
html body #outer #inner #main li.collection.blurb > div.header .icon img {
  position: static !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main .primary.header h2.heading {
  margin-bottom: 9px !important;
}

html body #outer #inner #main li.pseud.blurb > div.header .heading,
html body #outer #inner #main li.user.picture.blurb > div.header .heading {
  overflow-wrap: anywhere !important;
}

html body #outer #inner #main .bio.module h3.heading {
  margin: 0 0 8px !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 18px !important;
  line-height: 1.2 !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

html body #outer #inner #main .notice:not(.required),
html body #outer #inner #main .caution,
html body #outer #inner #main div.error,
html body #outer #inner #main .flash:not(:empty) {
  position: relative !important;
  min-height: 0 !important;
  margin: 0 0 14px !important;
  padding: 15px 16px 15px 116px !important;
  border: 1px solid #111111 !important;
  border-radius: 0 !important;
  background: #FFFFFF !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 16px !important;
  line-height: 1.45 !important;
  letter-spacing: 0 !important;
}

html body #outer #inner #main .notice:not(.required):before,
html body #outer #inner #main .caution:before,
html body #outer #inner #main div.error:before,
html body #outer #inner #main .flash:not(:empty):before {
  content: "Note" !important;
  position: absolute !important;
  top: 0 !important;
  right: auto !important;
  bottom: 0 !important;
  left: 0 !important;
  display: block !important;
  box-sizing: border-box !important;
  width: 98px !important;
  margin: 0 !important;
  padding: 18px 12px !important;
  border-right: 1px solid #111111 !important;
  background: #E8E7E1 !important;
  color: #111111 !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.4 !important;
  letter-spacing: 0.05em !important;
  text-transform: uppercase !important;
}

html body #outer #inner #main .flash.notice:before {
  content: "Done" !important;
  background: #D7FF3A !important;
}

html body #outer #inner #main p.caution.notice:before,
html body #outer #inner #main .caution:before {
  content: "Caution" !important;
  background-color: #FFFFFF !important;
  background-image: repeating-linear-gradient(135deg,#111111 0px,#111111 6px,transparent 6px,transparent 12px) !important;
  background-size: 100% 9px !important;
  background-position: 0 100% !important;
  background-repeat: no-repeat !important;
}

html body #outer #inner #main div.error:before,
html body #outer #inner #main .flash.error:before,
html body #outer #inner #main .flash.alert:before {
  content: "Fix this" !important;
  background: #FF4A1C !important;
}

html body #outer #inner #main div.error h4 {
  margin: 0 0 4px !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 17px !important;
  line-height: 1.35 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

html body #outer #inner #main div.error ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

html body #outer #inner #main div.error li {
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

html body #outer #inner #main .notice a,
html body #outer #inner #main .caution a,
html body #outer #inner #main div.error a,
html body #outer #inner #main .flash a {
  color: #1238FF !important;
  font-weight: 700 !important;
  text-decoration: underline !important;
  text-underline-offset: 3px !important;
}

html body #outer #inner #main .notice a:hover,
html body #outer #inner #main .caution a:hover,
html body #outer #inner #main div.error a:hover,
html body #outer #inner #main .flash a:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main div.error a {
  color: #111111 !important;
}

html body #outer #inner #main .blurb ul.required-tags li:has(span.rating),
html body #outer #inner #main .blurb ul.required-tags li:has(span.warning-no),
html body #outer #inner #main .blurb ul.required-tags li:has(span.category-none),
html body #outer #inner #main .blurb ul.required-tags li {
  display: block !important;
  margin: 0 !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span:not(.external-work) {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: 34px !important;
  height: 34px !important;
  padding: 0 !important;
  border: 1px solid #111111 !important;
  background: #FFFFFF !important;
  color: #111111 !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span:not(.external-work):before {
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  line-height: 1 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: inherit !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.rating-general-audience:before {
  content: "G" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.rating-teen {
  background: #D7FF3A !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.rating-teen:before {
  content: "T" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.rating-mature {
  background: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.rating-mature:before {
  content: "M" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.rating-explicit {
  background: #FF4A1C !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.rating-explicit:before {
  content: "E" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.rating-notrated {
  background: #E8E7E1 !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.rating-notrated:before {
  content: "NR" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.warning-no:before {
  content: "\2013" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.warning-yes {
  background: #111111 !important;
  color: #D7FF3A !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.warning-yes:before {
  content: "!!" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.warning-choosenotto:before {
  content: "?" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.category:before {
  letter-spacing: -0.08em !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.category-gen:before {
  content: "Gen" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.category-multi:before {
  content: "Mix" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.category-other:before {
  content: "Oth" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.category-none:before {
  content: "\00B7" !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.complete-yes {
  background: #FFFFFF !important;
  color: #111111 !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.complete-yes:before {
  content: "\2713\FE0E" !important;
  font-size: 16px !important;
}

html body #outer #inner #main .blurb .required-tags li > a > span.complete-no:before {
  content: "\2026" !important;
}

html body #outer #inner #main li.blurb:has(ul.required-tags) .header ul.required-tags {
  position: absolute !important;
  top: 0 !important;
  right: 100% !important;
  bottom: auto !important;
  left: auto !important;
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 0 !important;
  box-sizing: border-box !important;
  width: 5.3vmax !important;
  min-width: 56px !important;
  margin: 0 !important;
}

html body #outer #inner #main li.blurb:has(ul.required-tags) .header ul.required-tags li {
  flex: 0 0 50% !important;
  box-sizing: border-box !important;
}

html body #outer #inner #main li.blurb:has(ul.required-tags) .header ul.required-tags li > a > span {
  width: 100% !important;
  height: auto !important;
  aspect-ratio: 1 / 1 !important;
  border: 0 !important;
  border-right: 1px solid #111111 !important;
  border-bottom: 1px solid #111111 !important;
}

html body #outer #inner #main li.blurb:has(ul.required-tags) .header ul.required-tags li > a > span:before {
  font-size: 12px !important;
}

html body #outer #inner #main li.blurb:has(ul.required-tags):before {
  content: "" !important;
  min-height: 112px !important;
}

html body #outer #inner #main li.blurb:has(ul.required-tags):after {
  display: none !important;
}

html body #outer #inner #main li.blurb:has(ul.required-tags) .header h4.heading {
  margin-top: 20px !important;
}

html body #outer #inner #main li.blurb:has(span.rating-general-audience):before,
html body #outer #inner #main .blurb .required-tags li > a > span.rating-general-audience,
html body #outer #inner #main dl.work.meta dd.rating a.tag[href*="General"] {
  background-color: #B79BFF !important;
}

html body #outer #inner #main form.filters,
html body #outer #inner #main form.filters fieldset,
html body #outer.filtering #inner #main form.filters,
html body #outer.filtering #inner #main form.filters fieldset {
  border: 0 !important;
  background: #111111 !important;
}

html body #outer #inner #main form.filters fieldset > legend {
  padding: 14px 14px 2px !important;
  background: transparent !important;
  color: #D7FF3A !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 22px !important;
  line-height: 1 !important;
  letter-spacing: -0.04em !important;
  text-transform: none !important;
}

html body #outer #inner #main form.filters fieldset > dl > dt.sort,
html body #outer #inner #main form.filters fieldset > dl > dd.sort {
  color: #FFFFFF !important;
}

html body #outer #inner #main form.filters dt.sort label {
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 15px !important;
  line-height: 1.2 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

html body #outer #inner #main form.filters select,
html body #outer #inner #main form.filters input[type="text"] {
  border: 0 !important;
  border-radius: 0 !important;
  background-color: #FFFFFF !important;
}

html body #outer #inner #main form.filters dd.submit input[type="submit"] {
  min-height: 42px !important;
  border: 0 !important;
  border-radius: 0 !important;
  background: #D7FF3A !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 15px !important;
  line-height: 1 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

html body #outer #inner #main form.filters dd.submit input[type="submit"]:hover {
  background: #FFFFFF !important;
  color: #111111 !important;
}

html body #outer #inner #main form.filters fieldset > dl > dt.heading {
  padding: 12px 14px 7px !important;
  border: 0 !important;
  background: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main form.filters fieldset > dl > dt.heading h4.heading {
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 20px !important;
  line-height: 1 !important;
  letter-spacing: -0.035em !important;
  text-transform: none !important;
}

html body #outer #inner #main form.filters fieldset > dl > dt.heading .symbol.question > span {
  border-color: #FFFFFF !important;
  background: transparent !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main form.filters fieldset > dl > dd.group {
  border: 0 !important;
  background: #1238FF !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main form.filters fieldset > dl > dt.exclude,
html body #outer #inner #main form.filters fieldset > dl > dd.exclude {
  background: #FF4A1C !important;
  color: #111111 !important;
}

html body #outer #inner #main form.filters fieldset > dl > dt.exclude .symbol.question > span {
  border-color: #111111 !important;
  color: #111111 !important;
}

html body #outer #inner #main form.filters fieldset > dl > dt.more,
html body #outer #inner #main form.filters fieldset > dl > dd.more {
  background: #E8E7E1 !important;
  color: #111111 !important;
}

html body #outer #inner #main form.filters dt.filter-toggle {
  border: 0 !important;
  border-top: 2px solid !important;
}

html body #outer #inner #main form.filters dt.filter-toggle > .expander {
  padding: 9px 0 !important;
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 15px !important;
  line-height: 1.1 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

html body #outer #inner #main form.filters dt.filter-toggle:hover,
html body #outer #inner #main form.filters dt.filter-toggle:hover .expander {
  background: transparent !important;
  color: inherit !important;
}

html body #outer #inner #main form.filters dd.expandable li,
html body #outer #inner #main form.filters dd.expandable li label,
html body #outer #inner #main form.filters dd.expandable li label span {
  color: inherit !important;
}

html body #outer #inner #main form.filters dd.include dt,
html body #outer #inner #main form.filters dd.include dt label,
html body #outer #inner #main form.filters dd.include .expander,
html body #outer #inner #main form.filters dd.include li,
html body #outer #inner #main form.filters dd.include li label,
html body #outer #inner #main form.filters dd.include li label > span {
  color: #FFFFFF !important;
}

html body #outer #inner #main form.filters dd.expandable li {
  margin: 0 0 4px !important;
}

html body #outer #inner #main form.filters dd.expandable li label {
  padding: 6px 8px !important;
  margin: 0 -8px !important;
}

html body #outer #inner #main form.filters dd.expandable li label:has(input:checked) {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main form.filters dd.expandable.tags li label:has(input:checked) > span {
  color: #111111 !important;
}

html body #outer #inner #main form.filters input[type="checkbox"],
html body #outer #inner #main form.filters input[type="radio"] {
  border: 0 !important;
  background: #FFFFFF !important;
}

html body #outer #inner #main form.filters input[type="checkbox"]:checked,
html body #outer #inner #main form.filters input[type="radio"]:checked {
  background: #111111 !important;
  box-shadow: inset 0 0 0 5px #111111,inset 0 0 0 9px #D7FF3A !important;
}

html body #outer #inner #main form.filters dt.autocomplete label,
html body #outer #inner #main form.filters dl.range label {
  color: inherit !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1.2 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main form.filters fieldset > dl > dt:not(.heading):not(.landmark),
html body #outer #inner #main form.filters fieldset > dl > dt:not(.heading):not(.landmark) label,
html body #outer #inner #main form.filters fieldset > dl > dd:not(.group),
html body #outer #inner #main form.filters fieldset > dl > dd:not(.group) li,
html body #outer #inner #main form.filters fieldset > dl > dd:not(.group) label,
html body #outer #inner #main form.filters fieldset > dl > dd:not(.group) label > span {
  color: #FFFFFF !important;
}

html body #outer #inner #main form.filters fieldset > dl > dd:not(.group) label:has(input:checked) > span {
  color: #D7FF3A !important;
}

html body #outer #inner #main form.filters fieldset > dl > dd:not(.group) input[type="radio"]:checked,
html body #outer #inner #main form.filters fieldset > dl > dd:not(.group) input[type="checkbox"]:checked {
  background: #D7FF3A !important;
  box-shadow: inset 0 0 0 5px #D7FF3A,inset 0 0 0 9px #111111 !important;
}

html body #outer #inner #main form.filters fieldset:not(:has(> legend)) {
  padding-top: 16px !important;
}

html body #outer #inner #main form.filters fieldset > p a:not(.close),
html body #outer #inner #main form.filters fieldset > dl > dd:not(.group) > p {
  color: #FFFFFF !important;
}

html body #outer #inner #main form.filters dd.expandable li label {
  display: block !important;
  position: relative !important;
  padding-left: 32px !important;
}

html body #outer #inner #main form.filters dd.expandable li label input {
  position: absolute !important;
  left: 8px !important;
  top: 7px !important;
  margin: 0 !important;
}

html body #outer #inner #main form.filters dd.include p.footnote,
html body #outer #inner #main form.filters dd.include .autocomplete .notice {
  color: #FFFFFF !important;
}

html body #outer #inner #main li.blurb .header h4.heading:has(img[title="Restricted"]),
html body #outer #inner #main .splash .readings li.blurb:has(ul.required-tags) .header h4.heading:has(img[title="Restricted"]),
html body #outer #inner #main h2.title.heading:has(img[title="Restricted"]) {
  position: relative !important;
}

html body #outer #inner #main li.blurb .header h4.heading:has(img[title="Restricted"]):before,
html body #outer #inner #main .splash .readings li.blurb:has(ul.required-tags) .header h4.heading:has(img[title="Restricted"]):before,
html body #outer #inner #main h2.title.heading:has(img[title="Restricted"]):before {
  content: "Archive users only" !important;
  display: block !important;
  box-sizing: border-box !important;
  width: max-content !important;
  max-width: 100% !important;
  height: auto !important;
  margin: 8px 0 10px !important;
  padding: 8px 12px 8px 36px !important;
  background: #111111 !important;
  color: #D7FF3A !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1 !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
}

html body #outer #inner #main li.blurb .header h4.heading img[title="Restricted"],
html body #outer #inner #main .splash .readings li.blurb:has(ul.required-tags) .header h4.heading img[title="Restricted"],
html body #outer #inner #main h2.title.heading img[title="Restricted"] {
  position: absolute !important;
  top: 14px !important;
  right: auto !important;
  bottom: auto !important;
  left: 11px !important;
  box-sizing: content-box !important;
  width: 0 !important;
  height: 0 !important;
  margin: 0 !important;
  padding: 9px 8px !important;
  background-repeat: no-repeat !important;
  filter: none !important;
  background-image: linear-gradient(#111111,#111111),linear-gradient(#D7FF3A,#D7FF3A),linear-gradient(#D7FF3A,#D7FF3A),linear-gradient(#D7FF3A,#D7FF3A),linear-gradient(#D7FF3A,#D7FF3A) !important;
  background-size: 2px 4px,16px 10px,2px 6px,2px 6px,10px 2px !important;
  background-position: 7px 11px,0 8px,3px 2px,11px 2px,3px 0 !important;
}

html body #outer #inner #main h2.title.heading:has(img[title="Restricted"]):before {
  margin: 0 0 18px !important;
  padding: 14px 18px 14px 52px !important;
  font-size: 22px !important;
  letter-spacing: -0.025em !important;
}

html body #outer #inner #main h2.title.heading img[title="Restricted"] {
  position: absolute !important;
  top: 11px !important;
  right: auto !important;
  bottom: auto !important;
  left: 18px !important;
  padding: 13px 11px !important;
  background-size: 2px 6px,22px 14px,3px 9px,3px 9px,14px 3px !important;
  background-position: 10px 15px,0 11px,4px 3px,15px 3px,4px 0 !important;
}

html body #outer #header.region h1.heading {
  position: relative !important;
  box-sizing: border-box !important;
  height: auto !important;
  padding: 14px 0 17px !important;
  overflow: hidden !important;
}

html body #outer #header.region h1.heading a {
  display: block !important;
  white-space: nowrap !important;
  line-height: 1 !important;
}

html body #outer #header.region h1.heading a span {
  display: block !important;
  white-space: nowrap !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 3.4vmax !important;
  line-height: 1 !important;
  letter-spacing: -0.06em !important;
  text-transform: none !important;
}

html body #outer #header.region nav[aria-label="Site"],
html body #outer #header.region ul.primary,
html body #outer #header.region li.search,
html body #outer #header.region #search {
  background: #D7FF3A !important;
}

html body #outer #header.region ul.primary > li > a,
html body #outer #header.region ul.primary > li > a:visited {
  border-color: #111111 !important;
  background: #D7FF3A !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
}

html body #outer #header.region ul.primary > li > a:after {
  color: #111111 !important;
}

html body #outer #header.region ul.primary > li > a:hover {
  background: #111111 !important;
  color: #D7FF3A !important;
}

html body #outer #header.region #search label,
html body #outer #header.region #search label.landmark {
  color: #111111 !important;
}

html body #outer #header.region #search .submit input[type="submit"].button {
  background: #111111 !important;
  color: #D7FF3A !important;
}

html body #outer #footer.region:after {
  content: "The end." !important;
  color: #D7FF3A !important;
  margin: 16px 0 12px !important;
  font-size: 3.4vmax !important;
  line-height: 1 !important;
}

html body #outer #header.region h1.heading:after {
  content: none !important;
}

html body #outer #inner #main ul.work.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 0 !important;
  width: auto !important;
  margin: 0 0 28px !important;
  padding: 0 0 1px 1px !important;
  border: 0 !important;
  background: transparent !important;
  overflow: visible !important;
}

html body #outer #inner #main ul.work.navigation.actions > li {
  margin: 0 0 -1px -1px !important;
  border: 1px solid #111111 !important;
  background: #FFFFFF !important;
}

html body #outer #inner #main ul.work.navigation.actions ul.expandable.secondary {
  flex-direction: column !important;
  flex-wrap: nowrap !important;
}

html body #outer #inner #main ul.work.navigation.actions > li > form {
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
}

html body #outer #inner #main ul.work.navigation.actions > li > a,
html body #outer #inner #main ul.work.navigation.actions > li > button,
html body #outer #inner #main ul.work.navigation.actions > li > form > button,
html body #outer #inner #main ul.work.navigation.actions > li > form input[type="submit"] {
  height: auto !important;
  min-height: 46px !important;
  margin: 0 !important;
  padding: 0 17px !important;
  border: 0 !important;
  border-radius: 0 !important;
  background: transparent !important;
  color: #111111 !important;
  box-shadow: none !important;
}

html body #outer #inner #main ul.work.navigation.actions > li > a:hover,
html body #outer #inner #main ul.work.navigation.actions > li > button:hover,
html body #outer #inner #main ul.work.navigation.actions > li > form > button:hover,
html body #outer #inner #main ul.work.navigation.actions > li > form input[type="submit"]:hover {
  background: #D7FF3A !important;
  color: #111111 !important;
}

html body #outer #inner #main dl.work.meta.group {
  border: 0 !important;
  border-top: 2px solid #111111 !important;
  background: transparent !important;
  overflow: hidden !important;
}

html body #outer #inner #main dl.work.meta.group > dt:not(.stats):before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  right: auto !important;
  bottom: auto !important;
  left: 0 !important;
  width: 120vw !important;
  height: 1px !important;
  background: #111111 !important;
}

html body #outer #inner #main dl.work.meta.group > dt {
  position: relative !important;
  flex: 1 1 150px !important;
  margin: 0 !important;
  padding: 14px 12px 9px 0 !important;
  border: 0 !important;
  background: transparent !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-weight: 400 !important;
  font-size: 12px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main dl.work.meta.group > dd {
  min-width: 72% !important;
  margin: 0 !important;
  padding: 11px 0 11px !important;
  border: 0 !important;
  font-size: 17px !important;
  line-height: 1.4 !important;
}

html body #outer #inner #main dl.work.meta.group > dt.stats {
  display: none !important;
}

html body #outer #inner #main dl.work.meta.group > dd.stats {
  flex: 1 1 100% !important;
  min-width: 0 !important;
  padding: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  margin: 0 !important;
  padding: 22px 0 0 !important;
  border: 0 !important;
  background-image: repeating-linear-gradient(90deg,#111111 0px,#111111 1px,transparent 1px,transparent 8px) !important;
  background-size: 100% 7px !important;
  background-repeat: no-repeat !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dt {
  display: none !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dd {
  flex: 1 1 auto !important;
  margin: 0 22px 12px 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 2.1vmax !important;
  line-height: 1.1 !important;
  letter-spacing: -0.045em !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dd:before {
  content: "" !important;
  display: block !important;
  margin: 0 0 5px !important;
  color: #55544E !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  line-height: 1.2 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dd.published:before {
  content: "Published" !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dd.status:before {
  content: "Updated" !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dd.words:before {
  content: "Words" !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dd.chapters:before {
  content: "Chapters" !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dd.comments:before {
  content: "Comments" !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dd.kudos:before {
  content: "Kudos" !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dd.bookmarks:before {
  content: "Bookmarks" !important;
}

html body #outer #inner #main dl.work.meta.group dd.stats dl.stats dd.hits:before {
  content: "Hits" !important;
}

[id="chapters"] > .userstuff > p:first-of-type,
[id="chapters"] .userstuff.module > p:first-of-type {
  margin: 0 0 1.4em;
  font-size: 1.55em;
  font-weight: 700;
  line-height: 1.22;
  letter-spacing: -0.03em;
}

[id="chapters"] > .userstuff hr,
[id="chapters"] .userstuff.module hr {
  width: 64px;
  height: 34px;
  margin: 2.6em 0;
  border: 0;
  background-color: transparent;
  background-image: linear-gradient(to top right, transparent 50%, #1238FF 50%), linear-gradient(to top left, transparent 50%, #1238FF 50%);
  background-size: 33px 100%, 33px 100%;
  background-position: 0 0, 100% 0;
  background-repeat: no-repeat;
}

[id="chapters"] > .userstuff blockquote,
[id="chapters"] .userstuff.module blockquote {
  margin: 1.8em 0;
  padding: 1em 1.15em 1.05em;
  border: 0;
  background: #D7FF3A;
  color: #111111;
  font-size: 1.1em;
  font-weight: 400;
  line-height: 1.5;
  letter-spacing: 0;
}

[id="chapters"] > .userstuff blockquote:has(> p:only-child),
[id="chapters"] .userstuff.module blockquote:has(> p:only-child) {
  padding: 0.7em 0.8em 0.75em;
  font-size: 1.6em;
  font-weight: 700;
  line-height: 1.12;
  letter-spacing: -0.04em;
}

[id="chapters"] > .userstuff blockquote p:last-child,
[id="chapters"] .userstuff.module blockquote p:last-child {
  margin-bottom: 0;
}

[id="chapters"] > .userstuff blockquote a,
[id="chapters"] .userstuff.module blockquote a {
  color: #1238FF;
}

[id="chapters"] > .userstuff:after,
[id="chapters"] .userstuff.module:after {
  content: "";
  display: block;
  clear: both;
  width: 100%;
  height: 24px;
  margin: 3em 0 0;
  background: #D7FF3A;
}

html body #outer #inner #main #feedback > ul.actions {
  column-gap: 0 !important;
  margin: 0 0 6px !important;
}

html body #outer #inner #main #feedback > ul.actions > li {
  margin: 0 !important;
  order: 2 !important;
}

html body #outer #inner #main #feedback > ul.actions > li:has(#new_kudo) {
  order: 1 !important;
  flex: 1 1 100% !important;
  margin: 0 0 10px !important;
}

html body #outer #inner #main #feedback #new_kudo {
  display: block !important;
  width: 100% !important;
}

html body #outer #inner #main #feedback #kudo_submit {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 2.4vmax 2vmax 2.6vmax !important;
  border: 0 !important;
  border-radius: 0 !important;
  background: #FF4A1C !important;
  color: #111111 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 8vmax !important;
  line-height: 0.9 !important;
  letter-spacing: -0.065em !important;
  text-transform: none !important;
  text-align: left !important;
}

html body #outer #inner #main #feedback #kudo_submit:hover {
  background: #111111 !important;
  color: #FF4A1C !important;
  transform: none !important;
}

html body #outer #inner #main #feedback > ul.actions > li > a {
  margin: 0 6px 6px 0 !important;
  border: 0 !important;
  border-radius: 0 !important;
  background: #111111 !important;
  color: #FFFFFF !important;
}

html body #outer #inner #main #kudos p.kudos {
  max-width: none !important;
  margin: 0 !important;
  padding: 18px 20px !important;
  border: 0 !important;
  background: #E8E7E1 !important;
  font-size: 18px !important;
  line-height: 1.45 !important;
}

html body #outer #inner #main #kudos p.kudos:before {
  display: none !important;
}

html body #outer #inner #main .home > ul.actions {
  clear: both !important;
}

html body #outer #inner #main .skins.home {
  display: flex !important;
  flex-direction: column !important;
}

html body #outer #inner #main .skins.home > * {
  float: none !important;
  order: 3 !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
}

html body #outer #inner #main .skins.home > .primary.header {
  order: 1 !important;
  min-height: 0 !important;
  margin: 0 0 14px !important;
  padding: 0 0 16px !important;
  border: 0 !important;
  border-bottom: 1px solid #111111 !important;
}

html body #outer #inner #main .skins.home > ul.actions {
  order: 2 !important;
  margin: 0 0 26px !important;
  padding: 0 !important;
}

html body #outer #inner #main .skins .icon:not(:has(img)) {
  display: none !important;
}

html body #outer #inner #main li.skins.blurb > div.header {
  display: flex !important;
  flex-direction: column !important;
  align-items: flex-start !important;
  justify-content: center !important;
}

html body #outer #inner #main li.skins.blurb > div.header p.datetime {
  position: static !important;
  margin: 6px 0 0 !important;
}

html body #outer #inner #main .skins.home > .primary.header h2.heading {
  margin-bottom: 10px !important;
}

html body #outer #inner #main form.skin fieldset > h3.heading:not(.landmark) {
  margin: 4px 0 6px !important;
  padding: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 14px !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main .skins.home > .primary.header blockquote.userstuff {
  clear: both !important;
  margin: 12px 0 0 !important;
  padding: 0 !important;
}

html body #outer #inner #main .skins.home > .primary.header dl.stats {
  clear: both !important;
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 0 !important;
  margin: 8px 0 0 !important;
  padding: 0 !important;
}

html body #outer #inner #main .skins.home > .primary.header dl.stats dt {
  flex: 0 0 auto !important;
  margin: 0 6px 0 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  line-height: 1.5 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main .skins.home > .primary.header dl.stats dd {
  flex: 0 0 auto !important;
  margin: 0 20px 0 0 !important;
  padding: 0 !important;
  border: 0 !important;
  background: transparent !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 14px !important;
  line-height: 1.5 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

html body #outer #inner #main .skins.home > .module:not(.header) {
  margin: 0 0 26px !important;
  padding: 0 !important;
}

html body #outer #inner #main .skins.home > .module > h3.heading {
  margin: 0 0 10px !important;
  padding: 9px 14px 10px !important;
  border: 0 !important;
  background: #111111 !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Inter, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 18px !important;
  line-height: 1.1 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
}

html body #outer #inner #main .skins.home > .module > h3.heading abbr {
  text-decoration: none !important;
  border: 0 !important;
}

html body #outer #inner #main .skins.home .css.module blockquote {
  margin: 0 !important;
  padding: 0 !important;
  border: 0 !important;
}

html body #outer #inner #main .skins.home .css.module pre {
  box-sizing: border-box !important;
  max-height: 70vh !important;
  margin: 0 !important;
  padding: 14px !important;
  overflow: auto !important;
  border: 1px solid #111111 !important;
  background: #FFFFFF !important;
  font-family: ui-monospace, "SF Mono", "JetBrains Mono", "IBM Plex Mono", Menlo, Consolas, "Liberation Mono", "DejaVu Sans Mono", monospace !important;
  font-weight: 400 !important;
  font-size: 13px !important;
  line-height: 1.5 !important;
  letter-spacing: 0 !important;
  white-space: pre-wrap !important;
  overflow-wrap: anywhere !important;
}

html body #outer #inner #main .hidden.hidden.hidden:not(.narrow-shown):not([style*="display"]),
html body #outer #inner #main .hideme.hideme.hideme,
html body #outer #inner #main [style*="display: none"][style*="display: none"][style],
html body #outer #inner #main [style*="display:none"][style*="display:none"][style] {
  display: none !important;
}

#outer .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #header .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #dashboard .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #footer .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.actions li.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation.actions .expandable.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.expandable.secondary.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main #chapter_index.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hideme.hideme,
#outer #main a[style*="display: none"],
#outer #main a[style*="display:none"],
#outer #main li[style*="display: none"],
#outer #main li[style*="display:none"],
#outer #main ul[style*="display: none"],
#outer #main ul[style*="display:none"],
#outer #main ol[style*="display: none"],
#outer #main ol[style*="display:none"],
#outer #main div[style*="display: none"],
#outer #main div[style*="display:none"],
#outer #main p[style*="display: none"],
#outer #main p[style*="display:none"],
#outer #main form[style*="display: none"],
#outer #main form[style*="display:none"],
#outer #main span[style*="display: none"],
#outer #main span[style*="display:none"],
#outer #main dd[style*="display: none"],
#outer #main dd[style*="display:none"],
#outer #main .actions a[style*="display: none"],
#outer #main .actions li[style*="display: none"],
#outer #main ul.actions li[style*="display: none"],
#outer #main ul.navigation.actions li[style*="display: none"],
#outer #main a.bookmark_form_placement_close[style*="display: none"],
#outer #main a.bookmark_form_placement_close[style*="display:none"],
#outer #header .menu[style*="display: none"],
#outer #header .menu[style*="display:none"] {
  display: none !important;
}