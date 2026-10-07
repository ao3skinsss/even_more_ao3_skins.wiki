```css

html {
  min-height: 100% !important;
}

html,
body {
  overflow-x: hidden !important;
  max-width: 100% !important;
}

body {
  background-color: #0B0C0E !important;
  background-image: linear-gradient(rgba(198, 208, 224, 0.045) 1px, rgba(0, 0, 0, 0) 1px),
    linear-gradient(90deg, rgba(198, 208, 224, 0.045) 1px, rgba(0, 0, 0, 0) 1px),
    radial-gradient(60em 40em at 50% -8em, rgba(127, 166, 200, 0.07), rgba(127, 166, 200, 0) 70%),
    linear-gradient(180deg, rgba(6, 7, 9, 0) 0%, rgba(6, 7, 9, 0.9) 100%) !important;
  background-size: 100% 34px, 34px 100%, auto, auto !important;
  background-repeat: repeat, repeat, no-repeat, no-repeat !important;
  background-attachment: fixed, fixed, scroll, scroll !important;
  color: #DFE4EC !important;
}

#outer,
#outer .wrapper,
#inner,
#outer #inner,
.wrapper,
#outer .region,
#outer .group,
#outer .module,
#outer .index,
#outer .userstuff,
#outer .toggled,
#outer .dynamic,
#outer .expandable,
#outer .thread,
#outer .even,
#outer .odd,
#outer .own,
#outer .system,
#outer .splash,
#outer fieldset,
#outer form dl,
#outer form dl dt,
#outer form dl dd,
#outer li,
#outer dl,
#outer dd,
#outer dt,
#outer p,
#outer h1,
#outer h2,
#outer h3,
#outer h4,
#outer h5,
#outer h6 {
  background-image: none !important;
}

#outer,
#outer .wrapper,
#inner,
#outer #inner,
#outer .region,
#outer .group,
#outer .module,
#outer .index,
#outer .thread,
#outer .even,
#outer .odd,
#outer .toggled,
#outer .dynamic,
#outer .system,
#outer .own,
#outer .splash {
  background-color: transparent !important;
  box-shadow: none !important;
}

#outer #main .index li:nth-of-type(odd):not(.blurb),
#outer #main .index li:nth-of-type(even):not(.blurb),
#outer #main .listbox .index li:not(.blurb),
#outer #main dl.index dd:nth-of-type(even),
#outer #main dl.index dd:nth-of-type(odd),
#outer #main .statistics .index li:nth-of-type(even),
#outer #main .splash .favorite li:nth-of-type(odd) a,
#outer #main .splash li:nth-of-type(even),
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd,
#outer #main ul.thread li.even,
#outer #main ul.thread li.odd,
h4.viewed {
  background: transparent !important;
  background-image: none !important;
}

::selection {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
summary:focus-visible,
[tabindex]:focus-visible {
  outline: 1px solid #FF5A1F !important;
  outline-offset: 2px !important;
}

#outer .flash:empty,
#outer #main .notice:empty,
#outer #main .caution:empty,
#outer #main .error:empty,
#outer .LV_validation_message:empty {
  display: none !important;
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
}

html body,
#outer,
#outer p,
#outer li,
#outer dt,
#outer dd,
#outer span,
#outer label,
#outer legend,
#outer caption,
#outer th,
#outer td,
#outer input,
#outer textarea,
#outer select,
#outer button,
#outer option,
#outer optgroup {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, "DejaVu Sans Mono", monospace !important;
}

h1,
h2,
h3,
#outer #main h1,
#outer #main h2,
#outer #main h3,
#outer #main fieldset legend {
  font-family: Bahnschrift, "DIN Alternate", "DIN Condensed", "Avenir Next Condensed", "Arial Narrow", "Helvetica Neue", sans-serif !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.06em !important;
  color: #DFE4EC !important;
}

h4,
h5,
h6,
.heading {
  color: #DFE4EC;
}

a,
a:link,
a:visited,
#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #DFE4EC;
  text-decoration: none;
  border-bottom: none !important;
}

a:hover,
a:focus,
#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #FF5A1F;
  text-decoration: none;
}

#outer abbr,
#outer abbr[title],
#outer acronym {
  border: none !important;
  text-decoration: none !important;
  cursor: inherit !important;
}

#outer #main .userstuff a,
#outer #main .userstuff a:visited {
  color: #FF5A1F !important;
  text-decoration: underline !important;
  text-decoration-color: rgba(255, 90, 31, 0.45) !important;
  text-underline-offset: 0.15em !important;
}

#outer #main .userstuff a:hover {
  color: #FF8351 !important;
  text-decoration-color: #FF8351 !important;
}

#header,
#header.region,
#header .primary,
#header .user,
#header .actions,
#header .navigation,
#header .search,
#header .search:hover,
#header #site_search,
#header li,
#header p,
#header fieldset,
#header form,
#header .dropdown {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  text-shadow: none !important;
}

#header,
#header.region {
  display: flex !important;
  flex-direction: column !important;
  align-items: center !important;
  box-sizing: border-box !important;
  padding: 3em 1.5em 1.4em !important;
  margin: 0 0 1em !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.13) !important;
  text-align: center !important;
}

#header > * {
  flex: 0 0 auto !important;
  max-width: 100% !important;
}

#header h1.heading {
  order: 1 !important;
}

#header nav[aria-label],
#header > nav:not(#greeting) {
  order: 2 !important;
}

#header #greeting,
#header #login {
  order: 3 !important;
}

#header .clear,
#header h2.collections,
#header #admin-header,
#header .admin {
  order: 4 !important;
}

#header:after {
  content: "" !important;
  display: block !important;
  clear: both !important;
  height: 0 !important;
  visibility: hidden !important;
}

#header a,
#header a:link,
#header a:visited {
  color: #DFE4EC !important;
  border: none !important;
}

#header .logo,
#header img.logo,
#header .heading sup {
  display: none !important;
}

#header .landmark,
#header label.landmark,
#header .landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  font-size: 0 !important;
  opacity: 0 !important;
}

#header .heading,
#header h1.heading {
  float: none !important;
  display: block !important;
  width: auto !important;
  margin: 0 auto !important;
  padding: 0 !important;
  text-align: center !important;
}

#header .heading a,
#header .heading a:link,
#header .heading a:visited {
  display: inline-block !important;
  background: none !important;
  color: #DFE4EC !important;
  font-family: Bahnschrift, "DIN Alternate", "DIN Condensed", "Avenir Next Condensed", "Arial Narrow", sans-serif !important;
  font-size: 1.45em !important;
  font-weight: 700 !important;
  letter-spacing: 0.44em !important;
  text-indent: 0.44em !important;
  text-transform: uppercase !important;
  padding: 0 !important;
}

#header .heading a:hover {
  color: #FF5A1F !important;
  text-decoration: none !important;
}

#header nav,
#header nav[aria-label] {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
}

#header .primary,
#header ul.primary {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  column-gap: 0.15em !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 1.6em auto 0 !important;
  padding: 0 !important;
  border-radius: 0 !important;
  text-align: center !important;
}

#header .primary > li,
#header ul.primary > li,
#header .user > li,
#header ul.user > li,
#header li.search,
#header .primary .search {
  display: block !important;
  float: none !important;
  clear: none !important;
  position: relative !important;
  margin: 0 !important;
  padding: 0 !important;
}

#header .primary > li:first-of-type {
  margin-left: 0 !important;
}

#header .primary a,
#header ul.primary > li > a,
#header .user a,
#header ul.user > li > a,
#header #greeting a {
  display: inline-block !important;
  padding: 0.5em 1em !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  color: rgba(223, 228, 236, 0.5) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.72em !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
  border-radius: 0 !important;
  white-space: nowrap !important;
}

#header .primary a:hover,
#header .primary a:focus,
#header ul.primary > li > a:hover,
#header .primary .dropdown:hover > a,
#header .primary .open > a,
#header #greeting a:hover,
#header #greeting a:focus,
#header #greeting .dropdown:hover > a,
#header ul.user > li > a:hover {
  background: rgba(255, 90, 31, 0.12) !important;
  color: #FF5A1F !important;
  text-decoration: none !important;
}

#header li.search {
  margin-left: 0.9em !important;
}

#header .search form,
#header .search fieldset,
#header .search p,
#header #search > * {
  display: inline-block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  position: relative !important;
  vertical-align: middle !important;
}

#header .search input,
#header #site_search,
#header #search .text {
  box-sizing: border-box !important;
  width: 12em !important;
  height: auto !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  background: #121418 !important;
  color: #DFE4EC !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.75em !important;
  letter-spacing: 0.06em !important;
  padding: 0.55em 0.9em !important;
  margin: 0 !important;
  outline: none !important;
  vertical-align: middle !important;
}

#header .search input:focus,
#header #site_search:focus {
  border-color: #FF5A1F !important;
  box-shadow: 0 0 0 2px rgba(255, 90, 31, 0.2) !important;
  color: #DFE4EC !important;
  outline: none !important;
}

#header .search .submit,
#header .search span.submit.actions {
  display: inline-block !important;
  float: none !important;
  padding: 0 !important;
  margin: 0 0 0 0.3em !important;
}

#header .search input[type="submit"],
#header #search .button {
  width: auto !important;
  background: transparent !important;
  border: 1px solid rgba(255, 90, 31, 0.4) !important;
  border-radius: 0 !important;
  color: #FF5A1F !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.7em !important;
  padding: 0.5em 1em !important;
  cursor: pointer !important;
}

#header .search input[type="submit"]:hover,
#header #search .button:hover {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
  border-color: #FF5A1F !important;
}

#header .search [role="tooltip"],
#header .search .tip {
  background: #171A1F !important;
  color: rgba(223, 228, 236, 0.74) !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  padding: 0.6em 0.9em !important;
  font-size: 0.72em !important;
  text-align: left !important;
  top: 2.8em !important;
  z-index: 60 !important;
}

#login,
#greeting,
#header #greeting {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  column-gap: 0.4em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0.5em auto 0 !important;
  padding: 0 !important;
  opacity: 0.6;
}

#login:hover,
#greeting:hover,
#header #greeting:hover,
#header #greeting:focus-within {
  opacity: 1;
}

#header .user,
#header ul.user {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: center !important;
  z-index: 20 !important;
}

#header .user a,
#header ul.user > li > a,
#header #greeting a {
  font-size: 0.68em !important;
  padding: 0.45em 0.8em !important;
}

#greeting p.icon,
#header #greeting p.icon {
  float: none !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  line-height: 1 !important;
  order: -1 !important;
}

#greeting p.icon a {
  display: block !important;
  padding: 0 !important;
  border-radius: 0 !important;
  background: none !important;
}

#greeting img.icon,
#header #greeting .icon img {
  display: block !important;
  width: 22px !important;
  height: 22px !important;
  border-radius: 0 !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  background: #171A1F !important;
}

#login p.user.actions {
  float: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#header .menu,
#header ul.menu,
#header .primary .menu,
#header .dropdown .menu,
#header #user_nav .menu,
#header #greeting .menu,
#small_login,
#header #small_login {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  box-sizing: border-box !important;
  width: 17em !important;
  margin: 0 !important;
  padding: 0 !important;
  background: #121418 !important;
  background-image: none !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: 0 20px 40px -20px rgba(0, 0, 0, 0.95) !important;
  overflow: hidden !important;
  text-align: left !important;
  z-index: 55 !important;
}

#header #greeting .menu {
  left: 0 !important;
  right: auto !important;
}

#header .menu li,
#header ul.menu li {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
  text-align: left !important;
}

#header .menu li:last-child,
#header ul.menu li:last-child {
  border-bottom: none !important;
}

#header .menu a,
#header ul.menu a,
#header .dropdown .menu a,
#header .primary .menu a,
#header #greeting .dropdown .menu a {
  display: block !important;
  padding: 0.65em 1.2em !important;
  margin: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: rgba(223, 228, 236, 0.74) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  white-space: normal !important;
  line-height: 1.4 !important;
}

#header .menu a:hover,
#header ul.menu a:hover,
#header ul.menu a:focus,
#header .dropdown .menu a:hover,
#header .dropdown .menu a:focus {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
  text-decoration: none !important;
}

#small_login {
  width: 20em !important;
  padding: 1em 1.2em !important;
  color: #DFE4EC !important;
  overflow: visible !important;
}

#small_login dl,
#small_login dt,
#small_login dd,
#small_login .footnote,
#small_login .actions {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: left !important;
}

#small_login dt {
  padding: 0.6em 0 0.25em !important;
  color: rgba(223, 228, 236, 0.5) !important;
  font-size: 0.72em !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
}

#small_login input[type="text"],
#small_login input[type="password"] {
  box-sizing: border-box !important;
  width: 100% !important;
  background: #0B0C0E !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  color: #DFE4EC !important;
  padding: 0.5em 0.8em !important;
}

#small_login input[type="submit"],
#small_login .action {
  display: inline-block !important;
  background: transparent !important;
  border: 1px solid rgba(255, 90, 31, 0.4) !important;
  border-radius: 0 !important;
  color: #FF5A1F !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.7em !important;
  padding: 0.5em 1.1em !important;
  margin: 0.6em 0 0 !important;
  cursor: pointer !important;
}

#small_login input[type="submit"]:hover {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
}

#small_login .footnote li {
  display: inline-block !important;
  float: none !important;
  padding: 0 0.6em 0 0 !important;
}

#small_login .footnote a {
  color: rgba(223, 228, 236, 0.5) !important;
  font-size: 0.72em !important;
  padding: 0 !important;
}

#outer #header h2.collections,
#header h2.collections {
  display: block !important;
  background: rgba(255, 90, 31, 0.1) !important;
  background-image: none !important;
  color: #FF5A1F !important;
  font-family: Bahnschrift, "DIN Alternate", "Avenir Next Condensed", sans-serif !important;
  font-size: 1.15em !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.1em !important;
  border: 1px solid rgba(255, 90, 31, 0.3) !important;
  border-radius: 0 !important;
  margin: 1.2em auto 0 !important;
  padding: 0.7em 1.4em !important;
  max-width: 40em !important;
}

#header .donate,
#header .banner,
#outer #admin-banner,
#outer .admin-banner,
#outer .banner {
  background: rgba(255, 90, 31, 0.07) !important;
  background-image: none !important;
  border: 1px solid rgba(255, 90, 31, 0.24) !important;
  border-radius: 0 !important;
  color: #DFE4EC !important;
  box-shadow: none !important;
}

#outer #main p.muted.notice,
#outer p.muted.notice,
#outer #main .notice.muted {
  display: none !important;
}

#dashboard,
#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.5em 0 !important;
  margin-top: 0.4em !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  content: none !important;
  display: none !important;
}

#dashboard .heading,
#dashboard h4.heading,
#dashboard h3.heading,
#dashboard h4.landmark.heading,
#outer #dashboard .landmark {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  font-size: 0 !important;
  line-height: 0 !important;
  opacity: 0 !important;
}

#dashboard ul,
#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.navigation.actions {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  column-width: 10em !important;
  column-gap: 1.4em !important;
  margin: 0 !important;
  padding: 0.9em 0 !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.13) !important;
  text-align: right !important;
}

#outer #dashboard > ul:first-of-type,
#outer #dashboard > ul.navigation:first-of-type,
#outer #dashboard > ul.navigation.actions:first-of-type {
  border-top: none !important;
  padding-top: 0.3em !important;
}

#dashboard li,
#outer #dashboard ul li {
  display: block !important;
  float: none !important;
  position: relative !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  page-break-inside: avoid !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul {
  column-width: auto !important;
  column-count: 1 !important;
}

#dashboard a,
#dashboard span,
#outer #dashboard ul li a,
#outer #dashboard ul li span {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0.45em 0.9em !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: rgba(223, 228, 236, 0.6) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.66em !important;
  font-weight: 400 !important;
  line-height: 1.5 !important;
  white-space: normal !important;
  text-align: right !important;
}

#dashboard a:hover,
#dashboard a:focus,
#outer #dashboard ul li a:hover {
  color: #FF5A1F !important;
  background: rgba(255, 90, 31, 0.1) !important;
  text-decoration: none !important;
}

#dashboard .current,
#dashboard span.current,
#outer #dashboard ul li span.current {
  background: rgba(255, 90, 31, 0.14) !important;
  color: #FF5A1F !important;
}

#dashboard .current a,
#dashboard span.current a {
  background: transparent !important;
  color: #FF5A1F !important;
  padding: 0 !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul {
  position: absolute !important;
  left: 0 !important;
  right: auto !important;
  top: 100% !important;
  z-index: 54 !important;
  box-sizing: border-box !important;
  min-width: 100% !important;
  margin: 0.2em 0 0 !important;
  padding: 0 !important;
  background: #121418 !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: 0 20px 40px -20px rgba(0, 0, 0, 0.95) !important;
  overflow: hidden !important;
}

#outer #dashboard .secondary a,
#outer #dashboard .secondary span {
  border-radius: 0 !important;
}

#outer #dashboard .secondary:not(.hidden):not([style*="display"]) {
  display: block !important;
}

#main {
  max-width: 64em;
  margin: 0 auto;
  padding: 1.5em 2.5em 7em;
}

#main,
#outer #main,
#outer #main.region {
  display: flow-root !important;
  box-sizing: border-box !important;
  position: relative !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#main.dashboard {
  max-width: none;
}

#main.filtered,
#main.inbox-show,
#main.bookmarks-index,
#main.works-index,
#main.series-index,
#main.collections-index,
#main.users-show,
#main.readings-index,
#main.stats-index,
#main.subscriptions-index {
  max-width: 78em;
}

#main.home {
  padding-top: 2em;
}

#outer #main img,
#outer #main table {
  max-width: 100% !important;
}

#outer #main pre,
#outer #main .userstuff pre {
  overflow-x: auto !important;
}

#outer #main h2,
#outer #main h2.heading,
#outer #main > h2.heading,
#outer #main .wrapper > h2.heading {
  display: block !important;
}

#outer #main > h2.heading,
#outer #main > .wrapper > h2.heading,
#outer #main h2.heading {
  display: flex !important;
  align-items: center !important;
  column-gap: 0.5em !important;
  font-family: Bahnschrift, "DIN Alternate", "DIN Condensed", "Avenir Next Condensed", "Arial Narrow", sans-serif !important;
  font-size: 1.5em !important;
  font-weight: 700 !important;
  line-height: 1.25 !important;
  text-align: left !important;
  text-transform: uppercase !important;
  letter-spacing: 0.08em !important;
  color: #DFE4EC !important;
  margin: 1.2em 0 1.2em !important;
  clear: both !important;
  overflow-wrap: anywhere !important;
}

#outer #main > h2.heading:before,
#outer #main > .wrapper > h2.heading:before {
  content: "//" !important;
  flex: none !important;
  color: #FF5A1F !important;
  font-weight: 700 !important;
}

#outer #main > h2.heading:after,
#outer #main > .wrapper > h2.heading:after {
  content: "" !important;
  flex: 1 1 auto !important;
  height: 1px !important;
  min-width: 2em !important;
  background: rgba(198, 208, 224, 0.26) !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  color: #DFE4EC !important;
  border: none !important;
  background: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
}

#outer #main h2.heading a:hover {
  color: #FF5A1F !important;
}

#outer #main > h3.heading,
#outer #main .wrapper > h3.heading,
#outer #main .listbox > h3.heading,
#outer #main .listbox > .heading {
  font-family: Bahnschrift, "DIN Alternate", "Avenir Next Condensed", sans-serif !important;
  font-size: 1.1em !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
  color: #DFE4EC !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.13) !important;
  padding: 0 0 0.4em !important;
  margin: 2em 0 1em !important;
}

#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
}

#outer #main .blurb .datetime,
#outer #main .datetime,
#outer #main li.comment .posted,
#outer #main .count,
#outer #main span.count,
#outer #main p.character_counter,
#outer #main .filters .count {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
}

#outer #main ul.actions,
#outer #main ol.actions,
#outer #main .navigation.actions,
#outer #main ul.navigation.actions,
#outer #main .navigation.actions.module {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-start !important;
  column-gap: 0.3em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  height: auto !important;
  margin: 0.6em 0 0.25em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  text-align: left !important;
  list-style: none !important;
}

#outer #main .navigation.actions.module {
  display: block !important;
  margin: -0.6em 0 1.6em !important;
}

#outer #main ul.actions > li,
#outer #main ol.actions > li,
#outer #main ul.actions li,
#outer #main .navigation.actions li {
  float: none !important;
  position: relative !important;
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  vertical-align: middle !important;
  line-height: 1.4 !important;
}

#outer #main p.actions,
#outer #main dd.actions,
#outer #main span.actions,
#outer #main li.actions {
  float: none !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main p.submit,
#outer #main p.submit.actions,
#outer #main dd.submit.actions,
#outer #main .submit.actions {
  text-align: right !important;
}

#outer #main .heading .actions,
#outer #main .heading ul.actions,
#outer #main .heading .action,
#outer #main .heading span.actions,
#outer #main .heading p.actions {
  display: inline-flex !important;
  vertical-align: middle !important;
  margin: 0 0 0 0.6em !important;
  padding: 0 !important;
  font-size: 0.62em !important;
}

#outer #main ul.actions li form,
#outer #main .actions li form,
#outer #main .actions form.button_to,
#outer #main li.comment .actions form,
#outer #main .inbox .actions form {
  display: inline-block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  max-width: none !important;
  clear: none !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions input,
#outer #main .actions button,
#outer #main .actions label,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main button,
#outer #main button[type="submit"],
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .navigation a,
#outer #main .navigation button,
#outer #main .pagination a,
#outer #main .expandable > .action,
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main .narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: rgba(223, 228, 236, 0.74) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.68em !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
  padding: 0.6em 1.15em !important;
  text-decoration: none !important;
  white-space: nowrap !important;
  cursor: pointer !important;
  vertical-align: middle !important;
  transition: background 0.15s ease, color 0.15s ease, border-color 0.15s ease !important;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions input:hover,
#outer #main .actions button:hover,
#outer #main .actions label:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover,
#outer #main .pagination a:hover,
#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
  border-color: #FF5A1F !important;
  text-decoration: none !important;
}

#outer #main .actions .selected,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .navigation .current,
#outer #main .navigation li.current a,
#outer #main .navigation .current a,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main .current,
#outer #main a.current,
#outer #main .actions a.current,
#outer #main .actions a.current:link,
#outer #main .actions a.current:visited,
#outer #main .navigation a.current:link,
#outer #main .navigation a.current:visited,
#outer #main .pagination a.current:link,
#outer #main .html.form a.current {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  background-color: #FF5A1F !important;
  background-image: linear-gradient(135deg, #0B0C0E 25%, rgba(0, 0, 0, 0) 25%, rgba(0, 0, 0, 0) 50%, #0B0C0E 50%, #0B0C0E 75%, rgba(0, 0, 0, 0) 75%) !important;
  background-size: 6px 6px !important;
  background-position: 0 100% !important;
  background-repeat: repeat-x !important;
  background-origin: border-box !important;
  color: #0B0C0E !important;
  border: 1px solid #FF5A1F !important;
  border-bottom: 6px solid rgba(0, 0, 0, 0) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.68em !important;
  font-weight: 700 !important;
  line-height: 1.4 !important;
  padding: 0.6em 1.15em 0.35em !important;
  white-space: nowrap !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: block !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #0B0C0E !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled,
#outer #main .actions .disabled,
#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover,
#outer #main .actions .disabled:hover {
  cursor: default !important;
  background: transparent !important;
  border-color: rgba(198, 208, 224, 0.13) !important;
  color: rgba(223, 228, 236, 0.3) !important;
  opacity: 1 !important;
}

#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  border-color: #FF5A1F !important;
  color: #FF5A1F !important;
}

#outer #main #kudo_submit:hover,
#outer #main .kudos_button:hover {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
}

#outer #main .delete a,
#outer #main span.delete,
#outer #main span.delete a {
  box-shadow: none !important;
  border: none !important;
}

#outer #main .actions .unread,
#outer #main .actions .replied,
#outer #main .actions .frozen,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions span.defaulted,
#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main li.comment .unread,
#outer #main li.comment .replied {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(198, 208, 224, 0.2) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: rgba(223, 228, 236, 0.4) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.64em !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
  padding: 0.6em 1em !important;
  vertical-align: middle !important;
  margin: 0 !important;
}

#outer #main .actions .replied,
#outer #main span.replied,
#outer #main li.comment .replied {
  color: #FF5A1F !important;
  border-color: rgba(255, 90, 31, 0.5) !important;
}

#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  clear: both !important;
  margin: 0.4em 0 1em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}

#outer #main #leave_filters,
#outer #main a#leave_filters {
  display: block !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-size: 0 !important;
  line-height: 0 !important;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main nav.pagination,
#outer #main ol.pagination.actions,
#outer #main .pagination ol,
#outer #main .pagy-nav ol {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  column-gap: 0.3em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 2em auto !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: center !important;
  list-style: none !important;
}

#outer #main .pagination li,
#outer #main ol.pagination > li,
#outer #main .pagination .gap {
  display: block !important;
  float: none !important;
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .pagination .gap,
#outer #main .pagination li.gap,
#outer #main .pagination span.gap {
  color: rgba(223, 228, 236, 0.3) !important;
  font-size: 0.7em !important;
  padding: 0 0.3em !important;
  letter-spacing: 0.18em !important;
}

#outer #main .pagination .disabled,
#outer #main .pagination span.disabled,
#outer #main .pagination li.previous > span,
#outer #main .pagination li.next > span {
  display: inline-block !important;
  border: 1px solid rgba(198, 208, 224, 0.1) !important;
  border-radius: 0 !important;
  color: rgba(223, 228, 236, 0.22) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.68em !important;
  padding: 0.6em 1.15em !important;
}

#outer #main .expandable.secondary,
#outer #main ul.expandable.secondary,
#outer #main #chapter_index,
#outer #main .navigation.actions .secondary,
#outer #main ul.actions .secondary,
#outer #main .actions ul.expandable,
#outer #main .actions div.expandable,
#outer #main .dropdown .menu,
#outer #main ul.menu,
#outer #main li.download ul,
#outer #main li.chapter ul,
#outer #main li.share .expandable,
#outer #main .work.navigation .secondary,
#outer #main .work.navigation .download .secondary {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  z-index: 54 !important;
  box-sizing: border-box !important;
  flex-direction: column !important;
  align-items: stretch !important;
  justify-content: flex-start !important;
  column-gap: 0 !important;
  width: auto !important;
  min-width: 15em !important;
  max-width: 30em !important;
  height: auto !important;
  margin: 0.3em 0 0 !important;
  padding: 0 !important;
  background: #121418 !important;
  background-image: none !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: 0 20px 40px -20px rgba(0, 0, 0, 0.95) !important;
  overflow: visible !important;
  text-align: left !important;
  color: #DFE4EC !important;
}

#outer #main .expandable.secondary.hidden,
#outer #main ul.expandable.secondary.hidden,
#outer #main #chapter_index.hidden,
#outer #main .navigation.actions .secondary.hidden,
#outer #main ul.actions .secondary.hidden,
#outer #main .actions ul.expandable.hidden,
#outer #main .actions div.expandable.hidden,
#outer #main .dropdown .menu.hidden,
#outer #main ul.menu.hidden,
#outer #main li.download ul.hidden,
#outer #main li.chapter ul.hidden,
#outer #main li.share .expandable.hidden,
#outer #main .work.navigation .secondary.hidden {
  display: none !important;
}

#outer #main .expandable.secondary:not(.hidden):not([style*="display"]),
#outer #main ul.expandable.secondary:not(.hidden):not([style*="display"]),
#outer #main #chapter_index:not(.hidden):not([style*="display"]),
#outer #main .navigation.actions .secondary:not(.hidden):not([style*="display"]),
#outer #main ul.actions .secondary:not(.hidden):not([style*="display"]),
#outer #main .actions ul.expandable:not(.hidden):not([style*="display"]),
#outer #main .actions div.expandable:not(.hidden):not([style*="display"]),
#outer #main .dropdown .menu:not(.hidden):not([style*="display"]),
#outer #main ul.menu:not(.hidden):not([style*="display"]),
#outer #main li.download ul:not(.hidden):not([style*="display"]),
#outer #main li.chapter ul:not(.hidden):not([style*="display"]),
#outer #main li.share .expandable:not(.hidden):not([style*="display"]),
#outer #main .work.navigation .secondary:not(.hidden):not([style*="display"]) {
  display: block !important;
}

#outer #main .work.navigation li.download,
#outer #main .work.navigation .download {
  display: block !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main li.chapter .expandable.secondary,
#outer #main #chapter_index {
  min-width: 22em !important;
}

#outer #main .expandable.secondary > li,
#outer #main #chapter_index > li,
#outer #main .navigation.actions .secondary li,
#outer #main ul.actions .secondary li,
#outer #main .dropdown .menu > li,
#outer #main ul.menu > li,
#outer #main li.download ul > li,
#outer #main li.chapter ul > li {
  display: block !important;
  float: none !important;
  flex: 0 0 auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
  text-align: left !important;
}

#outer #main .expandable.secondary > li:last-child,
#outer #main #chapter_index > li:last-child,
#outer #main .dropdown .menu > li:last-child,
#outer #main ul.menu > li:last-child,
#outer #main li.download ul > li:last-child {
  border-bottom: none !important;
}

#outer #main .expandable.secondary li a,
#outer #main .expandable.secondary li .action,
#outer #main #chapter_index li a,
#outer #main .navigation.actions .secondary a,
#outer #main ul.actions .secondary a,
#outer #main .actions .expandable a,
#outer #main .dropdown .menu a,
#outer #main ul.menu a,
#outer #main li.download ul li a,
#outer #main li.chapter ul li a {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0.7em 1.2em !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: rgba(223, 228, 236, 0.74) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  text-decoration: none !important;
  white-space: normal !important;
}

#outer #main .expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover,
#outer #main .navigation.actions .secondary a:hover,
#outer #main .actions .expandable a:hover,
#outer #main .dropdown .menu a:hover,
#outer #main ul.menu a:hover,
#outer #main li.download ul li a:hover {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
  text-decoration: none !important;
}

#outer #main .expandable.secondary form,
#outer #main #chapter_index form,
#outer #main .actions .expandable form,
#outer #main .expandable.secondary fieldset,
#outer #main #chapter_index fieldset,
#outer #main .expandable.secondary form dl,
#outer #main #chapter_index form dl {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .expandable.secondary form p,
#outer #main #chapter_index form p,
#outer #main .actions .expandable form p {
  display: flex !important;
  align-items: center !important;
  column-gap: 0.5em !important;
  margin: 0 !important;
  padding: 0.7em 1em !important;
  clear: none !important;
}

#outer #main .expandable.secondary form label,
#outer #main #chapter_index form label,
#outer #main .actions .expandable label.landmark {
  display: none !important;
}

#outer #main .expandable.secondary select,
#outer #main #chapter_index select,
#outer #main .actions .expandable select {
  flex: 1 1 auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 !important;
  font-size: 0.82em !important;
}

#outer #main .expandable.secondary .submit,
#outer #main #chapter_index .submit,
#outer #main .navigation.actions .secondary .submit,
#outer #main .navigation.actions .secondary span.actions,
#outer #main #chapter_index span.actions {
  display: block !important;
  float: none !important;
  flex: 0 0 auto !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .expandable.secondary input[type="submit"],
#outer #main #chapter_index input[type="submit"],
#outer #main .actions .expandable input[type="submit"] {
  display: inline-block !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0.5em 1em !important;
}

#outer #main .work.navigation .secondary p {
  padding: 0.7em 1em !important;
}

#outer #main form,
#outer #main fieldset,
#outer #main form dl,
#outer #main fieldset fieldset,
#outer #main fieldset dl dl,
#outer #main fieldset fieldset fieldset,
#outer #main fieldset fieldset dl dl,
#outer #main form dl dt,
#outer #main form dl dd,
#outer #main dd.hideme,
#outer #main .toggled form,
#outer #main .dynamic form,
#outer #main form blockquote.userstuff,
fieldset,
form dl,
fieldset fieldset,
fieldset dl dl,
.toggled form,
.dynamic form {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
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
  max-width: 48em !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters,
#outer #main form.filters,
#outer #main form.inbox,
#outer #main .dynamic form,
#outer #main form.new_comment,
#outer #main li.blurb form,
#outer #main .listbox form,
#outer #main .actions form,
#outer #main .expandable.secondary form,
#outer #main #chapter_index form {
  max-width: 100% !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset,
#outer #main > form > fieldset,
#outer #main > .wrapper > form > fieldset {
  margin: 0 0 2.2em !important;
  padding: 1.2em 0 0 !important;
  border-top: 1px solid rgba(198, 208, 224, 0.13) !important;
}

#outer #main form.post fieldset fieldset,
#outer #main form.verbose fieldset fieldset,
#outer #main > form fieldset fieldset,
#outer #main dd fieldset {
  margin: 0.5em 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main fieldset legend,
#outer #main form legend {
  display: block !important;
  float: none !important;
  height: auto !important;
  width: auto !important;
  opacity: 1 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 0.4em 0 0 !important;
  margin: 0 0 0.6em 0 !important;
  color: #DFE4EC !important;
  font-family: Bahnschrift, "DIN Alternate", "Avenir Next Condensed", sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.1em !important;
  line-height: 1.3 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.12em !important;
}

#outer #main dd fieldset legend,
#outer #main fieldset fieldset legend,
#outer #main .post.comment legend,
#outer #main form.new_comment legend,
#outer #main .filters legend,
#outer #main .listbox legend,
#outer #main #inbox-filters legend,
#outer #main form.inbox fieldset.comments legend,
#outer #main .expandable.secondary legend,
#outer #main #chapter_index legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  opacity: 0 !important;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link,
#outer #main fieldset legend .action:visited {
  display: inline-block !important;
  vertical-align: middle !important;
  margin-left: 0.8em !important;
  font-size: 0.55em !important;
}

#outer #main fieldset .heading.landmark + dl,
#outer #main fieldset > dl {
  margin-top: 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl:not(.stats):not(.meta):not(.index):not(.statistics) {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  column-gap: 1.4em !important;
  align-items: start !important;
  margin: 0.4em 0 !important;
  padding: 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl:not(.stats):not(.meta):not(.index):not(.statistics) > dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 14em !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0.75em 0 0.3em !important;
  border: none !important;
  overflow-wrap: normal !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl:not(.stats):not(.meta):not(.index):not(.statistics) > dd {
  grid-column: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0.3em 0 0.5em !important;
  border: none !important;
}

#outer #main form dl dt,
#outer #main form dl dd,
#outer #main fieldset dl dt,
#outer #main fieldset dl dd,
#outer #main form dd + dd {
  border-color: rgba(198, 208, 224, 0.13) !important;
  margin-left: 0 !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label,
#outer #main .filters dl.range dt label {
  color: rgba(223, 228, 236, 0.5) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  font-weight: 400 !important;
  letter-spacing: 0.16em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-size: 1em !important;
}

#outer #main form dl dd label,
#outer #main form dl dd li,
#outer #main form dl dd p,
#outer #main form dl dd span,
#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form ~ p,
#outer #main .observe_textlength ~ span {
  color: #DFE4EC !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required {
  color: #FF5A1F !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete,
#outer #main .post .required .warnings {
  color: #DFE4EC !important;
  font-weight: 400 !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0 0 1.4em !important;
  padding: 0.5em 1em !important;
  background: rgba(255, 90, 31, 0.08) !important;
  border: 1px solid rgba(255, 90, 31, 0.3) !important;
  border-radius: 0 !important;
  color: #FF5A1F !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.68em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
}

#outer #main form p.note,
#outer #main form p.footnote,
#outer #main form p.important.footnote,
#outer #main form .rtf-html-instructions,
#outer #main p.character_counter,
#outer #main .character_counter,
#outer #main .character_counter .value,
#outer #main form dd p.informational,
#outer #main p.footnote,
#outer #main .footnote {
  float: none !important;
  clear: both !important;
  background: transparent !important;
  border: none !important;
  color: rgba(223, 228, 236, 0.5) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  font-weight: 400 !important;
  line-height: 1.7 !important;
  padding: 0 !important;
  margin: 0.4em 0 0.6em !important;
  text-transform: none !important;
}

#outer #main p.character_counter {
  margin: 0.35em 0 0.7em !important;
  font-size: 0.66em !important;
  text-align: right !important;
  text-transform: uppercase !important;
}

#outer #main .footnote a,
#outer #main .footnote a.help {
  color: #FF5A1F !important;
}

#outer #main .post .meta dd ul li,
#outer #main dd.warning ul li,
#outer #main dd.category ul li,
#outer #main dd.permissions ul li,
#outer #main dd fieldset ul li,
#outer #main form dd ul.dependent li {
  display: block !important;
  margin: 0.35em 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main form p {
  clear: right !important;
  margin: 0 !important;
  padding: 0.4em 0 !important;
}

#outer #main fieldset .submit,
#outer #main fieldset p.submit,
#outer #main fieldset.submit,
#outer #main form.post p.submit.actions,
#outer #main form.verbose p.submit.actions {
  margin: 0.6em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: right !important;
}

#outer #main fieldset.submit legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  opacity: 0 !important;
}

#outer #main fieldset.submit,
#outer #main > form > fieldset.submit {
  border-top: 1px solid rgba(198, 208, 224, 0.13) !important;
  padding-top: 1.4em !important;
}

#outer #main p.submit.actions input + input,
#outer #main p.submit.actions input + a,
#outer #main p.submit.actions a + input {
  margin-left: 0.4em !important;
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
#outer #main input.text,
#outer #main textarea,
#outer #main select,
#outer #main .navigation select,
#outer #main .actions select,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  box-sizing: border-box !important;
  max-width: 100% !important;
  height: auto !important;
  background: #121418 !important;
  background-image: none !important;
  color: #DFE4EC !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.55em 0.85em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.88em !important;
  line-height: 1.6 !important;
}

#outer #main textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength,
#outer #main textarea.mce-editor {
  border-radius: 0 !important;
  padding: 0.9em 1em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.9em !important;
  line-height: 1.9 !important;
  min-height: 9em !important;
  resize: vertical !important;
}

#outer #main select {
  padding-right: 2em !important;
  cursor: pointer !important;
}

#outer #main select[multiple],
#outer #main select[size] {
  border-radius: 0 !important;
  padding: 0.5em !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #121418 !important;
  color: #DFE4EC !important;
}

#outer #main input.number,
#outer #main input[type="number"] {
  width: 5em !important;
}

input:focus,
textarea:focus,
select:focus,
#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus {
  background: #0F1114 !important;
  background-image: none !important;
  color: #DFE4EC !important;
  border-color: #FF5A1F !important;
  box-shadow: 0 0 0 2px rgba(255, 90, 31, 0.2) !important;
  outline: none !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  position: relative !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: 15px !important;
  height: 15px !important;
  min-width: 15px !important;
  margin: 0 0.5em 0 0 !important;
  padding: 0 !important;
  border: 1px solid rgba(198, 208, 224, 0.45) !important;
  border-radius: 0 !important;
  background: #0B0C0E !important;
  box-shadow: none !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  color: #DFE4EC !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #FF5A1F !important;
  border-color: #FF5A1F !important;
}

#outer #main input[type="checkbox"]:checked:after {
  content: "" !important;
  position: absolute !important;
  top: 1px !important;
  left: 4px !important;
  width: 4px !important;
  height: 8px !important;
  border: solid #0B0C0E !important;
  border-width: 0 2px 2px 0 !important;
  transform: rotate(45deg) !important;
  display: block !important;
}

#outer #main input[type="radio"]:checked:after {
  content: "" !important;
  position: absolute !important;
  top: 3px !important;
  left: 3px !important;
  width: 5px !important;
  height: 5px !important;
  border-radius: 50% !important;
  background: #0B0C0E !important;
  display: block !important;
}

#outer #main input[type="checkbox"]:focus,
#outer #main input[type="radio"]:focus {
  box-shadow: 0 0 0 2px rgba(255, 90, 31, 0.25) !important;
}

#outer #main input[type="radio"] + label,
#outer #main input[type="checkbox"] + label {
  padding-left: 0 !important;
}

#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #121418 !important;
  color: #DFE4EC !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.45em 0.5em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.8em !important;
}

#outer #main input[type="file"]::file-selector-button,
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: transparent !important;
  border: 1px solid rgba(255, 90, 31, 0.4) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #FF5A1F !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.85em !important;
  padding: 0.45em 1.1em !important;
  margin-right: 0.9em !important;
  cursor: pointer !important;
}

#outer #main input[type="file"]::file-selector-button:hover,
#outer #main input[type="file"]::-webkit-file-upload-button:hover {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
}

#outer #main ul.autocomplete {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .autocomplete li.added,
#outer #main .autocomplete li.added.tag {
  display: inline-block !important;
  float: none !important;
  margin: 0 0.4em 0.45em 0 !important;
  padding: 0.3em 0.8em !important;
  background: rgba(255, 90, 31, 0.1) !important;
  border: 1px solid rgba(255, 90, 31, 0.3) !important;
  border-radius: 0 !important;
  color: #DFE4EC !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.8em !important;
  letter-spacing: 0.04em !important;
  line-height: 1.5 !important;
}

#outer #main .autocomplete li.added .delete,
#outer #main .autocomplete li.added span.delete,
#outer #main .autocomplete li.added .delete a {
  display: inline !important;
  margin: 0 0 0 0.5em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #FF5A1F !important;
  font-weight: 400 !important;
  text-decoration: none !important;
}

#outer #main .autocomplete li.added .delete a:hover {
  color: #FF3B30 !important;
}

#outer #main .autocomplete li.input {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .autocomplete input,
#outer #main .autocomplete li.input input {
  min-width: 10em !important;
}

.autocomplete .dropdown,
.autocomplete div.dropdown,
div.autocomplete.dropdown,
#outer #main .autocomplete .dropdown {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #121418 !important;
  background-image: none !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: 0 20px 40px -20px rgba(0, 0, 0, 0.95) !important;
  overflow: hidden !important;
  color: #DFE4EC !important;
}

.autocomplete .dropdown ul,
.autocomplete div.dropdown ul,
div.autocomplete.dropdown ul {
  background: transparent !important;
  border: none !important;
  color: #DFE4EC !important;
  margin: 0 !important;
  padding: 0 !important;
}

.autocomplete .dropdown ul li,
.autocomplete div.dropdown ul li.odd,
.autocomplete div.dropdown ul li.even,
div.autocomplete.dropdown ul li,
div.autocomplete.dropdown ul li.odd,
div.autocomplete.dropdown ul li.even,
#outer #main .autocomplete .dropdown ul li,
#outer #main div.autocomplete.dropdown ul li {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  color: #DFE4EC !important;
  margin: 0 !important;
  padding: 0.55em 1em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.82em !important;
  cursor: pointer !important;
}

.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
div.autocomplete.dropdown ul li:hover,
div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown ul li.selected,
#outer #main div.autocomplete.dropdown ul li:hover,
#outer #main div.autocomplete.dropdown ul li.selected {
  background: #FF5A1F !important;
  background-image: none !important;
  color: #0B0C0E !important;
}

.autocomplete .dropdown p.notice,
.autocomplete div.dropdown .notice,
div.autocomplete.dropdown .notice,
div.autocomplete.dropdown p.notice,
.autocomplete .notice {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.55em 1em !important;
  color: rgba(223, 228, 236, 0.5) !important;
  font-size: 0.8em !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #FF3B30 !important;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer span.LV_validation_message,
#outer .LV_validation_message.LV_valid,
#outer .LV_valid {
  display: none !important;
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
  margin: 0.5em 0 0 !important;
  padding: 0.6em 1em !important;
  background: rgba(255, 59, 48, 0.1) !important;
  border: none !important;
  border-left: 3px solid #FF3B30 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #FF6A5F !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  font-weight: 400 !important;
  line-height: 1.7 !important;
  text-align: left !important;
  text-transform: uppercase !important;
  letter-spacing: 0.1em !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after,
#outer #main .LV_validation_message:before,
#outer #main .LV_validation_message:after {
  content: none !important;
  display: none !important;
  border: none !important;
}

#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error {
  color: #FF6A5F !important;
  background: transparent !important;
}

#outer #main .html.form p.actions,
#outer #main .rtf.form p.actions,
#outer #main #content-html-form p.actions,
#outer #main #content-rtf-form p.actions {
  display: flex !important;
  column-gap: 0.3em !important;
  justify-content: flex-end !important;
  margin: 0 0 0.5em !important;
}

#outer #main .tox-tinymce {
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  overflow: hidden !important;
}

#outer #main .tox .tox-toolbar,
#outer #main .tox .tox-toolbar__overflow,
#outer #main .tox .tox-toolbar__primary,
#outer #main .tox .tox-toolbar-overlord,
#outer #main .tox .tox-menubar,
#outer #main .tox .tox-statusbar,
#outer #main .tox .tox-edit-area,
#outer #main .tox:not([dir="rtl"]) {
  background: #121418 !important;
  background-image: none !important;
  border-color: rgba(198, 208, 224, 0.09) !important;
  box-shadow: none !important;
}

#outer #main .tox .tox-toolbar__group {
  border-color: rgba(198, 208, 224, 0.09) !important;
}

#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #DFE4EC !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #DFE4EC !important;
}

#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus {
  background: rgba(255, 90, 31, 0.16) !important;
  color: #DFE4EC !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover,
#outer #main .tox .tox-tbtn:active {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
}

#outer #main .tox .tox-tbtn--enabled svg,
#outer #main .tox .tox-tbtn--enabled:hover svg,
#outer #main .tox .tox-tbtn:active svg {
  fill: #0B0C0E !important;
}

#outer #main .tox .tox-tbtn--disabled svg,
#outer #main .tox .tox-tbtn--disabled:hover svg,
#outer #main .tox .tox-tbtn__select-chevron svg {
  fill: rgba(223, 228, 236, 0.3) !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: rgba(223, 228, 236, 0.5) !important;
}

#outer #main .tox .tox-statusbar__resize-handle svg {
  fill: rgba(223, 228, 236, 0.5) !important;
}

#outer #main ol.index,
#outer #main ul.index,
#outer #main dl.index {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main ol.index,
#outer #main ul.index {
  position: relative !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main.filtered .index + h4.landmark,
#outer #main.filtered .index + .landmark,
#outer #main.filtered ol.index ~ .pagination,
#outer #main.filtered ol.index ~ nav.pagination,
#outer #main.filtered .index + div.pagination {
  clear: both !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even) {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  border-left: 1px solid rgba(198, 208, 224, 0.26) !important;
  padding: 0 0 3.4em 42px !important;
  margin: 0 !important;
  overflow: visible !important;
  transition: border-color 0.2s ease !important;
}

#outer #main li.blurb:last-child {
  padding-bottom: 1.5em !important;
}

#outer #main li.blurb:before {
  content: "" !important;
  position: absolute !important;
  left: -4px !important;
  top: 26px !important;
  width: 9px !important;
  height: 9px !important;
  background: rgba(198, 208, 224, 0.26) !important;
  transition: background 0.2s ease, box-shadow 0.2s ease !important;
}

#outer #main li.blurb:hover {
  border-left-color: #FF5A1F !important;
}

#outer #main li.blurb:hover:before {
  background: #FF5A1F !important;
  box-shadow: 0 0 0 3px rgba(255, 90, 31, 0.18) !important;
}

#outer #main li.blurb > h6.landmark,
#outer #main li.blurb > .landmark,
#outer #main li.blurb > h4.landmark,
#outer #main li.blurb > h5.landmark {
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
}

#outer #main .blurb .header,
#outer #main .blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
  position: static !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  min-height: 0 !important;
}

#outer #main .blurb .header .heading,
#outer #main .blurb h4.heading,
#outer #main .blurb h5.fandoms {
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main li.blurb .datetime,
#outer #main li.blurb .header .datetime {
  display: block !important;
  position: absolute !important;
  left: 8px !important;
  top: 46px !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  transform: rotate(90deg) !important;
  transform-origin: 0 0 !important;
  text-align: left !important;
  color: rgba(223, 228, 236, 0.3) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 8.5px !important;
  line-height: 1 !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags,
#outer #main .blurb .required-tags * {
  position: static !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: none !important;
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  transform: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .blurb ul.required-tags {
  display: flex !important;
  flex-wrap: wrap !important;
  order: -1 !important;
  width: fit-content !important;
  align-self: flex-start !important;
  max-width: 100% !important;
  margin: 0 0 1em 0 !important;
  padding: 0 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  list-style: none !important;
  text-align: left !important;
  line-height: 1.6 !important;
}

#outer #main .blurb ul.required-tags li {
  display: block !important;
  margin: 0 !important;
  padding: 4px 11px !important;
  border-right: 1px solid rgba(198, 208, 224, 0.13) !important;
  line-height: 1.6 !important;
  vertical-align: middle !important;
}

#outer #main .blurb ul.required-tags li:last-child {
  border-right: none !important;
}

#outer #main .blurb ul.required-tags li a {
  display: inline !important;
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
  background: none !important;
  text-decoration: none !important;
}

#outer #main .blurb .required-tags .text {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  padding: 0 !important;
  border: 0 !important;
}

#outer #main .blurb .required-tags span[class*="rating-"],
#outer #main .blurb .required-tags span[class*="category-"],
#outer #main .blurb .required-tags span[class*="warning-"],
#outer #main .blurb .required-tags span[class*="complete-"] {
  display: inline !important;
  font-size: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
}

#outer #main .blurb .required-tags span[class*="rating-"]:after,
#outer #main .blurb .required-tags span[class*="category-"]:after,
#outer #main .blurb .required-tags span[class*="warning-"]:after,
#outer #main .blurb .required-tags span[class*="complete-"]:after {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9px !important;
  font-weight: 400 !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
  color: rgba(223, 228, 236, 0.5) !important;
}

#outer #main .blurb .required-tags .rating-general-audience:after {
  content: "GENERAL" !important;
}

#outer #main .blurb .required-tags .rating-teen:after {
  content: "TEEN" !important;
}

#outer #main .blurb .required-tags .rating-mature:after {
  content: "MATURE" !important;
}

#outer #main .blurb .required-tags .rating-explicit:after {
  content: "EXPLICIT" !important;
}

#outer #main .blurb .required-tags .rating-notrated:after,
#outer #main .blurb .required-tags .rating-none:after {
  content: "NOT RATED" !important;
}

#outer #main .blurb .required-tags .category-gen:after {
  content: "GEN" !important;
}

#outer #main .blurb .required-tags .category-het:after {
  content: "F/M" !important;
}

#outer #main .blurb .required-tags .category-slash:after {
  content: "M/M" !important;
}

#outer #main .blurb .required-tags .category-femslash:after {
  content: "F/F" !important;
}

#outer #main .blurb .required-tags .category-multi:after {
  content: "MULTI" !important;
}

#outer #main .blurb .required-tags .category-other:after {
  content: "OTHER" !important;
}

#outer #main .blurb .required-tags .warning-yes:after {
  content: "WARNINGS" !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:after {
  content: "CHOSE NOT TO WARN" !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  content: "COMPLETE" !important;
}

#outer #main .blurb .required-tags .complete-no:after {
  content: "WIP" !important;
}

#outer #main .blurb .required-tags .rating-explicit:after,
#outer #main .blurb .required-tags .rating-mature:after,
#outer #main .blurb .required-tags .warning-yes:after {
  color: #FF3B30 !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  color: #FF5A1F !important;
}

#outer #main .blurb .required-tags .category-none,
#outer #main .blurb .required-tags .warning-no,
#outer #main .blurb .required-tags .external-work,
#outer #main .blurb ul.required-tags li:has(.warning-no),
#outer #main .blurb ul.required-tags li:has(.category-none),
#outer #main .blurb ul.required-tags li:has(.external-work),
#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
  margin: 0 !important;
}

#outer #main .blurb h4.heading {
  font-size: 0 !important;
  line-height: 1.2 !important;
  margin: 0 !important;
  text-align: left !important;
}

#outer #main .blurb h4.heading a:first-of-type,
#outer #main .blurb h4.heading a:first-of-type:link,
#outer #main .blurb h4.heading a:first-of-type:visited {
  display: block !important;
  margin: 0 0 0.3em 0 !important;
  padding: 0 !important;
  max-width: 26ch !important;
  font-family: Bahnschrift, "DIN Alternate", "DIN Condensed", "Avenir Next Condensed", "Arial Narrow", sans-serif !important;
  font-weight: 700 !important;
  font-size: 24px !important;
  line-height: 1.2 !important;
  letter-spacing: 0.03em !important;
  text-transform: uppercase !important;
  color: #DFE4EC !important;
  border: none !important;
  overflow-wrap: anywhere !important;
  transition: color 0.2s ease !important;
}

#outer #main li.blurb:hover h4.heading a:first-of-type {
  color: #FF5A1F !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a[rel="author"]:link,
#outer #main .blurb h4.heading a[rel="author"]:visited,
#outer #main .blurb h4.heading a[href*="/users/"],
#outer #main .blurb h4.heading a[href*="/collections/"] {
  display: inline-block !important;
  margin: 0.1em 0 0 !important;
  max-width: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-size: 11.5px !important;
  letter-spacing: 0.1em !important;
  line-height: 1.5 !important;
  text-transform: none !important;
  color: rgba(223, 228, 236, 0.5) !important;
  border: none !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover {
  color: #FF5A1F !important;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: ", " !important;
  font-size: 11.5px !important;
  color: rgba(223, 228, 236, 0.3) !important;
}

#outer #main .blurb h4.heading img {
  display: inline-block !important;
  width: 13px !important;
  height: 13px !important;
  margin: 0 0 0 0.4em !important;
  vertical-align: baseline !important;
  opacity: 0.6 !important;
}

#outer #main .blurb h4.heading .status,
#outer #main .blurb h4.heading span.status {
  display: inline-block !important;
  margin: 0 0.4em 0.3em 0 !important;
  padding: 0.25em 0.8em !important;
  background: transparent !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
  color: rgba(223, 228, 236, 0.5) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9px !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
}

#outer #main .blurb h5.fandoms {
  text-align: left !important;
  margin: 0.5em 0 0 !important;
  padding: 0 !important;
  font-weight: 400 !important;
  font-size: 1em !important;
  border: none !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.7em !important;
  font-weight: 400 !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: #FF5A1F !important;
  border: none !important;
  background: none !important;
  padding: 0 !important;
}

#outer #main .blurb h5.fandoms a:hover {
  color: #FF8351 !important;
  text-decoration: underline !important;
}

#outer #main .blurb ul.tags,
#outer #main li.blurb > ul.tags {
  margin: 1em 0 0 !important;
  padding: 0 !important;
  line-height: 2 !important;
  border: none !important;
  background: transparent !important;
  text-indent: 0 !important;
  overflow-wrap: anywhere !important;
}

#outer a.tag,
#outer a.tag:visited,
#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag,
#outer #main dl.meta .tags a.tag,
#outer #main ul.tags a.tag,
#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.warnings a {
  display: inline !important;
  padding: 0 !important;
  margin: 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.02em !important;
  text-transform: none !important;
  color: rgba(223, 228, 236, 0.5) !important;
  text-decoration: none !important;
  transition: color 0.2s ease !important;
}

#outer #main .blurb .tags a.tag:before,
#outer #main .blurb .tags a:before {
  content: "[" !important;
  color: rgba(223, 228, 236, 0.28) !important;
}

#outer #main .blurb .tags a.tag:after,
#outer #main .blurb .tags a:after {
  content: "]" !important;
  color: rgba(223, 228, 236, 0.28) !important;
}

#outer a.tag:hover,
#outer #main .blurb .tags a.tag:hover,
#outer #main .blurb .tags a:hover {
  background: none !important;
  color: #FF5A1F !important;
  text-decoration: none !important;
  outline: none !important;
}

#outer #main .blurb .tags li,
#outer #main dl.meta dd ul.commas li,
#outer #main ul.tags.commas li,
#outer #main ul.commas li {
  display: inline !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main .blurb .tags li strong,
#outer #main .blurb .tags li.warnings strong {
  font-weight: 400 !important;
}

#outer #main .tags.commas li:after,
#outer #main ul.commas li:after {
  content: "" !important;
  margin: 0 !important;
}

#outer #main .blurb ul.tags li:not(:last-child):after {
  content: " " !important;
  margin: 0 !important;
}

#outer #main dl.meta dd ul.commas li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: ", " !important;
  color: rgba(223, 228, 236, 0.3) !important;
  margin: 0 !important;
}

#outer #main .blurb .tags li.relationships a.tag,
#outer #main dl.meta dd.relationship a.tag {
  color: rgba(223, 228, 236, 0.82) !important;
}

#outer #main .blurb .tags li.warnings a.tag,
#outer #main dl.meta dd.warning a.tag,
#outer #main dl.meta dd.rating a.tag[href*="Explicit"] {
  color: #FF3B30 !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"],
#outer #main dl.meta dd.warning a.tag[href*="Apply"] {
  color: rgba(223, 228, 236, 0.35) !important;
}

#outer #main li.blurb blockquote.userstuff,
#outer #main li.blurb .summary,
#outer #main li.blurb .summary p,
#outer #main li.blurb blockquote.userstuff p {
  margin: 1.2em 0 0 !important;
  padding: 0 0 0 16px !important;
  border: none !important;
  border-left: 1px solid rgba(198, 208, 224, 0.13) !important;
  background: transparent !important;
  box-shadow: none !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", system-ui, sans-serif !important;
  font-size: 15px !important;
  line-height: 1.85 !important;
  color: rgba(223, 228, 236, 0.78) !important;
  max-width: none !important;
  text-align: left !important;
}

#outer #main li.blurb .summary p,
#outer #main li.blurb blockquote.userstuff p {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main li.blurb blockquote.userstuff p + p {
  margin-top: 0.7em !important;
}

#outer #main li.blurb ul.series,
#outer #main .blurb ul.series {
  margin: 1em 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  border: none !important;
  background: transparent !important;
}

#outer #main li.blurb ul.series li {
  display: block !important;
  margin: 0 0 0.25em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 10.5px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.4) !important;
}

#outer #main li.blurb ul.series li strong {
  font-weight: 400 !important;
  color: rgba(223, 228, 236, 0.6) !important;
}

#outer #main li.blurb ul.series li a {
  color: #FF5A1F !important;
  font-size: 11px !important;
  text-transform: none !important;
  letter-spacing: 0.04em !important;
}

#outer #main .blurb dl.stats,
#outer #main dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 1.3em 0 0 !important;
  padding: 0.9em 0 0 !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.13) !important;
  background: transparent !important;
  box-shadow: none !important;
  text-align: left !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd,
#outer #main dl.stats dt,
#outer #main dl.stats dd,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  padding: 0 !important;
  vertical-align: baseline !important;
  white-space: nowrap !important;
}

#outer #main dl.stats dt:before,
#outer #main dl.stats dd:before,
#outer #main dt.kudos:before,
#outer #main dd.kudos:before,
#outer #main dl.stats .kudos:before,
#outer #main dl.statistics .kudos:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dt.kudos {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 8.5px !important;
  line-height: 2.1 !important;
  color: rgba(223, 228, 236, 0.3) !important;
  margin: 0 0.3em 0 0 !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.04em !important;
  font-size: 11px !important;
  line-height: 2.1 !important;
  margin: 0 1.1em 0 0 !important;
  color: rgba(223, 228, 236, 0.6) !important;
}

#outer #main .blurb dl.stats dd.kudos {
  color: #FF5A1F !important;
}

#outer #main .blurb dl.stats dd a,
#outer #main .blurb dl.stats dd.kudos a,
#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd.kudos a {
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  text-decoration: none !important;
  border: none !important;
  color: #FF5A1F !important;
}

#outer #main .blurb dl.stats dd a:hover,
#outer #main dl.meta dl.stats dd a:hover {
  color: #FF8351 !important;
  text-decoration: underline !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb ul.actions {
  margin: 1.1em 0 0 !important;
}

#outer #main li.blurb p.caution.notice,
#outer #main li.blurb p.notice {
  display: inline-block !important;
  margin: 0.8em 0 0 !important;
}

#outer #main p.status,
#outer #main .bookmark p.status,
#outer #main li.blurb p.status {
  position: static !important;
  float: none !important;
  display: block !important;
  order: -2 !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 0.5em !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  line-height: 1.6 !important;
}

#outer #main p.status a,
#outer #main p.status > span,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span {
  position: static !important;
  float: none !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  margin: 0 12px 0 0 !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  font-size: 0 !important;
}

#outer #main p.status .text,
#outer #main p.status .count,
#outer #main p.status span.count,
#outer #main .bookmark p.status .text,
#outer #main .bookmark p.status .private ~ .text,
#outer #main .bookmark p.status .rec ~ .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  margin: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 9px !important;
  color: rgba(223, 228, 236, 0.35) !important;
}

#outer #main p.status .count:after,
#outer #main p.status span.count:after {
  content: " BOOKMARKS" !important;
  letter-spacing: 0.2em !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .rec ~ .text {
  color: #FF5A1F !important;
  font-weight: 400 !important;
}

#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user,
#outer #main li.blurb > .user.module {
  background: rgba(198, 208, 224, 0.035) !important;
  border: none !important;
  border-left: 1px solid rgba(198, 208, 224, 0.2) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 1.3em 0 0 0 !important;
  padding: 1em 1.3em !important;
  overflow-wrap: anywhere !important;
}

#outer #main .bookmark .user h5.byline,
#outer #main li.blurb .user.module h5.byline {
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-size: 0.82em !important;
  font-weight: 400 !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.5) !important;
}

#outer #main .bookmark .user h5.byline a {
  color: #FF5A1F !important;
}

#outer #main li.blurb .user .datetime,
#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb div.user p.datetime {
  position: static !important;
  float: none !important;
  display: block !important;
  transform: none !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
  font-size: 9px !important;
}

#outer #main .blurb h6.meta.heading,
#outer #main li.blurb .user.module h6.meta.heading {
  display: inline !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9px !important;
  font-weight: 400 !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.3) !important;
}

#outer #main li.blurb .user.module ul.meta,
#outer #main li.blurb .user.module ul.meta.tags,
#outer #main .blurb h6.meta.heading + ul.meta {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  list-style: none !important;
  line-height: 1.9 !important;
}

#outer #main li.blurb .user.module ul.meta:after,
#outer #main .bookmark .user ul.meta:after {
  content: "" !important;
  display: block !important;
  height: 0.4em !important;
}

#outer #main li.blurb .user.module ul.meta li {
  display: inline !important;
  font-size: 11px !important;
}

#outer #main li.blurb .user.module ul.meta li:not(:last-child):after {
  content: " " !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p,
#outer #main li.blurb .user.module blockquote.userstuff {
  max-width: none !important;
  text-align: left !important;
  margin: 0.5em 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: rgba(223, 228, 236, 0.78) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", system-ui, sans-serif !important;
  font-size: 14px !important;
  line-height: 1.8 !important;
}

#outer #main .bookmark .user ul.actions,
#outer #main li.blurb .user.module ul.actions {
  margin: 0.9em 0 0 !important;
}

#outer #main li.blurb .new.dynamic,
#outer #main li.blurb .dynamic {
  clear: both !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module,
#outer #main li.skin.blurb .header,
#outer #main li.tagset.blurb .header {
  display: block !important;
  position: relative !important;
  min-height: 52px !important;
  padding: 0 0 0 64px !important;
}

#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon,
#outer #main li.skin.blurb .header .icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  width: 48px !important;
  height: 48px !important;
  overflow: hidden !important;
  border-radius: 0 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  background: #171A1F !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img,
#outer #main li.skin.blurb .header .icon img {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  border: none !important;
  border-radius: 0 !important;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading {
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main li.user.blurb .header h4.heading a:first-of-type,
#outer #main li.collection.blurb .header h4.heading a:first-of-type {
  font-size: 19px !important;
}

#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb {
  overflow: visible !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main li.user.short.blurb .header.module,
#outer #main.bookmarks-index li.user.short.blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  position: static !important;
  min-height: 0 !important;
  padding: 0 !important;
  max-width: 100% !important;
  overflow: visible !important;
}

#outer #main li.user.short.blurb .header.module p.status {
  order: 1 !important;
  margin: 0 0 0.3em !important;
}

#outer #main li.user.short.blurb .header.module h5.byline,
#outer #main li.user.short.blurb .header.module .byline {
  order: 2 !important;
  margin: 0 !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-size: 0.9em !important;
  font-weight: 400 !important;
  letter-spacing: 0.1em !important;
  color: rgba(223, 228, 236, 0.7) !important;
}

#outer #main li.user.short.blurb .header.module h5.byline a {
  color: #FF5A1F !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb p.datetime,
#outer #main.bookmarks-index li.user.short.blurb .header.module .datetime,
#outer #main ol.bookmark.index li.user.short.blurb .datetime {
  position: static !important;
  float: none !important;
  order: 3 !important;
  transform: none !important;
  top: auto !important;
  left: auto !important;
  right: auto !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0.4em 0 0 !important;
  font-size: 9px !important;
  text-align: left !important;
  white-space: normal !important;
}

#outer #main .icon a,
#outer #main p.icon a,
#outer #main div.icon a {
  display: block !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .icon img,
#outer #main .index .icon img {
  border: none !important;
  max-width: 100% !important;
}

#outer #main .icon .icon,
#outer #main .icon span.icon,
#outer #main div.icon span {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: rgba(198, 208, 224, 0.06) !important;
  box-shadow: none !important;
}

#outer #main .reading h4.viewed,
#outer #main .reading .deleted h4.viewed {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.09) !important;
  margin: 1.2em 0 0 !important;
  padding: 0.9em 0 0 !important;
  color: rgba(223, 228, 236, 0.45) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.12em !important;
  line-height: 2.2 !important;
  text-transform: uppercase !important;
  text-align: left !important;
  overflow: hidden !important;
}

#outer #main .reading h4.viewed .actions,
#outer #main .reading h4.viewed span.actions {
  display: inline-flex !important;
  vertical-align: middle !important;
  margin: 0 0 0 0.6em !important;
  font-size: 1em !important;
}

#outer #main .reading .user.module {
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .primary.header,
#outer #main .home .primary.header {
  display: block !important;
  position: relative !important;
  float: none !important;
  clear: both !important;
  min-height: 64px !important;
  margin: 0 0 1.6em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .primary.header p.icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  width: 64px !important;
  height: 64px !important;
  overflow: hidden !important;
  margin: 0 !important;
  padding: 0 !important;
  border-radius: 0 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  background: #171A1F !important;
}

#outer #main .primary.header p.icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 64px !important;
  max-height: 64px !important;
  min-width: 0 !important;
  min-height: 0 !important;
  border: none !important;
  border-radius: 0 !important;
}

#outer #main .primary.header h2.heading,
#outer #main .home .header h2.heading,
#outer #main .user.home .primary.header h2.heading,
#outer #main .collection .primary.header h2.heading,
#outer #main .primary.header h2 {
  display: flex !important;
  align-items: center !important;
  min-height: 64px !important;
  margin: 0 0 0 82px !important;
  padding: 0 !important;
  border: none !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main .primary.header .landmark,
#outer #main .primary.header h3.landmark.heading {
  display: block !important;
  height: 0 !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
  opacity: 0 !important;
  overflow: hidden !important;
}

#outer #main .home .header .userstuff,
#outer #main .home .header dl.stats,
#outer #main .home .header .type {
  clear: both !important;
  margin-left: 82px !important;
}

#outer #main .primary.header ul.actions,
#outer #main .home .header ul.actions {
  clear: both !important;
  justify-content: flex-start !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
}

#outer #main .user.home .listbox,
#outer #main .home .listbox,
#outer #main .collection .listbox {
  float: none !important;
  clear: both !important;
  width: auto !important;
  min-height: 0 !important;
}

.listbox,
.listbox .index,
#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox,
#outer #main fieldset fieldset.listbox {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 0 2.5em !important;
  overflow: visible !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox > h3.heading,
#outer #main .listbox > h4.heading {
  display: block !important;
  margin: 0 0 0.8em !important;
  color: #DFE4EC !important;
}

#outer #main .listbox .heading a {
  color: #DFE4EC !important;
}

#outer #main .listbox .index,
#outer #main .listbox ul,
#outer #main .listbox ol {
  background: transparent !important;
  box-shadow: none !important;
  padding: 0 !important;
}

#outer #main .listbox > .index > li:not(.blurb):not(.hidden),
#outer #main .listbox > .index > li:nth-child(odd):not(.blurb):not(.hidden),
#outer #main .listbox > .index > li:nth-child(even):not(.blurb):not(.hidden) {
  display: inline-block !important;
  margin: 0 1.6em 0.5em 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.82em !important;
  color: rgba(223, 228, 236, 0.45) !important;
}

#outer #main .listbox > .index > li:not(.blurb) > a {
  color: #DFE4EC !important;
}

#outer #main .listbox > .index > li:not(.blurb) > a:hover {
  color: #FF5A1F !important;
}

#outer #main .listbox .actions,
#outer #main .listbox p.actions,
#outer #main .listbox ul.actions {
  padding: 0 !important;
  margin: 0.6em 0 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .listbox .index li.blurb {
  display: block !important;
  margin: 0 !important;
}

#outer #main dl.index dt {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.7em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.45) !important;
}

#outer #main dl.index dd {
  background: transparent !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
  padding-bottom: 0.5em !important;
  margin-bottom: 0.5em !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  align-items: baseline !important;
  box-sizing: border-box !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.6em 0 !important;
  margin: 0 auto 2.8em !important;
  max-width: 46em !important;
  overflow: visible !important;
}

#outer #main dl.meta:before,
#outer #main dl.meta:after {
  display: none !important;
  content: none !important;
}

#outer #main dl.meta > dt,
#outer #main dl.meta dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 14em !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0.5em 1.6em 0.35em 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: right !important;
  color: #FF5A1F !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.64em !important;
  font-weight: 400 !important;
  line-height: 2 !important;
  overflow-wrap: normal !important;
  opacity: 0.75 !important;
}

#outer #main dl.meta dt a {
  color: #FF5A1F !important;
  border: none !important;
}

#outer #main dl.meta > dd,
#outer #main dl.meta dd {
  grid-column: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0.3em 0 !important;
  border: none !important;
  background: transparent !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.8em !important;
  line-height: 2.1 !important;
  color: rgba(223, 228, 236, 0.78) !important;
  overflow-wrap: anywhere !important;
}

#outer #main dl.meta dd a {
  color: #DFE4EC !important;
}

#outer #main dl.meta dd a:hover {
  color: #FF5A1F !important;
}

#outer #main dl.meta dd ul,
#outer #main dl.meta dd ul.commas {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main dl.meta dd ul li,
#outer #main dl.meta dd ul.commas li {
  display: inline !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.meta dl.stats {
  float: none !important;
  clear: none !important;
  display: block !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: left !important;
  white-space: normal !important;
  overflow-wrap: normal !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dt.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  border: none !important;
  padding: 0 !important;
  text-align: left !important;
  vertical-align: baseline !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.62em !important;
  color: rgba(223, 228, 236, 0.3) !important;
  opacity: 1 !important;
  margin: 0 0.3em 0 0 !important;
  line-height: 2.1 !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dl.stats dd,
#outer #main dl.meta dl.stats dd.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  border: none !important;
  padding: 0 !important;
  text-align: left !important;
  vertical-align: baseline !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  font-size: 0.7em !important;
  margin: 0 1.1em 0 0 !important;
  color: rgba(223, 228, 236, 0.6) !important;
  line-height: 2.1 !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dl.stats dd:after,
#outer #main .blurb dl.stats dd:after,
#outer #main dl.stats dd:after {
  content: " " !important;
  display: inline !important;
  white-space: normal !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos,
#outer #main dl.statistics .kudos {
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  padding: 0 !important;
}

#outer #main.works-show ul.work.navigation.actions,
#outer #main.chapters-show ul.work.navigation.actions,
#outer #main ul.work.navigation.actions {
  justify-content: center !important;
  max-width: 48em !important;
  margin: 0 auto 1.6em !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  float: none !important;
  clear: both !important;
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: flex-end !important;
  column-gap: 0.3em !important;
  width: auto !important;
  margin: 0 0 1.75em 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: block !important;
  margin: 0 0 0.3em !important;
}

#workskin,
#outer #main #workskin {
  box-sizing: border-box !important;
  max-width: 38em !important;
  margin: 0 auto !important;
  padding: 0 0 3em !important;
  font-size: 1em !important;
  background: transparent !important;
  border: none !important;
}

#outer #main #work-skin,
#outer #main div.work {
  background: transparent !important;
  border: none !important;
}

#outer #main #workskin .userstuff,
#outer #main #workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main #workskin .userstuff blockquote,
#outer #main .chapter .userstuff p {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, "DejaVu Sans Mono", monospace !important;
}

#outer #main #workskin .userstuff {
  font-size: 0.94em !important;
  line-height: 2.02 !important;
  letter-spacing: -0.01em !important;
  color: rgba(223, 228, 236, 0.86) !important;
}

#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  color: rgba(223, 228, 236, 0.86);
  background: transparent !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  margin: 2em 0 !important;
  padding: 0 0 0 1.6em !important;
  background: transparent !important;
  border: none !important;
  border-left: 1px solid rgba(255, 90, 31, 0.45) !important;
  border-radius: 0 !important;
  color: rgba(223, 228, 236, 0.62) !important;
  font-style: normal !important;
}

#outer #main .userstuff hr,
#outer #main #workskin .userstuff hr {
  border: 0 !important;
  border-top: 1px solid rgba(198, 208, 224, 0.13) !important;
  width: 100% !important;
  height: auto !important;
  margin: 3em 0 !important;
  background: transparent !important;
}

#outer #main .userstuff hr:after,
#outer #main #workskin .userstuff hr:after {
  content: "§ SECTION BREAK" !important;
  display: block !important;
  margin-top: 12px !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9px !important;
  letter-spacing: 0.3em !important;
  color: rgba(223, 228, 236, 0.3) !important;
  text-align: center !important;
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp,
#workskin .userstuff tt,
#outer #main .userstuff pre,
#outer #main .userstuff code {
  background: #121418 !important;
  color: #DFE4EC !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
  padding: 0.2em 0.45em !important;
}

#workskin .userstuff pre,
#outer #main .userstuff pre {
  padding: 1em 1.2em !important;
  overflow-x: auto !important;
}

#workskin .userstuff table,
#workskin .userstuff td,
#workskin .userstuff th,
#outer #main .userstuff table,
#outer #main .userstuff td,
#outer #main .userstuff th {
  background: transparent !important;
  color: #DFE4EC !important;
  border-color: rgba(198, 208, 224, 0.13) !important;
}

#workskin .userstuff img {
  max-width: 100% !important;
  height: auto !important;
}

#outer #main .userstuff h1,
#outer #main .userstuff h2,
#outer #main .userstuff h3,
#outer #main .userstuff h4,
#outer #main .userstuff h5,
#outer #main .userstuff h6 {
  display: block !important;
  text-align: left !important;
  color: #DFE4EC !important;
  margin: 1.6em 0 0.6em !important;
}

#outer #main #workskin .preface,
#outer #main #workskin div.preface,
#outer #main div.afterword,
#outer #main #workskin .chapter .preface {
  margin: 0 0 2em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  float: none !important;
}

#outer #main #workskin .chapter .preface,
#outer #main #workskin .chapter .preface.group {
  border-top: 1px solid rgba(198, 208, 224, 0.13) !important;
  margin: 2.6em 0 1.6em !important;
  padding: 2em 0 0 !important;
}

#outer #main #workskin .preface .module,
#outer #main #workskin div.preface .module {
  float: none !important;
  width: auto !important;
  min-height: 0 !important;
}

#outer #main #workskin .preface h2.title,
#outer #main #workskin .preface .title,
#outer #main #workskin .chapter h3.title,
#outer #main #workskin .chapter .title {
  display: block !important;
  font-family: Bahnschrift, "DIN Alternate", "DIN Condensed", "Avenir Next Condensed", "Arial Narrow", sans-serif !important;
  font-weight: 700 !important;
  text-align: center !important;
  font-size: 1.8em !important;
  line-height: 1.2 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.06em !important;
  color: #DFE4EC !important;
  background: none !important;
  border: none !important;
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  overflow-wrap: anywhere !important;
}

#outer #main #workskin .chapter h3.title,
#outer #main #workskin .chapter .title {
  font-size: 1.15em !important;
  letter-spacing: 0.16em !important;
  margin: 0 0 1.4em !important;
}

#outer #main #workskin .preface .title a,
#outer #main #workskin .chapter .title a {
  background: none !important;
  border: none !important;
  color: #DFE4EC !important;
  text-decoration: none !important;
}

#outer #main #workskin .preface .title a:hover,
#outer #main #workskin .chapter .title a:hover {
  color: #FF5A1F !important;
}

#outer #main #workskin .preface .title img {
  width: 14px !important;
  height: 14px !important;
  vertical-align: middle !important;
  opacity: 0.6 !important;
}

#outer #main #workskin .preface .byline,
#outer #main #workskin .preface h3.byline {
  display: block !important;
  text-align: center !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-size: 0.8em !important;
  font-weight: 400 !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.5) !important;
  border: none !important;
  margin: 0.6em 0 2.8em !important;
  padding: 0 !important;
}

#outer #main #workskin .preface .byline a {
  color: rgba(223, 228, 236, 0.7) !important;
  border: none !important;
}

#outer #main #workskin .preface .byline a:hover {
  color: #FF5A1F !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .end.notes.module,
#outer #main #workskin .preface div.series,
#outer #main #workskin .preface div.children,
#outer #main #workskin .preface div.associations {
  background: transparent !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
  padding: 1.3em 1.6em !important;
  margin: 0 0 1.4em !important;
  min-height: 0 !important;
}

#outer #main #workskin .summary.module h3.heading,
#outer #main #workskin .notes.module h3.heading,
#outer #main #workskin .preface .module h3.heading,
#outer #main #workskin .afterword h3.heading,
#outer #main #workskin .preface div.series h3.heading,
#outer #main #workskin .preface div.children h3.heading {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.64em !important;
  font-weight: 400 !important;
  color: #FF5A1F !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.7em !important;
  padding: 0 !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-size: 0.86em !important;
  font-style: normal !important;
  color: rgba(223, 228, 236, 0.7) !important;
}

#outer #main #workskin .preface .jump,
#outer #main #workskin div.preface .jump {
  margin: 0.9em 0 0 !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.66em !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.45) !important;
}

#outer #main #workskin .preface .jump a {
  color: #FF5A1F !important;
}

#outer #main #workskin .preface div.series ul,
#outer #main #workskin .preface div.children ul,
#outer #main #workskin .preface div.associations ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main #workskin .preface div.series li,
#outer #main #workskin .preface div.series span,
#outer #main #workskin .preface div.children li,
#outer #main #workskin .preface div.children span,
#outer #main #workskin .preface div.associations li {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.82em !important;
  line-height: 1.9 !important;
  color: rgba(223, 228, 236, 0.7) !important;
}

#outer #main #workskin .preface div.series a,
#outer #main #workskin .preface div.children a,
#outer #main #workskin .preface span.series a {
  color: #FF5A1F !important;
}

#workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#workskin div.userstuff.module > p:first-of-type:first-letter {
  float: none;
  margin: 0 0.25em 0 0;
  padding: 0 0.3em;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace;
  font-size: 1em;
  line-height: inherit;
  font-weight: 700;
  background: #FF5A1F;
  color: #0B0C0E;
  border: none;
}

#outer #main #workskin .userstuff.module,
#outer #main #workskin div.userstuff.module,
#outer #main #workskin .userstuff[role="article"],
#outer #main #workskin .chapter .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main #workskin h3.landmark.heading {
  font-size: 0 !important;
  height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  opacity: 0 !important;
}

#outer #main #feedback,
#outer #main .feedback,
#outer #main #comments_placeholder,
#outer #main #add_comment,
#outer #main #add_comment_placeholder,
#outer #main .comment_form,
#outer #main .commentbox,
#feedback,
#feedback div,
#comments_placeholder,
#add_comment,
#add_comment_placeholder {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main #feedback,
#outer #main .feedback {
  box-sizing: border-box !important;
  max-width: 42em !important;
  margin: 3.6em auto 0 !important;
  clear: both !important;
}

#outer #main .feedback > ul.actions,
#outer #main #feedback > ul.actions {
  justify-content: center !important;
  margin: 0 0 1em !important;
}

#outer #main #kudos {
  margin: 0 !important;
}

#outer #main p.kudos,
#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 2.4em 0 !important;
  padding: 1.4em 0 !important;
  color: rgba(223, 228, 236, 0.6) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.8em !important;
  line-height: 2 !important;
  text-align: left !important;
}

#outer #main p.kudos:before,
#outer #main #feedback p.kudos:before,
#outer #main .feedback p.kudos:before {
  content: "■ ACKNOWLEDGED" !important;
  display: block !important;
  margin-bottom: 0.8em !important;
  color: #FF5A1F !important;
  font-size: 0.8em !important;
  letter-spacing: 0.3em !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander,
#outer #main .kudos_collapser {
  color: rgba(223, 228, 236, 0.8) !important;
  background: none !important;
  border: none !important;
  padding: 0 !important;
  font: inherit !important;
  cursor: pointer !important;
}

#outer #main p.kudos a:hover,
#outer #main .kudos_expander:hover {
  color: #FF5A1F !important;
  text-decoration: underline !important;
}

#outer #main #kudos_message,
#outer #main .kudos_notice,
#outer #main .kudos_error {
  margin: 0.6em 0 !important;
}

#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main .comment.form,
#outer #main form.new_comment,
#outer #main form.comment,
#outer #main .inbox .comment {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment fieldset,
#outer #main form.new_comment fieldset,
#outer #main .comment_form fieldset,
#outer #main .dynamic fieldset,
#outer #main form.new_comment:has(input[value="inbox"]) fieldset {
  display: block !important;
  background: transparent !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
  padding: 1.5em 1.7em !important;
  margin: 0 0 1.4em !important;
}

#outer #main .post.comment fieldset dl,
#outer #main .post.comment dl,
#outer #main .post.comment dt,
#outer #main .post.comment dd {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .post.comment dd {
  margin: 0 0 0.8em !important;
}

#outer #main .post.comment dt {
  padding: 0.6em 0 0.25em !important;
}

#outer #main .post.comment h4.heading,
#outer #main .post.comment > form > fieldset > h4.heading {
  display: block !important;
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.7em !important;
  font-weight: 400 !important;
  color: rgba(223, 228, 236, 0.5) !important;
}

#outer #main .post.comment h4.heading .byline,
#outer #main .post.comment h4.heading a {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-size: 1.1em !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  color: #FF5A1F !important;
}

#outer #main .post.comment h4.heading select {
  display: inline-block !important;
  width: auto !important;
  margin: 0 0.4em !important;
  font-size: 1em !important;
  padding: 0.25em 2em 0.25em 0.8em !important;
}

#outer #main .post.comment p,
#outer #main .post.comment p.footnote {
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0.3em 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}

#outer #main .post.comment p.footnote {
  margin: 0 0 0.4em !important;
  font-size: 0.7em !important;
}

#outer #main .post.comment textarea,
#outer #main .comment_form textarea,
#outer #main textarea.comment_form {
  display: block !important;
  width: 100% !important;
  min-height: 9em !important;
  margin: 0.4em 0 0 !important;
}

#outer #main .post.comment input[type="text"],
#outer #main .post.comment input[type="email"] {
  width: 100% !important;
  max-width: 24em !important;
}

#outer #main .post.comment p.character_counter,
#outer #main .comment .character_counter {
  float: none !important;
  clear: both !important;
  margin: 0.3em 0 0 !important;
  text-align: right !important;
}

#outer #main .post.comment p.submit,
#outer #main .post.comment p.submit.actions,
#outer #main form.new_comment p.submit,
#outer #main form.new_comment p.submit.actions,
#outer #main .comment_form p.submit {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: flex-end !important;
  align-items: center !important;
  column-gap: 0.35em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0.8em 0 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment p.submit a,
#outer #main .post.comment p.submit a#comment_cancel,
#outer #main .post.comment p.submit a.cancel {
  display: inline-block !important;
  border: 1px solid rgba(198, 208, 224, 0.2) !important;
  border-radius: 0 !important;
  color: rgba(223, 228, 236, 0.5) !important;
  font-size: 0.68em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  padding: 0.6em 1.15em !important;
  cursor: pointer !important;
}

#outer #main .post.comment p.submit a:hover {
  color: #DFE4EC !important;
  border-color: rgba(198, 208, 224, 0.5) !important;
  text-decoration: none !important;
}

#outer #main .post.comment p.notice {
  margin: 0 0 0.8em !important;
}

#outer #main ol.thread,
#outer #main ul.thread,
#outer #main .thread,
#outer #main .thread li,
#outer #main .thread .even,
#outer #main .thread .odd {
  background: transparent !important;
  background-image: none !important;
  list-style: none !important;
}

#outer #main ol.thread,
#outer #main ul.thread {
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  margin: 0 0 0 1.4em !important;
  padding: 0 0 0 1em !important;
  border-left: 1px solid rgba(198, 208, 224, 0.09) !important;
}

#outer #main ol.thread > li:not(.comment),
#outer #main ul.thread > li:not(.comment) {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment {
  display: block !important;
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.1) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.7em 0 1.7em 34px !important;
  margin: 0 !important;
  overflow: visible !important;
}

#outer #main li.comment:before {
  content: "" !important;
  position: absolute !important;
  left: 4px !important;
  top: 2.1em !important;
  width: 8px !important;
  height: 8px !important;
  background: rgba(198, 208, 224, 0.26) !important;
  border: none !important;
  transition: background 0.2s ease !important;
}

#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}

#outer #main li.comment:hover:before,
#outer #main li.comment.unread:before,
#outer #main .inbox li.unread:before {
  background: #FF5A1F !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment h4.heading.byline,
#outer #main li.comment .byline {
  display: block !important;
  clear: none !important;
  float: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 0 0.7rem 0 !important;
  color: #FF5A1F !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-style: normal !important;
  font-size: 0.8em !important;
  font-weight: 400 !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  line-height: 1.5 !important;
}

#outer #main li.comment > h4.heading.byline,
#outer #main li.comment > h4.byline {
  box-sizing: border-box !important;
  min-height: 48px !important;
  padding: 0.35em 0 0 64px !important;
  margin: 0 0 1.1rem 0 !important;
}

#outer #main li.comment > div.icon {
  position: absolute !important;
  top: 1.7em !important;
  left: 34px !important;
  float: none !important;
  margin: 0 !important;
}

#outer #main li.comment > blockquote.userstuff {
  min-height: 0 !important;
}

#outer #main li.comment:has(> div.icon):before {
  top: 1.7em !important;
  margin-top: 20px !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: #FF5A1F !important;
  border: none !important;
}

#outer #main li.comment .byline a:hover {
  color: #FF8351 !important;
}

#outer #main li.comment .byline .parent,
#outer #main li.comment .byline .parent a {
  color: rgba(223, 228, 236, 0.5) !important;
}

#outer #main li.comment .byline .unreviewed,
#outer #main li.comment .byline .status {
  color: rgba(223, 228, 236, 0.45) !important;
  font-style: normal !important;
  font-size: 0.85em !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main li.comment p.edited,
#outer #main .comment h4.byline .posted {
  display: block !important;
  float: none !important;
  clear: both !important;
  position: static !important;
  transform: none !important;
  width: auto !important;
  margin: 0.3rem 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
  color: rgba(223, 228, 236, 0.3) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
  font-size: 0.64em !important;
  font-style: normal !important;
  line-height: 1.5 !important;
}

#outer #main li.comment p.edited {
  clear: both !important;
  margin-top: 0.6rem !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  float: left !important;
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  margin: 0 1rem 0.5rem 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  overflow: hidden !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  border: none !important;
  border-radius: 0 !important;
}

#outer #main li.comment .icon .anonymous,
#outer #main li.comment .icon .visitor,
#outer #main li.comment .icon span.icon {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  border-radius: 0 !important;
  background: rgba(198, 208, 224, 0.06) !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  overflow: hidden !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", system-ui, sans-serif !important;
  font-style: normal !important;
  color: rgba(223, 228, 236, 0.82) !important;
  font-size: 0.92em !important;
  line-height: 1.9 !important;
}

#outer #main li.comment blockquote.userstuff p {
  margin: 0 0 1.4em !important;
}

#outer #main li.comment blockquote.userstuff p:last-child {
  margin-bottom: 0 !important;
}

#outer #main li.comment .userstuff blockquote {
  margin: 0.8em 0 !important;
  padding-left: 1.2em !important;
  overflow: visible !important;
}

#outer #main li.comment > p,
#outer #main li.comment p.message,
#outer #main li.comment p.email,
#outer #main li.comment p.ip {
  clear: both !important;
  color: rgba(223, 228, 236, 0.5) !important;
  font-size: 0.78em !important;
}

#outer #main li.comment .actions,
#outer #main li.comment > ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  clear: both !important;
  margin: 1.1rem 0 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main li.comment ul.actions label,
#outer #main .inbox ul.actions label,
#outer #main ol.comment.index ul.actions label {
  display: inline-flex !important;
  align-items: center !important;
  column-gap: 0.5em !important;
  cursor: pointer !important;
}

#outer #main li.comment ul.actions label input[type="checkbox"],
#outer #main .inbox ul.actions label input[type="checkbox"] {
  width: 12px !important;
  height: 12px !important;
  min-width: 12px !important;
  margin: 0 !important;
  border-radius: 0 !important;
}

#outer #main li.comment ul.actions label:hover input[type="checkbox"] {
  border-color: #0B0C0E !important;
}

#outer #main div.comment,
#outer #main .inbox li {
  overflow: visible !important;
}

#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main .dynamic .toggled,
#outer #main .toggled form,
#outer #main .toggled {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main #reply-to-comment,
#outer #main .dynamic:not(.hidden) {
  clear: both !important;
}

#outer #main #comments_placeholder .pagination {
  margin: 1.4em auto !important;
}

#outer #main.filtered .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters,
#outer #main .filters {
  box-sizing: border-box !important;
  font-size: 0.92em !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-left: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.4em 0 0.4em 1.4em !important;
  color: #DFE4EC !important;
}

form.filters {
  margin-top: 1.2em;
}

#outer #main form.filters.filtering,
#outer #main .filtering form.filters,
#outer #main .filtering .filters {
  background: #121418 !important;
  border-left: 1px solid rgba(198, 208, 224, 0.26) !important;
  box-shadow: 0 0 60px rgba(0, 0, 0, 0.7) !important;
  padding: 1em 1.2em 1.4em !important;
}

.inbox {
  float: left;
  clear: left;
  box-sizing: border-box;
}

.heading,
.filters .expander,
.filters ul,
.filters li,
.filters ul.actions,
#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters h3,
#outer #main .filters h4,
#outer #main .filters h5,
#outer #main .filters p,
#outer #main .filters li,
#outer #main .filters ul,
#outer #main .filters a,
#outer #main .filters fieldset,
#outer #main #work-filters dt,
#outer #main #work-filters dd,
#outer #main #work-filters li,
#outer #main #work-filters ul,
#outer #main #work-filters a,
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd,
#outer #main #bookmark-filters li,
#outer #main #bookmark-filters ul,
#outer #main #bookmark-filters a {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

.filters,
.filters .heading,
.filters legend,
.filters label,
#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters li,
#outer #main .filters a {
  color: #DFE4EC !important;
}

#outer #main .filters dl,
#outer #main #work-filters dl,
#outer #main #bookmark-filters dl,
#outer #main #inbox-filters dl {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .filters dl dt,
#outer #main .filters dl dd,
#outer #main #work-filters dl dt,
#outer #main #work-filters dl dd,
#outer #main #bookmark-filters dl dt,
#outer #main #bookmark-filters dl dd,
#outer #main #inbox-filters dl dt,
#outer #main #inbox-filters dl dd {
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .filters fieldset,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main .filters .submit,
#outer #main .filters dd.submit.actions,
#outer #main #work-filters .submit.actions {
  margin: 0 0 1.2em !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main .filters .submit input,
#outer #main .filters input[type="submit"] {
  width: 100% !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0.7em 1em !important;
  text-align: center !important;
  white-space: normal !important;
}

#outer #main #inbox-filters dl > dt,
#outer #main .filters dt.sort,
#outer #main .filters dd.sort,
#outer #main .filters dt.search,
#outer #main .filters dt.autocomplete,
#outer #main .filters dt.language,
#outer #main .filters dt.bookmarker,
#outer #main .filters .range dt {
  padding: 0.6em 0 0.25em !important;
  border: none !important;
  color: rgba(223, 228, 236, 0.5) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
}

#outer #main .filters dt.sort label,
#outer #main .filters dt.search label,
#outer #main .filters dt.autocomplete label,
#outer #main .filters dt.language label,
#outer #main .filters .range dt label {
  font-size: 1em !important;
  color: rgba(223, 228, 236, 0.5) !important;
}

#outer #main .filters dt.heading,
#outer #main #work-filters dt.heading,
#outer #main #bookmark-filters dt.heading {
  margin: 1.8em 0 0.4em !important;
  padding: 0 0 0.35em !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.13) !important;
}

#outer #main .filters .sort + .heading {
  margin-top: 1.4em !important;
}

#outer #main .filters .heading h4,
#outer #main .filters h4.heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  display: inline !important;
  font-family: Bahnschrift, "DIN Alternate", "Avenir Next Condensed", sans-serif !important;
  font-size: 1.05em !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.12em !important;
  color: #DFE4EC !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .filters .filter-toggle,
#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle,
#outer #main #bookmark-filters dt.filter-toggle {
  margin: 0.2em 0 0 !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.7) !important;
}

#outer #main .filters .filter-toggle .landmark {
  display: inline !important;
  font-size: 0 !important;
}

#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main .expander {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0.5em 0 0.5em 1.2em !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  position: relative !important;
  color: rgba(223, 228, 236, 0.7) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 1em !important;
  font-weight: 400 !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  white-space: normal !important;
  cursor: pointer !important;
}

#outer #main .filters .expander:before,
#outer #main #work-filters .expander:before {
  content: "+" !important;
  position: absolute !important;
  left: 0 !important;
  top: 0.45em !important;
  color: #FF5A1F !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 1.05em !important;
  line-height: 1.4 !important;
}

#outer #main .filters .expanded .expander:before,
#outer #main #work-filters .expanded .expander:before {
  content: "−" !important;
}

#outer #main .filters .expander:hover,
#outer #main .filters .expander:focus {
  color: #FF5A1F !important;
  background: none !important;
  outline: none !important;
}

#outer #main .filters .expandable,
#outer #main .filters dd.expandable,
#outer #main .filters .group dd.autocomplete,
#outer #main .filters dd.tags {
  margin: 0 0 0.4em !important;
  padding: 0 0 0 1.2em !important;
}

#outer #main .filters .expandable ul,
#outer #main #work-filters .expandable ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .filters li,
#outer #main #work-filters li,
#outer #main #inbox-filters li {
  display: block !important;
  margin: 0 0 0.25em !important;
  padding: 0 !important;
  line-height: 1.5 !important;
}

#outer #main .filters input[type="radio"],
#outer #main .filters input[type="checkbox"],
#outer #main #inbox-filters input[type="radio"],
#outer #main #inbox-filters input[type="checkbox"] {
  position: relative !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
  width: 13px !important;
  height: 13px !important;
  min-width: 13px !important;
  margin: 0 0.5em 0 0 !important;
  vertical-align: text-bottom !important;
  border-radius: 0 !important;
}

#outer #main .filters input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main .filters .indicator,
#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label {
  display: inline !important;
  padding: 0 !important;
  margin: 0 !important;
  color: rgba(223, 228, 236, 0.75) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.8em !important;
  letter-spacing: 0.02em !important;
  cursor: pointer !important;
}

#outer #main .filters input:checked + .indicator + span,
#outer #main .filters input:checked ~ span,
#outer #main #inbox-filters input:checked ~ span {
  color: #FF5A1F !important;
  font-weight: 400 !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count {
  margin-left: 0.3em !important;
  font-size: 0.85em !important;
  color: rgba(223, 228, 236, 0.3) !important;
}

#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters input[type="text"],
#outer #main .filters select {
  width: 100% !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  font-size: 0.85em !important;
}

#outer #main .filters .range dd,
#outer #main .filters .more dd.search,
#outer #main .filters .more dt.search {
  margin: 0 0 0.4em !important;
}

#outer #main .filters .warning {
  font-weight: 400 !important;
}

#outer #main .filters .symbol.question,
#outer #main .filters a.question {
  margin-left: 0.4em !important;
  font-size: 0.7em !important;
  vertical-align: middle !important;
}

#outer #main .filters #work-filters,
#outer #main .filters #bookmark-filters,
#outer #main .filters form,
#outer #main.filtered .filters form {
  float: none !important;
  width: auto !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main.inbox-show form.inbox,
#outer #main.inbox-show #inbox-form {
  margin-top: 1.2em !important;
}

#outer #main.inbox-show #reply-to-comment,
#outer #main.inbox-show .dynamic {
  clear: both !important;
}

#outer #main.inbox-show form.inbox fieldset.comments {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main.inbox-show ol.comment.index {
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main fieldset.actions,
#outer #main form.inbox fieldset.actions {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.09) !important;
  margin: 1em 0 !important;
  padding: 0.9em 0 0 !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.3em !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 0 0.3em !important;
  padding: 0 !important;
}

#outer #main fieldset.actions legend,
#outer #main form.inbox fieldset.actions legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  opacity: 0 !important;
}

#outer #main fieldset.actions a,
#outer #main fieldset.actions a.check_all,
#outer #main fieldset.actions a.check_none {
  display: inline-block !important;
  border: 1px solid rgba(198, 208, 224, 0.2) !important;
  border-radius: 0 !important;
  color: rgba(223, 228, 236, 0.6) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.68em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  padding: 0.6em 1.15em !important;
  cursor: pointer !important;
}

#outer #main fieldset.actions a:hover {
  color: #DFE4EC !important;
  border-color: rgba(198, 208, 224, 0.5) !important;
  text-decoration: none !important;
}

#outer #main.stats-index > h3.heading:not(.landmark) {
  display: none !important;
}

#outer #main.stats-index > ul.navigation.actions {
  margin: -0.4em 0 1.1em !important;
}

#outer #main.stats-index ol.year.actions,
#outer #main.stats-index div.actions.module > ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.3em !important;
  margin: 0 0 1.6em !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main.stats-index ol.year.actions:before,
#outer #main.stats-index ul.view.actions:before {
  content: "Year" !important;
  display: block !important;
  margin: 0 0.9em 0.3em 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.62em !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.4) !important;
}

#outer #main.stats-index ul.view.actions:before {
  content: "View" !important;
}

#outer #main.stats-index ul.sorting.actions li h4.heading {
  display: block !important;
  margin: 0 0.9em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.62em !important;
  font-weight: 400 !important;
  letter-spacing: 0.22em !important;
  line-height: 1.4 !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.4) !important;
}

#outer #main.stats-index div.actions.module {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0 0 1.4em !important;
  padding: 1.1em 0 0 !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.13) !important;
  background: transparent !important;
}

#outer #main.stats-index div.actions.module > ul.actions {
  margin: 0 0 0.5em !important;
}

#outer #main.stats-index #stat_chart,
#outer #main #stat_chart.statistics.chart {
  display: block !important;
  position: relative !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  height: 22em !important;
  margin: 0 0 2rem !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: #121418 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
}

#outer #main #stat_chart svg > rect,
#outer #main #stat_chart svg rect[fill="#ffffff"] {
  fill: transparent !important;
}

#outer #main #stat_chart svg rect[height="1"] {
  fill: rgba(198, 208, 224, 0.1) !important;
}

#outer #main #stat_chart svg rect[height="1"][fill="#333333"] {
  fill: rgba(198, 208, 224, 0.42) !important;
}

#outer #main #stat_chart svg rect:not([height="1"]):not([fill="#ffffff"]):not([fill="none"]):not([fill-opacity="0"]) {
  fill: #FF5A1F !important;
}

#outer #main #stat_chart svg text {
  fill: rgba(223, 228, 236, 0.55) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.04em !important;
}

#outer #main #stat_chart svg text[font-weight="bold"] {
  fill: #DFE4EC !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
}

#outer #main #stat_chart svg > g:last-child path[fill="#ffffff"] {
  fill: #0B0C0E !important;
  stroke: rgba(255, 90, 31, 0.6) !important;
}

#outer #main #stat_chart svg > g:last-child path[fill="#cccccc"] {
  fill: #000000 !important;
}

#outer #main #stat_chart svg > g:last-child text {
  fill: #DFE4EC !important;
  font-size: 11px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main.stats-index dl.statistics {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 0 2rem !important;
  padding: 0.6em 2em !important;
  background: #121418 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
  overflow: visible !important;
}

#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dt.kudos {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  clear: none !important;
  overflow: visible !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 14px 1.5em 14px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
  background: transparent !important;
  color: rgba(223, 228, 236, 0.38) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.2em !important;
  font-size: 0.62em !important;
  font-weight: 400 !important;
  line-height: 1 !important;
  white-space: nowrap !important;
  opacity: 1 !important;
}

#outer #main.stats-index dl.statistics dd,
#outer #main.stats-index dl.statistics dd.kudos {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  clear: none !important;
  overflow: visible !important;
  width: auto !important;
  margin: 0 !important;
  padding: 14px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
  background: transparent !important;
  text-align: right !important;
  color: #FF5A1F !important;
  font-family: Bahnschrift, "DIN Alternate", "Avenir Next Condensed", sans-serif !important;
  font-weight: 700 !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  font-size: 1.6em !important;
  line-height: 1 !important;
}

#outer #main.stats-index dl.statistics dt:last-of-type,
#outer #main.stats-index dl.statistics dd:last-of-type {
  border-bottom: none !important;
}

#outer #main.stats-index > form,
#outer #main.stats-index > p {
  max-width: none !important;
  margin: 0 0 1.4em !important;
}

#outer #main.stats-index > form fieldset,
#outer #main.stats-index > form p {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.6em !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main.stats-index > form legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  opacity: 0 !important;
}

#outer #main.stats-index label,
#outer #main.stats-index form label {
  color: rgba(223, 228, 236, 0.5) !important;
  font-size: 0.72em !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index select,
#outer #main.stats-index form select {
  width: auto !important;
  min-width: 8em !important;
  font-size: 0.82em !important;
}

#outer #main.stats-index ul.statistics,
#outer #main.stats-index .index,
#outer #main.stats-index ul {
  border: none !important;
  box-shadow: none !important;
  background: transparent !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main.stats-index ul.statistics > li {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 0 2em !important;
}

#outer #main.stats-index .index li,
#outer #main.stats-index ul ul > li {
  box-sizing: border-box !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
  padding: 1rem 0 !important;
  margin: 0 !important;
  width: 100% !important;
  text-align: left !important;
  color: #DFE4EC !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5,
#outer #main.stats-index ul.statistics > li > h4,
#outer #main.stats-index ul.statistics > li > h5 {
  font-family: Bahnschrift, "DIN Alternate", "Avenir Next Condensed", sans-serif !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.1em !important;
  color: #DFE4EC !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main.stats-index ul.statistics > li > h4,
#outer #main.stats-index .index h4 {
  font-size: 1.35em !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.13) !important;
  padding-bottom: 0.3em !important;
  margin: 2rem 0 0.3rem !important;
}

#outer #main.stats-index ul.statistics > li > h5,
#outer #main.stats-index .index h5 {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.66em !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.4) !important;
  margin: 0 0 0.6rem !important;
}

#outer #main.stats-index .index li > dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  column-gap: 2em !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index .index li > dl > dt {
  flex: 1 1 16em !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: left !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.88em !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  color: rgba(223, 228, 236, 0.6) !important;
  opacity: 1 !important;
}

#outer #main.stats-index .index li > dl > dt a {
  color: #DFE4EC !important;
  font-size: 1em !important;
}

#outer #main.stats-index .index li > dl > dt a:hover {
  color: #FF5A1F !important;
}

#outer #main.stats-index .index li > dl > dd {
  flex: 0 1 auto !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: right !important;
  font-size: 1em !important;
  color: rgba(223, 228, 236, 0.6) !important;
}

#outer #main.stats-index dl.stats {
  float: none !important;
  clear: none !important;
  display: block !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats dt,
#outer #main.stats-index dl.stats dt.kudos {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 8.5px !important;
  color: rgba(223, 228, 236, 0.3) !important;
  margin: 0 0.3em 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index dl.stats dd.kudos {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  font-size: 11px !important;
  color: rgba(223, 228, 236, 0.6) !important;
  margin: 0 1.1em 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main.stats-index dl.stats dd.kudos {
  color: #FF5A1F !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 1.4em 0 0 0 !important;
  padding: 0.4em 2em !important;
  background: #121418 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
  overflow: visible !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  flex-wrap: wrap !important;
  column-gap: 0.5em !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 1.1em 1.5em 1.1em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
  background: transparent !important;
  color: rgba(223, 228, 236, 0.6) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.82em !important;
  text-align: left !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  overflow-wrap: anywhere !important;
  opacity: 1 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 1.1em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
  background: transparent !important;
}

#outer #main.subscriptions-index dl.subscription.index dt:last-of-type,
#outer #main.subscriptions-index dl.subscription.index dd:last-of-type {
  border-bottom: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #DFE4EC !important;
  text-decoration: none !important;
  font-size: 1.1em !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: rgba(223, 228, 236, 0.45) !important;
  font-style: normal !important;
  font-size: 1em !important;
}

#outer #main.subscriptions-index form.edit_subscription {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  font-size: 0.62em !important;
  white-space: nowrap !important;
}

#outer #main.works-navigate ol.chapter.index {
  list-style: none !important;
  margin: 1.2em 0 0 0 !important;
  padding: 0.4em 2em !important;
  background: #121418 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
  margin: 0 !important;
  padding: 0.95em 0 !important;
}

#outer #main.works-navigate ol.chapter.index li:last-child {
  border-bottom: none !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #DFE4EC !important;
  text-decoration: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.88em !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #FF5A1F !important;
  text-decoration: underline !important;
}

#outer #main.works-navigate .datetime {
  display: inline !important;
  position: static !important;
  transform: none !important;
  margin-left: 0.8em !important;
  color: rgba(223, 228, 236, 0.35) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.64em !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: flex-start !important;
  column-gap: 3em !important;
}

#outer #main .splash > .module {
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 0 2.5em 0 !important;
}

#outer #main .splash > .browse,
#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite {
  order: 1 !important;
  flex: 1 1 20em !important;
}

#outer #main .splash > .latest.messages,
#outer #main .splash > .messages,
#outer #main .splash > .module.messages {
  order: 2 !important;
  flex: 1 1 20em !important;
}

#outer #main .splash > .random,
#outer #main .splash > .random.readings,
#outer #main .splash > .readings {
  order: 3 !important;
  flex: 1 1 100% !important;
}

#outer #main .splash > .latest.news,
#outer #main .splash > div.news {
  order: 4 !important;
  flex: 2 1 24em !important;
  margin-top: 1.5em !important;
}

#outer #main .splash > .social {
  order: 5 !important;
  flex: 1 1 14em !important;
  margin-top: 1.5em !important;
}

#outer #main .splash .news ul.news,
#outer #main .splash ul.news.index {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  list-style: none !important;
}

#outer #main .splash .news li.post,
#outer #main .splash .news li.post:nth-of-type(odd),
#outer #main .splash .news li.post:nth-of-type(even) {
  display: block !important;
  position: relative !important;
  margin: 0 !important;
  padding: 1.1em 0 1.15em 1.6em !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
}

#outer #main .splash .news li.post:first-child {
  padding-top: 0.4em !important;
}

#outer #main .splash .news li.post:last-child {
  border-bottom: none !important;
}

#outer #main .splash .news li.post:before {
  content: "" !important;
  position: absolute !important;
  left: 1px !important;
  top: 1.65em !important;
  width: 6px !important;
  height: 6px !important;
  background: rgba(198, 208, 224, 0.26) !important;
  transition: background 0.15s ease !important;
}

#outer #main .splash .news li.post:first-child:before {
  top: 0.95em !important;
}

#outer #main .splash .news li.post:hover:before {
  background: #FF5A1F !important;
}

#outer #main .splash .news .header.module {
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  min-height: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .splash .news li.post h4.heading,
#outer #main .splash .news .header h4.heading {
  margin: 0 0 0.35em !important;
  padding: 0 !important;
  border: none !important;
  font-family: Bahnschrift, "DIN Alternate", "DIN Condensed", "Avenir Next Condensed", "Arial Narrow", sans-serif !important;
  font-size: 1.05em !important;
  font-weight: 700 !important;
  line-height: 1.3 !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
}

#outer #main .splash .news li.post h4.heading a {
  font-family: inherit !important;
  font-size: 1em !important;
  letter-spacing: inherit !important;
  color: #DFE4EC !important;
}

#outer #main .splash .news li.post h4.heading a:hover {
  color: #FF5A1F !important;
}

#outer #main .splash .news p.meta {
  margin: 0 0 0.7em !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.66em !important;
  letter-spacing: 0.16em !important;
  line-height: 1.7 !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.4) !important;
}

#outer #main .splash .news p.meta span {
  font-family: inherit !important;
  color: inherit !important;
}

#outer #main .splash .news p.meta .published {
  margin-right: 1.4em !important;
}

#outer #main .splash .news p.meta .comments a {
  font-size: 1em !important;
  color: #FF5A1F !important;
}

#outer #main .splash .news blockquote.userstuff,
#outer #main .splash .news blockquote.userstuff p {
  float: none !important;
  width: auto !important;
  max-width: 40em !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", system-ui, sans-serif !important;
  font-size: 14px !important;
  line-height: 1.75 !important;
  color: rgba(223, 228, 236, 0.66) !important;
}

#outer #main .splash .news p.jump {
  margin: 0.6em 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main .splash .news p.jump a {
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.66em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: #FF5A1F !important;
}

#outer #main .splash .news p.jump a:after {
  content: " →" !important;
}

#outer #main .splash .news p.jump a:hover {
  color: #FF8351 !important;
}

#outer #main .splash .social p.note {
  margin: 0 0 1.2em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", system-ui, sans-serif !important;
  font-size: 14px !important;
  line-height: 1.75 !important;
  color: rgba(223, 228, 236, 0.66) !important;
}

#outer #main .splash .social p.note a {
  color: #DFE4EC !important;
  text-decoration: underline !important;
  text-decoration-color: rgba(255, 90, 31, 0.55) !important;
  text-underline-offset: 0.18em !important;
}

#outer #main .splash .social p.note a:hover {
  color: #FF5A1F !important;
}

#outer #main .splash .social ul {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  list-style: none !important;
  text-align: left !important;
}

#outer #main .splash .social li,
#outer #main .splash .social li:nth-of-type(odd),
#outer #main .splash .social li:nth-of-type(even) {
  display: block !important;
  margin: 0 0 0.5em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .splash .social a.resp-sharing-button__link {
  display: block !important;
  font-size: 1em !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  text-decoration: none !important;
}

#outer #main .splash .social .resp-sharing-button,
#outer #main .splash .social .resp-sharing-button--bluesky,
#outer #main .splash .social .resp-sharing-button--tumblr {
  display: flex !important;
  align-items: center !important;
  column-gap: 0.9em !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0.75em 1em !important;
  background: transparent !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  color: rgba(223, 228, 236, 0.74) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.68em !important;
  letter-spacing: 0.12em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  overflow-wrap: anywhere !important;
  transition: background 0.15s ease, color 0.15s ease, border-color 0.15s ease !important;
}

#outer #main .splash .social .resp-sharing-button__icon {
  display: block !important;
  flex: none !important;
  margin: 0 !important;
  line-height: 0 !important;
  fill: #FF5A1F !important;
  stroke: none !important;
}

#outer #main .splash .social .resp-sharing-button__icon svg {
  display: block !important;
  width: 16px !important;
  height: 16px !important;
  margin: 0 !important;
}

#outer #main .splash .social a:hover .resp-sharing-button,
#outer #main .splash .social a:focus .resp-sharing-button {
  background: #FF5A1F !important;
  border-color: #FF5A1F !important;
  color: #0B0C0E !important;
}

#outer #main .splash .social a:hover .resp-sharing-button__icon,
#outer #main .splash .social a:focus .resp-sharing-button__icon {
  fill: #0B0C0E !important;
}

#outer #main .splash .readings .user.module h4.viewed.heading,
#outer #main .splash .reading .user.module h4.viewed {
  margin: 0 0 0.5em !important;
  padding: 0 !important;
  border: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.12em !important;
  line-height: 2 !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.45) !important;
}

#outer #main .splash .readings .user.module h4.viewed span {
  color: rgba(223, 228, 236, 0.7) !important;
}

#outer #main .splash .module,
#outer #main.home .module {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .splash .module .heading,
#outer #main.home .module h3.heading,
#outer #main.home .module h4.heading {
  font-family: Bahnschrift, "DIN Alternate", "Avenir Next Condensed", sans-serif !important;
  font-size: 1.1em !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
  color: #DFE4EC !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.13) !important;
  padding: 0 0 0.35em !important;
  margin: 0 0 0.8em !important;
}

#outer #main .splash .favorite li a,
#outer #main .splash li a {
  background: transparent !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.85em !important;
  color: #DFE4EC !important;
}

#outer #main .splash .favorite li a:hover {
  color: #FF5A1F !important;
}

#outer #main.home .browse ul {
  display: grid !important;
  grid-template-columns: 1fr !important;
  margin: 0 !important;
  padding: 0 2em !important;
  list-style: none !important;
  background: #121418 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
}

#outer #main.home .browse li {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
}

#outer #main.home .browse li:last-child {
  border-bottom: none !important;
}

#outer #main.home .browse li a {
  display: block !important;
  position: relative !important;
  padding: 1.05em 0 1.05em 3.4em !important;
  background: none !important;
  color: #DFE4EC !important;
  text-decoration: none !important;
  font-family: Bahnschrift, "DIN Alternate", "Avenir Next Condensed", sans-serif !important;
  font-size: 17px !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.08em !important;
  line-height: 1.25 !important;
}

#outer #main.home .browse li a:before {
  position: absolute !important;
  left: 0 !important;
  top: 22px !important;
  color: #FF5A1F !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 10px !important;
  letter-spacing: 0.2em !important;
  line-height: 1 !important;
}

#outer #main.home .browse li:nth-child(1) a:before {
  content: "01" !important;
}

#outer #main.home .browse li:nth-child(2) a:before {
  content: "02" !important;
}

#outer #main.home .browse li:nth-child(3) a:before {
  content: "03" !important;
}

#outer #main.home .browse li:nth-child(4) a:before {
  content: "04" !important;
}

#outer #main.home .browse li:nth-child(5) a:before {
  content: "05" !important;
}

#outer #main.home .browse li:nth-child(6) a:before {
  content: "06" !important;
}

#outer #main.home .browse li:nth-child(7) a:before {
  content: "07" !important;
}

#outer #main.home .browse li:nth-child(8) a:before {
  content: "08" !important;
}

#outer #main.home .browse li:nth-child(9) a:before {
  content: "09" !important;
}

#outer #main.home .browse li:nth-child(10) a:before {
  content: "10" !important;
}

#outer #main.home .browse li:nth-child(11) a:before {
  content: "11" !important;
}

#outer #main.home .browse li:nth-child(12) a:before {
  content: "12" !important;
}

#outer #main.home .browse li a:hover {
  color: #FF5A1F !important;
  text-decoration: none !important;
}

#outer #main.home .browse p {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", system-ui, sans-serif !important;
  color: rgba(223, 228, 236, 0.62) !important;
  max-width: 34em !important;
  margin: 0 0 2.2em 0 !important;
}

#outer #main .skins .icon,
#outer #main .skins p.icon,
#outer #main li.skin .icon,
#outer #main li.skin p.icon,
#outer #main .skin .icon img,
#outer #main .skins .icon img {
  display: none !important;
}

#outer #main table,
#outer #main table.index {
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
  border-collapse: separate !important;
  border-spacing: 0 !important;
  color: #DFE4EC !important;
  width: 100% !important;
  margin: 1em 0 1.6em !important;
  overflow: hidden !important;
}

#outer #main caption {
  text-align: left !important;
  padding: 0 0 0.5em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.7em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.45) !important;
}

#outer #main thead,
#outer #main tfoot {
  border: none !important;
}

#outer #main th,
#outer #main thead td,
#outer #main col.name,
th,
thead td {
  background: rgba(198, 208, 224, 0.04) !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.13) !important;
  padding: 0.7em 1em !important;
  color: rgba(223, 228, 236, 0.45) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.68em !important;
  font-weight: 400 !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  text-align: left !important;
}

#outer #main td,
td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.07) !important;
  padding: 0.7em 1em !important;
  color: #DFE4EC !important;
  font-size: 0.85em !important;
  vertical-align: middle !important;
}

#outer #main tbody tr:last-child td {
  border-bottom: none !important;
}

#outer #main tbody tr:hover td {
  background: rgba(198, 208, 224, 0.03) !important;
}

#outer #main tfoot td {
  border-top: 1px solid rgba(198, 208, 224, 0.13) !important;
}

#outer #main td .actions,
#outer #main th .actions,
#outer #main td ul.actions {
  margin: 0 !important;
}

#outer .flash,
#outer #main .notice,
#outer #main .caution,
#outer #main .error,
#outer #main .comment_notice,
#outer #main .kudos_notice,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main .alert.flash,
#outer #main .flash.notice,
#outer #main .flash.caution,
#outer #main .flash.error,
#outer #main div.error,
#outer #main form .notice,
#outer .system.messages,
.notice,
.comment_notice,
.kudos_notice,
.flash.notice {
  background: rgba(255, 90, 31, 0.07) !important;
  background-image: none !important;
  color: #DFE4EC !important;
  border: none !important;
  border-left: 3px solid #FF5A1F !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.9em 1.3em !important;
  margin: 0 0 1.2em !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.8em !important;
  line-height: 1.7 !important;
}

#outer #main .caution,
#outer #main .flash.caution,
.caution,
.flash.caution {
  background: rgba(255, 90, 31, 0.11) !important;
  color: #FF8351 !important;
}

#outer .flash.error,
#outer .flash.alert,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main .alert.flash,
.error,
.comment_error,
.kudos_error,
.flash.error,
.flash.alert {
  background: rgba(255, 59, 48, 0.1) !important;
  border-left-color: #FF3B30 !important;
  color: #DFE4EC !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #FF5A1F !important;
  text-decoration: underline !important;
}

#outer #main .error ul,
#outer #main .error li,
#outer .flash ul,
#outer .flash li {
  background: transparent !important;
  border: none !important;
  color: inherit !important;
}

#outer #main .flash .submit.actions {
  text-align: left !important;
  margin: 0.6em 0 0 !important;
}

#outer #main ul.notes {
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #DFE4EC !important;
  margin: 1em 0 !important;
  padding: 1.25em 1.75em !important;
  list-style: none !important;
}

#outer #main ul.notes li,
#outer #main ul.notes li a {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #DFE4EC !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.82em !important;
  line-height: 1.8 !important;
}

#outer #main ul.notes li a {
  color: #FF5A1F !important;
}

#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content,
#modal .content {
  background: #121418 !important;
  background-image: none !important;
  color: #DFE4EC !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  border-radius: 0 !important;
  box-shadow: 0 30px 60px -30px rgba(0, 0, 0, 0.95) !important;
}

#modal .heading,
#outer #tos_prompt .heading,
#modal h2,
#modal h3 {
  color: #DFE4EC !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.13) !important;
  padding-bottom: 0.4em !important;
}

#outer #tos_prompt a,
#modal a {
  color: #FF5A1F !important;
  text-decoration: underline !important;
}

#modal .actions,
#modal ul.actions,
#modal p.actions {
  background: transparent !important;
  border: none !important;
}

#modal .action,
#modal .actions a,
#modal .actions input,
#modal button {
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(255, 90, 31, 0.4) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #FF5A1F !important;
  text-transform: uppercase !important;
  letter-spacing: 0.18em !important;
  font-size: 0.72em !important;
  padding: 0.55em 1.2em !important;
}

#modal .action:hover,
#modal .actions a:hover,
#modal button:hover {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
}

#outer .symbol.question,
#outer span.symbol.question,
#outer .symbol.question a,
#outer a.question,
#outer a.help.symbol.question,
#outer span.question {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  text-decoration: none !important;
  color: rgba(255, 90, 31, 0.7) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  vertical-align: middle !important;
}

#outer .symbol.question span,
#outer a.question span,
#outer .symbol span {
  display: inline-block !important;
  box-sizing: border-box !important;
  min-width: 1.5em !important;
  height: 1.5em !important;
  border: 1px solid rgba(255, 90, 31, 0.45) !important;
  border-radius: 0 !important;
  background: transparent !important;
  background-image: none !important;
  color: #FF5A1F !important;
  font-size: 0.7em !important;
  line-height: 1.4em !important;
  text-align: center !important;
  padding: 0 0.3em !important;
}

#outer a.question:hover span,
#outer .symbol.question a:hover span {
  background: #FF5A1F !important;
  color: #0B0C0E !important;
  border-color: #FF5A1F !important;
}

#outer .blurb .symbol.question span,
#outer .required-tags .symbol.question span {
  border: none !important;
  min-width: 0 !important;
  height: auto !important;
  padding: 0 !important;
}

#outer .symbol img,
#outer .symbol.question a img,
#outer span.question img,
img[src*="lockblue"],
img[src*="lockred"] {
  filter: brightness(0) invert(88%) !important;
}

#outer #main a.rss .symbol,
#outer #main a.rss span.symbol {
  display: none !important;
}

#footer,
#footer.region {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  color: rgba(223, 228, 236, 0.38) !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.13) !important;
  box-shadow: none !important;
  opacity: 0.72;
  padding: 3.5em 2.5em !important;
  margin: 2em 0 0 !important;
}

#footer:hover,
#footer:focus-within {
  opacity: 1;
}

#footer .landmark,
#footer h3.landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  font-size: 0 !important;
}

#footer > ul,
#footer ul.navigation,
#footer > ul.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 3em !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  max-width: 64em !important;
  margin: 0 auto !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  list-style: none !important;
}

#footer li.module,
#footer ul.navigation > li {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  flex: 1 1 11em !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 0 2em !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#footer .heading,
#footer h3.heading,
#footer h4.heading {
  display: block !important;
  color: #FF5A1F !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  text-transform: uppercase !important;
  letter-spacing: 0.24em !important;
  font-size: 0.6em !important;
  font-weight: 400 !important;
  margin: 0 0 1em 0 !important;
  padding: 0 0 0.6em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.13) !important;
  background: transparent !important;
}

#footer ul.menu {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  list-style: none !important;
}

#footer li,
#footer ul.menu li {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  color: rgba(223, 228, 236, 0.38) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 0.72em !important;
  line-height: 2 !important;
  letter-spacing: 0.04em !important;
}

#footer a,
#footer a:link,
#footer a:visited,
#footer .menu a,
#footer .menu li button,
#footer ul li form.button_to button {
  display: inline !important;
  text-decoration: none !important;
  border: none !important;
  background: none !important;
  background-image: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 !important;
  color: rgba(223, 228, 236, 0.38) !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 1em !important;
  font-weight: 400 !important;
  line-height: 2 !important;
  text-transform: none !important;
  letter-spacing: 0.04em !important;
  cursor: pointer !important;
}

#footer ul li form.button_to button {
  font-size: 1em !important;
}

#footer a:hover,
#footer .menu li button:hover {
  background: transparent !important;
  color: #FF5A1F !important;
  text-decoration: none !important;
}

#footer .menu li form.button_to,
#footer ul li form.button_to {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
}

#outer .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions a.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation.actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .expandable.secondary.hidden:not([style*="display"]),
#outer #main .navigation.actions .secondary.hidden:not([style*="display"]),
#outer #main button.hidden:not([style*="display"]),
#outer #dashboard .hidden:not([style*="display"]),
#outer #dashboard .secondary.hidden:not([style*="display"]),
#header .hidden:not([style*="display"]),
#outer #main .hideme,
#outer #main .expandable.secondary[style*="display: none"],
#outer #main .expandable.secondary[style*="display:none"],
#outer #main ul.actions[style*="display: none"],
#outer #main ul.actions[style*="display:none"],
#outer #main ul.actions li[style*="display: none"],
#outer #main ul.actions li[style*="display:none"],
#outer #main .actions a[style*="display: none"],
#outer #main .actions a[style*="display:none"],
#outer #main div[style*="display: none"],
#outer #main div[style*="display:none"],
#outer #main p[style*="display: none"],
#outer #main p[style*="display:none"],
#outer #main li[style*="display: none"],
#outer #main li[style*="display:none"],
#outer #main ul[style*="display: none"],
#outer #main ul[style*="display:none"],
#outer #main dl[style*="display: none"],
#outer #main dl[style*="display:none"],
#outer #main fieldset[style*="display: none"],
#outer #main fieldset[style*="display:none"],
#outer #main span[style*="display: none"],
#outer #main span[style*="display:none"],
#outer #main a[style*="display: none"],
#outer #main a[style*="display:none"] {
  display: none !important;
}

#outer #main .landmark:not(.notice):not(dt):not(dd),
#outer #main h2.landmark,
#outer #main h3.landmark,
#outer #main h4.landmark,
#outer #main h5.landmark,
#outer #main h6.landmark,
#outer #main ul.landmark,
#outer #main .index .heading.landmark {
  display: block !important;
  font-size: 0 !important;
  line-height: 0 !important;
  height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  color: transparent !important;
  opacity: 0 !important;
  overflow: hidden !important;
  clear: both !important;
}

#outer #main span.landmark,
#outer #main label.landmark,
#outer #main a.landmark {
  display: inline !important;
  height: auto !important;
  overflow: visible !important;
}

#outer #main .own,
#outer #main .draft,
#outer #main .unread,
#outer #main .child,
#outer #main .unwrangled,
#outer #main .unreviewed,
#outer #main li.unread,
#outer #main span.unread,
#outer #dashboard.own,
#outer #main .bookmark .own {
  opacity: 1 !important;
}

#outer #main li.blurb.draft,
#outer #main li.draft,
#outer #main li.comment.unread,
#outer #main .inbox li.unread {
  background: transparent !important;
  background-image: none !important;
}

#outer #main :has(#workskin),
#outer #main #workskin > *,
#outer #main .preview,
#outer #main #preview,
#outer #main div.draft,
#outer #main .draft > .userstuff,
#outer #main .unposted {
  background-color: transparent !important;
  background-image: none !important;
  color: #DFE4EC !important;
}

#outer #main .clear {
  clear: both !important;
}

#header .heading a,
#header .heading a:link,
#header .heading a:visited {
  letter-spacing: 0.56em !important;
  text-indent: 0.56em !important;
  opacity: 0.55 !important;
}

body:hover #header .heading a,
body:hover #header .heading a:link,
body:hover #header .heading a:visited {
  letter-spacing: 0.44em !important;
  text-indent: 0.44em !important;
  opacity: 1 !important;
  transition: letter-spacing 1.1s linear, text-indent 1.1s linear, opacity 0.05s step-end 0.3s !important;
}

#outer #main > h2.heading,
#outer #main > .wrapper > h2.heading {
  background-image: linear-gradient(90deg, #DFE4EC 0%, #DFE4EC 50%, rgba(223, 228, 236, 0.45) 50%, rgba(223, 228, 236, 0.45) 100%) !important;
  background-size: 200% 100% !important;
  background-repeat: no-repeat !important;
  background-position: 100% 0 !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: rgba(0, 0, 0, 0) !important;
}

body:hover #outer #main > h2.heading,
body:hover #outer #main > .wrapper > h2.heading {
  background-position: 0% 0 !important;
  transition: background-position 0.9s linear 0.1s !important;
}

#outer #main > h2.heading:before,
#outer #main > .wrapper > h2.heading:before {
  -webkit-text-fill-color: #FF5A1F !important;
}

#outer #main li.blurb {
  opacity: 0.62 !important;
}

body:hover #outer #main li.blurb {
  opacity: 1 !important;
  transition: opacity 0.05s step-end, border-color 0.2s ease !important;
}

#outer #main .blurb h4.heading a:first-of-type,
#outer #main .blurb h4.heading a:first-of-type:link,
#outer #main .blurb h4.heading a:first-of-type:visited {
  background-image: linear-gradient(90deg, #DFE4EC 0%, #DFE4EC 50%, rgba(223, 228, 236, 0.45) 50%, rgba(223, 228, 236, 0.45) 100%) !important;
  background-size: 200% 100% !important;
  background-repeat: no-repeat !important;
  background-position: 100% 0 !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: rgba(0, 0, 0, 0) !important;
}

body:hover #outer #main .blurb h4.heading a:first-of-type,
body:hover #outer #main .blurb h4.heading a:first-of-type:link,
body:hover #outer #main .blurb h4.heading a:first-of-type:visited {
  background-position: 0% 0 !important;
  transition: background-position 0.75s linear !important;
}

#outer #main li.blurb:hover h4.heading a:first-of-type {
  background-image: linear-gradient(90deg, #FF5A1F 0%, #FF5A1F 50%, rgba(255, 90, 31, 0.45) 50%, rgba(255, 90, 31, 0.45) 100%) !important;
}

body:hover #outer #main li.blurb:nth-child(1) h4.heading a:first-of-type {
  transition-delay: 0.90s !important;
}

body:hover #outer #main li.blurb:nth-child(1) {
  transition-delay: 0.80s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(2) h4.heading a:first-of-type {
  transition-delay: 1.35s !important;
}

body:hover #outer #main li.blurb:nth-child(2) {
  transition-delay: 1.25s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(3) h4.heading a:first-of-type {
  transition-delay: 1.80s !important;
}

body:hover #outer #main li.blurb:nth-child(3) {
  transition-delay: 1.70s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(4) h4.heading a:first-of-type {
  transition-delay: 2.25s !important;
}

body:hover #outer #main li.blurb:nth-child(4) {
  transition-delay: 2.15s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(5) h4.heading a:first-of-type {
  transition-delay: 2.70s !important;
}

body:hover #outer #main li.blurb:nth-child(5) {
  transition-delay: 2.60s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(6) h4.heading a:first-of-type {
  transition-delay: 3.15s !important;
}

body:hover #outer #main li.blurb:nth-child(6) {
  transition-delay: 3.05s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(7) h4.heading a:first-of-type {
  transition-delay: 3.40s !important;
}

body:hover #outer #main li.blurb:nth-child(7) {
  transition-delay: 3.30s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(8) h4.heading a:first-of-type {
  transition-delay: 3.65s !important;
}

body:hover #outer #main li.blurb:nth-child(8) {
  transition-delay: 3.55s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(9) h4.heading a:first-of-type {
  transition-delay: 3.90s !important;
}

body:hover #outer #main li.blurb:nth-child(9) {
  transition-delay: 3.80s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(10) h4.heading a:first-of-type {
  transition-delay: 4.15s !important;
}

body:hover #outer #main li.blurb:nth-child(10) {
  transition-delay: 4.05s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(11) h4.heading a:first-of-type {
  transition-delay: 4.40s !important;
}

body:hover #outer #main li.blurb:nth-child(11) {
  transition-delay: 4.30s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(12) h4.heading a:first-of-type {
  transition-delay: 4.65s !important;
}

body:hover #outer #main li.blurb:nth-child(12) {
  transition-delay: 4.55s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(13) h4.heading a:first-of-type {
  transition-delay: 4.90s !important;
}

body:hover #outer #main li.blurb:nth-child(13) {
  transition-delay: 4.80s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(14) h4.heading a:first-of-type {
  transition-delay: 5.15s !important;
}

body:hover #outer #main li.blurb:nth-child(14) {
  transition-delay: 5.05s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(15) h4.heading a:first-of-type {
  transition-delay: 5.40s !important;
}

body:hover #outer #main li.blurb:nth-child(15) {
  transition-delay: 5.30s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(16) h4.heading a:first-of-type {
  transition-delay: 5.65s !important;
}

body:hover #outer #main li.blurb:nth-child(16) {
  transition-delay: 5.55s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(17) h4.heading a:first-of-type {
  transition-delay: 5.90s !important;
}

body:hover #outer #main li.blurb:nth-child(17) {
  transition-delay: 5.80s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(18) h4.heading a:first-of-type {
  transition-delay: 6.15s !important;
}

body:hover #outer #main li.blurb:nth-child(18) {
  transition-delay: 6.05s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(19) h4.heading a:first-of-type {
  transition-delay: 6.40s !important;
}

body:hover #outer #main li.blurb:nth-child(19) {
  transition-delay: 6.30s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(20) h4.heading a:first-of-type {
  transition-delay: 6.65s !important;
}

body:hover #outer #main li.blurb:nth-child(20) {
  transition-delay: 6.55s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(21) h4.heading a:first-of-type {
  transition-delay: 6.90s !important;
}

body:hover #outer #main li.blurb:nth-child(21) {
  transition-delay: 6.80s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(22) h4.heading a:first-of-type {
  transition-delay: 7.15s !important;
}

body:hover #outer #main li.blurb:nth-child(22) {
  transition-delay: 7.05s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(23) h4.heading a:first-of-type {
  transition-delay: 7.40s !important;
}

body:hover #outer #main li.blurb:nth-child(23) {
  transition-delay: 7.30s, 0s !important;
}

body:hover #outer #main li.blurb:nth-child(24) h4.heading a:first-of-type {
  transition-delay: 7.65s !important;
}

body:hover #outer #main li.blurb:nth-child(24) {
  transition-delay: 7.55s, 0s !important;
}

#outer #main li.blurb:after {
  content: "◼ SELECTED" !important;
  position: absolute !important;
  right: 0 !important;
  bottom: 20px !important;
  padding: 7px 7px 6px 26px !important;
  border-right: 1px solid #FF5A1F !important;
  border-bottom: 1px solid #FF5A1F !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.26em !important;
  line-height: 1 !important;
  white-space: nowrap !important;
  text-transform: uppercase !important;
  color: #FF5A1F !important;
  opacity: 0 !important;
  transform: translate(10px, 10px) !important;
}

#outer #main li.blurb:hover:after {
  opacity: 1 !important;
  transform: translate(0, 0) !important;
  transition: opacity 0.02s step-end 0.24s, transform 0.02s step-end 0.24s !important;
}

#outer #main li.blurb .header:before,
#outer #main li.blurb .header.module:before {
  content: "" !important;
  position: absolute !important;
  left: 33px !important;
  top: -5px !important;
  width: 15px !important;
  height: 15px !important;
  border-top: 1px solid #FF5A1F !important;
  border-left: 1px solid #FF5A1F !important;
  opacity: 0 !important;
  transform: translate(-8px, -8px) !important;
}

#outer #main li.blurb:hover .header:before,
#outer #main li.blurb:hover .header.module:before {
  opacity: 1 !important;
  transform: translate(0, 0) !important;
  transition: opacity 0.02s step-end 0.08s, transform 0.02s step-end 0.08s !important;
}

#outer #main .blurb h4.heading a:first-of-type:after {
  content: "▌" !important;
  display: inline !important;
  margin-left: 0.18em !important;
  color: #FF5A1F !important;
  -webkit-text-fill-color: #FF5A1F !important;
  opacity: 0 !important;
}

#outer #main li.blurb:hover h4.heading a:first-of-type:after {
  opacity: 1 !important;
  transition: opacity 0.02s step-end 0.16s !important;
}

#outer #main li.blurb:hover .datetime,
#outer #main li.blurb:hover .header .datetime {
  color: #FF5A1F !important;
  letter-spacing: 0.34em !important;
  transition: color 0.02s step-end 0.12s, letter-spacing 0.02s step-end 0.12s !important;
}

#outer #main li.blurb:hover:before {
  transition: background 0.02s step-end, box-shadow 0.02s step-end 0.05s !important;
}

#outer #main li.blurb:hover {
  transition: border-color 0.02s step-end !important;
}

#outer #main li.blurb:hover ul.required-tags li {
  background: #FF5A1F !important;
  border-right-color: rgba(11, 12, 14, 0.55) !important;
  transition: background 0.02s step-end, border-color 0.02s step-end !important;
}

#outer #main li.blurb:hover .required-tags span[class*="rating-"]:after,
#outer #main li.blurb:hover .required-tags span[class*="category-"]:after,
#outer #main li.blurb:hover .required-tags span[class*="warning-"]:after,
#outer #main li.blurb:hover .required-tags span[class*="complete-"]:after {
  color: #0B0C0E !important;
  transition: color 0.02s step-end !important;
}

#outer #main li.blurb:hover dl.stats dt,
#outer #main li.blurb:hover dl.stats dt.kudos {
  color: #FF5A1F !important;
  transition: color 0.02s step-end !important;
}

#outer #main li.blurb:hover dl.stats dd {
  color: #DFE4EC !important;
  transition: color 0.02s step-end !important;
}

#outer #header,
#outer #header.region {
  border-bottom-color: rgba(0, 0, 0, 0) !important;
  background-color: transparent !important;
  background-image: linear-gradient(90deg, rgba(198, 208, 224, 0.13) 0%, rgba(198, 208, 224, 0.13) 44%, rgba(255, 90, 31, 0.04) 44%, #FF5A1F 50%, rgba(198, 208, 224, 0.13) 50%, rgba(198, 208, 224, 0.13) 100%) !important;
  background-size: 300% 1px !important;
  background-repeat: no-repeat !important;
  background-position: 100% 100% !important;
}

body:hover #outer #header,
body:hover #outer #header.region {
  background-position: 0% 100% !important;
  transition: background-position 5s linear 0.2s !important;
}

#outer #main li.blurb:hover ul.required-tags li:nth-child(1),
#outer #main li.blurb:hover ul.required-tags li:nth-child(1) span:after {
  transition-delay: 0.00s !important;
}

#outer #main li.blurb:hover ul.required-tags li:nth-child(2),
#outer #main li.blurb:hover ul.required-tags li:nth-child(2) span:after {
  transition-delay: 0.06s !important;
}

#outer #main li.blurb:hover ul.required-tags li:nth-child(3),
#outer #main li.blurb:hover ul.required-tags li:nth-child(3) span:after {
  transition-delay: 0.12s !important;
}

#outer #main li.blurb:hover ul.required-tags li:nth-child(4),
#outer #main li.blurb:hover ul.required-tags li:nth-child(4) span:after {
  transition-delay: 0.18s !important;
}

#outer #main li.blurb:hover ul.required-tags li:nth-child(5),
#outer #main li.blurb:hover ul.required-tags li:nth-child(5) span:after {
  transition-delay: 0.24s !important;
}

#outer #main li.blurb:hover ul.required-tags li:nth-child(6),
#outer #main li.blurb:hover ul.required-tags li:nth-child(6) span:after {
  transition-delay: 0.30s !important;
}

#outer #main li.blurb:hover dl.stats dt:nth-of-type(1),
#outer #main li.blurb:hover dl.stats dd:nth-of-type(1) {
  transition-delay: 0.10s !important;
}

#outer #main li.blurb:hover dl.stats dt:nth-of-type(2),
#outer #main li.blurb:hover dl.stats dd:nth-of-type(2) {
  transition-delay: 0.16s !important;
}

#outer #main li.blurb:hover dl.stats dt:nth-of-type(3),
#outer #main li.blurb:hover dl.stats dd:nth-of-type(3) {
  transition-delay: 0.22s !important;
}

#outer #main li.blurb:hover dl.stats dt:nth-of-type(4),
#outer #main li.blurb:hover dl.stats dd:nth-of-type(4) {
  transition-delay: 0.28s !important;
}

#outer #main li.blurb:hover dl.stats dt:nth-of-type(5),
#outer #main li.blurb:hover dl.stats dd:nth-of-type(5) {
  transition-delay: 0.34s !important;
}

#outer #main li.blurb:hover dl.stats dt:nth-of-type(6),
#outer #main li.blurb:hover dl.stats dd:nth-of-type(6) {
  transition-delay: 0.40s !important;
}

#outer #main li.blurb:hover dl.stats dt:nth-of-type(7),
#outer #main li.blurb:hover dl.stats dd:nth-of-type(7) {
  transition-delay: 0.46s !important;
}

#outer #main li.blurb:hover dl.stats dt:nth-of-type(8),
#outer #main li.blurb:hover dl.stats dd:nth-of-type(8) {
  transition-delay: 0.52s !important;
}

body {
  background-position: 0 0, 0 0, 0 0, 0 0 !important;
  transition: background-position 40s linear !important;
}

body:hover {
  background-position: 0 136px, 136px 0, 0 0, 0 0 !important;
}

#outer #main li.blurb .datetime,
#outer #main li.blurb .header .datetime {
  transition: transform 40s linear !important;
}

body:hover #outer #main li.blurb .datetime,
body:hover #outer #main li.blurb .header .datetime {
  transform: rotate(90deg) translate(26px, 0) !important;
}

body:hover #outer #main li.blurb:hover .datetime,
body:hover #outer #main li.blurb:hover .header .datetime {
  transition: color 0.02s step-end 0.12s, letter-spacing 0.02s step-end 0.12s, transform 40s linear !important;
}

#outer #main.bookmarks-index ol.bookmark.index:has(> li.user.short.blurb) {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  column-gap: 14px !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.work.blurb {
  flex: 1 1 100% !important;
  box-sizing: border-box !important;
  margin: 0 0 26px !important;
  padding: 22px 26px 26px 52px !important;
  background: #121418 !important;
  border: 1px solid rgba(198, 208, 224, 0.2) !important;
  opacity: 1 !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.work.blurb:hover {
  border-color: rgba(255, 90, 31, 0.6) !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.work.blurb:before {
  left: -1px !important;
  top: -1px !important;
  width: 12px !important;
  height: 12px !important;
  background: rgba(0, 0, 0, 0) !important;
  border-top: 1px solid #FF5A1F !important;
  border-left: 1px solid #FF5A1F !important;
  box-shadow: none !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.work.blurb .datetime {
  left: 18px !important;
  top: 26px !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.work.blurb .header:before {
  display: none !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.work.blurb:after {
  bottom: 12px !important;
  right: 12px !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb {
  position: relative !important;
  display: flex !important;
  flex-direction: column !important;
  flex: 1 1 20em !important;
  box-sizing: border-box !important;
  margin: 0 0 14px !important;
  padding: 16px 18px 18px !important;
  background: #101215 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  opacity: 1 !important;
  transition: border-color 0.15s ease !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb:hover {
  border-color: rgba(255, 90, 31, 0.55) !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb:before {
  left: -1px !important;
  top: -1px !important;
  width: 7px !important;
  height: 7px !important;
  background: rgba(198, 208, 224, 0.35) !important;
  box-shadow: none !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb:has(.rec):before {
  background: #FF5A1F !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb:after,
#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb .header:before {
  display: none !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb .header.module {
  display: flex !important;
  flex-direction: row !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 10px !important;
  margin: 0 0 12px !important;
  padding: 0 0 12px !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.09) !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb .header.module p.status {
  order: 1 !important;
  margin: 0 !important;
  line-height: 1 !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb p.status a {
  margin: 0 !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb p.status .text {
  display: inline-block !important;
  padding: 5px 8px 4px !important;
  border: 1px solid rgba(198, 208, 224, 0.26) !important;
  font-size: 8.5px !important;
  letter-spacing: 0.22em !important;
  line-height: 1 !important;
  color: rgba(223, 228, 236, 0.55) !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb p.status .rec .text {
  background: #FF5A1F !important;
  border-color: #FF5A1F !important;
  color: #0B0C0E !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb .header.module .datetime,
#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb p.datetime {
  order: 2 !important;
  margin: 0 0 0 auto !important;
  font-size: 8.5px !important;
  letter-spacing: 0.2em !important;
  color: rgba(223, 228, 236, 0.4) !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb .header.module h5.byline {
  order: 3 !important;
  flex: 1 1 100% !important;
  margin: 12px 0 0 !important;
  font-size: 8.5px !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.38) !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb .header.module h5.byline a {
  display: block !important;
  margin: 5px 0 0 !important;
  font-family: Bahnschrift, "DIN Alternate", "DIN Condensed", "Avenir Next Condensed", "Arial Narrow", sans-serif !important;
  font-size: 20px !important;
  font-weight: 700 !important;
  letter-spacing: 0.06em !important;
  color: #DFE4EC !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb:hover .header.module h5.byline a {
  color: #FF5A1F !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb h6.meta.heading {
  display: block !important;
  margin: 0 0 4px !important;
  font-size: 8px !important;
  letter-spacing: 0.24em !important;
  color: rgba(223, 228, 236, 0.32) !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb ul.meta {
  display: block !important;
  margin: 0 0 12px !important;
  line-height: 2 !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb blockquote.userstuff.summary,
#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb blockquote.userstuff.summary p {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  font-size: 14px !important;
  line-height: 1.75 !important;
  color: rgba(223, 228, 236, 0.82) !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb blockquote.userstuff.summary {
  margin: auto 0 0 !important;
  padding: 1px 0 1px 14px !important;
  border-left: 2px solid #FF5A1F !important;
}

#outer #main.bookmarks-index ol.bookmark.index > li.user.short.blurb blockquote.userstuff.summary p + p {
  margin-top: 0.7em !important;
}

#outer #main .splash > .browse p.note {
  margin: 0 0 14px !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9.5px !important;
  letter-spacing: 0.12em !important;
  line-height: 1.8 !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.45) !important;
}

#outer #main .splash > .browse ul,
#outer #main .splash > .favorite ul {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  list-style: none !important;
}

#outer #main .splash > .browse li,
#outer #main .splash > .favorite li,
#outer #main .splash > .browse li:nth-of-type(odd),
#outer #main .splash > .browse li:nth-of-type(even),
#outer #main .splash > .favorite li:nth-of-type(odd),
#outer #main .splash > .favorite li:nth-of-type(even) {
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .splash > .browse li a:before {
  content: none !important;
  display: none !important;
}

#outer #main .splash > .browse li a,
#outer #main .splash > .favorite li a,
#outer #main .splash > .favorite li:nth-of-type(odd) a {
  background: transparent !important;
  border: none !important;
}

#outer #main .splash > .browse ul,
#outer #main .splash > .favorite ul {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 8px !important;
}

#outer #main .splash > .browse.module li,
#outer #main .splash > .favorite.module li {
  position: relative !important;
  flex: 1 1 140px !important;
  margin: 0 0 8px !important;
}

#outer #main .splash > .browse li:first-child {
  flex-basis: 100% !important;
}

#outer #main .splash > .browse li:before,
#outer #main .splash > .favorite li:before {
  position: absolute !important;
  left: 11px !important;
  top: 9px !important;
  z-index: 1 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 8.5px !important;
  letter-spacing: 0.2em !important;
  line-height: 1 !important;
  color: rgba(223, 228, 236, 0.35) !important;
}

#outer #main .splash > .browse li:nth-child(1):before {
  content: "01" !important;
}

#outer #main .splash > .browse li:nth-child(2):before {
  content: "02" !important;
}

#outer #main .splash > .browse li:nth-child(3):before {
  content: "03" !important;
}

#outer #main .splash > .browse li:nth-child(4):before {
  content: "04" !important;
}

#outer #main .splash > .browse li:nth-child(5):before {
  content: "05" !important;
}

#outer #main .splash > .browse li:nth-child(6):before {
  content: "06" !important;
}

#outer #main .splash > .browse li:nth-child(7):before {
  content: "07" !important;
}

#outer #main .splash > .browse li:nth-child(8):before {
  content: "08" !important;
}

#outer #main .splash > .browse li:nth-child(9):before {
  content: "09" !important;
}

#outer #main .splash > .browse li:nth-child(10):before {
  content: "10" !important;
}

#outer #main .splash > .browse li:nth-child(11):before {
  content: "11" !important;
}

#outer #main .splash > .browse li:nth-child(12):before {
  content: "12" !important;
}

#outer #main .splash > .favorite li:nth-child(1):before {
  content: "01" !important;
}

#outer #main .splash > .favorite li:nth-child(2):before {
  content: "02" !important;
}

#outer #main .splash > .favorite li:nth-child(3):before {
  content: "03" !important;
}

#outer #main .splash > .favorite li:nth-child(4):before {
  content: "04" !important;
}

#outer #main .splash > .favorite li:nth-child(5):before {
  content: "05" !important;
}

#outer #main .splash > .favorite li:nth-child(6):before {
  content: "06" !important;
}

#outer #main .splash > .favorite li:nth-child(7):before {
  content: "07" !important;
}

#outer #main .splash > .favorite li:nth-child(8):before {
  content: "08" !important;
}

#outer #main .splash > .favorite li:nth-child(9):before {
  content: "09" !important;
}

#outer #main .splash > .favorite li:nth-child(10):before {
  content: "10" !important;
}

#outer #main .splash > .favorite li:nth-child(11):before {
  content: "11" !important;
}

#outer #main .splash > .favorite li:nth-child(12):before {
  content: "12" !important;
}

#outer #main .splash > .favorite li:nth-child(13):before {
  content: "13" !important;
}

#outer #main .splash > .favorite li:nth-child(14):before {
  content: "14" !important;
}

#outer #main .splash > .favorite li:nth-child(15):before {
  content: "15" !important;
}

#outer #main .splash > .favorite li:nth-child(16):before {
  content: "16" !important;
}

#outer #main .splash > .favorite li:nth-child(17):before {
  content: "17" !important;
}

#outer #main .splash > .favorite li:nth-child(18):before {
  content: "18" !important;
}

#outer #main .splash > .favorite li:nth-child(19):before {
  content: "19" !important;
}

#outer #main .splash > .favorite li:nth-child(20):before {
  content: "20" !important;
}

#outer #main .splash > .browse li a,
#outer #main .splash > .favorite li a,
#outer #main .splash > .favorite li:nth-of-type(odd) a {
  position: relative !important;
  display: flex !important;
  align-items: flex-end !important;
  box-sizing: border-box !important;
  height: 100% !important;
  min-height: 62px !important;
  padding: 26px 30px 10px 11px !important;
  background: #121418 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  font-family: Bahnschrift, "DIN Alternate", "DIN Condensed", "Avenir Next Condensed", "Arial Narrow", sans-serif !important;
  font-size: 12.5px !important;
  font-weight: 700 !important;
  letter-spacing: 0.08em !important;
  line-height: 1.25 !important;
  text-transform: uppercase !important;
  color: #DFE4EC !important;
  transition: background 0.12s ease, color 0.12s ease, border-color 0.12s ease !important;
}

#outer #main .splash > .browse li a:after,
#outer #main .splash > .favorite li a:after {
  content: "→" !important;
  position: absolute !important;
  right: 11px !important;
  top: 8px !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  color: rgba(223, 228, 236, 0.3) !important;
}

#outer #main .splash > .browse li:first-child a {
  min-height: 56px !important;
  border-color: rgba(255, 90, 31, 0.5) !important;
  background: rgba(255, 90, 31, 0.08) !important;
  color: #FF5A1F !important;
  font-size: 15px !important;
}

#outer #main .splash > .browse li a:hover,
#outer #main .splash > .favorite li a:hover,
#outer #main .splash > .browse li:first-child a:hover {
  background: #FF5A1F !important;
  border-color: #FF5A1F !important;
  color: #0B0C0E !important;
}

#outer #main .splash > .browse li a:hover:after,
#outer #main .splash > .favorite li a:hover:after {
  color: #0B0C0E !important;
}

#outer #main .splash > .browse li:hover:before,
#outer #main .splash > .favorite li:hover:before {
  color: rgba(11, 12, 14, 0.6) !important;
}

#outer #main.inbox-show {
  display: flex !important;
  flex-direction: column !important;
}

#outer #main.inbox-show > * {
  flex: none !important;
  min-width: 0 !important;
}

#outer #main.inbox-show > h2.heading {
  order: -3 !important;
}

#outer #main.inbox-show > form#inbox-filters {
  order: -2 !important;
}

#outer #main.inbox-show > form.inbox,
#outer #main.inbox-show > form#inbox-form {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
}

#outer #main.inbox-show form#inbox-filters {
  float: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 0 6px !important;
  padding: 10px 0 !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.13) !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.13) !important;
}

#outer #main.inbox-show #inbox-filters dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 12px !important;
}

#outer #main.inbox-show #inbox-filters dl > dt {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #main.inbox-show #inbox-filters dl > dd {
  flex: none !important;
  margin: 4px 22px 4px 0 !important;
}

#outer #main.inbox-show #inbox-filters dd ul {
  display: flex !important;
  align-items: center !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.inbox-show #inbox-filters dd ul:before {
  flex: none !important;
  margin: 0 10px 0 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 8.5px !important;
  letter-spacing: 0.24em !important;
  color: rgba(223, 228, 236, 0.4) !important;
}

#outer #main.inbox-show #inbox-filters dd:nth-of-type(1) ul:before {
  content: "READ" !important;
}

#outer #main.inbox-show #inbox-filters dd:nth-of-type(2) ul:before {
  content: "REPLIES" !important;
}

#outer #main.inbox-show #inbox-filters dd:nth-of-type(3) ul:before {
  content: "DATE" !important;
}

#outer #main.inbox-show #inbox-filters dd li {
  margin: 0 0 0 -1px !important;
}

#outer #main.inbox-show #inbox-filters label {
  display: block !important;
  padding: 6px 10px !important;
  border: 1px solid rgba(198, 208, 224, 0.2) !important;
  font-size: 9px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main.inbox-show #inbox-filters label input[type="radio"] {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  min-width: 0 !important;
  margin: 0 !important;
  opacity: 0 !important;
}

#outer #main.inbox-show #inbox-filters label:has(input:checked) {
  position: relative !important;
  background: #FF5A1F !important;
  border-color: #FF5A1F !important;
}

#outer #main.inbox-show #inbox-filters label:has(input:checked) span {
  color: #0B0C0E !important;
}

#outer #main.inbox-show #inbox-filters dd.submit {
  margin: 4px 0 4px auto !important;
}

#outer #main.inbox-show #inbox-filters dd.submit input[type="submit"] {
  width: auto !important;
  padding: 0.55em 1.4em !important;
  border-color: #FF5A1F !important;
  color: #FF5A1F !important;
}

#outer #main.inbox-show form.inbox fieldset.actions {
  margin: 0 !important;
  padding: 8px 0 !important;
  border-top: none !important;
}

#outer #main.inbox-show form.inbox fieldset.actions a,
#outer #main.inbox-show form.inbox fieldset.actions input[type="submit"] {
  border-color: rgba(0, 0, 0, 0) !important;
  padding: 0.5em 0.7em !important;
}

#outer #main.inbox-show form.inbox fieldset.actions a:hover,
#outer #main.inbox-show form.inbox fieldset.actions input[type="submit"]:hover {
  background: rgba(255, 90, 31, 0.1) !important;
  color: #FF5A1F !important;
}

#outer #main.inbox-show ol.comment.index {
  border-top: 2px solid rgba(223, 228, 236, 0.85) !important;
}

#outer #main.inbox-show ol.comment.index > li.comment {
  padding: 14px 0 12px 26px !important;
  border-top: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.1) !important;
}

#outer #main.inbox-show ol.comment.index > li.comment:hover {
  background: rgba(198, 208, 224, 0.025) !important;
}

#outer #main.inbox-show ol.comment.index > li.comment:before {
  left: 4px !important;
  top: 26px !important;
  margin-top: 0 !important;
  width: 7px !important;
  height: 7px !important;
  box-sizing: border-box !important;
  background: rgba(0, 0, 0, 0) !important;
  border: 1px solid rgba(198, 208, 224, 0.35) !important;
}

#outer #main.inbox-show ol.comment.index > li.comment.unread:before {
  background: #FF5A1F !important;
  border-color: #FF5A1F !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > div.icon,
#outer #main.inbox-show ol.comment.index > li.comment > div.icon img,
#outer #main.inbox-show ol.comment.index > li.comment > div.icon span.icon {
  width: 32px !important;
  height: 32px !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > div.icon {
  top: 14px !important;
  left: 26px !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > h4.heading.byline {
  min-height: 32px !important;
  margin-bottom: 6px !important;
  padding: 0 0 0 46px !important;
  font-size: 11px !important;
  letter-spacing: 0.08em !important;
  color: rgba(223, 228, 236, 0.4) !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > h4.heading.byline a:first-child {
  color: rgba(223, 228, 236, 0.75) !important;
}

#outer #main.inbox-show ol.comment.index > li.comment.unread > h4.heading.byline a:first-child {
  color: #FF5A1F !important;
  font-weight: 700 !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > h4.heading.byline a + a {
  color: rgba(223, 228, 236, 0.75) !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > h4.heading.byline .posted {
  margin-top: 2px !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > blockquote.userstuff {
  margin-left: 46px !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > blockquote.userstuff,
#outer #main.inbox-show ol.comment.index > li.comment > blockquote.userstuff p {
  font-size: 13.5px !important;
  line-height: 1.7 !important;
  color: rgba(223, 228, 236, 0.62) !important;
}

#outer #main.inbox-show ol.comment.index > li.comment.unread > blockquote.userstuff,
#outer #main.inbox-show ol.comment.index > li.comment.unread > blockquote.userstuff p {
  color: rgba(223, 228, 236, 0.9) !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > blockquote.userstuff p {
  margin-bottom: 0.9em !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > ul.actions {
  justify-content: flex-end !important;
  margin: 8px 0 0 !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > ul.actions a,
#outer #main.inbox-show ol.comment.index > li.comment > ul.actions label,
#outer #main.inbox-show ol.comment.index > li.comment > ul.actions span.unread,
#outer #main.inbox-show ol.comment.index > li.comment > ul.actions span.replied {
  border-color: rgba(0, 0, 0, 0) !important;
  padding: 0.4em 0.7em !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > ul.actions span.unread {
  color: #FF5A1F !important;
}

#outer #main.inbox-show ol.comment.index > li.comment > ul.actions a:hover,
#outer #main.inbox-show ol.comment.index > li.comment > ul.actions label:hover {
  background: rgba(255, 90, 31, 0.1) !important;
  color: #FF5A1F !important;
}

#outer #main.stats-index > div.wrapper {
  margin: 0 0 18px !important;
}

#outer #main.stats-index dl.statistics {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  column-gap: 10px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dt.kudos {
  position: relative !important;
  display: block !important;
  flex: 1 1 140px !important;
  box-sizing: border-box !important;
  min-height: 88px !important;
  text-align: left !important;
  opacity: 1 !important;
  margin: 0 0 10px !important;
  padding: 13px 12px 0 !important;
  background: #121418 !important;
  border: 1px solid rgba(198, 208, 224, 0.13) !important;
  font-size: 8.5px !important;
  line-height: 1.5 !important;
  letter-spacing: 0.22em !important;
  white-space: normal !important;
  color: rgba(223, 228, 236, 0.45) !important;
}

#outer #main.stats-index dl.statistics dt:before {
  content: "" !important;
  position: absolute !important;
  left: -1px !important;
  top: -1px !important;
  width: 7px !important;
  height: 7px !important;
  border-top: 1px solid #FF5A1F !important;
  border-left: 1px solid #FF5A1F !important;
}

#outer #main.stats-index dl.statistics dd,
#outer #main.stats-index dl.statistics dd.kudos {
  position: relative !important;
  z-index: 1 !important;
  display: block !important;
  flex: 0 0 136px !important;
  box-sizing: border-box !important;
  margin: 46px 0 0 -146px !important;
  white-space: nowrap !important;
  padding: 0 12px 0 0 !important;
  border: none !important;
  text-align: right !important;
  font-size: 26px !important;
  line-height: 1 !important;
  letter-spacing: 0.01em !important;
  color: #DFE4EC !important;
}

#outer #main.stats-index dl.statistics dt.hits {
  order: -2 !important;
  flex: 1 1 100% !important;
  min-height: 104px !important;
  border-color: rgba(255, 90, 31, 0.45) !important;
  background: rgba(255, 90, 31, 0.07) !important;
  color: #FF5A1F !important;
}

#outer #main.stats-index dl.statistics dd.hits {
  order: -1 !important;
  flex: 0 0 300px !important;
  margin: 34px 0 0 -310px !important;
  font-size: 54px !important;
  color: #FF5A1F !important;
}

#outer #main.stats-index dl.statistics dt.kudos + dd.kudos {
  color: #FF5A1F !important;
}

#outer #main.stats-index #stat_chart.statistics.chart {
  background-color: #0E1013 !important;
  background-image: linear-gradient(rgba(198, 208, 224, 0.05) 1px, rgba(0, 0, 0, 0) 1px), linear-gradient(90deg, rgba(198, 208, 224, 0.05) 1px, rgba(0, 0, 0, 0) 1px) !important;
  background-size: 100% 17px, 17px 100% !important;
  border: 1px solid rgba(198, 208, 224, 0.2) !important;
}

#outer #main.stats-index #stat_chart.statistics.chart:before {
  content: "CH.01 // TELEMETRY" !important;
  position: absolute !important;
  top: 12px !important;
  right: 16px !important;
  z-index: 2 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 8.5px !important;
  letter-spacing: 0.26em !important;
  color: #FF5A1F !important;
}

#outer #main.stats-index #stat_chart.statistics.chart:after {
  content: "" !important;
  position: absolute !important;
  right: -1px !important;
  bottom: -1px !important;
  z-index: 2 !important;
  width: 12px !important;
  height: 12px !important;
  border-right: 1px solid #FF5A1F !important;
  border-bottom: 1px solid #FF5A1F !important;
}

#outer #main.stats-index ul.statistics > li.fandom.listbox {
  margin: 0 0 30px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main.stats-index ul.statistics > li.fandom.listbox > h5.heading {
  display: inline !important;
  margin: 0 !important;
  padding: 0.42em 0 0.42em 0.37ch !important;
  border: none !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 15px !important;
  font-weight: 700 !important;
  line-height: 2.3 !important;
  letter-spacing: 0.6ch !important;
  text-transform: uppercase !important;
  color: #EEF1F5 !important;
  background-color: transparent !important;
  background-image: repeating-linear-gradient(90deg, #0B0C0E 0, #0B0C0E 0.14ch, rgba(11, 12, 14, 0) 0.14ch, rgba(11, 12, 14, 0) 1.6ch), linear-gradient(180deg, #2A2D33 0, #1F2227 48%, #050607 48%, #050607 53%, #191B1F 53%, #121417 100%) !important;
}

#outer #main.stats-index ul.statistics > li.fandom.listbox > h5.heading:after {
  content: "" !important;
  position: absolute !important;
  width: 0.3ch !important;
  height: 2.6em !important;
  margin: -0.62em 0 0 -0.3ch !important;
  background: #0B0C0E !important;
}

#outer #main.stats-index ul.statistics > li.fandom.listbox > ul.index {
  margin: 12px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  border: none !important;
  border-top: 1px solid rgba(198, 208, 224, 0.16) !important;
}

#outer #main.stats-index ul.statistics > li.fandom.listbox > ul.index:after {
  content: none !important;
  display: none !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index > li:not(.blurb) {
  position: relative !important;
  display: block !important;
  box-sizing: border-box !important;
  min-height: 64px !important;
  margin: 0 !important;
  padding: 13px 150px 13px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(198, 208, 224, 0.08) !important;
  background: transparent !important;
  transition: background 0.15s ease !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index > li:not(.blurb):hover {
  background: rgba(255, 90, 31, 0.04) !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index > li:not(.blurb) > dl {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index > li:not(.blurb) > dl > dt {
  display: block !important;
  margin: 0 0 7px !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 9.5px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.38) !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index > li:not(.blurb) > dl > dt a {
  display: block !important;
  margin: 0 0 4px !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
  letter-spacing: 0.08em !important;
  line-height: 1.35 !important;
  color: #EEF1F5 !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index > li:not(.blurb) > dl > dt a:hover {
  color: #FF5A1F !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index > li:not(.blurb) > dl > dt span.words,
#outer #main.stats-index ul.statistics > li.fandom > ul.index > li:not(.blurb) > dl > dt span.fandom {
  margin: 0 1em 0 0 !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index > li:not(.blurb) > dl > dd {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: flex-start !important;
  column-gap: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dt,
#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dt.kudos {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  white-space: nowrap !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dd,
#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dd.kudos {
  margin: 0 1.4em 0.2em 0 !important;
  font-size: 11px !important;
  white-space: nowrap !important;
  color: rgba(223, 228, 236, 0.62) !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dd:before,
#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dd.kudos:before {
  display: inline !important;
  margin: 0 0.6em 0 0 !important;
  font-size: 8.5px !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  color: rgba(223, 228, 236, 0.3) !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dd.subscriptions:before {
  content: "Subscriptions" !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dd.hits:before {
  content: "Hits" !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dd.kudos:before {
  content: "Kudos" !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dd.comments:before {
  content: "Comment threads" !important;
}

#outer #main.stats-index ul.statistics > li.fandom > ul.index dl.stats dd.bookmarks:before {
  content: "Bookmarks" !important;
}

#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=hits"]) ul.statistics dl.stats dd.hits,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=date"]) ul.statistics dl.stats dd.hits,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=word_count"]) ul.statistics dl.stats dd.hits,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=kudos"]) ul.statistics dl.stats dd.kudos,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=comment_thread_count"]) ul.statistics dl.stats dd.comments,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=bookmarks"]) ul.statistics dl.stats dd.bookmarks,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=subscriptions"]) ul.statistics dl.stats dd.subscriptions {
  position: absolute !important;
  top: 13px !important;
  right: 0 !important;
  box-sizing: content-box !important;
  width: 11.57ch !important;
  margin: 0 !important;
  padding: 0 !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 19px !important;
  font-weight: 700 !important;
  line-height: 1.55 !important;
  letter-spacing: 0.6ch !important;
  text-align: right !important;
  white-space: nowrap !important;
  color: #FF5A1F !important;
  background-color: transparent !important;
  background-image: repeating-linear-gradient(90deg, #0B0C0E 0, #0B0C0E 0.14ch, rgba(11, 12, 14, 0) 0.14ch, rgba(11, 12, 14, 0) 1.6ch), linear-gradient(180deg, #2A2D33 0, #1F2227 48%, #050607 48%, #050607 53%, #191B1F 53%, #121417 100%) !important;
  background-size: 11.34ch 100%, 11.34ch 100% !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
}

#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=hits"]) ul.statistics dl.stats dd.hits:before,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=date"]) ul.statistics dl.stats dd.hits:before,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=word_count"]) ul.statistics dl.stats dd.hits:before,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=kudos"]) ul.statistics dl.stats dd.kudos:before,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=comment_thread_count"]) ul.statistics dl.stats dd.comments:before,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=bookmarks"]) ul.statistics dl.stats dd.bookmarks:before,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=subscriptions"]) ul.statistics dl.stats dd.subscriptions:before {
  content: none !important;
  display: none !important;
}

#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=hits"]) ul.statistics dl.stats dt.hits,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=date"]) ul.statistics dl.stats dt.hits,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=word_count"]) ul.statistics dl.stats dt.hits,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=kudos"]) ul.statistics dl.stats dt.kudos,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=comment_thread_count"]) ul.statistics dl.stats dt.comments,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=bookmarks"]) ul.statistics dl.stats dt.bookmarks,
#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=subscriptions"]) ul.statistics dl.stats dt.subscriptions {
  position: absolute !important;
  top: 47px !important;
  right: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
  clip: auto !important;
  margin: 0 !important;
  font-size: 8.5px !important;
  letter-spacing: 0.2em !important;
  color: rgba(255, 90, 31, 0.75) !important;
}

#outer #main.stats-index:has(ul.sorting a.current[href*="sort_column=subscriptions"]) ul.statistics > li.fandom > ul.index > li:not(.blurb):not(:has(dd.subscriptions)) dl.stats:after {
  content: "0" !important;
  position: absolute !important;
  top: 13px !important;
  right: 0 !important;
  box-sizing: content-box !important;
  width: 11.57ch !important;
  font-family: ui-monospace, "SF Mono", SFMono-Regular, Menlo, Consolas, monospace !important;
  font-size: 19px !important;
  font-weight: 700 !important;
  line-height: 1.55 !important;
  letter-spacing: 0.6ch !important;
  text-align: right !important;
  color: #FF5A1F !important;
  background-image: repeating-linear-gradient(90deg, #0B0C0E 0, #0B0C0E 0.14ch, rgba(11, 12, 14, 0) 0.14ch, rgba(11, 12, 14, 0) 1.6ch), linear-gradient(180deg, #2A2D33 0, #1F2227 48%, #050607 48%, #050607 53%, #191B1F 53%, #121417 100%) !important;
  background-size: 11.34ch 100%, 11.34ch 100% !important;
  background-repeat: no-repeat !important;
}

#outer #main ul.work.navigation.actions {
  position: relative !important;
}

#outer #main ul.work.navigation.actions > li.chapter,
#outer #main ul.work.navigation.actions > li.download {
  position: static !important;
}

#outer #main ul.work.navigation.actions #chapter_index,
#outer #main ul.work.navigation.actions > li.chapter > ul.expandable.secondary,
#outer #main ul.work.navigation.actions > li.download > ul.expandable.secondary {
  top: 100% !important;
  left: 0 !important;
  right: 0 !important;
  box-sizing: border-box !important;
  width: 30em !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0.6em auto 0 !important;
  border-color: rgba(255, 90, 31, 0.45) !important;
}

#outer #main ul.work.navigation.actions #chapter_index form p {
  display: flex !important;
  align-items: stretch !important;
  column-gap: 0.5em !important;
  padding: 0.8em !important;
}

#outer #main ul.work.navigation.actions #chapter_index select {
  flex: 1 1 0 !important;
  box-sizing: border-box !important;
  width: 0 !important;
  min-width: 0 !important;
  max-width: none !important;
  min-height: 44px !important;
  margin: 0 !important;
  padding: 0.4em 0.7em !important;
  font-size: 16px !important;
  text-overflow: ellipsis !important;
}

#outer #main ul.work.navigation.actions #chapter_index .submit,
#outer #main ul.work.navigation.actions #chapter_index span.actions {
  display: flex !important;
  flex: 0 0 auto !important;
}

#outer #main ul.work.navigation.actions #chapter_index input[type="submit"] {
  min-width: 3.4em !important;
  min-height: 44px !important;
  padding: 0 1.1em !important;
}

#outer #main ul.work.navigation.actions #chapter_index li a {
  display: flex !important;
  align-items: center !important;
  min-height: 44px !important;
  padding: 0.4em 1.2em !important;
}

#outer #main ul.work.navigation.actions > li.download > ul.expandable.secondary:not(.hidden) {
  display: flex !important;
  flex-direction: row !important;
  flex-wrap: wrap !important;
}

#outer #main ul.work.navigation.actions > li.download > ul.expandable.secondary > li {
  flex: 1 1 4.5em !important;
  border-bottom: none !important;
  border-right: 1px solid rgba(198, 208, 224, 0.09) !important;
}

#outer #main ul.work.navigation.actions > li.download > ul.expandable.secondary > li:last-child {
  border-right: none !important;
}

#outer #main ul.work.navigation.actions > li.download > ul.expandable.secondary li a {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  min-height: 44px !important;
  padding: 0.4em 0.6em !important;
  text-align: center !important;
}