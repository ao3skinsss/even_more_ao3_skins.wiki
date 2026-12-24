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
  background-color: #12261D !important;
  background-image: radial-gradient(60em 36em at 50% -10em, rgba(235, 98, 87, 0.09), rgba(235, 98, 87, 0) 64%),
    radial-gradient(44em 30em at 50% 0, rgba(63, 191, 106, 0.14), rgba(63, 191, 106, 0) 70%),
    linear-gradient(180deg, rgba(16, 18, 24, 0) 0%, rgba(16, 18, 24, 0.9) 100%) !important;
  color: #E9E2D0 !important;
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
  background: rgba(235, 98, 87, 0.85) !important;
  color: #12261D !important;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
summary:focus-visible,
[tabindex]:focus-visible {
  outline: 1px dashed rgba(235, 98, 87, 0.8) !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
}

h1,
h2,
h3,
#outer #main h1,
#outer #main h2,
#outer #main h3,
#outer #main fieldset legend {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-weight: normal !important;
  color: #E9E2D0;
}

h4,
h5,
h6,
.heading {
  color: #E9E2D0;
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
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.9em !important;
  font-weight: normal !important;
  line-height: 1.25 !important;
  text-align: center !important;
  color: #F2EBD9 !important;
  margin: 1.2em 0 1.6em !important;
  clear: both !important;
  overflow-wrap: anywhere !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  color: #F5847A !important;
  border: none !important;
  background: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
}

#outer #main > h3.heading,
#outer #main .wrapper > h3.heading,
#outer #main .listbox > h3.heading,
#outer #main .listbox > .heading {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.35em !important;
  font-weight: normal !important;
  color: #F2EBD9 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  padding: 0 0 0.35em !important;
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

a,
a:link,
a:visited,
#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #E9E2D0;
  text-decoration: none;
  border-bottom: none !important;
}

a:hover,
a:focus,
#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #F5847A;
  text-decoration: underline;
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
  color: #EB6257 !important;
  text-decoration: underline !important;
  text-decoration-color: rgba(235, 98, 87, 0.45) !important;
  text-underline-offset: 0.15em !important;
}

#outer #main .userstuff a:hover {
  color: #F5847A !important;
  text-decoration-color: #F5847A !important;
}

#outer #main .blurb .datetime,
#outer #main .datetime,
#outer #main li.comment .posted,
#outer #main .count,
#outer #main span.count,
#outer #main p.character_counter,
#outer #main .filters .count {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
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
  padding: 3em 1.5em 0.8em !important;
  margin: 0 0 1em !important;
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
  color: #E9E2D0 !important;
  border: none !important;
}

#header .logo,
#header img.logo,
#header .heading sup {
  display: none !important;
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
  color: rgba(233, 226, 208, 0.8) !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.5em !important;
  font-weight: normal !important;
  letter-spacing: 0.3em !important;
  text-indent: 0.3em !important;
  text-transform: lowercase !important;
  padding: 0 !important;
  text-shadow: 0 0 22px rgba(235, 98, 87, 0.3) !important;
}

#header .heading a:hover {
  color: #EB6257 !important;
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
  column-gap: 0.2em !important;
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
  padding: 0.5em 1.05em !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.09em !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  line-height: 1.4 !important;
  border-radius: 999px !important;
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
  background: rgba(235, 98, 87, 0.1) !important;
  color: #EB6257 !important;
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
  border: 1px solid transparent !important;
  border-radius: 999px !important;
  background: rgba(233, 226, 208, 0.07) !important;
  color: #E9E2D0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  padding: 0.5em 1.1em !important;
  margin: 0 !important;
  outline: none !important;
  vertical-align: middle !important;
}

#header .search input:focus,
#header #site_search:focus {
  border-color: rgba(235, 98, 87, 0.5) !important;
  box-shadow: 0 0 0 3px rgba(235, 98, 87, 0.16) !important;
  color: #E9E2D0 !important;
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
  border: 1px solid rgba(235, 98, 87, 0.3) !important;
  color: #EB6257 !important;
  text-transform: lowercase !important;
  letter-spacing: 0.05em !important;
  font-size: 0.78em !important;
  padding: 0.45em 1em !important;
  cursor: pointer !important;
}

#header .search input[type="submit"]:hover,
#header #search .button:hover {
  background: #EB6257 !important;
  color: #12261D !important;
  border-color: #EB6257 !important;
}

#header .search [role="tooltip"],
#header .search .tip {
  background: #1A3128 !important;
  color: rgba(233, 226, 208, 0.7) !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 10px !important;
  padding: 0.5em 0.9em !important;
  font-size: 0.75em !important;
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
  column-gap: 0.5em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0.4em auto 0 !important;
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
  font-size: 0.74em !important;
  padding: 0.4em 0.85em !important;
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
  border-radius: 50% !important;
  background: none !important;
}

#greeting img.icon,
#header #greeting .icon img {
  display: block !important;
  width: 22px !important;
  height: 22px !important;
  border-radius: 50% !important;
  border: 1px solid rgba(233, 226, 208, 0.2) !important;
  background: #1A3128 !important;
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
  padding: 0.4em 0 !important;
  background: #1A3128 !important;
  background-image: none !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 14px !important;
  box-shadow: 0 22px 44px -24px rgba(0, 0, 0, 0.9) !important;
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
  border-bottom: 1px solid rgba(233, 226, 208, 0.07) !important;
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
  padding: 0.6em 1.2em !important;
  margin: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #E9E2D0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.78em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  white-space: normal !important;
  line-height: 1.4 !important;
}

#header .menu a:hover,
#header ul.menu a:hover,
#header ul.menu a:focus,
#header .dropdown .menu a:hover,
#header .dropdown .menu a:focus {
  background: #EB6257 !important;
  color: #12261D !important;
  text-decoration: none !important;
}

#small_login {
  width: 20em !important;
  padding: 1em 1.2em !important;
  color: #E9E2D0 !important;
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
  padding: 0.6em 0 0.2em !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-size: 0.75em !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
}

#small_login input[type="text"],
#small_login input[type="password"] {
  box-sizing: border-box !important;
  width: 100% !important;
  background: rgba(233, 226, 208, 0.07) !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  color: #E9E2D0 !important;
  padding: 0.45em 0.9em !important;
}

#small_login input[type="submit"],
#small_login .action {
  display: inline-block !important;
  background: transparent !important;
  border: 1px solid rgba(235, 98, 87, 0.3) !important;
  border-radius: 999px !important;
  color: #EB6257 !important;
  text-transform: lowercase !important;
  font-size: 0.78em !important;
  padding: 0.45em 1.1em !important;
  margin: 0.6em 0 0 !important;
  cursor: pointer !important;
}

#small_login input[type="submit"]:hover {
  background: #EB6257 !important;
  color: #12261D !important;
}

#small_login .footnote li {
  display: inline-block !important;
  float: none !important;
  padding: 0 0.6em 0 0 !important;
}

#small_login .footnote a {
  color: rgba(233, 226, 208, 0.6) !important;
  font-size: 0.75em !important;
  padding: 0 !important;
}

#outer #header h2.collections,
#header h2.collections {
  display: block !important;
  background: rgba(235, 98, 87, 0.12) !important;
  background-image: none !important;
  color: #F5847A !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.3em !important;
  font-weight: normal !important;
  border-radius: 14px !important;
  margin: 1.2em auto 0 !important;
  padding: 0.7em 1.4em !important;
  max-width: 40em !important;
}

#header .donate,
#header .banner,
#outer #admin-banner,
#outer .admin-banner,
#outer .banner {
  background: rgba(235, 98, 87, 0.07) !important;
  background-image: none !important;
  border: 1px solid rgba(235, 98, 87, 0.2) !important;
  border-radius: 14px !important;
  color: #E9E2D0 !important;
  box-shadow: none !important;
}

#outer #main .news,
#outer #main.home .news,
#outer #main ul.news,
#outer #main .social,
#outer #main .follow,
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
  border-top: 1px solid rgba(233, 226, 208, 0.1) !important;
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
  border-radius: 999px 0 0 999px !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: rgba(233, 226, 208, 0.72) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.12em !important;
  font-size: 0.68em !important;
  font-weight: normal !important;
  line-height: 1.5 !important;
  white-space: normal !important;
  text-align: right !important;
}

#dashboard a:hover,
#dashboard a:focus,
#outer #dashboard ul li a:hover {
  color: #F5847A !important;
  background: rgba(235, 98, 87, 0.1) !important;
  text-decoration: none !important;
}

#dashboard .current,
#dashboard span.current,
#outer #dashboard ul li span.current {
  background: rgba(235, 98, 87, 0.14) !important;
  color: #F5847A !important;
}

#dashboard .current a,
#dashboard span.current a {
  background: transparent !important;
  color: #F5847A !important;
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
  padding: 0.4em 0 !important;
  background: #1A3128 !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 14px !important;
  box-shadow: 0 22px 44px -24px rgba(0, 0, 0, 0.9) !important;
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
  max-width: 62em;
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

#outer #main ul.actions,
#outer #main ol.actions,
#outer #main .navigation.actions,
#outer #main ul.navigation.actions,
#outer #main .navigation.actions.module {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-start !important;
  column-gap: 0.35em !important;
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

#outer #main .navigation.actions.module > ul.actions,
#outer #main > h2.heading + ul.navigation.actions,
#outer #main > h2.heading + ul.actions,
#outer #main .user.home .primary.header ul.actions {
  justify-content: center !important;
  margin: 0 !important;
}

#outer #main ul.actions > li,
#outer #main ol.actions > li,
#outer #main ul.actions li,
#outer #main .navigation.actions li {
  float: none !important;
  position: relative !important;
  margin: 0 0 0.35em !important;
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
  font-size: 0.6em !important;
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
  border: 1px solid rgba(235, 98, 87, 0.3) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #EB6257 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.05em !important;
  font-size: 0.74em !important;
  font-weight: normal !important;
  line-height: 1.4 !important;
  padding: 0.55em 1.25em !important;
  text-decoration: none !important;
  white-space: nowrap !important;
  cursor: pointer !important;
  vertical-align: middle !important;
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
  background: #EB6257 !important;
  color: #12261D !important;
  border-color: #EB6257 !important;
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
#outer #main .html.form a.current {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  background: #EB6257 !important;
  background-image: none !important;
  color: #12261D !important;
  border: 1px solid #EB6257 !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.05em !important;
  font-size: 0.74em !important;
  font-weight: normal !important;
  line-height: 1.4 !important;
  padding: 0.55em 1.25em !important;
  white-space: nowrap !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: block !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #12261D !important;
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
  border-color: rgba(233, 226, 208, 0.12) !important;
  color: rgba(233, 226, 208, 0.35) !important;
  opacity: 1 !important;
}

#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  border-color: #EB6257 !important;
  color: #F5847A !important;
  text-shadow: 0 0 12px rgba(235, 98, 87, 0.5) !important;
}

#outer #main #kudo_submit:hover,
#outer #main .kudos_button:hover {
  background: #EB6257 !important;
  color: #12261D !important;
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
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: rgba(233, 226, 208, 0.45) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.1em !important;
  font-size: 0.68em !important;
  font-weight: normal !important;
  line-height: 1.4 !important;
  padding: 0.55em 1.1em !important;
  vertical-align: middle !important;
  margin: 0 !important;
}

#outer #main .actions .replied,
#outer #main span.replied,
#outer #main li.comment .replied {
  color: #F5847A !important;
  border-color: rgba(235, 98, 87, 0.6) !important;
}

#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  clear: both !important;
  margin: 0.4em 0 1em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: center !important;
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
  column-gap: 0.35em !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 1.4em auto !important;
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
  margin: 0 0 0.35em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .pagination .gap,
#outer #main .pagination li.gap,
#outer #main .pagination span.gap {
  color: rgba(233, 226, 208, 0.35) !important;
  font-size: 0.8em !important;
  padding: 0 0.2em !important;
}

#outer #main .pagination .disabled,
#outer #main .pagination span.disabled,
#outer #main .pagination li.previous > span,
#outer #main .pagination li.next > span {
  display: inline-block !important;
  border: 1px solid rgba(233, 226, 208, 0.1) !important;
  border-radius: 999px !important;
  color: rgba(233, 226, 208, 0.3) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.05em !important;
  font-size: 0.74em !important;
  padding: 0.55em 1.25em !important;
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
  margin: 0.4em 0 0 !important;
  padding: 0.4em 0 !important;
  background: #1A3128 !important;
  background-image: none !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 14px !important;
  box-shadow: 0 22px 44px -24px rgba(0, 0, 0, 0.9) !important;
  overflow: visible !important;
  text-align: left !important;
  color: #E9E2D0 !important;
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
  border-bottom: 1px solid rgba(233, 226, 208, 0.07) !important;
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
  padding: 0.65em 1.2em !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #E9E2D0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  letter-spacing: 0.05em !important;
  text-transform: lowercase !important;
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
  background: rgba(235, 98, 87, 0.14) !important;
  color: #F2EBD9 !important;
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
  font-size: 0.85em !important;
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
  border-top: 1px solid rgba(233, 226, 208, 0.1) !important;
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
  color: #F2EBD9 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 1.35em !important;
  line-height: 1.3 !important;
  text-transform: none !important;
  letter-spacing: normal !important;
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
  font-size: 0.5em !important;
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
  border-bottom: none !important;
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
  border-color: rgba(233, 226, 208, 0.1) !important;
  margin-left: 0 !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label,
#outer #main .filters dl.range dt label {
  color: rgba(233, 226, 208, 0.55) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  line-height: 1.5 !important;
  text-transform: lowercase !important;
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
  color: #E9E2D0 !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required {
  color: rgba(235, 98, 87, 0.85) !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete,
#outer #main .post .required .warnings {
  color: #E9E2D0 !important;
  font-weight: normal !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0 0 1.4em !important;
  padding: 0.4em 1em !important;
  background: rgba(235, 98, 87, 0.08) !important;
  border: none !important;
  border-radius: 999px !important;
  color: rgba(235, 98, 87, 0.85) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.08em !important;
  text-transform: lowercase !important;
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
  color: rgba(233, 226, 208, 0.5) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  padding: 0 !important;
  margin: 0.4em 0 0.6em !important;
  text-transform: none !important;
}

#outer #main p.character_counter {
  margin: 0.35em 0 0.7em !important;
  font-size: 0.72em !important;
  text-align: right !important;
}

#outer #main .footnote a,
#outer #main .footnote a.help {
  color: rgba(235, 98, 87, 0.8) !important;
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
  border-top: 1px solid rgba(233, 226, 208, 0.1) !important;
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
  background: rgba(233, 226, 208, 0.07) !important;
  background-image: none !important;
  color: #E9E2D0 !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  padding: 0.5em 0.9em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.95em !important;
  line-height: 1.5 !important;
}

#outer #main textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength,
#outer #main textarea.mce-editor {
  border-radius: 14px !important;
  padding: 0.8em 1em !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 1em !important;
  line-height: 1.7 !important;
  min-height: 9em !important;
  resize: vertical !important;
}

#outer #main select {
  padding-right: 2em !important;
  cursor: pointer !important;
}

#outer #main select[multiple],
#outer #main select[size] {
  border-radius: 14px !important;
  padding: 0.5em !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #1A3128 !important;
  color: #E9E2D0 !important;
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
  background: rgba(233, 226, 208, 0.07) !important;
  background-image: none !important;
  color: #E9E2D0 !important;
  border-color: #EB6257 !important;
  box-shadow: 0 0 0 3px rgba(235, 98, 87, 0.2) !important;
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
  width: 17px !important;
  height: 17px !important;
  min-width: 17px !important;
  margin: 0 0.5em 0 0 !important;
  padding: 0 !important;
  border: 1.5px solid rgba(235, 98, 87, 0.8) !important;
  border-radius: 5px !important;
  background: rgba(233, 226, 208, 0.07) !important;
  box-shadow: none !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  color: #E9E2D0 !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #EB6257 !important;
  border-color: #EB6257 !important;
}

#outer #main input[type="checkbox"]:checked:after {
  content: "" !important;
  position: absolute !important;
  top: 1px !important;
  left: 5px !important;
  width: 4px !important;
  height: 9px !important;
  border: solid #12261D !important;
  border-width: 0 2px 2px 0 !important;
  transform: rotate(45deg) !important;
  display: block !important;
}

#outer #main input[type="radio"]:checked:after {
  content: "" !important;
  position: absolute !important;
  top: 4px !important;
  left: 4px !important;
  width: 6px !important;
  height: 6px !important;
  border-radius: 50% !important;
  background: #12261D !important;
  display: block !important;
}

#outer #main input[type="checkbox"]:focus,
#outer #main input[type="radio"]:focus {
  box-shadow: 0 0 0 3px rgba(235, 98, 87, 0.2) !important;
}

#outer #main input[type="radio"] + label,
#outer #main input[type="checkbox"] + label {
  padding-left: 0 !important;
}

#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: rgba(233, 226, 208, 0.07) !important;
  color: #E9E2D0 !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  padding: 0.4em 0.5em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.85em !important;
}

#outer #main input[type="file"]::file-selector-button,
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: transparent !important;
  border: 1px solid rgba(235, 98, 87, 0.3) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: #EB6257 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.05em !important;
  font-size: 0.85em !important;
  padding: 0.45em 1.1em !important;
  margin-right: 0.9em !important;
  cursor: pointer !important;
}

#outer #main input[type="file"]::file-selector-button:hover,
#outer #main input[type="file"]::-webkit-file-upload-button:hover {
  background: #EB6257 !important;
  color: #12261D !important;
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
  padding: 0.3em 0.9em !important;
  background: rgba(235, 98, 87, 0.1) !important;
  border: 1px solid rgba(235, 98, 87, 0.25) !important;
  border-radius: 999px !important;
  color: #E9E2D0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.85em !important;
  letter-spacing: 0.02em !important;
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
  color: rgba(235, 98, 87, 0.9) !important;
  font-weight: normal !important;
  text-decoration: none !important;
}

#outer #main .autocomplete li.added .delete a:hover {
  color: #F2B96B !important;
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
  background: #1A3128 !important;
  background-image: none !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 14px !important;
  box-shadow: 0 22px 44px -24px rgba(0, 0, 0, 0.9) !important;
  overflow: hidden !important;
  color: #E9E2D0 !important;
}

.autocomplete .dropdown ul,
.autocomplete div.dropdown ul,
div.autocomplete.dropdown ul {
  background: transparent !important;
  border: none !important;
  color: #E9E2D0 !important;
  margin: 0 !important;
  padding: 0.3em 0 !important;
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
  color: #E9E2D0 !important;
  margin: 0 !important;
  padding: 0.5em 1em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.9em !important;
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
  background: #EB6257 !important;
  background-image: none !important;
  color: #12261D !important;
}

.autocomplete .dropdown p.notice,
.autocomplete div.dropdown .notice,
div.autocomplete.dropdown .notice,
div.autocomplete.dropdown p.notice,
.autocomplete .notice {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.5em 1em !important;
  color: rgba(233, 226, 208, 0.6) !important;
  font-size: 0.85em !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #F2B96B !important;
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
  padding: 0.5em 1em !important;
  background: rgba(242, 185, 107, 0.1) !important;
  border: none !important;
  border-left: 3px solid #F2B96B !important;
  border-radius: 0 12px 12px 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #F2B96B !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
  text-align: left !important;
  text-transform: none !important;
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
  color: #F2B96B !important;
  background: transparent !important;
}

#outer #main .html.form p.actions,
#outer #main .rtf.form p.actions,
#outer #main #content-html-form p.actions,
#outer #main #content-rtf-form p.actions {
  display: flex !important;
  column-gap: 0.35em !important;
  justify-content: flex-end !important;
  margin: 0 0 0.5em !important;
}

#outer #main .tox-tinymce {
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 14px !important;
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
  background: #1A3128 !important;
  background-image: none !important;
  border-color: rgba(233, 226, 208, 0.08) !important;
  box-shadow: none !important;
}

#outer #main .tox .tox-toolbar__group {
  border-color: rgba(233, 226, 208, 0.08) !important;
}

#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border: none !important;
  border-radius: 8px !important;
  box-shadow: none !important;
  color: #E9E2D0 !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #E9E2D0 !important;
}

#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus {
  background: rgba(235, 98, 87, 0.14) !important;
  color: #E9E2D0 !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover,
#outer #main .tox .tox-tbtn:active {
  background: #EB6257 !important;
  color: #12261D !important;
}

#outer #main .tox .tox-tbtn--enabled svg,
#outer #main .tox .tox-tbtn--enabled:hover svg,
#outer #main .tox .tox-tbtn:active svg {
  fill: #12261D !important;
}

#outer #main .tox .tox-tbtn--disabled svg,
#outer #main .tox .tox-tbtn--disabled:hover svg,
#outer #main .tox .tox-tbtn__select-chevron svg {
  fill: rgba(233, 226, 208, 0.3) !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: rgba(233, 226, 208, 0.5) !important;
}

#outer #main .tox .tox-statusbar__resize-handle svg {
  fill: rgba(233, 226, 208, 0.5) !important;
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
  border-left: 2px solid rgba(62, 122, 78, 0.35) !important;
  padding: 0 0 4em 40px !important;
  margin: 0 0 0 9px !important;
  overflow: visible !important;
}

#outer #main li.blurb:last-child {
  padding-bottom: 1.5em !important;
}

#outer #main li.blurb:before {
  content: "" !important;
  position: absolute !important;
  left: -10px !important;
  top: 30px !important;
  width: 18px !important;
  height: 18px !important;
  border-radius: 50% !important;
  background-image: radial-gradient(circle at 38% 32%, #FFE3DF 0, #EB6257 55%, #B5362E 100%) !important;
  box-shadow: 0 0 16px 4px rgba(235, 98, 87, 0.35),
    0 0 44px 12px rgba(235, 98, 87, 0.12) !important;
}

#outer #main li.blurb:after {
  content: "" !important;
  position: absolute !important;
  left: -5px !important;
  top: 22px !important;
  width: 8px !important;
  height: 8px !important;
  border-radius: 2px !important;
  background: #2C4437 !important;
}

#outer #main li.blurb:hover:before {
  box-shadow: 0 0 20px 6px rgba(235, 98, 87, 0.5),
    0 0 60px 18px rgba(235, 98, 87, 0.18) !important;
}

#outer #main li.blurb.draft:before,
#outer #main li.blurb.unread:before,
#outer #main li.blurb.mystery:before {
  background-image: radial-gradient(circle at 38% 32%, rgba(233, 226, 208, 0.9) 0, rgba(233, 226, 208, 0.45) 55%, rgba(233, 226, 208, 0.2) 100%) !important;
  box-shadow: 0 0 12px 3px rgba(233, 226, 208, 0.12) !important;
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

#outer #main .blurb .datetime,
#outer #main li.blurb .header .datetime {
  display: block !important;
  position: static !important;
  float: none !important;
  order: -2 !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  text-align: left !important;
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-size: 10.5px !important;
  line-height: 1.4 !important;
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
  margin: 0 0 0.25em 0 !important;
  padding: 0 !important;
  max-width: 92% !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-weight: normal !important;
  font-size: 27px !important;
  line-height: 1.28 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: #F2EBD9 !important;
  border: none !important;
  overflow-wrap: anywhere !important;
}

#outer #main .blurb h4.heading a:first-of-type:hover {
  color: #EB6257 !important;
  text-decoration: none !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a[rel="author"]:link,
#outer #main .blurb h4.heading a[rel="author"]:visited,
#outer #main .blurb h4.heading a[href*="/users/"],
#outer #main .blurb h4.heading a[href*="/collections/"] {
  display: inline-block !important;
  margin: 0.15em 0 0 !important;
  max-width: none !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 13.5px !important;
  line-height: 1.5 !important;
  text-transform: none !important;
  color: rgba(233, 226, 208, 0.6) !important;
  border: none !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover {
  color: #F5847A !important;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: ", " !important;
  font-size: 13.5px !important;
  font-style: italic !important;
  color: rgba(233, 226, 208, 0.4) !important;
}

#outer #main .blurb h4.heading img {
  display: inline-block !important;
  width: 13px !important;
  height: 13px !important;
  margin: 0 0 0 0.4em !important;
  vertical-align: baseline !important;
  opacity: 0.7 !important;
}

#outer #main .blurb h4.heading .status,
#outer #main .blurb h4.heading span.status {
  display: inline-block !important;
  margin: 0 0.4em 0.3em 0 !important;
  padding: 0.25em 0.8em !important;
  background: rgba(233, 226, 208, 0.06) !important;
  border-radius: 999px !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 10.5px !important;
  letter-spacing: 0.08em !important;
  text-transform: lowercase !important;
}

#outer #main .blurb h5.fandoms {
  text-align: left !important;
  margin: 0.45em 0 0 !important;
  padding: 0 !important;
  font-weight: normal !important;
  font-size: 1em !important;
  border: none !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.76em !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(235, 98, 87, 0.8) !important;
  border: none !important;
  background: none !important;
  padding: 0 !important;
}

#outer #main .blurb h5.fandoms a:hover {
  color: #EB6257 !important;
  text-decoration: underline !important;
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
  display: block !important;
  order: -1 !important;
  margin: 0 0 0.9em 0 !important;
  padding: 0 !important;
  list-style: none !important;
  text-align: left !important;
  line-height: 1.8 !important;
  white-space: normal !important;
}

#outer #main .blurb ul.required-tags li {
  display: inline-block !important;
  margin: 0 0.9em 0 0 !important;
  padding: 0 !important;
  line-height: 1.6 !important;
  vertical-align: middle !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 11px !important;
  font-weight: normal !important;
  letter-spacing: 0.05em !important;
  text-transform: lowercase !important;
  white-space: nowrap !important;
  color: rgba(233, 226, 208, 0.5) !important;
}

#outer #main .blurb .required-tags .rating-general-audience:after {
  content: "general" !important;
}

#outer #main .blurb .required-tags .rating-teen:after {
  content: "teen" !important;
}

#outer #main .blurb .required-tags .rating-mature:after {
  content: "mature" !important;
}

#outer #main .blurb .required-tags .rating-explicit:after {
  content: "explicit" !important;
}

#outer #main .blurb .required-tags .rating-notrated:after,
#outer #main .blurb .required-tags .rating-none:after {
  content: "not rated" !important;
}

#outer #main .blurb .required-tags .category-gen:after {
  content: "gen" !important;
}

#outer #main .blurb .required-tags .category-het:after {
  content: "f/m" !important;
}

#outer #main .blurb .required-tags .category-slash:after {
  content: "m/m" !important;
}

#outer #main .blurb .required-tags .category-femslash:after {
  content: "f/f" !important;
}

#outer #main .blurb .required-tags .category-multi:after {
  content: "multi" !important;
}

#outer #main .blurb .required-tags .category-other:after {
  content: "other" !important;
}

#outer #main .blurb .required-tags .warning-yes:after {
  content: "warnings" !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:after {
  content: "chose not to warn" !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  content: "finished" !important;
}

#outer #main .blurb .required-tags .complete-no:after {
  content: "unfinished" !important;
}

#outer #main .blurb .required-tags .rating-explicit:after,
#outer #main .blurb .required-tags .rating-mature:after,
#outer #main .blurb .required-tags .warning-yes:after {
  color: #F2B96B !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  color: rgba(235, 98, 87, 0.85) !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 12.5px !important;
  font-weight: normal !important;
  letter-spacing: 0.01em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.5) !important;
  text-decoration: none !important;
}

#outer a.tag:hover,
#outer #main .blurb .tags a.tag:hover,
#outer #main .blurb .tags a:hover {
  background: none !important;
  color: #EB6257 !important;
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
  font-weight: normal !important;
}

#outer #main .tags.commas li:after,
#outer #main ul.commas li:after {
  content: "" !important;
  margin: 0 !important;
}

#outer #main .blurb ul.tags li:not(:last-child):after,
#outer #main dl.meta dd ul.commas li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: " · " !important;
  color: rgba(233, 226, 208, 0.2) !important;
  margin: 0 0.15em !important;
}

#outer #main .blurb .tags li.relationships a.tag,
#outer #main dl.meta dd.relationship a.tag {
  color: rgba(235, 98, 87, 0.9) !important;
}

#outer #main .blurb .tags li.warnings a.tag,
#outer #main dl.meta dd.warning a.tag,
#outer #main dl.meta dd.rating a.tag[href*="Explicit"] {
  color: #F2B96B !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"],
#outer #main dl.meta dd.warning a.tag[href*="Apply"] {
  color: rgba(233, 226, 208, 0.4) !important;
}

#outer #main li.blurb blockquote.userstuff,
#outer #main li.blurb .summary,
#outer #main li.blurb .summary p,
#outer #main li.blurb blockquote.userstuff p {
  margin: 1.1em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  box-shadow: none !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 16px !important;
  line-height: 1.95 !important;
  color: rgba(233, 226, 208, 0.85) !important;
  max-width: none !important;
  text-align: left !important;
}

#outer #main li.blurb .summary p,
#outer #main li.blurb blockquote.userstuff p {
  margin: 0 !important;
}

#outer #main li.blurb blockquote.userstuff p + p {
  margin-top: 0.6em !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0.04em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.45) !important;
}

#outer #main li.blurb ul.series li strong {
  font-weight: normal !important;
  color: rgba(233, 226, 208, 0.7) !important;
}

#outer #main li.blurb ul.series li a {
  color: rgba(235, 98, 87, 0.85) !important;
  font-size: 13px !important;
  text-transform: none !important;
  letter-spacing: 0 !important;
}

#outer #main .blurb dl.stats,
#outer #main dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 1.2em 0 0 !important;
  padding: 0 !important;
  border: none !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.04em !important;
  font-size: 10.5px !important;
  line-height: 2 !important;
  color: rgba(233, 226, 208, 0.3) !important;
  margin: 0 0.35em 0 0 !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.02em !important;
  font-size: 11.5px !important;
  line-height: 2 !important;
  margin: 0 1.3em 0 0 !important;
  color: rgba(233, 226, 208, 0.6) !important;
}

#outer #main .blurb dl.stats dd.kudos {
  color: rgba(235, 98, 87, 0.8) !important;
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
  color: rgba(235, 98, 87, 0.85) !important;
}

#outer #main .blurb dl.stats dd a:hover,
#outer #main dl.meta dl.stats dd a:hover {
  color: #F5847A !important;
  text-decoration: underline !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb ul.actions {
  margin: 1em 0 0 !important;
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
  order: -3 !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 0.4em !important;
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
  margin: 0 10px 0 0 !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
  font-size: 10px !important;
  color: rgba(233, 226, 208, 0.38) !important;
}

#outer #main p.status .count:after,
#outer #main p.status span.count:after {
  content: " bookmarks" !important;
  letter-spacing: 0.14em !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .rec ~ .text {
  color: #F5847A !important;
  font-weight: normal !important;
  text-shadow: 0 0 12px rgba(235, 98, 87, 0.5) !important;
}

#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user,
#outer #main li.blurb > .user.module {
  background: rgba(233, 226, 208, 0.04) !important;
  border: none !important;
  border-radius: 14px !important;
  box-shadow: none !important;
  margin: 1.2em 0 0 0 !important;
  padding: 1em 1.3em !important;
  overflow-wrap: anywhere !important;
}

#outer #main .bookmark .user h5.byline,
#outer #main li.blurb .user.module h5.byline {
  margin: 0 0 0.2em !important;
  padding: 0 !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 0.95em !important;
  font-weight: normal !important;
  color: rgba(233, 226, 208, 0.6) !important;
}

#outer #main .bookmark .user h5.byline a {
  color: rgba(235, 98, 87, 0.85) !important;
}

#outer #main li.blurb .user .datetime,
#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb div.user p.datetime {
  position: static !important;
  float: none !important;
  display: block !important;
  order: 0 !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
}

#outer #main .blurb h6.meta.heading,
#outer #main li.blurb .user.module h6.meta.heading {
  display: inline !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 10.5px !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.35) !important;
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
  font-size: 12.5px !important;
}

#outer #main li.blurb .user.module ul.meta li:not(:last-child):after {
  content: " · " !important;
  color: rgba(233, 226, 208, 0.2) !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p,
#outer #main li.blurb .user.module blockquote.userstuff {
  max-width: none !important;
  text-align: left !important;
  margin: 0.4em 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: rgba(233, 226, 208, 0.85) !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 15px !important;
  line-height: 1.85 !important;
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
  border-radius: 12px !important;
  background: #1A3128 !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img,
#outer #main li.skin.blurb .header .icon img {
  display: block !important;
  width: 48px !important;
  height: 48px !important;
  border: none !important;
  border-radius: 12px !important;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading {
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main li.user.blurb .header h4.heading a:first-of-type,
#outer #main li.collection.blurb .header h4.heading a:first-of-type {
  font-size: 22px !important;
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
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 1em !important;
  font-weight: normal !important;
  color: rgba(233, 226, 208, 0.7) !important;
}

#outer #main li.user.short.blurb .header.module h5.byline a {
  color: rgba(235, 98, 87, 0.85) !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb p.datetime,
#outer #main.bookmarks-index li.user.short.blurb .header.module .datetime,
#outer #main ol.bookmark.index li.user.short.blurb .datetime {
  position: static !important;
  float: none !important;
  order: 3 !important;
  top: auto !important;
  right: auto !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0.4em 0 0 !important;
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
  background: rgba(233, 226, 208, 0.06) !important;
  box-shadow: none !important;
}

#outer #main .reading h4.viewed,
#outer #main .reading .deleted h4.viewed {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(233, 226, 208, 0.08) !important;
  margin: 1.2em 0 0 !important;
  padding: 0.9em 0 0 !important;
  color: rgba(233, 226, 208, 0.45) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 11.5px !important;
  font-weight: normal !important;
  letter-spacing: 0.04em !important;
  line-height: 2.2 !important;
  text-transform: lowercase !important;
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
  border-radius: 16px !important;
  background: #1A3128 !important;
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
  border-radius: 16px !important;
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
  color: #F2EBD9 !important;
}

#outer #main .listbox .heading a {
  color: #F2EBD9 !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.9em !important;
  color: rgba(233, 226, 208, 0.45) !important;
}

#outer #main .listbox > .index > li:not(.blurb) > a {
  color: #E9E2D0 !important;
}

#outer #main .listbox > .index > li:not(.blurb) > a:hover {
  color: #F5847A !important;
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
  margin: 0 0 0 9px !important;
}

#outer #main dl.index dt {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.75em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.45) !important;
}

#outer #main dl.index dd {
  background: transparent !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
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
  border-top: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.6em 0 !important;
  margin: 0 auto 2.8em !important;
  max-width: 44em !important;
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
  padding: 0.55em 1.6em 0.4em 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: right !important;
  color: rgba(233, 226, 208, 0.35) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  line-height: 1.8 !important;
  overflow-wrap: normal !important;
}

#outer #main dl.meta dt a {
  color: rgba(233, 226, 208, 0.35) !important;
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
  padding: 0.35em 0 !important;
  border: none !important;
  background: transparent !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 2 !important;
  color: rgba(233, 226, 208, 0.85) !important;
  overflow-wrap: anywhere !important;
}

#outer #main dl.meta dd a {
  color: #E9E2D0 !important;
}

#outer #main dl.meta dd a:hover {
  color: #F5847A !important;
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

#outer #main dl.meta dd.series .series,
#outer #main dl.meta dd.series .position {
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  font-size: 0.68em !important;
  color: rgba(233, 226, 208, 0.35) !important;
  margin: 0 0.35em 0 0 !important;
  line-height: 2 !important;
  white-space: nowrap !important;
  overflow-wrap: normal !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  font-size: 0.74em !important;
  margin: 0 1.3em 0 0 !important;
  color: rgba(233, 226, 208, 0.6) !important;
  line-height: 2 !important;
  white-space: nowrap !important;
  overflow-wrap: normal !important;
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
  column-gap: 0.35em !important;
  width: auto !important;
  margin: 0 0 1.75em 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: block !important;
  margin: 0 0 0.35em !important;
}

#workskin,
#outer #main #workskin {
  box-sizing: border-box !important;
  max-width: 33em !important;
  margin: 0 auto !important;
  padding: 0 0 3em !important;
  font-size: 1.15em !important;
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
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
}

#outer #main #workskin .userstuff {
  line-height: 2.08 !important;
  color: rgba(233, 226, 208, 0.88) !important;
}

#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  color: rgba(233, 226, 208, 0.88);
  background: transparent !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  margin: 2em 0 !important;
  padding: 0 0 0 1.8em !important;
  background: transparent !important;
  border: none !important;
  border-left: 1px solid rgba(235, 98, 87, 0.4) !important;
  border-radius: 0 !important;
  color: rgba(233, 226, 208, 0.68) !important;
  font-style: italic !important;
}

#outer #main .userstuff hr,
#outer #main #workskin .userstuff hr {
  border: 0 !important;
  width: 7em !important;
  height: 16px !important;
  margin: 3em auto !important;
  background: transparent !important;
  background-image: radial-gradient(circle at 12% 50%, rgba(235, 98, 87, 0.95) 2.5px, rgba(235, 98, 87, 0.2) 5px, rgba(0, 0, 0, 0) 8px),
    radial-gradient(circle at 50% 50%, rgba(235, 98, 87, 0.95) 2.5px, rgba(235, 98, 87, 0.2) 5px, rgba(0, 0, 0, 0) 8px),
    radial-gradient(circle at 88% 50%, rgba(235, 98, 87, 0.95) 2.5px, rgba(235, 98, 87, 0.2) 5px, rgba(0, 0, 0, 0) 8px) !important;
}

#outer #main .userstuff hr:after {
  content: none !important;
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp,
#workskin .userstuff tt,
#outer #main .userstuff pre,
#outer #main .userstuff code {
  background: rgba(233, 226, 208, 0.07) !important;
  color: #E9E2D0 !important;
  border: 1px solid rgba(233, 226, 208, 0.08) !important;
  border-radius: 6px !important;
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
  color: #E9E2D0 !important;
  border-color: rgba(233, 226, 208, 0.08) !important;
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
  color: #F2EBD9 !important;
  margin: 1.4em 0 0.6em !important;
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
  border-top: 1px solid rgba(233, 226, 208, 0.1) !important;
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
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-weight: normal !important;
  text-align: center !important;
  font-size: 1.8em !important;
  line-height: 1.32 !important;
  color: #F2EBD9 !important;
  background: none !important;
  border: none !important;
  margin: 0 0 0.3em !important;
  padding: 0 !important;
  text-shadow: 0 0 26px rgba(235, 98, 87, 0.3) !important;
  overflow-wrap: anywhere !important;
}

#outer #main #workskin .chapter h3.title,
#outer #main #workskin .chapter .title {
  font-size: 1.35em !important;
  margin: 0 0 1.4em !important;
  text-shadow: none !important;
}

#outer #main #workskin .preface .title a,
#outer #main #workskin .chapter .title a {
  background: none !important;
  border: none !important;
  color: #F2EBD9 !important;
  text-decoration: none !important;
}

#outer #main #workskin .preface .title a:hover,
#outer #main #workskin .chapter .title a:hover {
  color: #EB6257 !important;
}

#outer #main #workskin .preface .title img {
  width: 14px !important;
  height: 14px !important;
  vertical-align: middle !important;
  opacity: 0.7 !important;
}

#outer #main #workskin .preface .byline,
#outer #main #workskin .preface h3.byline {
  display: block !important;
  text-align: center !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 0.95em !important;
  font-weight: normal !important;
  color: rgba(233, 226, 208, 0.6) !important;
  border: none !important;
  margin: 0.4em 0 2.8em !important;
  padding: 0 !important;
}

#outer #main #workskin .preface .byline a {
  color: rgba(233, 226, 208, 0.75) !important;
  border: none !important;
}

#outer #main #workskin .preface .byline a:hover {
  color: #F5847A !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .end.notes.module,
#outer #main #workskin .preface div.series,
#outer #main #workskin .preface div.children,
#outer #main #workskin .preface div.associations {
  background: rgba(233, 226, 208, 0.045) !important;
  border: none !important;
  border-radius: 14px !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.07em !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  color: rgba(235, 98, 87, 0.7) !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-size: 0.95em !important;
  font-style: italic !important;
  color: rgba(233, 226, 208, 0.7) !important;
}

#outer #main #workskin .preface .jump,
#outer #main #workskin div.preface .jump {
  margin: 0.9em 0 0 !important;
  padding: 0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.04em !important;
  color: rgba(233, 226, 208, 0.45) !important;
}

#outer #main #workskin .preface .jump a {
  color: rgba(235, 98, 87, 0.8) !important;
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
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.9 !important;
  color: rgba(233, 226, 208, 0.75) !important;
}

#outer #main #workskin .preface div.series a,
#outer #main #workskin .preface div.children a,
#outer #main #workskin .preface span.series a {
  color: #EB6257 !important;
}

#workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#workskin div.userstuff.module > p:first-of-type:first-letter {
  float: left;
  margin: 0.08em 0.15em 0 0;
  padding: 0;
  font-family: "Iowan Old Style", "Palatino Linotype", Georgia, serif;
  font-size: 3.7em;
  line-height: 0.84;
  font-weight: normal;
  color: #EB6257;
  background: none;
  border: none;
  text-shadow: 0 0 26px rgba(235, 98, 87, 0.4);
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
  max-width: 40em !important;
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
  border-top: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 2.4em 0 !important;
  padding: 1.4em 0 !important;
  color: rgba(233, 226, 208, 0.6) !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 0.93em !important;
  line-height: 2 !important;
  text-align: left !important;
}

#outer #main p.kudos:before,
#outer #main #feedback p.kudos:before,
#outer #main .feedback p.kudos:before {
  content: "♥" !important;
  display: block !important;
  margin-bottom: 0.7em !important;
  color: #EB6257 !important;
  font-size: 0.95em !important;
  text-shadow: 0 0 16px rgba(235, 98, 87, 0.5) !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander,
#outer #main .kudos_collapser {
  color: rgba(233, 226, 208, 0.8) !important;
  background: none !important;
  border: none !important;
  padding: 0 !important;
  font: inherit !important;
  cursor: pointer !important;
}

#outer #main p.kudos a:hover,
#outer #main .kudos_expander:hover {
  color: #EB6257 !important;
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
  background: rgba(233, 226, 208, 0.045) !important;
  border: none !important;
  border-radius: 16px !important;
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
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  color: rgba(233, 226, 208, 0.5) !important;
}

#outer #main .post.comment h4.heading .byline,
#outer #main .post.comment h4.heading a {
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 1.25em !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: rgba(235, 98, 87, 0.9) !important;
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
  font-size: 0.75em !important;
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
  column-gap: 0.4em !important;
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
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  color: rgba(233, 226, 208, 0.5) !important;
  font-size: 0.74em !important;
  letter-spacing: 0.05em !important;
  text-transform: lowercase !important;
  padding: 0.55em 1.25em !important;
  cursor: pointer !important;
}

#outer #main .post.comment p.submit a:hover {
  color: #E9E2D0 !important;
  border-color: rgba(233, 226, 208, 0.4) !important;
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
  border-left: 1px solid rgba(233, 226, 208, 0.08) !important;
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
  border-top: 1px solid rgba(233, 226, 208, 0.09) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.7em 0 1.7em 38px !important;
  margin: 0 !important;
  overflow: visible !important;
}

#outer #main li.comment:before {
  content: "" !important;
  position: absolute !important;
  left: 4px !important;
  top: 2em !important;
  width: 11px !important;
  height: 11px !important;
  border-radius: 50% !important;
  background-image: radial-gradient(circle at 38% 32%, #FFE3DF 0, #EB6257 60%, #B5362E 100%) !important;
  box-shadow: 0 0 12px 3px rgba(235, 98, 87, 0.3) !important;
  border: none !important;
}

#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}

#outer #main li.comment.unread:before,
#outer #main .inbox li.unread:before {
  box-shadow: 0 0 14px 5px rgba(235, 98, 87, 0.55), 0 0 40px 14px rgba(235, 98, 87, 0.15) !important;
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
  margin: 0 0 0.8rem 0 !important;
  color: rgba(235, 98, 87, 0.9) !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: italic !important;
  font-size: 1em !important;
  font-weight: normal !important;
  line-height: 1.5 !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: rgba(235, 98, 87, 0.9) !important;
  border: none !important;
}

#outer #main li.comment .byline a:hover {
  color: #F5847A !important;
}

#outer #main li.comment .byline .parent,
#outer #main li.comment .byline .parent a {
  color: rgba(233, 226, 208, 0.55) !important;
}

#outer #main li.comment .byline .unreviewed,
#outer #main li.comment .byline .status {
  color: rgba(233, 226, 208, 0.45) !important;
  font-style: normal !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.72em !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main li.comment p.edited,
#outer #main .comment h4.byline .posted {
  display: block !important;
  float: none !important;
  clear: both !important;
  position: static !important;
  width: auto !important;
  margin: 0.3rem 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
  color: rgba(233, 226, 208, 0.3) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.04em !important;
  font-size: 0.7em !important;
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
  width: 54px !important;
  height: 54px !important;
  margin: 0 1rem 0.5rem 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-radius: 50% !important;
  box-shadow: none !important;
  overflow: hidden !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 54px !important;
  height: 54px !important;
  border: none !important;
  border-radius: 50% !important;
}

#outer #main li.comment .icon .anonymous,
#outer #main li.comment .icon .visitor,
#outer #main li.comment .icon span.icon {
  display: block !important;
  width: 54px !important;
  height: 54px !important;
  border-radius: 50% !important;
  background: rgba(233, 226, 208, 0.07) !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  overflow: hidden !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-style: normal !important;
  color: rgba(233, 226, 208, 0.85) !important;
  font-size: 0.95em !important;
  line-height: 1.95 !important;
}

#outer #main li.comment .userstuff p + p {
  margin-top: 0.7em !important;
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
  color: rgba(233, 226, 208, 0.5) !important;
  font-size: 0.85em !important;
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
  width: 13px !important;
  height: 13px !important;
  min-width: 13px !important;
  margin: 0 !important;
  border-radius: 4px !important;
}

#outer #main li.comment ul.actions label:hover input[type="checkbox"] {
  border-color: #12261D !important;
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
  border-left: 2px solid rgba(62, 122, 78, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.4em 0 0.4em 1.4em !important;
  color: #E9E2D0 !important;
}

form.filters {
  margin-top: 1.2em;
}

#outer #main form.filters.filtering,
#outer #main .filtering form.filters,
#outer #main .filtering .filters {
  background: #1A3128 !important;
  border-left: 1px solid rgba(233, 226, 208, 0.16) !important;
  box-shadow: 0 0 60px rgba(0, 0, 0, 0.6) !important;
  padding: 1em 1.2em 1.4em !important;
}

.inbox {
  float: left;
  clear: left;
  box-sizing: border-box;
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
  border-top: 1px solid rgba(233, 226, 208, 0.08) !important;
  margin: 1em 0 !important;
  padding: 0.9em 0 0 !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.35em !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 0 0.35em !important;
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
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 999px !important;
  color: rgba(233, 226, 208, 0.6) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.74em !important;
  letter-spacing: 0.05em !important;
  text-transform: lowercase !important;
  padding: 0.55em 1.25em !important;
  cursor: pointer !important;
}

#outer #main fieldset.actions a:hover {
  color: #E9E2D0 !important;
  border-color: rgba(233, 226, 208, 0.4) !important;
  text-decoration: none !important;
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
  color: #E9E2D0 !important;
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
  padding: 0.6em 1em !important;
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
  color: rgba(233, 226, 208, 0.5) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
}

#outer #main .filters dt.sort label,
#outer #main .filters dt.search label,
#outer #main .filters dt.autocomplete label,
#outer #main .filters dt.language label,
#outer #main .filters .range dt label {
  font-size: 1em !important;
  color: rgba(233, 226, 208, 0.5) !important;
}

#outer #main .filters dt.heading,
#outer #main #work-filters dt.heading,
#outer #main #bookmark-filters dt.heading {
  margin: 1.8em 0 0.4em !important;
  padding: 0 0 0.35em !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.1) !important;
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
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.2em !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: normal !important;
  color: #F2EBD9 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .filters .filter-toggle,
#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle,
#outer #main #bookmark-filters dt.filter-toggle {
  margin: 0.2em 0 0 !important;
  padding: 0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.8em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.7) !important;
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
  color: rgba(233, 226, 208, 0.7) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 1em !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  text-align: left !important;
  white-space: normal !important;
  cursor: pointer !important;
}

#outer #main .filters .expander:before,
#outer #main #work-filters .expander:before {
  content: "" !important;
  position: absolute !important;
  left: 0 !important;
  top: 0.95em !important;
  width: 5px !important;
  height: 5px !important;
  border-right: 1.5px solid rgba(235, 98, 87, 0.8) !important;
  border-bottom: 1.5px solid rgba(235, 98, 87, 0.8) !important;
  transform: rotate(-45deg) !important;
}

#outer #main .filters .expanded .expander:before,
#outer #main #work-filters .expanded .expander:before {
  transform: rotate(45deg) !important;
  top: 0.8em !important;
}

#outer #main .filters .expander:hover,
#outer #main .filters .expander:focus {
  color: #F5847A !important;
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
  width: 14px !important;
  height: 14px !important;
  min-width: 14px !important;
  margin: 0 0.5em 0 0 !important;
  vertical-align: text-bottom !important;
  border-radius: 4px !important;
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
  color: rgba(233, 226, 208, 0.75) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.85em !important;
  letter-spacing: 0.01em !important;
  cursor: pointer !important;
}

#outer #main .filters input:checked + .indicator + span,
#outer #main .filters input:checked ~ span,
#outer #main #inbox-filters input:checked ~ span {
  color: #F5847A !important;
  font-weight: normal !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count {
  margin-left: 0.3em !important;
  font-size: 0.85em !important;
  color: rgba(233, 226, 208, 0.35) !important;
}

#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters input[type="text"],
#outer #main .filters select {
  width: 100% !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  font-size: 0.9em !important;
}

#outer #main .filters .range dd,
#outer #main .filters .more dd.search,
#outer #main .filters .more dt.search {
  margin: 0 0 0.4em !important;
}

#outer #main .filters .warning {
  font-weight: normal !important;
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

#stat_chart,
#outer #main.stats-index > .navigation.actions,
#outer #main.stats-index > .module.actions,
#outer #main.stats-index ol.year.actions,
#outer #main.stats-index > h3.heading {
  display: none !important;
}

#outer #main.stats-index dl.statistics {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 0 2rem !important;
  padding: 0.6em 2em !important;
  background: #1A3128 !important;
  border: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 16px !important;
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
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  background: transparent !important;
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
  font-size: 0.66em !important;
  font-weight: normal !important;
  line-height: 1 !important;
  white-space: nowrap !important;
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
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  background: transparent !important;
  text-align: right !important;
  color: #F5847A !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  text-transform: none !important;
  letter-spacing: normal !important;
  font-size: 1.7em !important;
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
  color: rgba(233, 226, 208, 0.5) !important;
  font-size: 0.8em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
}

#outer #main.stats-index select,
#outer #main.stats-index form select {
  width: auto !important;
  min-width: 8em !important;
  font-size: 0.85em !important;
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
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  padding: 1rem 0 !important;
  margin: 0 !important;
  width: 100% !important;
  text-align: left !important;
  color: #E9E2D0 !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5,
#outer #main.stats-index ul.statistics > li > h4,
#outer #main.stats-index ul.statistics > li > h5 {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-weight: normal !important;
  text-transform: none !important;
  color: #F2EBD9 !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main.stats-index ul.statistics > li > h4,
#outer #main.stats-index .index h4 {
  font-size: 1.5em !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  padding-bottom: 0.3em !important;
  margin: 2rem 0 0.3rem !important;
}

#outer #main.stats-index ul.statistics > li > h5,
#outer #main.stats-index .index h5 {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.4) !important;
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
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 1.05em !important;
  color: rgba(233, 226, 208, 0.6) !important;
}

#outer #main.stats-index .index li > dl > dt a {
  color: #E9E2D0 !important;
  font-size: 1.05em !important;
}

#outer #main.stats-index .index li > dl > dt a:hover {
  color: #F5847A !important;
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
}

#outer #main.stats-index dl.stats {
  float: none !important;
  clear: none !important;
  display: block !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats dt,
#outer #main.stats-index dl.stats dt.kudos {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.04em !important;
  font-size: 10.5px !important;
  color: rgba(233, 226, 208, 0.3) !important;
  margin: 0 0.35em 0 0 !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index dl.stats dd.kudos {
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  font-size: 11.5px !important;
  color: rgba(233, 226, 208, 0.6) !important;
  margin: 0 1.2em 0 0 !important;
}

#outer #main.stats-index dl.stats dd.kudos {
  color: rgba(235, 98, 87, 0.8) !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 1.4em 0 0 0 !important;
  padding: 0.4em 2em !important;
  background: #1A3128 !important;
  border: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 16px !important;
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
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  background: transparent !important;
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 0.95em !important;
  text-align: left !important;
  text-transform: none !important;
  letter-spacing: normal !important;
  overflow-wrap: anywhere !important;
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
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  background: transparent !important;
}

#outer #main.subscriptions-index dl.subscription.index dt:last-of-type,
#outer #main.subscriptions-index dl.subscription.index dd:last-of-type {
  border-bottom: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #E9E2D0 !important;
  text-decoration: none !important;
  font-size: 1.15em !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: rgba(233, 226, 208, 0.45) !important;
  font-style: italic !important;
  font-size: 1em !important;
}

#outer #main.subscriptions-index form.edit_subscription {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  font-size: 0.66em !important;
  white-space: nowrap !important;
}

#outer #main.works-navigate ol.chapter.index {
  list-style: none !important;
  margin: 1.2em 0 0 0 !important;
  padding: 0.4em 2em !important;
  background: #1A3128 !important;
  border: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 16px !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
  margin: 0 !important;
  padding: 0.95em 0 !important;
}

#outer #main.works-navigate ol.chapter.index li:last-child {
  border-bottom: none !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #E9E2D0 !important;
  text-decoration: none !important;
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  font-size: 1.05em !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #F5847A !important;
  text-decoration: underline !important;
}

#outer #main.works-navigate .datetime {
  display: inline !important;
  margin-left: 0.8em !important;
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-size: 0.7em !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
}

#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite {
  order: 1 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 48% !important;
  margin: 0 0 2.5em 0 !important;
}

#outer #main .splash > .latest,
#outer #main .splash > .latest.messages,
#outer #main .splash > .messages,
#outer #main .splash > .module.messages {
  order: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 48% !important;
  margin: 0 0 2.5em 0 !important;
}

#outer #main .splash > .random,
#outer #main .splash > .random.readings,
#outer #main .splash > .readings {
  order: 3 !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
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
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 1.3em !important;
  color: #F2EBD9 !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  padding: 0 0 0.35em !important;
  margin: 0 0 0.8em !important;
}

#outer #main .splash .favorite li a,
#outer #main .splash li a {
  background: transparent !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.95em !important;
  color: #E9E2D0 !important;
}

#outer #main .splash .favorite li a:hover {
  color: #F5847A !important;
}

#outer #main.home .browse ul {
  display: grid !important;
  grid-template-columns: 1fr !important;
  margin: 0 !important;
  padding: 0 2em !important;
  list-style: none !important;
  background: #1A3128 !important;
  border: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 16px !important;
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
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
}

#outer #main.home .browse li:last-child {
  border-bottom: none !important;
}

#outer #main.home .browse li a {
  display: block !important;
  position: relative !important;
  padding: 1.05em 0 1.05em 2.8em !important;
  background: none !important;
  color: #E9E2D0 !important;
  text-decoration: none !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 20px !important;
  text-transform: none !important;
  line-height: 1.25 !important;
}

#outer #main.home .browse li a:before {
  position: absolute !important;
  left: 0 !important;
  top: 24px !important;
  color: #EB6257 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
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
  color: #F5847A !important;
  text-decoration: underline !important;
}

#outer #main.home .browse p {
  font-family: Charter, "Sitka Text", Cambria, Georgia, serif !important;
  color: rgba(233, 226, 208, 0.62) !important;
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
  border: 1px solid rgba(233, 226, 208, 0.12) !important;
  border-radius: 14px !important;
  border-collapse: separate !important;
  border-spacing: 0 !important;
  color: #E9E2D0 !important;
  width: 100% !important;
  margin: 1em 0 1.6em !important;
  overflow: hidden !important;
}

#outer #main caption {
  text-align: left !important;
  padding: 0 0 0.5em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.75em !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  color: rgba(233, 226, 208, 0.45) !important;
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
  background: rgba(233, 226, 208, 0.04) !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  padding: 0.7em 1em !important;
  color: rgba(233, 226, 208, 0.45) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.74em !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  text-transform: lowercase !important;
  text-align: left !important;
}

#outer #main td,
td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.07) !important;
  padding: 0.7em 1em !important;
  color: #E9E2D0 !important;
  font-size: 0.92em !important;
  vertical-align: middle !important;
}

#outer #main tbody tr:last-child td {
  border-bottom: none !important;
}

#outer #main tbody tr:hover td {
  background: rgba(233, 226, 208, 0.03) !important;
}

#outer #main tfoot td {
  border-top: 1px solid rgba(233, 226, 208, 0.12) !important;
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
  background: rgba(235, 98, 87, 0.08) !important;
  background-image: none !important;
  color: #E9E2D0 !important;
  border: none !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  padding: 0.9em 1.3em !important;
  margin: 0 0 1.2em !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.9em !important;
  line-height: 1.6 !important;
}

#outer #main .caution,
#outer #main .flash.caution,
.caution,
.flash.caution {
  background: rgba(235, 98, 87, 0.12) !important;
  color: #F5847A !important;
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
  background: rgba(242, 185, 107, 0.1) !important;
  color: #E9E2D0 !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #F5847A !important;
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
  background: rgba(233, 226, 208, 0.04) !important;
  background-image: none !important;
  border: 1px solid rgba(233, 226, 208, 0.08) !important;
  border-radius: 14px !important;
  box-shadow: none !important;
  color: #E9E2D0 !important;
  margin: 1em 0 !important;
  padding: 1.25em 1.75em !important;
  list-style: none !important;
}

#outer #main ul.notes li,
#outer #main ul.notes li a {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #E9E2D0 !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.92em !important;
  line-height: 1.7 !important;
}

#outer #main ul.notes li a {
  color: #F5847A !important;
}

#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content,
#modal .content {
  background: #1A3128 !important;
  background-image: none !important;
  color: #E9E2D0 !important;
  border: 1px solid rgba(233, 226, 208, 0.16) !important;
  border-radius: 16px !important;
  box-shadow: 0 30px 60px -30px rgba(0, 0, 0, 0.9) !important;
}

#modal .heading,
#outer #tos_prompt .heading,
#modal h2,
#modal h3 {
  color: #F2EBD9 !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.12) !important;
  padding-bottom: 0.4em !important;
}

#outer #tos_prompt a,
#modal a {
  color: #F5847A !important;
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
  border: 1px solid rgba(235, 98, 87, 0.3) !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: #EB6257 !important;
  text-transform: lowercase !important;
  font-size: 0.8em !important;
  padding: 0.5em 1.2em !important;
}

#modal .action:hover,
#modal .actions a:hover,
#modal button:hover {
  background: #EB6257 !important;
  color: #12261D !important;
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
  color: rgba(235, 98, 87, 0.7) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  vertical-align: middle !important;
}

#outer .symbol.question span,
#outer a.question span,
#outer .symbol span {
  display: inline-block !important;
  box-sizing: border-box !important;
  min-width: 1.5em !important;
  height: 1.5em !important;
  border: 1px solid rgba(235, 98, 87, 0.45) !important;
  border-radius: 50% !important;
  background: transparent !important;
  background-image: none !important;
  color: rgba(235, 98, 87, 0.8) !important;
  font-size: 0.72em !important;
  line-height: 1.4em !important;
  text-align: center !important;
  padding: 0 0.3em !important;
}

#outer a.question:hover span,
#outer .symbol.question a:hover span {
  background: #EB6257 !important;
  color: #12261D !important;
  border-color: #EB6257 !important;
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
  filter: brightness(0) invert(88%) sepia(10%) saturate(300%) hue-rotate(350deg) !important;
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
  color: rgba(233, 226, 208, 0.38) !important;
  border: none !important;
  border-top: 1px solid rgba(233, 226, 208, 0.08) !important;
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
  color: rgba(233, 226, 208, 0.62) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 0.64em !important;
  font-weight: normal !important;
  margin: 0 0 1em 0 !important;
  padding: 0 0 0.6em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(233, 226, 208, 0.08) !important;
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
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 0.78em !important;
  line-height: 2 !important;
  letter-spacing: 0.02em !important;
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
  color: rgba(233, 226, 208, 0.38) !important;
  font-family: "Avenir Next", Avenir, Corbel, "Segoe UI", sans-serif !important;
  font-size: 1em !important;
  font-weight: normal !important;
  line-height: 2 !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  cursor: pointer !important;
}

#footer ul li form.button_to button {
  font-size: 1em !important;
}

#footer a:hover,
#footer .menu li button:hover {
  background: transparent !important;
  color: #F5847A !important;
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
  color: #E9E2D0 !important;
}

#outer #main .clear {
  clear: both !important;
}

#outer #main li.blurb:before {
  box-shadow: none !important;
  filter: brightness(0.34) saturate(0.6) !important;
  opacity: 0.9 !important;
  z-index: 2 !important;
  transition: box-shadow 0.45s ease, transform 0.45s ease, filter 0.45s ease, opacity 0.45s ease !important;
}

#outer #main li.blurb:after {
  background: #243A2E !important;
  z-index: 3 !important;
}

#outer #main li.blurb:after {
  transition: background 0.45s ease, box-shadow 0.45s ease !important;
}

#outer #main .blurb h4.heading a:first-of-type,
#outer #main .blurb h5.fandoms a,
#outer #main .blurb .tags a.tag,
#outer #main li.blurb blockquote.userstuff,
#outer #main li.blurb .summary p {
  transition: color 0.45s ease, text-shadow 0.45s ease !important;
}

#outer #main li.blurb:hover:before {
  filter: brightness(1) saturate(1) !important;
  opacity: 1 !important;
  transform: scale(1.4) !important;
  background-image: radial-gradient(circle at 38% 32%, #FFFFFF 0, #FFF1D2 28%, #F5847A 58%, #EB6257 100%) !important;
  box-shadow: 0 0 26px 10px rgba(235, 98, 87, 0.8),
    0 0 70px 40px rgba(235, 98, 87, 0.35),
    0 0 120px 120px rgba(235, 98, 87, 0.12) !important;
}

#outer #main li.blurb:hover:after {
  background: #FFE3DF !important;
  box-shadow: 0 0 8px 2px rgba(235, 98, 87, 0.7) !important;
}

#outer #main ol.index > li.blurb:hover,
#outer #main ul.index > li.blurb:hover,
#outer #main li.blurb:hover {
  background-image: radial-gradient(520px 150px at 1px 108px, rgba(235, 98, 87, 0.18) 0, rgba(235, 98, 87, 0.06) 45%, rgba(235, 98, 87, 0) 78%) !important;
}

#outer #main li.blurb:hover h4.heading a:first-of-type {
  color: #F2EBD9 !important;
  background-image: radial-gradient(560px 200px at -42px -14px, #FFFFFF 0, #FFFAF0 12%, #F7F0E1 38%, #F2EBD9 70%, #F2EBD9 100%) !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: transparent !important;
  text-shadow: 0 0 15px rgba(235, 98, 87, 0.24) !important;
}

#outer #main li.blurb:hover h5.fandoms a {
  color: #F5847A !important;
}

#outer #main li.blurb:hover .tags a.tag {
  color: rgba(242, 235, 217, 0.75) !important;
}

#outer #main li.blurb:hover .tags li.relationships a.tag {
  color: #F5847A !important;
}

#outer #main li.blurb:hover .tags li.warnings a.tag {
  color: #F7CD92 !important;
}

#outer #main li.blurb:hover blockquote.userstuff,
#outer #main li.blurb:hover .summary p {
  color: #F2EBD9 !important;
}

#outer #main li.blurb > .header:before,
#outer #main li.blurb > .header.module:before {
  content: "" !important;
  position: absolute !important;
  left: -8px !important;
  top: -201px !important;
  width: 14px !important;
  height: 480px !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 7px !important;
  box-shadow: none !important;
  background: transparent !important;
  background-image: linear-gradient(180deg, rgba(255, 241, 210, 0) 0, rgba(255, 241, 210, 0.03) 10%, rgba(255, 241, 210, 0.09) 20%, rgba(255, 241, 210, 0.2) 29%, rgba(255, 241, 210, 0.4) 37%, rgba(255, 241, 210, 0.68) 44%, rgba(255, 241, 210, 0.94) 49%, rgba(255, 241, 210, 1) 50%, rgba(255, 241, 210, 0.94) 51%, rgba(255, 241, 210, 0.68) 56%, rgba(255, 241, 210, 0.4) 63%, rgba(255, 241, 210, 0.2) 71%, rgba(255, 241, 210, 0.09) 80%, rgba(255, 241, 210, 0.03) 90%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 50% 50% at 50% 50%, rgba(235, 98, 87, 0.5) 0, rgba(235, 98, 87, 0.28) 30%, rgba(235, 98, 87, 0.1) 60%, rgba(235, 98, 87, 0.02) 85%, rgba(235, 98, 87, 0) 100%) !important;
  background-size: 2px 100%, 100% 100% !important;
  background-position: 6px 0, 0 0 !important;
  background-repeat: no-repeat !important;
  opacity: 0 !important;
  transition: opacity 0.55s ease !important;
  z-index: 0 !important;
}

#outer #main li.blurb:hover > .header:before,
#outer #main li.blurb:hover > .header.module:before {
  opacity: 1 !important;
}

#outer #main li.bookmark.blurb > .header:before,
#outer #main li.bookmark.blurb > .header.module:before {
  top: -223px !important;
}

#outer #main li.user.blurb:not(.short) > .header:before,
#outer #main li.pseud.blurb > .header:before,
#outer #main li.collection.blurb > .header:before,
#outer #main li.skin.blurb > .header:before,
#outer #main li.tagset.blurb > .header:before {
  left: -48px !important;
}

#outer #main li.user.short.blurb:hover:before {
  transform: scale(1.2) !important;
  box-shadow: 0 0 14px 5px rgba(235, 98, 87, 0.45),
    0 0 38px 18px rgba(235, 98, 87, 0.15),
    0 0 70px 55px rgba(235, 98, 87, 0.05) !important;
}

#outer #main li.user.short.blurb > .header:before,
#outer #main li.user.short.blurb > .header.module:before {
  top: -91px !important;
  height: 260px !important;
}

#outer #main li.user.short.blurb:hover > .header:before,
#outer #main li.user.short.blurb:hover > .header.module:before {
  opacity: 0.5 !important;
}

#outer #main ol.index > li.user.short.blurb:hover,
#outer #main ul.index > li.user.short.blurb:hover,
#outer #main li.user.short.blurb:hover {
  background-image: none !important;
}

#outer #main li.comment:before {
  box-shadow: none !important;
  filter: brightness(0.34) saturate(0.6) !important;
  opacity: 0.9 !important;
  transition: box-shadow 0.4s ease, transform 0.4s ease, filter 0.4s ease, opacity 0.4s ease !important;
}

#outer #main li.comment.unread:before,
#outer #main .inbox li.unread:before {
  filter: brightness(1) saturate(1) !important;
  opacity: 1 !important;
  box-shadow: 0 0 12px 3px rgba(235, 98, 87, 0.45) !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment .byline,
#outer #main li.comment .byline a,
#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff p {
  transition: color 0.4s ease, text-shadow 0.4s ease !important;
}

#outer #main li.comment:hover:not(:has(li.comment:hover)):before {
  filter: brightness(1) saturate(1) !important;
  opacity: 1 !important;
  transform: scale(1.5) !important;
  background-image: radial-gradient(circle at 38% 32%, #FFFFFF 0, #FFF1D2 30%, #F5847A 60%, #EB6257 100%) !important;
  box-shadow: 0 0 14px 5px rgba(235, 98, 87, 0.8),
    0 0 40px 18px rgba(235, 98, 87, 0.3),
    0 0 70px 50px rgba(235, 98, 87, 0.1) !important;
}

#outer #main li.comment:hover > h4.heading,
#outer #main li.comment:hover > h4.heading a,
#outer #main li.comment:hover > .byline a {
  color: #FFE3DF !important;
  text-shadow: 0 0 18px rgba(235, 98, 87, 0.6) !important;
}

#outer #main li.comment:hover > blockquote.userstuff,
#outer #main li.comment:hover > blockquote.userstuff p {
  color: #F2EBD9 !important;
}

#outer #main.dashboard > h2.heading,
#outer #main.dashboard .primary.header h2.heading {
  position: relative !important;
  margin-bottom: 0.9em !important;
  transition: color 0.5s ease, text-shadow 0.5s ease !important;
}

#outer #main.dashboard > h2.heading:before,
#outer #main.dashboard .primary.header h2.heading:before,
#outer #main.dashboard > h2.heading:after,
#outer #main.dashboard .primary.header h2.heading:after {
  content: "" !important;
  display: block !important;
  width: 100% !important;
  height: 76px !important;
  padding: 0 !important;
  border: none !important;
  background-color: transparent !important;
  background-repeat: no-repeat !important;
}

#outer #main.dashboard > h2.heading:after,
#outer #main.dashboard .primary.header h2.heading:after {
  margin: 24px 0 0 !important;
  background-image: linear-gradient(to bottom left, transparent 33%, #3E7A4E 43%, #3E7A4E 57%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 25%, #3E7A4E 40%, #3E7A4E 60%, transparent 75%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 545.01% 535.4px at 0.81% -524.7px, transparent 99.73%, #3E7A4E 99.84%, #3E7A4E 100.16%, transparent 100.27%),
    radial-gradient(ellipse 545.01% 535.4px at 99.19% 537.4px, transparent 99.73%, #3E7A4E 99.84%, #3E7A4E 100.16%, transparent 100.27%),
    radial-gradient(ellipse 425.23% 307.4px at 1.11% 309.4px, transparent 99.53%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.47%),
    radial-gradient(ellipse 425.23% 307.4px at 98.89% -297.2px, transparent 99.53%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.47%),
    radial-gradient(ellipse 587.91% 498.2px at 0.94% -489.2px, transparent 99.71%, #3E7A4E 99.83%, #3E7A4E 100.17%, transparent 100.29%),
    radial-gradient(ellipse 587.91% 498.2px at 99.06% 500.2px, transparent 99.71%, #3E7A4E 99.83%, #3E7A4E 100.17%, transparent 100.29%),
    radial-gradient(ellipse 339.44% 245px at 1.11% 247px, transparent 99.41%, #3E7A4E 99.65%, #3E7A4E 100.35%, transparent 100.59%),
    radial-gradient(ellipse 339.44% 245px at 98.89% -232.6px, transparent 99.41%, #3E7A4E 99.65%, #3E7A4E 100.35%, transparent 100.59%),
    radial-gradient(ellipse 486.09% 425.7px at 0.91% -414.9px, transparent 99.66%, #3E7A4E 99.8%, #3E7A4E 100.2%, transparent 100.34%),
    radial-gradient(ellipse 486.09% 425.7px at 99.09% 427.7px, transparent 99.66%, #3E7A4E 99.8%, #3E7A4E 100.2%, transparent 100.34%),
    radial-gradient(ellipse 378.89% 246.6px at 1.23% 248.6px, transparent 99.41%, #3E7A4E 99.66%, #3E7A4E 100.34%, transparent 100.59%),
    radial-gradient(ellipse 378.89% 246.6px at 98.77% -236.3px, transparent 99.41%, #3E7A4E 99.66%, #3E7A4E 100.34%, transparent 100.59%),
    radial-gradient(ellipse 258.67% 158px at 1.31% -144.4px, transparent 99.08%, #3E7A4E 99.46%, #3E7A4E 100.54%, transparent 100.92%),
    radial-gradient(ellipse 258.67% 158px at 98.69% 160px, transparent 99.08%, #3E7A4E 99.46%, #3E7A4E 100.54%, transparent 100.92%) !important;
  background-size: 1.5px 7.3px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 5.1px, 4.4px 2.7px, 9.1px 12.9px, 0.8px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 1px 4.7px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.6px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.6px, 4.4px 2.7px, 9.1px 12.9px, 1px 5px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.1px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 6px, 4.4px 2.7px, 9.1px 12.9px, 1.6px 7px, 4.4px 2.7px, 9.1px 12.9px, 1px 6px, 4.4px 2.7px, 9.1px 12.9px, 9.82% 12.8px, 9.82% 12.8px, 7.23% 12.2px, 7.23% 12.2px, 8.47% 11px, 8.47% 11px, 7.22% 14.4px, 7.22% 14.4px, 8.76% 12.8px, 8.76% 12.8px, 6.51% 12.3px, 6.51% 12.3px, 6.11% 15.6px, 6.11% 15.6px !important;
  background-position: 4.37% 22.3px, 4.35% 29.6px, 4.27% 31.1px, 13.97% 12.8px, 13.94% 17.9px, 13.92% 19.4px, 25.25% 27.6px, 25.1% 32.4px, 24.87% 34.1px, 30.31% 29px, 30.23% 33.7px, 30.07% 35.4px, 38.6% 19.7px, 38.55% 25.2px, 38.46% 26.9px, 49.37% 18.9px, 49.37% 24.5px, 49.35% 26.3px, 58.46% 35.9px, 58.52% 40.9px, 58.59% 42.6px, 70.13% 23.3px, 70.2% 29.4px, 70.26% 31.1px, 77.6% 18.7px, 77.78% 24.7px, 78.08% 26.2px, 85.63% 32.4px, 85.84% 39.4px, 86.17% 40.9px, 94.02% 27.6px, 94.16% 33.6px, 94.32% 35.3px, -5.53% 19.6px, 5.19% 10.8px, 15.46% 10.8px, 23.08% 19.1px, 31.12% 20.3px, 40.2% 13.3px, 48.62% 13.3px, 56.22% 23.7px, 64.91% 25.3px, 74.33% 16.5px, 81.74% 16.5px, 88.53% 24.9px, 94.91% 21.5px, 101.25% 9.9px !important;
  filter: brightness(1) !important;
  transition: filter 0.9s ease !important;
}

#outer #main.dashboard > h2.heading:before,
#outer #main.dashboard .primary.header h2.heading:before {
  position: absolute !important;
  left: 0 !important;
  right: 0 !important;
  bottom: -24px !important;
  height: 124px !important;
  z-index: 1 !important;
  margin: 0 !important;
  filter: drop-shadow(0 0 2px rgba(255, 255, 255, 0.35)) !important;
  transition: background-size 1s linear -0.5s !important;
}

#outer #main.dashboard > h2.heading:before,
#outer #main.dashboard .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 4.69% 61.6px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 4.69% 61.6px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 4.55% 59.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 14.25% bottom 74.1px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 14.25% bottom 74.1px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 14.12% bottom 76.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 25.09% bottom 59.5px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 25.09% bottom 59.5px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 24.96% bottom 61.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 30.26% 65.8px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 30.26% 65.8px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 30.12% 63.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 38.57% bottom 66.6px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 38.57% bottom 66.6px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 38.43% bottom 68.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 49.35% bottom 67.3px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 49.35% bottom 67.3px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 49.22% bottom 69.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 58.51% bottom 50.9px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 58.51% bottom 50.9px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 58.38% bottom 53px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 70.07% 61.6px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 70.07% 61.6px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 69.93% 59.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 77.83% bottom 67.4px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 77.83% bottom 67.4px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 77.69% bottom 69.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 85.84% 71.4px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 85.84% 71.4px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 85.7% 69.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 93.91% bottom 58.3px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 93.91% bottom 58.3px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 93.78% bottom 60.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard > h2.heading:hover,
#outer #main.dashboard .primary.header h2.heading:hover {
  color: #FFF6E3 !important;
  text-shadow: 0 0 14px rgba(255, 232, 190, 0.4) !important;
}

#outer #main.dashboard > h2.heading:hover:after,
#outer #main.dashboard .primary.header h2.heading:hover:after {
  filter: brightness(1.35) !important;
  transition: filter 1.4s ease 0.3s !important;
}

#outer #main.dashboard > h2.heading:hover:before,
#outer #main.dashboard .primary.header h2.heading:hover:before {
  background-size: 100% 874.9px, 100% 874.9px, 100% 874.9px, 100% 277.5px, 100% 277.5px, 100% 277.5px, 100% 121.2px, 100% 121.2px, 100% 121.2px, 100% 89.7px, 100% 89.7px, 100% 89.7px, 100% 464.3px, 100% 464.3px, 100% 464.3px, 100% 118.7px, 100% 118.7px, 100% 118.7px, 100% 86.2px, 100% 86.2px, 100% 86.2px, 100% 575.3px, 100% 575.3px, 100% 575.3px, 100% 213px, 100% 213px, 100% 213px, 100% 310.8px, 100% 310.8px, 100% 310.8px, 100% 153.5px, 100% 153.5px, 100% 153.5px !important;
  transition: background-size 1.8s ease-in -0.31s !important;
}

#outer #main.dashboard .primary.header h2.heading {
  flex-wrap: wrap !important;
  margin-bottom: 0.3em !important;
}

#outer #main.dashboard .primary.header h2.heading:after {
  flex: 0 0 100% !important;
}

#outer #main.dashboard.users-show > h2.heading:after,
#outer #main.dashboard.users-show .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom right, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 388.59% 269.8px at 1.15% -259.2px, transparent 99.46%, #3E7A4E 99.68%, #3E7A4E 100.32%, transparent 100.54%),
    radial-gradient(ellipse 388.59% 269.8px at 98.85% 271.8px, transparent 99.46%, #3E7A4E 99.68%, #3E7A4E 100.32%, transparent 100.54%),
    radial-gradient(ellipse 351.86% 240.7px at 1.17% 242.7px, transparent 99.4%, #3E7A4E 99.65%, #3E7A4E 100.35%, transparent 100.6%),
    radial-gradient(ellipse 351.86% 240.7px at 98.83% -229.2px, transparent 99.4%, #3E7A4E 99.65%, #3E7A4E 100.35%, transparent 100.6%),
    radial-gradient(ellipse 228.79% 141px at 1.3% -125.6px, transparent 98.97%, #3E7A4E 99.4%, #3E7A4E 100.6%, transparent 101.03%),
    radial-gradient(ellipse 228.79% 141px at 98.7% 143px, transparent 98.97%, #3E7A4E 99.4%, #3E7A4E 100.6%, transparent 101.03%),
    radial-gradient(ellipse 288.3% 186.4px at 1.24% 188.4px, transparent 99.22%, #3E7A4E 99.54%, #3E7A4E 100.46%, transparent 100.78%),
    radial-gradient(ellipse 288.3% 186.4px at 98.76% -173.4px, transparent 99.22%, #3E7A4E 99.54%, #3E7A4E 100.46%, transparent 100.78%),
    radial-gradient(ellipse 578.73% 587.8px at 0.79% -577.2px, transparent 99.75%, #3E7A4E 99.86%, #3E7A4E 100.14%, transparent 100.25%),
    radial-gradient(ellipse 578.73% 587.8px at 99.21% 589.8px, transparent 99.75%, #3E7A4E 99.86%, #3E7A4E 100.14%, transparent 100.25%),
    radial-gradient(ellipse 372.7% 288.2px at 1.03% 290.2px, transparent 99.5%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.5%),
    radial-gradient(ellipse 372.7% 288.2px at 98.97% -276.1px, transparent 99.5%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.5%),
    radial-gradient(ellipse 377.51% 370.6px at 0.81% -355.8px, transparent 99.61%, #3E7A4E 99.77%, #3E7A4E 100.23%, transparent 100.39%),
    radial-gradient(ellipse 377.51% 370.6px at 99.19% 372.6px, transparent 99.61%, #3E7A4E 99.77%, #3E7A4E 100.23%, transparent 100.39%) !important;
  background-size: 1.4px 6.1px, 4.4px 2.7px, 9.1px 12.9px, 1px 6px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 5.3px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 6.1px, 4.4px 2.7px, 9.1px 12.9px, 0.6px 5.4px, 4.4px 2.7px, 9.1px 12.9px, 1px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 7px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.2px, 4.4px 2.7px, 9.1px 12.9px, 1px 4.7px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 6.4px, 4.4px 2.7px, 9.1px 12.9px, 0.9px 6px, 4.4px 2.7px, 9.1px 12.9px, 6.94% 12.7px, 6.94% 12.7px, 6.84% 13.5px, 6.84% 13.5px, 6.16% 17.4px, 6.16% 17.4px, 6.47% 15px, 6.47% 15px, 10.16% 12.6px, 10.16% 12.6px, 7.73% 14.1px, 7.73% 14.1px, 9.82% 16.8px, 9.82% 16.8px !important;
  background-position: 4.56% 21.7px, 4.32% 27.7px, 3.95% 29.3px, 15.91% 29.9px, 15.78% 35.8px, 15.58% 37.6px, 25.23% 34px, 25.25% 39.2px, 25.3% 40.8px, 34.09% 10.8px, 34.16% 16.8px, 34.25% 18.4px, 43.45% 30.1px, 43.38% 35.4px, 43.27% 37.1px, 50.99% 31.2px, 51.02% 36.1px, 51.05% 37.8px, 59.71% 19.8px, 59.83% 26.8px, 59.99% 28.5px, 65.55% 15.7px, 65.59% 21px, 65.6% 22.7px, 79.66% 35.1px, 79.76% 39.8px, 79.85% 41.6px, 84.79% 34.8px, 84.99% 41.2px, 85.29% 42.7px, 93.49% 18.4px, 93.71% 24.4px, 94.01% 26.1px, -5.34% 25.4px, 1.95% 16.7px, 9.23% 16.7px, 16.4% 26.2px, 23.4% 22.2px, 29.8% 8.8px, 36.31% 8.8px, 43.05% 19.8px, 51.84% 22.2px, 62.97% 13.6px, 72.15% 13.6px, 80.36% 23.8px, 90.61% 21.1px, 101.32% 8.3px !important;
}

#outer #main.dashboard.users-show > h2.heading:before,
#outer #main.dashboard.users-show .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 4.37% 59.8px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 4.37% 59.8px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 4.24% 57.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 15.89% 68px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 15.89% 68px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 15.75% 65.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 25.52% bottom 52.8px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 25.52% bottom 52.8px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 25.39% bottom 54.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 34.4% bottom 75.2px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 34.4% bottom 75.2px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 34.26% bottom 77.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 43.33% bottom 56.4px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 43.33% bottom 56.4px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 43.2% bottom 58.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 51.04% 68.3px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 51.04% 68.3px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 50.91% 66.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 59.9% bottom 65.1px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 59.9% bottom 65.1px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 59.77% bottom 67.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 65.46% 53.1px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 65.46% 53.1px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 65.32% 51px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 79.57% bottom 52px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 79.57% bottom 52px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 79.44% bottom 54.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 84.97% bottom 50.8px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 84.97% bottom 50.8px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 84.83% bottom 52.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 93.61% bottom 67.5px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 93.61% bottom 67.5px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 93.47% bottom 69.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.users-show > h2.heading:hover:before,
#outer #main.dashboard.users-show .primary.header h2.heading:hover:before {
  background-size: 100% 153.2px, 100% 153.2px, 100% 153.2px, 100% 119.1px, 100% 119.1px, 100% 119.1px, 100% 266px, 100% 266px, 100% 266px, 100% 471.9px, 100% 471.9px, 100% 471.9px, 100% 128.2px, 100% 128.2px, 100% 128.2px, 100% 110.8px, 100% 110.8px, 100% 110.8px, 100% 210.8px, 100% 210.8px, 100% 210.8px, 100% 193.8px, 100% 193.8px, 100% 193.8px, 100% 982.3px, 100% 982.3px, 100% 982.3px, 100% 72.9px, 100% 72.9px, 100% 72.9px, 100% 589.8px, 100% 589.8px, 100% 589.8px !important;
}

#outer #main.dashboard.profile-show > h2.heading:after,
#outer #main.dashboard.profile-show .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom left, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 28%, #3E7A4E 42%, #3E7A4E 58%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 33%, #3E7A4E 44%, #3E7A4E 56%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 372.67% 237.9px at 1.25% -227.6px, transparent 99.39%, #3E7A4E 99.64%, #3E7A4E 100.36%, transparent 100.61%),
    radial-gradient(ellipse 372.67% 237.9px at 98.75% 239.9px, transparent 99.39%, #3E7A4E 99.64%, #3E7A4E 100.36%, transparent 100.61%),
    radial-gradient(ellipse 505.31% 387.9px at 1.04% 389.9px, transparent 99.63%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.37%),
    radial-gradient(ellipse 505.31% 387.9px at 98.96% -378.5px, transparent 99.63%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.37%),
    radial-gradient(ellipse 442.03% 320.7px at 1.1% -310.8px, transparent 99.55%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.45%),
    radial-gradient(ellipse 442.03% 320.7px at 98.9% 322.7px, transparent 99.55%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.45%),
    radial-gradient(ellipse 567.54% 618.8px at 0.73% 620.8px, transparent 99.77%, #3E7A4E 99.86%, #3E7A4E 100.14%, transparent 100.23%),
    radial-gradient(ellipse 567.54% 618.8px at 99.27% -607.4px, transparent 99.77%, #3E7A4E 99.86%, #3E7A4E 100.14%, transparent 100.23%),
    radial-gradient(ellipse 558.67% 525.4px at 0.85% -515.2px, transparent 99.72%, #3E7A4E 99.84%, #3E7A4E 100.16%, transparent 100.28%),
    radial-gradient(ellipse 558.67% 525.4px at 99.15% 527.4px, transparent 99.72%, #3E7A4E 99.84%, #3E7A4E 100.16%, transparent 100.28%),
    radial-gradient(ellipse 411.71% 266.2px at 1.24% 268.2px, transparent 99.46%, #3E7A4E 99.68%, #3E7A4E 100.32%, transparent 100.54%),
    radial-gradient(ellipse 411.71% 266.2px at 98.76% -256.6px, transparent 99.46%, #3E7A4E 99.68%, #3E7A4E 100.32%, transparent 100.54%),
    radial-gradient(ellipse 330.07% 199.1px at 1.33% -188.2px, transparent 99.27%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.73%),
    radial-gradient(ellipse 330.07% 199.1px at 98.67% 201.1px, transparent 99.27%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.73%) !important;
  background-size: 1.4px 5.4px, 4.4px 2.7px, 9.1px 12.9px, 1.6px 6.8px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 5.9px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.4px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 6.2px, 4.4px 2.7px, 9.1px 12.9px, 1px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 6.5px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.5px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 6.2px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.4px, 4.4px 2.7px, 9.1px 12.9px, 1.7px 7.7px, 4.4px 2.7px, 9.1px 12.9px, 6.38% 12.3px, 6.38% 12.3px, 7.68% 11.4px, 7.68% 11.4px, 7.26% 11.9px, 7.26% 11.9px, 10.9% 13.4px, 10.9% 13.4px, 9.4% 12.2px, 9.4% 12.2px, 6.47% 11.6px, 6.47% 11.6px, 6.03% 12.9px, 6.03% 12.9px !important;
  background-position: 5.16% 18px, 5.12% 23.4px, 5.08% 25px, 13.6% 17.2px, 13.38% 23.9px, 13.04% 25.5px, 23.1% 29.1px, 23.1% 35px, 23.1% 36.6px, 31.59% 20.7px, 31.55% 27.1px, 31.48% 28.9px, 41.33% 14px, 41.39% 20.1px, 41.49% 21.7px, 47.36% 19.8px, 47.35% 24.6px, 47.32% 26.3px, 59.07% 32.1px, 59.18% 38.6px, 59.36% 40.2px, 70.27% 22px, 70.33% 27.5px, 70.36% 29.2px, 78.68% 15.8px, 78.66% 21.9px, 78.63% 23.4px, 83.87% 21.3px, 84.01% 26.7px, 84.2% 28.5px, 97.48% 20.3px, 97.5% 28px, 97.58% 29.6px, -3.53% 20.8px, 3.12% 12.5px, 9.9% 12.5px, 18.04% 19.9px, 26.06% 19.3px, 33.71% 11.3px, 43.06% 11.3px, 55.12% 20.7px, 66.06% 21.9px, 76.27% 13.7px, 83.75% 13.7px, 90.5% 21.3px, 96.79% 20px, 103.04% 11.2px !important;
}

#outer #main.dashboard.profile-show > h2.heading:before,
#outer #main.dashboard.profile-show .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at left 5.49% bottom 68.6px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 5.49% bottom 68.6px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 5.35% bottom 70.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 13.38% bottom 68.1px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 13.38% bottom 68.1px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 13.25% bottom 70.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 23.34% 67px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 23.34% 67px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 23.21% 64.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 31.65% 59.3px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 31.65% 59.3px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 31.52% 57.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 41.57% bottom 71.8px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 41.57% bottom 71.8px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 41.43% bottom 73.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 47.34% 56.8px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 47.34% 56.8px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 47.2% 54.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 59.27% 70.6px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 59.27% 70.6px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 59.13% 68.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 70.17% bottom 64.3px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 70.17% bottom 64.3px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 70.03% bottom 66.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 78.37% bottom 70.1px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 78.37% bottom 70.1px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 78.24% bottom 72.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 83.89% bottom 65.1px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 83.89% bottom 65.1px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 83.75% bottom 67.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 97.14% 60px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 97.14% 60px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 97.01% 57.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0 !important;
}

#outer #main.dashboard.profile-show > h2.heading:hover:before,
#outer #main.dashboard.profile-show .primary.header h2.heading:hover:before {
  background-size: 100% 200.5px, 100% 200.5px, 100% 200.5px, 100% 301.3px, 100% 301.3px, 100% 301.3px, 100% 141.5px, 100% 141.5px, 100% 141.5px, 100% 372.9px, 100% 372.9px, 100% 372.9px, 100% 95.6px, 100% 95.6px, 100% 95.6px, 100% 217.7px, 100% 217.7px, 100% 217.7px, 100% 165.4px, 100% 165.4px, 100% 165.4px, 100% 112.3px, 100% 112.3px, 100% 112.3px, 100% 999px, 100% 999px, 100% 999px, 100% 643.4px, 100% 643.4px, 100% 643.4px, 100% 99.2px, 100% 99.2px, 100% 99.2px !important;
}

#outer #main.dashboard.pseuds-index > h2.heading:after,
#outer #main.dashboard.pseuds-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom right, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 25%, #3E7A4E 40%, #3E7A4E 60%, transparent 75%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 25%, #3E7A4E 40%, #3E7A4E 60%, transparent 75%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 28%, #3E7A4E 42%, #3E7A4E 58%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 401.3% 309.6px at 1.04% -298.2px, transparent 99.53%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.47%),
    radial-gradient(ellipse 401.3% 309.6px at 98.96% 311.6px, transparent 99.53%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.47%),
    radial-gradient(ellipse 278.49% 151.1px at 1.47% 153.1px, transparent 99.04%, #3E7A4E 99.44%, #3E7A4E 100.56%, transparent 100.96%),
    radial-gradient(ellipse 278.49% 151.1px at 98.53% -139.6px, transparent 99.04%, #3E7A4E 99.44%, #3E7A4E 100.56%, transparent 100.96%),
    radial-gradient(ellipse 385.11% 320.4px at 0.96% -307.8px, transparent 99.55%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.45%),
    radial-gradient(ellipse 385.11% 320.4px at 99.04% 322.4px, transparent 99.55%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.45%),
    radial-gradient(ellipse 284.98% 210.5px at 1.08% 212.5px, transparent 99.31%, #3E7A4E 99.6%, #3E7A4E 100.4%, transparent 100.69%),
    radial-gradient(ellipse 284.98% 210.5px at 98.92% -195.7px, transparent 99.31%, #3E7A4E 99.6%, #3E7A4E 100.4%, transparent 100.69%),
    radial-gradient(ellipse 423.59% 351px at 0.97% -339.5px, transparent 99.59%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.41%),
    radial-gradient(ellipse 423.59% 351px at 99.03% 353px, transparent 99.59%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.41%),
    radial-gradient(ellipse 642.38% 549.5px at 0.94% 551.5px, transparent 99.74%, #3E7A4E 99.85%, #3E7A4E 100.15%, transparent 100.26%),
    radial-gradient(ellipse 642.38% 549.5px at 99.06% -541px, transparent 99.74%, #3E7A4E 99.85%, #3E7A4E 100.15%, transparent 100.26%),
    radial-gradient(ellipse 586.04% 494.2px at 0.95% -485.2px, transparent 99.71%, #3E7A4E 99.83%, #3E7A4E 100.17%, transparent 100.29%),
    radial-gradient(ellipse 586.04% 494.2px at 99.05% 496.2px, transparent 99.71%, #3E7A4E 99.83%, #3E7A4E 100.17%, transparent 100.29%) !important;
  background-size: 0.6px 6.1px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 5.1px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.9px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 5.9px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 5.3px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 5px, 4.4px 2.7px, 9.1px 12.9px, 1px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 0.9px 5.6px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 6.5px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 6.8px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 5.8px, 4.4px 2.7px, 9.1px 12.9px, 7.72% 13.4px, 7.72% 13.4px, 5.42% 13.5px, 5.42% 13.5px, 8.32% 14.6px, 8.32% 14.6px, 7.39% 16.8px, 7.39% 16.8px, 8.29% 13.5px, 8.29% 13.5px, 8.55% 10.4px, 8.55% 10.4px, 8.43% 11px, 8.43% 11px !important;
  background-position: 6.78% 15.9px, 6.57% 22px, 6.3% 23.7px, 15.69% 18.3px, 15.61% 23.4px, 15.54% 25.1px, 24.25% 30.5px, 24.17% 36.4px, 24.06% 38.1px, 31.4% 17.5px, 31.25% 23.4px, 31% 24.9px, 39.94% 10.8px, 40.01% 16px, 40.12% 17.6px, 49.71% 33.6px, 49.62% 38.6px, 49.47% 40.2px, 61.03% 25.9px, 61.07% 30.7px, 61.09% 32.4px, 70.65% 16.9px, 70.65% 22.5px, 70.65% 24.1px, 78.2% 24.1px, 78.38% 30.6px, 78.64% 32.2px, 86.59% 29.5px, 86.68% 36.3px, 86.79% 38px, 96.08% 19.6px, 96.11% 25.4px, 96.16% 26.9px, -4.03% 19.7px, 4.16% 10.4px, 12.05% 10.4px, 17.61% 19.8px, 23.91% 18.7px, 32.81% 8.2px, 41.29% 8.2px, 49.1% 21px, 57.46% 24.2px, 66.32% 14.7px, 75.4% 14.7px, 84.58% 21.1px, 93.64% 20.6px, 102.67% 13.6px !important;
}

#outer #main.dashboard.pseuds-index > h2.heading:before,
#outer #main.dashboard.pseuds-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at left 6.7% bottom 69.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 6.7% bottom 69.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 6.56% bottom 72px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 15.85% bottom 68.5px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 15.85% bottom 68.5px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 15.72% bottom 70.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 24.29% 68.6px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 24.29% 68.6px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 24.16% 66.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 31.17% 55.4px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 31.17% 55.4px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 31.04% 53.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 40.21% bottom 76px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 40.21% bottom 76px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 40.08% bottom 78.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 49.47% 70.6px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 49.47% 70.6px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 49.34% 68.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 60.98% bottom 61.1px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 60.98% bottom 61.1px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 60.85% bottom 63.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 70.46% 54.6px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 70.46% 54.6px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 70.32% 52.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 78.38% bottom 61.3px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 78.38% bottom 61.3px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 78.24% bottom 63.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 86.45% bottom 55.5px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 86.45% bottom 55.5px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 86.32% bottom 57.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 95.74% bottom 66.6px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 95.74% bottom 66.6px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 95.6% bottom 68.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.pseuds-index > h2.heading:hover:before,
#outer #main.dashboard.pseuds-index .primary.header h2.heading:hover:before {
  background-size: 100% 440.3px, 100% 440.3px, 100% 440.3px, 100% 258.1px, 100% 258.1px, 100% 258.1px, 100% 952.8px, 100% 952.8px, 100% 952.8px, 100% 301.5px, 100% 301.5px, 100% 301.5px, 100% 187.1px, 100% 187.1px, 100% 187.1px, 100% 142.8px, 100% 142.8px, 100% 142.8px, 100% 98.3px, 100% 98.3px, 100% 98.3px, 100% 106.4px, 100% 106.4px, 100% 106.4px, 100% 88.7px, 100% 88.7px, 100% 88.7px, 100% 174.6px, 100% 174.6px, 100% 174.6px, 100% 680.5px, 100% 680.5px, 100% 680.5px !important;
}

#outer #main.dashboard.preferences-index > h2.heading:after,
#outer #main.dashboard.preferences-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 25%, #3E7A4E 40%, #3E7A4E 60%, transparent 75%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 33%, #3E7A4E 44%, #3E7A4E 56%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 28%, #3E7A4E 42%, #3E7A4E 58%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 396.17% 290.9px at 1.09% 292.9px, transparent 99.5%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.5%),
    radial-gradient(ellipse 396.17% 290.9px at 98.91% -279.9px, transparent 99.5%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.5%),
    radial-gradient(ellipse 427.53% 314.4px at 1.09% -304.1px, transparent 99.54%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.46%),
    radial-gradient(ellipse 427.53% 314.4px at 98.91% 316.4px, transparent 99.54%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.46%),
    radial-gradient(ellipse 648.41% 641.1px at 0.81% 643.1px, transparent 99.77%, #3E7A4E 99.87%, #3E7A4E 100.13%, transparent 100.23%),
    radial-gradient(ellipse 648.41% 641.1px at 99.19% -631.7px, transparent 99.77%, #3E7A4E 99.87%, #3E7A4E 100.13%, transparent 100.23%),
    radial-gradient(ellipse 333.75% 222.5px at 1.2% -210.8px, transparent 99.35%, #3E7A4E 99.62%, #3E7A4E 100.38%, transparent 100.65%),
    radial-gradient(ellipse 333.75% 222.5px at 98.8% 224.5px, transparent 99.35%, #3E7A4E 99.62%, #3E7A4E 100.38%, transparent 100.65%),
    radial-gradient(ellipse 479.23% 439.8px at 0.87% 441.8px, transparent 99.67%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.33%),
    radial-gradient(ellipse 479.23% 439.8px at 99.13% -428.5px, transparent 99.67%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.33%),
    radial-gradient(ellipse 384.41% 278.2px at 1.11% -267.1px, transparent 99.48%, #3E7A4E 99.69%, #3E7A4E 100.31%, transparent 100.52%),
    radial-gradient(ellipse 384.41% 278.2px at 98.89% 280.2px, transparent 99.48%, #3E7A4E 99.69%, #3E7A4E 100.31%, transparent 100.52%),
    radial-gradient(ellipse 360.66% 232.7px at 1.24% 234.7px, transparent 99.38%, #3E7A4E 99.63%, #3E7A4E 100.37%, transparent 100.62%),
    radial-gradient(ellipse 360.66% 232.7px at 98.76% -222px, transparent 99.38%, #3E7A4E 99.63%, #3E7A4E 100.37%, transparent 100.62%) !important;
  background-size: 1.6px 6.1px, 4.4px 2.7px, 9.1px 12.9px, 1px 5px, 4.4px 2.7px, 9.1px 12.9px, 2.1px 7.6px, 4.4px 2.7px, 9.1px 12.9px, 1px 7px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 5.8px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.6px, 4.4px 2.7px, 9.1px 12.9px, 1px 7px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.8px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 6.5px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.1px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 7.34% 13px, 7.34% 13px, 7.35% 12.3px, 7.35% 12.3px, 9.89% 11.4px, 9.89% 11.4px, 6.67% 13.7px, 6.67% 13.7px, 9.18% 13.3px, 9.18% 13.3px, 7.24% 13.2px, 7.24% 13.2px, 6.45% 12.7px, 6.45% 12.7px !important;
  background-position: 6.22% 32.1px, 6.21% 38.1px, 6.18% 39.6px, 12.62% 32.3px, 12.42% 37.4px, 12.11% 39px, 24.96% 17.4px, 24.76% 24.9px, 24.46% 26.4px, 33.37% 24.3px, 33.38% 31.4px, 33.35% 33.1px, 39.67% 31.1px, 39.53% 36.9px, 39.32% 38.4px, 47.42% 28.4px, 47.43% 36px, 47.44% 37.8px, 56.44% 12.7px, 56.46% 19.7px, 56.49% 21.4px, 70.18% 29.3px, 70.3% 37.1px, 70.43% 38.8px, 77.24% 29.9px, 77.23% 36.4px, 77.23% 38px, 87.88% 13.2px, 88.01% 18.2px, 88.19% 19.9px, 97.11% 26.9px, 97.17% 31.7px, 97.23% 33.3px, -5.33% 14px, 2.43% 23px, 10.18% 23.6px, 17.95% 15.3px, 26.43% 15.3px, 37.23% 22.7px, 46.37% 20.4px, 53.34% 10.7px, 61.98% 10.7px, 71.91% 20px, 80.13% 20.2px, 87.76% 11.1px, 94.58% 11.1px, 101.31% 19.7px !important;
}

#outer #main.dashboard.preferences-index > h2.heading:before,
#outer #main.dashboard.preferences-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at left 6.58% bottom 53.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 6.58% bottom 53.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 6.44% bottom 56px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 12.45% 69.4px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 12.45% 69.4px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 12.32% 67.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 24.69% 56.9px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 24.69% 56.9px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 24.55% 54.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 33.5% 63.5px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 33.5% 63.5px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 33.37% 61.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 39.41% 68.9px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 39.41% 68.9px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 39.28% 66.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 47.46% bottom 55.8px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 47.46% bottom 55.8px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 47.32% bottom 57.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 56.43% 51.8px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 56.43% 51.8px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 56.29% 49.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 70.25% 69.3px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 70.25% 69.3px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 70.11% 67.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 76.98% bottom 55.6px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 76.98% bottom 55.6px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 76.85% bottom 57.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 87.84% 50.4px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 87.84% 50.4px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 87.7% 48.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 96.79% 63.7px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 96.79% 63.7px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 96.66% 61.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0 !important;
}

#outer #main.dashboard.preferences-index > h2.heading:hover:before,
#outer #main.dashboard.preferences-index .primary.header h2.heading:hover:before {
  background-size: 100% 170.6px, 100% 170.6px, 100% 170.6px, 100% 95.4px, 100% 95.4px, 100% 95.4px, 100% 299.7px, 100% 299.7px, 100% 299.7px, 100% 255.4px, 100% 255.4px, 100% 255.4px, 100% 118.9px, 100% 118.9px, 100% 118.9px, 100% 147.5px, 100% 147.5px, 100% 147.5px, 100% 388.3px, 100% 388.3px, 100% 388.3px, 100% 108.4px, 100% 108.4px, 100% 108.4px, 100% 125.9px, 100% 125.9px, 100% 125.9px, 100% 722.9px, 100% 722.9px, 100% 722.9px, 100% 603.3px, 100% 603.3px, 100% 603.3px !important;
}

#outer #main.dashboard.skins-index > h2.heading:after,
#outer #main.dashboard.skins-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom left, transparent 28%, #3E7A4E 41%, #3E7A4E 59%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 23%, #3E7A4E 40%, #3E7A4E 60%, transparent 77%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 496.29% 500.5px at 0.79% -488.6px, transparent 99.71%, #3E7A4E 99.83%, #3E7A4E 100.17%, transparent 100.29%),
    radial-gradient(ellipse 496.29% 500.5px at 99.21% 502.5px, transparent 99.71%, #3E7A4E 99.83%, #3E7A4E 100.17%, transparent 100.29%),
    radial-gradient(ellipse 449.96% 335.2px at 1.07% 337.2px, transparent 99.57%, #3E7A4E 99.75%, #3E7A4E 100.25%, transparent 100.43%),
    radial-gradient(ellipse 449.96% 335.2px at 98.93% -325.1px, transparent 99.57%, #3E7A4E 99.75%, #3E7A4E 100.25%, transparent 100.43%),
    radial-gradient(ellipse 545.85% 378.2px at 1.15% -370.1px, transparent 99.62%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.38%),
    radial-gradient(ellipse 545.85% 378.2px at 98.85% 380.2px, transparent 99.62%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.38%),
    radial-gradient(ellipse 525.23% 358.2px at 1.17% 360.2px, transparent 99.6%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.4%),
    radial-gradient(ellipse 525.23% 358.2px at 98.83% -349.9px, transparent 99.6%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.4%),
    radial-gradient(ellipse 324.01% 196.9px at 1.32% -185.8px, transparent 99.26%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.74%),
    radial-gradient(ellipse 324.01% 196.9px at 98.68% 198.9px, transparent 99.26%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.74%),
    radial-gradient(ellipse 411.75% 367.7px at 0.9% 369.7px, transparent 99.61%, #3E7A4E 99.77%, #3E7A4E 100.23%, transparent 100.39%),
    radial-gradient(ellipse 411.75% 367.7px at 99.1% -355.1px, transparent 99.61%, #3E7A4E 99.77%, #3E7A4E 100.23%, transparent 100.39%),
    radial-gradient(ellipse 519.71% 407px at 1.02% -397.7px, transparent 99.64%, #3E7A4E 99.79%, #3E7A4E 100.21%, transparent 100.36%),
    radial-gradient(ellipse 519.71% 407px at 98.98% 409px, transparent 99.64%, #3E7A4E 99.79%, #3E7A4E 100.21%, transparent 100.36%) !important;
  background-size: 1px 5.7px, 4.4px 2.7px, 9.1px 12.9px, 1px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 7px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.7px, 4.4px 2.7px, 9.1px 12.9px, 0.9px 5.7px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.8px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 6.7px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 5.5px, 4.4px 2.7px, 9.1px 12.9px, 1px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 10.09% 13.9px, 10.09% 13.9px, 7.45% 12px, 7.45% 12px, 6.93% 10.1px, 6.93% 10.1px, 6.82% 10.2px, 6.82% 10.2px, 6.08% 13.1px, 6.08% 13.1px, 8.93% 14.6px, 8.93% 14.6px, 7.83% 11.3px, 7.83% 11.3px !important;
  background-position: 4.72% 22.4px, 4.63% 28.1px, 4.53% 29.7px, 14.7% 11.9px, 14.65% 16.7px, 14.61% 18.3px, 25.17% 25.3px, 25% 32.3px, 24.77% 33.9px, 33.64% 25.6px, 33.51% 32.2px, 33.32% 33.9px, 41.18% 16.2px, 41.21% 21.9px, 41.27% 23.5px, 52.6% 26.3px, 52.68% 33.1px, 52.75% 34.8px, 60.86% 22.8px, 60.8% 27.5px, 60.68% 29px, 70.59% 10.8px, 70.75% 15.6px, 71.02% 17.1px, 74.95% 16.4px, 74.94% 23.1px, 74.94% 24.7px, 86.69% 31.2px, 86.89% 36.6px, 87.22% 38.2px, 93.19% 24.3px, 93.33% 29.2px, 93.47% 30.9px, -5.6% 19.8px, 5.44% 9.9px, 16% 9.9px, 23.88% 17.9px, 31.58% 19.8px, 38.85% 13.7px, 46.07% 13.7px, 53.22% 20px, 59.88% 17.1px, 66.18% 8px, 74.75% 8px, 84.38% 18.6px, 92.89% 22px, 101.22% 14.7px !important;
}

#outer #main.dashboard.skins-index > h2.heading:before,
#outer #main.dashboard.skins-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 4.95% 60.2px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 4.95% 60.2px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 4.81% 58.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 14.94% bottom 75.3px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 14.94% bottom 75.3px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 14.8% bottom 77.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 25% bottom 59.6px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 25% bottom 59.6px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 24.87% bottom 61.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 33.48% 64.3px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 33.48% 64.3px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 33.34% 62.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 41.35% bottom 70px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 41.35% bottom 70px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 41.22% bottom 72.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 52.73% bottom 58.7px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 52.73% bottom 58.7px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 52.59% bottom 60.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 60.58% 59.5px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 60.58% 59.5px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 60.45% 57.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 70.83% bottom 76.4px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 70.83% bottom 76.4px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 70.69% bottom 78.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 74.71% bottom 68.8px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 74.71% bottom 68.8px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 74.57% bottom 70.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 86.88% 68.6px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 86.88% 68.6px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 86.75% 66.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 93.07% bottom 62.6px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 93.07% bottom 62.6px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 92.94% bottom 64.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.skins-index > h2.heading:hover:before,
#outer #main.dashboard.skins-index .primary.header h2.heading:hover:before {
  background-size: 100% 641.5px, 100% 641.5px, 100% 641.5px, 100% 149.5px, 100% 149.5px, 100% 149.5px, 100% 291.6px, 100% 291.6px, 100% 291.6px, 100% 88.4px, 100% 88.4px, 100% 88.4px, 100% 999px, 100% 999px, 100% 999px, 100% 243.7px, 100% 243.7px, 100% 243.7px, 100% 155.2px, 100% 155.2px, 100% 155.2px, 100% 235.9px, 100% 235.9px, 100% 235.9px, 100% 124.4px, 100% 124.4px, 100% 124.4px, 100% 489.9px, 100% 489.9px, 100% 489.9px, 100% 96.2px, 100% 96.2px, 100% 96.2px !important;
}

#outer #main.dashboard.works-index > h2.heading:after,
#outer #main.dashboard.works-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom left, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 279.88% 191.9px at 1.17% -177.9px, transparent 99.24%, #3E7A4E 99.56%, #3E7A4E 100.44%, transparent 100.76%),
    radial-gradient(ellipse 279.88% 191.9px at 98.83% 193.9px, transparent 99.24%, #3E7A4E 99.56%, #3E7A4E 100.44%, transparent 100.76%),
    radial-gradient(ellipse 344.8% 309.9px at 0.89% 311.9px, transparent 99.53%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.47%),
    radial-gradient(ellipse 344.8% 309.9px at 99.11% -295px, transparent 99.53%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.47%),
    radial-gradient(ellipse 267.85% 184.7px at 1.16% -170px, transparent 99.22%, #3E7A4E 99.54%, #3E7A4E 100.46%, transparent 100.78%),
    radial-gradient(ellipse 267.85% 184.7px at 98.84% 186.7px, transparent 99.22%, #3E7A4E 99.54%, #3E7A4E 100.46%, transparent 100.78%),
    radial-gradient(ellipse 358.04% 240.7px at 1.19% 242.7px, transparent 99.4%, #3E7A4E 99.65%, #3E7A4E 100.35%, transparent 100.6%),
    radial-gradient(ellipse 358.04% 240.7px at 98.81% -229.6px, transparent 99.4%, #3E7A4E 99.65%, #3E7A4E 100.35%, transparent 100.6%),
    radial-gradient(ellipse 627.64% 442.7px at 1.13% -435.3px, transparent 99.67%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.33%),
    radial-gradient(ellipse 627.64% 442.7px at 98.87% 444.7px, transparent 99.67%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.33%),
    radial-gradient(ellipse 534.74% 486.7px at 0.88% 488.7px, transparent 99.7%, #3E7A4E 99.83%, #3E7A4E 100.17%, transparent 100.3%),
    radial-gradient(ellipse 534.74% 486.7px at 99.12% -476.4px, transparent 99.7%, #3E7A4E 99.83%, #3E7A4E 100.17%, transparent 100.3%),
    radial-gradient(ellipse 520.25% 442.2px at 0.94% -432.3px, transparent 99.67%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.33%),
    radial-gradient(ellipse 520.25% 442.2px at 99.06% 444.2px, transparent 99.67%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.33%) !important;
  background-size: 0.7px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 1.7px 6.1px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.8px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.2px, 4.4px 2.7px, 9.1px 12.9px, 1.8px 6.3px, 4.4px 2.7px, 9.1px 12.9px, 1px 5px, 4.4px 2.7px, 9.1px 12.9px, 1.6px 7.1px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 6.9px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.1px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.6px, 4.4px 2.7px, 9.1px 12.9px, 1.6px 6px, 4.4px 2.7px, 9.1px 12.9px, 6.86% 16.1px, 6.86% 16.1px, 8.99% 16.8px, 8.99% 16.8px, 6.9% 16.7px, 6.9% 16.7px, 6.72% 13.1px, 6.72% 13.1px, 7.05% 9.4px, 7.05% 9.4px, 9.1% 12.3px, 9.1% 12.3px, 8.5% 11.9px, 8.5% 11.9px !important;
  background-position: 6.32% 11px, 6.21% 15.8px, 6.09% 17.5px, 15.46% 16.6px, 15.49% 22.7px, 15.51% 24.2px, 22.03% 32px, 21.94% 39.8px, 21.81% 41.5px, 32.9% 23.5px, 32.92% 28.7px, 32.96% 30.3px, 43.36% 12px, 43.47% 18.2px, 43.62% 19.7px, 47.3% 21.1px, 47.28% 26.1px, 47.21% 27.8px, 56.66% 26.4px, 56.79% 33.5px, 56.97% 35.1px, 66.06% 17.1px, 66.19% 24px, 66.39% 25.6px, 75.87% 25.5px, 76.03% 30.6px, 76.23% 32.3px, 87.6% 32.7px, 87.76% 40.3px, 87.97% 42px, 95.6% 21.8px, 95.84% 27.7px, 96.24% 29.2px, -5.05% 19.5px, 2.14% 7.4px, 9.55% 7.4px, 19.25% 20.2px, 28.3% 20.3px, 35.53% 7.6px, 42.69% 7.6px, 49.72% 16.7px, 56.96% 20.5px, 64.38% 15.1px, 73.41% 15.1px, 83.25% 23.3px, 92.48% 23.7px, 101.59% 15.8px !important;
}

#outer #main.dashboard.works-index > h2.heading:before,
#outer #main.dashboard.works-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 6.49% 47.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 6.49% 47.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 6.35% 45.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 15.83% bottom 69.3px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 15.83% bottom 69.3px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 15.69% bottom 71.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 22.07% 72px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 22.07% 72px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 21.93% 69.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 33.12% bottom 63.3px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 33.12% bottom 63.3px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 32.98% bottom 65.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 43.68% bottom 73.8px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 43.68% bottom 73.8px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 43.54% bottom 75.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 47.23% 58.2px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 47.23% 58.2px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 47.09% 56.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 56.91% bottom 58.5px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 56.91% bottom 58.5px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 56.77% bottom 60.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 66.24% bottom 67.9px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 66.24% bottom 67.9px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 66.1% bottom 70px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 75.99% bottom 61.2px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 75.99% bottom 61.2px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 75.85% bottom 63.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 87.62% bottom 51.5px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 87.62% bottom 51.5px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 87.48% bottom 53.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 95.82% bottom 64.3px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 95.82% bottom 64.3px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 95.68% bottom 66.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.works-index > h2.heading:hover:before,
#outer #main.dashboard.works-index .primary.header h2.heading:hover:before {
  background-size: 100% 129.9px, 100% 129.9px, 100% 129.9px, 100% 352.8px, 100% 352.8px, 100% 352.8px, 100% 212.7px, 100% 212.7px, 100% 212.7px, 100% 223.2px, 100% 223.2px, 100% 223.2px, 100% 108.6px, 100% 108.6px, 100% 108.6px, 100% 554.9px, 100% 554.9px, 100% 554.9px, 100% 107.2px, 100% 107.2px, 100% 107.2px, 100% 95px, 100% 95px, 100% 95px, 100% 370.8px, 100% 370.8px, 100% 370.8px, 100% 689.4px, 100% 689.4px, 100% 689.4px, 100% 134.3px, 100% 134.3px, 100% 134.3px !important;
}

#outer #main.dashboard.works-drafts > h2.heading:after,
#outer #main.dashboard.works-drafts .primary.header h2.heading:after {
  background-image: linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 23%, #3E7A4E 40%, #3E7A4E 60%, transparent 77%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 467.31% 360.3px at 1.04% 362.3px, transparent 99.6%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.4%),
    radial-gradient(ellipse 467.31% 360.3px at 98.96% -350.3px, transparent 99.6%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.4%),
    radial-gradient(ellipse 387.42% 220.7px at 1.4% -211.6px, transparent 99.34%, #3E7A4E 99.61%, #3E7A4E 100.39%, transparent 100.66%),
    radial-gradient(ellipse 387.42% 220.7px at 98.6% 222.7px, transparent 99.34%, #3E7A4E 99.61%, #3E7A4E 100.39%, transparent 100.66%),
    radial-gradient(ellipse 478.33% 440.1px at 0.87% 442.1px, transparent 99.67%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.33%),
    radial-gradient(ellipse 478.33% 440.1px at 99.13% -428.7px, transparent 99.67%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.33%),
    radial-gradient(ellipse 304.98% 227.1px at 1.07% -213.1px, transparent 99.36%, #3E7A4E 99.63%, #3E7A4E 100.37%, transparent 100.64%),
    radial-gradient(ellipse 304.98% 227.1px at 98.93% 229.1px, transparent 99.36%, #3E7A4E 99.63%, #3E7A4E 100.37%, transparent 100.64%),
    radial-gradient(ellipse 515.11% 456.6px at 0.9% 458.6px, transparent 99.68%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.32%),
    radial-gradient(ellipse 515.11% 456.6px at 99.1% -446.2px, transparent 99.68%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.32%),
    radial-gradient(ellipse 561.1% 514.8px at 0.87% -504.9px, transparent 99.72%, #3E7A4E 99.83%, #3E7A4E 100.17%, transparent 100.28%),
    radial-gradient(ellipse 561.1% 514.8px at 99.13% 516.8px, transparent 99.72%, #3E7A4E 99.83%, #3E7A4E 100.17%, transparent 100.28%),
    radial-gradient(ellipse 372.41% 224.5px at 1.33% 226.5px, transparent 99.35%, #3E7A4E 99.62%, #3E7A4E 100.38%, transparent 100.65%),
    radial-gradient(ellipse 372.41% 224.5px at 98.67% -214.7px, transparent 99.35%, #3E7A4E 99.62%, #3E7A4E 100.38%, transparent 100.65%) !important;
  background-size: 1px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 1.9px 6.6px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.5px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 5.5px, 4.4px 2.7px, 9.1px 12.9px, 0.8px 6.7px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 4.6px, 4.4px 2.7px, 9.1px 12.9px, 0.9px 6.4px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.9px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.2px, 4.4px 2.7px, 9.1px 12.9px, 1px 6px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.6px, 4.4px 2.7px, 9.1px 12.9px, 7.71% 12px, 7.71% 12px, 5.7% 11.1px, 5.7% 11.1px, 9.2% 13.4px, 9.2% 13.4px, 7.45% 16px, 7.45% 16px, 8.86% 12.4px, 8.86% 12.4px, 9.18% 12px, 9.18% 12px, 6.03% 11.8px, 6.03% 11.8px !important;
  background-position: 1.8% 20.4px, 1.63% 25.3px, 1.35% 27px, 15.41% 27.3px, 15.45% 33.9px, 15.48% 35.4px, 22.16% 17.4px, 22.09% 24.9px, 21.97% 26.6px, 31.58% 27.7px, 31.42% 33.2px, 31.16% 34.7px, 41.2% 36px, 41.23% 42.7px, 41.27% 44.3px, 48.64% 20.6px, 48.54% 25.2px, 48.37% 26.7px, 57.29% 12.8px, 57.38% 19.2px, 57.51% 20.8px, 68.41% 27.3px, 68.47% 33.2px, 68.51% 34.9px, 76.55% 27.1px, 76.65% 33.3px, 76.79% 35.1px, 83.65% 17.2px, 83.76% 23.3px, 83.87% 25px, 97.75% 24.6px, 97.9% 30.1px, 98.05% 31.8px, -4.42% 13.5px, 3.75% 21.5px, 11.68% 22.5px, 17.55% 15.4px, 24.32% 15.4px, 34.28% 24.8px, 43.4% 22.2px, 51.27% 10.2px, 60.06% 10.2px, 69.61% 18.5px, 79.44% 18.9px, 89.36% 11px, 95.96% 11px, 102.21% 18.8px !important;
}

#outer #main.dashboard.works-drafts > h2.heading:before,
#outer #main.dashboard.works-drafts .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 1.79% 57.4px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 1.79% 57.4px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 1.66% 55.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 15.79% bottom 58.2px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 15.79% bottom 58.2px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 15.65% bottom 60.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 22.23% bottom 66.9px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 22.23% bottom 66.9px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 22.09% bottom 69px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 31.33% bottom 58.8px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 31.33% bottom 58.8px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 31.2% bottom 60.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 41.35% bottom 49.2px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 41.35% bottom 49.2px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 41.21% bottom 51.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 48.39% bottom 66.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 48.39% bottom 66.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 48.25% bottom 69px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 57.44% bottom 72.7px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 57.44% bottom 72.7px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 57.3% bottom 74.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 68.34% 65.4px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 68.34% 65.4px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 68.21% 63.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 76.54% 65.5px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 76.54% 65.5px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 76.4% 63.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 83.56% 55.4px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 83.56% 55.4px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 83.43% 53.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 97.61% bottom 61.7px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 97.61% bottom 61.7px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 97.48% bottom 63.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.works-drafts > h2.heading:hover:before,
#outer #main.dashboard.works-drafts .primary.header h2.heading:hover:before {
  background-size: 100% 167px, 100% 167px, 100% 167px, 100% 278px, 100% 278px, 100% 278px, 100% 239.2px, 100% 239.2px, 100% 239.2px, 100% 619.3px, 100% 619.3px, 100% 619.3px, 100% 709.9px, 100% 709.9px, 100% 709.9px, 100% 122.4px, 100% 122.4px, 100% 122.4px, 100% 100.2px, 100% 100.2px, 100% 100.2px, 100% 465.5px, 100% 465.5px, 100% 465.5px, 100% 165.4px, 100% 165.4px, 100% 165.4px, 100% 128.2px, 100% 128.2px, 100% 128.2px, 100% 101.4px, 100% 101.4px, 100% 101.4px !important;
}

#outer #main.dashboard.series-index > h2.heading:after,
#outer #main.dashboard.series-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom left, transparent 33%, #3E7A4E 43%, #3E7A4E 57%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 23%, #3E7A4E 40%, #3E7A4E 60%, transparent 77%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 25%, #3E7A4E 40%, #3E7A4E 60%, transparent 75%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 23%, #3E7A4E 40%, #3E7A4E 60%, transparent 77%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 498.88% 297px at 1.34% -289.3px, transparent 99.51%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.49%),
    radial-gradient(ellipse 498.88% 297px at 98.66% 299px, transparent 99.51%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.49%),
    radial-gradient(ellipse 376.19% 306.1px at 0.98% 308.1px, transparent 99.53%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.47%),
    radial-gradient(ellipse 376.19% 306.1px at 99.02% -293.5px, transparent 99.53%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.47%),
    radial-gradient(ellipse 242.56% 168.3px at 1.15% -152.1px, transparent 99.14%, #3E7A4E 99.5%, #3E7A4E 100.5%, transparent 100.86%),
    radial-gradient(ellipse 242.56% 168.3px at 98.85% 170.3px, transparent 99.14%, #3E7A4E 99.5%, #3E7A4E 100.5%, transparent 100.86%),
    radial-gradient(ellipse 393.64% 384.3px at 0.82% 386.3px, transparent 99.62%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.38%),
    radial-gradient(ellipse 393.64% 384.3px at 99.18% -370.1px, transparent 99.62%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.38%),
    radial-gradient(ellipse 455.79% 377.2px at 0.97% -366.4px, transparent 99.62%, #3E7A4E 99.77%, #3E7A4E 100.23%, transparent 100.38%),
    radial-gradient(ellipse 455.79% 377.2px at 99.03% 379.2px, transparent 99.62%, #3E7A4E 99.77%, #3E7A4E 100.23%, transparent 100.38%),
    radial-gradient(ellipse 469.89% 436.1px at 0.86% 438.1px, transparent 99.67%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.33%),
    radial-gradient(ellipse 469.89% 436.1px at 99.14% -424.5px, transparent 99.67%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.33%),
    radial-gradient(ellipse 249.84% 144.2px at 1.39% -130.8px, transparent 98.99%, #3E7A4E 99.41%, #3E7A4E 100.59%, transparent 101.01%),
    radial-gradient(ellipse 249.84% 144.2px at 98.61% 146.2px, transparent 98.99%, #3E7A4E 99.41%, #3E7A4E 100.59%, transparent 101.01%) !important;
  background-size: 1.2px 7.6px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 5px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.3px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 7.2px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 6.5px, 4.4px 2.7px, 9.1px 12.9px, 0.9px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 0.8px 5.2px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.4px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 4.7px, 4.4px 2.7px, 9.1px 12.9px, 1px 6px, 4.4px 2.7px, 9.1px 12.9px, 5.95% 9.7px, 5.95% 9.7px, 8.14% 14.6px, 8.14% 14.6px, 6.94% 18.3px, 6.94% 18.3px, 9.76% 16.2px, 9.76% 16.2px, 8.28% 12.8px, 8.28% 12.8px, 9.28% 13.6px, 9.28% 13.6px, 5.77% 15.4px, 5.77% 15.4px !important;
  background-position: 6.76% 16.7px, 6.69% 24.3px, 6.59% 26px, 15.32% 28.7px, 15.24% 33.5px, 15.17% 35.2px, 22.36% 37.9px, 22.21% 42.8px, 21.98% 44.5px, 33.67% 11.4px, 33.68% 17.8px, 33.66% 19.5px, 39.03% 10.3px, 39.07% 17.5px, 39.13% 19.1px, 48.43% 27px, 48.54% 33.4px, 48.69% 35px, 59.05% 32.1px, 59.15% 36.9px, 59.31% 38.6px, 67.63% 18.3px, 67.63% 23.4px, 67.61% 25.1px, 75.48% 17.7px, 75.56% 24px, 75.67% 25.8px, 87.49% 34.6px, 87.5% 39.3px, 87.49% 40.8px, 97.28% 18.3px, 97.5% 24.2px, 97.77% 25.9px, -5.16% 20.4px, 1% 14.7px, 7.33% 14.7px, 16.01% 25.3px, 24.37% 21.6px, 31.66% 7.4px, 40.16% 7.4px, 50.8% 19.5px, 60.45% 22.9px, 69.3% 14.1px, 79.01% 14.1px, 89.06% 23.7px, 95.43% 22px, 101.38% 10.6px !important;
}

#outer #main.dashboard.series-index > h2.heading:before,
#outer #main.dashboard.series-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 6.99% 56.4px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 6.99% 56.4px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 6.85% 54.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 15.49% 65.7px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 15.49% 65.7px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 15.35% 63.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 22.23% bottom 49px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 22.23% bottom 49px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 22.1% bottom 51.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 33.81% 49.9px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 33.81% 49.9px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 33.68% 47.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 39.23% 49.6px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 39.23% 49.6px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 39.09% 47.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 48.7% 65.4px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 48.7% 65.4px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 48.57% 63.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 59.23% bottom 55px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 59.23% bottom 55px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 59.09% bottom 57.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 67.45% 55.6px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 67.45% 55.6px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 67.31% 53.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 75.44% bottom 67.8px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 75.44% bottom 67.8px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 75.3% bottom 69.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 87.15% 71.2px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 87.15% 71.2px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 87.02% 69.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 97.33% bottom 67.6px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 97.33% bottom 67.6px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 97.2% bottom 69.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.series-index > h2.heading:hover:before,
#outer #main.dashboard.series-index .primary.header h2.heading:hover:before {
  background-size: 100% 81.9px, 100% 81.9px, 100% 81.9px, 100% 136.3px, 100% 136.3px, 100% 136.3px, 100% 267.8px, 100% 267.8px, 100% 267.8px, 100% 92.8px, 100% 92.8px, 100% 92.8px, 100% 192.6px, 100% 192.6px, 100% 192.6px, 100% 172.2px, 100% 172.2px, 100% 172.2px, 100% 357.2px, 100% 357.2px, 100% 357.2px, 100% 88.2px, 100% 88.2px, 100% 88.2px, 100% 999px, 100% 999px, 100% 999px, 100% 204.8px, 100% 204.8px, 100% 204.8px, 100% 669.2px, 100% 669.2px, 100% 669.2px !important;
}

#outer #main.dashboard.bookmarks-index > h2.heading:after,
#outer #main.dashboard.bookmarks-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 33%, #3E7A4E 44%, #3E7A4E 56%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 25%, #3E7A4E 40%, #3E7A4E 60%, transparent 75%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 23%, #3E7A4E 40%, #3E7A4E 60%, transparent 77%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 33%, #3E7A4E 43%, #3E7A4E 57%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 405.23% 294.8px at 1.1% 296.8px, transparent 99.51%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.49%),
    radial-gradient(ellipse 405.23% 294.8px at 98.9% -284.1px, transparent 99.51%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.49%),
    radial-gradient(ellipse 670.17% 556px at 0.96% -548.1px, transparent 99.74%, #3E7A4E 99.85%, #3E7A4E 100.15%, transparent 100.26%),
    radial-gradient(ellipse 670.17% 556px at 99.04% 558px, transparent 99.74%, #3E7A4E 99.85%, #3E7A4E 100.15%, transparent 100.26%),
    radial-gradient(ellipse 480.05% 413.3px at 0.93% 415.3px, transparent 99.65%, #3E7A4E 99.79%, #3E7A4E 100.21%, transparent 100.35%),
    radial-gradient(ellipse 480.05% 413.3px at 99.07% -402.5px, transparent 99.65%, #3E7A4E 99.79%, #3E7A4E 100.21%, transparent 100.35%),
    radial-gradient(ellipse 448.69% 347.5px at 1.03% -337.1px, transparent 99.58%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.42%),
    radial-gradient(ellipse 448.69% 347.5px at 98.97% 349.5px, transparent 99.58%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.42%),
    radial-gradient(ellipse 770.13% 573.8px at 1.07% 575.8px, transparent 99.75%, #3E7A4E 99.85%, #3E7A4E 100.15%, transparent 100.25%),
    radial-gradient(ellipse 770.13% 573.8px at 98.93% -567.1px, transparent 99.75%, #3E7A4E 99.85%, #3E7A4E 100.15%, transparent 100.25%),
    radial-gradient(ellipse 797.71% 643.5px at 0.99% -636.6px, transparent 99.77%, #3E7A4E 99.87%, #3E7A4E 100.13%, transparent 100.23%),
    radial-gradient(ellipse 797.71% 643.5px at 99.01% 645.5px, transparent 99.77%, #3E7A4E 99.87%, #3E7A4E 100.13%, transparent 100.23%),
    radial-gradient(ellipse 576.57% 385px at 1.2% 387px, transparent 99.62%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.38%),
    radial-gradient(ellipse 576.57% 385px at 98.8% -377.4px, transparent 99.62%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.38%) !important;
  background-size: 1.3px 5.9px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 7.2px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 7.7px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 6.8px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 5px, 4.4px 2.7px, 9.1px 12.9px, 0.8px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 7.4px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.7px, 4.4px 2.7px, 9.1px 12.9px, 1px 6px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 5.3px, 4.4px 2.7px, 9.1px 12.9px, 7.28% 12.7px, 7.28% 12.7px, 8.3% 10px, 8.3% 10px, 8.61% 12.7px, 8.61% 12.7px, 7.74% 12.4px, 7.74% 12.4px, 7.45% 8.7px, 7.45% 8.7px, 8.07% 8.9px, 8.07% 8.9px, 6.68% 9.6px, 6.68% 9.6px !important;
  background-position: 3.94% 25.4px, 3.89% 31.3px, 3.82% 32.9px, 13.61% 28.5px, 13.41% 35.7px, 13.11% 37.4px, 24.27% 18.4px, 24.09% 26.1px, 23.84% 27.7px, 29.59% 20.2px, 29.64% 27px, 29.69% 28.6px, 38.54% 33.9px, 38.55% 38.8px, 38.6% 40.4px, 50.78% 25.9px, 50.87% 30.9px, 51.02% 32.5px, 61.53% 20.3px, 61.63% 25.1px, 61.8% 26.8px, 66.11% 25px, 66.24% 32.4px, 66.43% 34px, 77.36% 26.3px, 77.46% 34px, 77.59% 35.7px, 88.79% 18.6px, 88.85% 24.6px, 88.92% 26.3px, 97.42% 27.9px, 97.66% 33.1px, 98.03% 34.7px, -5.42% 10.9px, 2.26% 19.6px, 10.04% 22.3px, 18.91% 16.3px, 27.88% 16.3px, 37.13% 25px, 45.94% 25.4px, 54.16% 17px, 62.18% 17px, 70.06% 21.7px, 78.46% 21.4px, 87.06% 16.6px, 94.23% 16.6px, 101.22% 22.1px !important;
}

#outer #main.dashboard.bookmarks-index > h2.heading:before,
#outer #main.dashboard.bookmarks-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 4.24% 63.3px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 4.24% 63.3px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 4.11% 61.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 13.45% 67.8px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 13.45% 67.8px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 13.31% 65.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 24.08% 58.2px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 24.08% 58.2px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 23.94% 56.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 29.88% bottom 65px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 29.88% bottom 65px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 29.74% bottom 67.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 38.7% bottom 53.1px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 38.7% bottom 53.1px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 38.57% bottom 55.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 51.01% bottom 61.1px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 51.01% bottom 61.1px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 50.87% bottom 63.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 61.69% bottom 66.8px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 61.69% bottom 66.8px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 61.55% bottom 68.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 66.28% bottom 59.5px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 66.28% bottom 59.5px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 66.14% bottom 61.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 77.34% bottom 57.8px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 77.34% bottom 57.8px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 77.2% bottom 59.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 88.57% bottom 67.3px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 88.57% bottom 67.3px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 88.43% bottom 69.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 97.59% bottom 58.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 97.59% bottom 58.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 97.45% bottom 61px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.bookmarks-index > h2.heading:hover:before,
#outer #main.dashboard.bookmarks-index .primary.header h2.heading:hover:before {
  background-size: 100% 553.4px, 100% 553.4px, 100% 553.4px, 100% 323.2px, 100% 323.2px, 100% 323.2px, 100% 151.6px, 100% 151.6px, 100% 151.6px, 100% 142px, 100% 142px, 100% 142px, 100% 161.6px, 100% 161.6px, 100% 161.6px, 100% 88.7px, 100% 88.7px, 100% 88.7px, 100% 118.6px, 100% 118.6px, 100% 118.6px, 100% 95.5px, 100% 95.5px, 100% 95.5px, 100% 369.4px, 100% 369.4px, 100% 369.4px, 100% 260.5px, 100% 260.5px, 100% 260.5px, 100% 999px, 100% 999px, 100% 999px !important;
}

#outer #main.dashboard.collections-index > h2.heading:after,
#outer #main.dashboard.collections-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom right, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 28%, #3E7A4E 42%, #3E7A4E 58%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 28%, #3E7A4E 41%, #3E7A4E 59%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 33%, #3E7A4E 43%, #3E7A4E 57%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 354.51% 271.4px at 1.05% -258.8px, transparent 99.47%, #3E7A4E 99.69%, #3E7A4E 100.31%, transparent 100.53%),
    radial-gradient(ellipse 354.51% 271.4px at 98.95% 273.4px, transparent 99.47%, #3E7A4E 99.69%, #3E7A4E 100.31%, transparent 100.53%),
    radial-gradient(ellipse 345.69% 250.7px at 1.1% 252.7px, transparent 99.42%, #3E7A4E 99.66%, #3E7A4E 100.34%, transparent 100.58%),
    radial-gradient(ellipse 345.69% 250.7px at 98.9% -238.4px, transparent 99.42%, #3E7A4E 99.66%, #3E7A4E 100.34%, transparent 100.58%),
    radial-gradient(ellipse 399.34% 357.5px at 0.89% -344.6px, transparent 99.59%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.41%),
    radial-gradient(ellipse 399.34% 357.5px at 99.11% 359.5px, transparent 99.59%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.41%),
    radial-gradient(ellipse 306.04% 205.2px at 1.19% 207.2px, transparent 99.29%, #3E7A4E 99.59%, #3E7A4E 100.41%, transparent 100.71%),
    radial-gradient(ellipse 306.04% 205.2px at 98.81% -192.5px, transparent 99.29%, #3E7A4E 99.59%, #3E7A4E 100.41%, transparent 100.71%),
    radial-gradient(ellipse 353.91% 230.3px at 1.23% -219.4px, transparent 99.37%, #3E7A4E 99.63%, #3E7A4E 100.37%, transparent 100.63%),
    radial-gradient(ellipse 353.91% 230.3px at 98.77% 232.3px, transparent 99.37%, #3E7A4E 99.63%, #3E7A4E 100.37%, transparent 100.63%),
    radial-gradient(ellipse 516.47% 393px at 1.05% 395px, transparent 99.63%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.37%),
    radial-gradient(ellipse 516.47% 393px at 98.95% -383.9px, transparent 99.63%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.37%),
    radial-gradient(ellipse 659.2% 622.1px at 0.85% -613.2px, transparent 99.77%, #3E7A4E 99.86%, #3E7A4E 100.14%, transparent 100.23%),
    radial-gradient(ellipse 659.2% 622.1px at 99.15% 624.1px, transparent 99.77%, #3E7A4E 99.86%, #3E7A4E 100.14%, transparent 100.23%) !important;
  background-size: 0.8px 6.4px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.2px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.3px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.5px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 5.7px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 5.7px, 4.4px 2.7px, 9.1px 12.9px, 0.8px 6px, 4.4px 2.7px, 9.1px 12.9px, 1px 6px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 7.5px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.5px, 4.4px 2.7px, 9.1px 12.9px, 7.65% 14.6px, 7.65% 14.6px, 7.25% 14.2px, 7.25% 14.2px, 8.95% 15px, 8.95% 15px, 6.71% 14.7px, 6.71% 14.7px, 6.51% 12.9px, 6.51% 12.9px, 7.61% 11.1px, 7.61% 11.1px, 9.44% 11px, 9.44% 11px !important;
  background-position: 6.81% 16.1px, 6.59% 22.6px, 6.3% 24.2px, 13.05% 14.9px, 12.97% 22.1px, 12.84% 23.9px, 24.52% 34.1px, 24.34% 38.9px, 24.05% 40.4px, 33.04% 24.3px, 33.02% 29.6px, 32.98% 31.4px, 40.26% 12.7px, 40.24% 18.3px, 40.21% 20px, 51.02% 28.6px, 51.13% 34.3px, 51.31% 35.9px, 60.67% 27.7px, 60.8% 33.3px, 60.99% 34.9px, 69.61% 16px, 69.74% 22px, 69.93% 23.7px, 75.65% 23px, 75.75% 29px, 75.88% 30.7px, 88.87% 27.4px, 89.08% 34.8px, 89.39% 36.4px, 94.31% 20.4px, 94.5% 26.9px, 94.74% 28.7px, -4.88% 22.2px, 3.24% 11.6px, 11.31% 11.6px, 18.95% 21.9px, 27.09% 21.1px, 36.75% 10.2px, 45.29% 10.2px, 52.31% 20.9px, 59.2% 22.7px, 65.99% 13.7px, 73.65% 13.7px, 81.71% 20.9px, 91.58% 21px, 101.83% 14.1px !important;
}

#outer #main.dashboard.collections-index > h2.heading:before,
#outer #main.dashboard.collections-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at left 6.7% bottom 69.3px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 6.7% bottom 69.3px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 6.56% bottom 71.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 13.18% bottom 69.7px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 13.18% bottom 69.7px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 13.04% bottom 71.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 24.28% 70.8px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 24.28% 70.8px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 24.15% 68.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 33.14% bottom 62.2px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 33.14% bottom 62.2px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 33% bottom 64.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 40.3% 50.4px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 40.3% 50.4px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 40.16% 48.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 51.29% bottom 57.7px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 51.29% bottom 57.7px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 51.16% bottom 59.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 60.89% 65.4px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 60.89% 65.4px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 60.75% 63.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 69.74% 54.2px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 69.74% 54.2px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 69.61% 52.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 75.64% bottom 62.8px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 75.64% bottom 62.8px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 75.51% bottom 64.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 89.03% bottom 57.1px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 89.03% bottom 57.1px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 88.9% bottom 59.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 94.33% bottom 64.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 94.33% bottom 64.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 94.19% bottom 67px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.collections-index > h2.heading:hover:before,
#outer #main.dashboard.collections-index .primary.header h2.heading:hover:before {
  background-size: 100% 404.4px, 100% 404.4px, 100% 404.4px, 100% 128.8px, 100% 128.8px, 100% 128.8px, 100% 172.2px, 100% 172.2px, 100% 172.2px, 100% 88.7px, 100% 88.7px, 100% 88.7px, 100% 507.8px, 100% 507.8px, 100% 507.8px, 100% 184.4px, 100% 184.4px, 100% 184.4px, 100% 847.5px, 100% 847.5px, 100% 847.5px, 100% 205.6px, 100% 205.6px, 100% 205.6px, 100% 104.3px, 100% 104.3px, 100% 104.3px, 100% 283.3px, 100% 283.3px, 100% 283.3px, 100% 141.3px, 100% 141.3px, 100% 141.3px !important;
}

#outer #main.dashboard.inbox-show > h2.heading:after,
#outer #main.dashboard.inbox-show .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom left, transparent 28%, #3E7A4E 42%, #3E7A4E 58%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 28%, #3E7A4E 42%, #3E7A4E 58%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 33%, #3E7A4E 43%, #3E7A4E 57%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 401.61% 351.7px at 0.91% -339px, transparent 99.59%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.41%),
    radial-gradient(ellipse 401.61% 351.7px at 99.09% 353.7px, transparent 99.59%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.41%),
    radial-gradient(ellipse 292.25% 210.5px at 1.11% 212.5px, transparent 99.31%, #3E7A4E 99.6%, #3E7A4E 100.4%, transparent 100.69%),
    radial-gradient(ellipse 292.25% 210.5px at 98.89% -196.4px, transparent 99.31%, #3E7A4E 99.6%, #3E7A4E 100.4%, transparent 100.69%),
    radial-gradient(ellipse 287.65% 199.7px at 1.15% -185.8px, transparent 99.27%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.73%),
    radial-gradient(ellipse 287.65% 199.7px at 98.85% 201.7px, transparent 99.27%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.73%),
    radial-gradient(ellipse 432.51% 347.9px at 0.99% 349.9px, transparent 99.58%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.42%),
    radial-gradient(ellipse 432.51% 347.9px at 99.01% -336.9px, transparent 99.58%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.42%),
    radial-gradient(ellipse 438.99% 340.8px at 1.03% -330.2px, transparent 99.57%, #3E7A4E 99.75%, #3E7A4E 100.25%, transparent 100.43%),
    radial-gradient(ellipse 438.99% 340.8px at 98.97% 342.8px, transparent 99.57%, #3E7A4E 99.75%, #3E7A4E 100.25%, transparent 100.43%),
    radial-gradient(ellipse 304.6% 199.5px at 1.22% 201.5px, transparent 99.27%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.73%),
    radial-gradient(ellipse 304.6% 199.5px at 98.78% -187px, transparent 99.27%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.73%),
    radial-gradient(ellipse 515.66% 457px at 0.9% -446.7px, transparent 99.68%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.32%),
    radial-gradient(ellipse 515.66% 457px at 99.1% 459px, transparent 99.68%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.32%) !important;
  background-size: 1.4px 5.8px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 6.2px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 7.1px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 5.6px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.2px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 5.8px, 4.4px 2.7px, 9.1px 12.9px, 1px 5px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 7.3px, 4.4px 2.7px, 9.1px 12.9px, 1px 5px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 6px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 6.3px, 4.4px 2.7px, 9.1px 12.9px, 8.76% 14.7px, 8.76% 14.7px, 7.2% 16.1px, 7.2% 16.1px, 6.94% 15.9px, 6.94% 15.9px, 8.04% 13.1px, 8.04% 13.1px, 7.76% 12.6px, 7.76% 12.6px, 6.55% 14.5px, 6.55% 14.5px, 8.86% 12.4px, 8.86% 12.4px !important;
  background-position: 3.64% 24.1px, 3.61% 29.9px, 3.55% 31.4px, 11.18% 11.2px, 10.96% 17.3px, 10.62% 18.9px, 20.65% 23.1px, 20.49% 30.2px, 20.28% 31.9px, 29.35% 34px, 29.33% 39.6px, 29.32% 41.3px, 38.96% 12.1px, 38.91% 19.4px, 38.82% 21.1px, 47.37% 16.7px, 47.26% 22.5px, 47.08% 24px, 57.22% 29.1px, 57.28% 34.1px, 57.35% 35.8px, 69.26% 13.2px, 69.41% 20.5px, 69.62% 22.2px, 76.81% 17.5px, 76.89% 22.5px, 76.97% 24.2px, 87.4% 32.3px, 87.61% 38.2px, 87.93% 39.8px, 94.7% 22.8px, 94.93% 29.1px, 95.3% 30.7px, -4.12% 19.1px, 5.3% 8.5px, 14.48% 8.5px, 22.07% 20.6px, 29.57% 20.9px, 36.86% 9px, 44.68% 9px, 53.25% 18px, 61.64% 18.5px, 69.88% 9.9px, 77.11% 9.9px, 83.94% 20.4px, 93.09% 22.6px, 102.63% 14.2px !important;
}

#outer #main.dashboard.inbox-show > h2.heading:before,
#outer #main.dashboard.inbox-show .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 3.97% 61.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 3.97% 61.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 3.84% 59.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 10.98% bottom 74.7px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 10.98% bottom 74.7px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 10.84% bottom 76.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 20.55% bottom 61.6px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 20.55% bottom 61.6px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 20.42% bottom 63.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 29.51% bottom 52.3px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 29.51% bottom 52.3px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 29.37% bottom 54.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 38.92% 51.5px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 38.92% 51.5px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 38.79% 49.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 47.1% 54.5px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 47.1% 54.5px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 46.97% 52.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 57.28% bottom 57.7px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 57.28% bottom 57.7px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 57.15% bottom 59.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 69.44% 52.6px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 69.44% 52.6px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 69.3% 50.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 76.72% bottom 69.4px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 76.72% bottom 69.4px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 76.58% bottom 71.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 87.58% 70.3px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 87.58% 70.3px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 87.44% 68.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 94.88% bottom 62.8px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 94.88% bottom 62.8px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 94.75% bottom 64.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.inbox-show > h2.heading:hover:before,
#outer #main.dashboard.inbox-show .primary.header h2.heading:hover:before {
  background-size: 100% 100.5px, 100% 100.5px, 100% 100.5px, 100% 170.9px, 100% 170.9px, 100% 170.9px, 100% 320.1px, 100% 320.1px, 100% 320.1px, 100% 94.8px, 100% 94.8px, 100% 94.8px, 100% 154.9px, 100% 154.9px, 100% 154.9px, 100% 77.8px, 100% 77.8px, 100% 77.8px, 100% 371.3px, 100% 371.3px, 100% 371.3px, 100% 465.8px, 100% 465.8px, 100% 465.8px, 100% 242.6px, 100% 242.6px, 100% 242.6px, 100% 148px, 100% 148px, 100% 148px, 100% 999px, 100% 999px, 100% 999px !important;
}

#outer #main.dashboard.stats-index > h2.heading:after,
#outer #main.dashboard.stats-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom right, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 33%, #3E7A4E 44%, #3E7A4E 56%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 23%, #3E7A4E 39%, #3E7A4E 61%, transparent 77%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 325.17% 214px at 1.22% -202.2px, transparent 99.32%, #3E7A4E 99.6%, #3E7A4E 100.4%, transparent 100.68%),
    radial-gradient(ellipse 325.17% 214px at 98.78% 216px, transparent 99.32%, #3E7A4E 99.6%, #3E7A4E 100.4%, transparent 100.68%),
    radial-gradient(ellipse 467.3% 384.3px at 0.97% 386.3px, transparent 99.62%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.38%),
    radial-gradient(ellipse 467.3% 384.3px at 99.03% -373.8px, transparent 99.62%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.38%),
    radial-gradient(ellipse 772.34% 681.7px at 0.91% -674.2px, transparent 99.79%, #3E7A4E 99.88%, #3E7A4E 100.12%, transparent 100.21%),
    radial-gradient(ellipse 772.34% 681.7px at 99.09% 683.7px, transparent 99.79%, #3E7A4E 99.88%, #3E7A4E 100.12%, transparent 100.21%),
    radial-gradient(ellipse 708.15% 651.8px at 0.87% 653.8px, transparent 99.78%, #3E7A4E 99.87%, #3E7A4E 100.13%, transparent 100.22%),
    radial-gradient(ellipse 708.15% 651.8px at 99.13% -643.5px, transparent 99.78%, #3E7A4E 99.87%, #3E7A4E 100.13%, transparent 100.22%),
    radial-gradient(ellipse 362.05% 285.3px at 1.02% -272.6px, transparent 99.49%, #3E7A4E 99.7%, #3E7A4E 100.3%, transparent 100.51%),
    radial-gradient(ellipse 362.05% 285.3px at 98.98% 287.3px, transparent 99.49%, #3E7A4E 99.7%, #3E7A4E 100.3%, transparent 100.51%),
    radial-gradient(ellipse 309.55% 199.8px at 1.24% 201.8px, transparent 99.27%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.73%),
    radial-gradient(ellipse 309.55% 199.8px at 98.76% -187.6px, transparent 99.27%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.73%),
    radial-gradient(ellipse 439% 305px at 1.15% -295.4px, transparent 99.52%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.48%),
    radial-gradient(ellipse 439% 305px at 98.85% 307px, transparent 99.52%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.48%) !important;
  background-size: 1.3px 5.2px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.1px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.4px, 4.4px 2.7px, 9.1px 12.9px, 1px 6px, 4.4px 2.7px, 9.1px 12.9px, 0.8px 7.2px, 4.4px 2.7px, 9.1px 12.9px, 0.8px 7.8px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 6.2px, 4.4px 2.7px, 9.1px 12.9px, 1px 4.6px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.2px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.1px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 7.3px, 4.4px 2.7px, 9.1px 12.9px, 6.58% 13.9px, 6.58% 13.9px, 8.22% 12.6px, 8.22% 12.6px, 8.83% 9.5px, 8.83% 9.5px, 9.2% 10.3px, 9.2% 10.3px, 7.88% 14.6px, 7.88% 14.6px, 6.45% 14.2px, 6.45% 14.2px, 6.95% 11.6px, 6.95% 11.6px !important;
  background-position: 2.36% 23.4px, 2.12% 28.6px, 1.72% 30.1px, 11.87% 14.1px, 11.81% 19.2px, 11.71% 20.9px, 24.47% 30.1px, 24.45% 35.5px, 24.46% 37.1px, 29.78% 28.6px, 29.7% 34.6px, 29.57% 36.3px, 40.41% 19.4px, 40.32% 26.6px, 40.21% 28.3px, 50.09% 23.4px, 50.15% 31.2px, 50.22% 32.9px, 56.8% 30.6px, 56.78% 36.8px, 56.74% 38.5px, 65.91% 26.9px, 66.05% 31.5px, 66.27% 33.1px, 78.51% 11.9px, 78.63% 17.1px, 78.79% 18.8px, 87.58% 30.4px, 87.78% 37.5px, 88.05% 39.2px, 94.21% 25.6px, 94.28% 32.9px, 94.39% 34.6px, -4.13% 20.9px, 2.75% 11px, 9.79% 11px, 18.58% 19.6px, 27.55% 22.6px, 37.05% 17.1px, 46.75% 17.1px, 56.72% 23.4px, 65.72% 19px, 74.1% 8.4px, 81.22% 8.4px, 87.95% 18.6px, 95.18% 21.1px, 102.48% 13.5px !important;
}

#outer #main.dashboard.stats-index > h2.heading:before,
#outer #main.dashboard.stats-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 2.17% 60.5px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 2.17% 60.5px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 2.03% 58.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 12.06% bottom 72.6px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 12.06% bottom 72.6px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 11.92% bottom 74.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 24.69% bottom 56.4px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 24.69% bottom 56.4px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 24.55% bottom 58.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 29.75% 66.7px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 29.75% 66.7px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 29.62% 64.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 40.29% bottom 65.3px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 40.29% bottom 65.3px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 40.16% bottom 67.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 50.21% bottom 60.6px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 50.21% bottom 60.6px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 50.08% bottom 62.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 56.68% 68.9px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 56.68% 68.9px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 56.54% 66.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 66.12% bottom 60.5px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 66.12% bottom 60.5px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 65.98% bottom 62.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 78.53% 49.2px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 78.53% 49.2px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 78.39% 47.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 87.7% bottom 54.4px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 87.7% bottom 54.4px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 87.57% bottom 56.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 93.98% 65px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 93.98% 65px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 93.85% 62.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0 !important;
}

#outer #main.dashboard.stats-index > h2.heading:hover:before,
#outer #main.dashboard.stats-index .primary.header h2.heading:hover:before {
  background-size: 100% 93.1px, 100% 93.1px, 100% 93.1px, 100% 99.4px, 100% 99.4px, 100% 99.4px, 100% 149.3px, 100% 149.3px, 100% 149.3px, 100% 422.9px, 100% 422.9px, 100% 422.9px, 100% 346.3px, 100% 346.3px, 100% 346.3px, 100% 126.1px, 100% 126.1px, 100% 126.1px, 100% 239.6px, 100% 239.6px, 100% 239.6px, 100% 807.7px, 100% 807.7px, 100% 807.7px, 100% 523.3px, 100% 523.3px, 100% 523.3px, 100% 106.2px, 100% 106.2px, 100% 106.2px, 100% 192.8px, 100% 192.8px, 100% 192.8px !important;
}

#outer #main.dashboard.readings-index > h2.heading:after,
#outer #main.dashboard.readings-index .primary.header h2.heading:after {
  background-image: linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 33%, #3E7A4E 44%, #3E7A4E 56%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 28%, #3E7A4E 41%, #3E7A4E 59%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 459.83% 423.2px at 0.87% -411.4px, transparent 99.66%, #3E7A4E 99.8%, #3E7A4E 100.2%, transparent 100.34%),
    radial-gradient(ellipse 459.83% 423.2px at 99.13% 425.2px, transparent 99.66%, #3E7A4E 99.8%, #3E7A4E 100.2%, transparent 100.34%),
    radial-gradient(ellipse 436.38% 352.5px at 0.99% 354.5px, transparent 99.59%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.41%),
    radial-gradient(ellipse 436.38% 352.5px at 99.01% -341.5px, transparent 99.59%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.41%),
    radial-gradient(ellipse 396.9% 349.4px at 0.91% -336.6px, transparent 99.59%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.41%),
    radial-gradient(ellipse 396.9% 349.4px at 99.09% 351.4px, transparent 99.59%, #3E7A4E 99.76%, #3E7A4E 100.24%, transparent 100.41%),
    radial-gradient(ellipse 392.11% 310.3px at 1.01% 312.3px, transparent 99.53%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.47%),
    radial-gradient(ellipse 392.11% 310.3px at 98.99% -298.5px, transparent 99.53%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.47%),
    radial-gradient(ellipse 394.74% 312.1px at 1.01% -300.4px, transparent 99.54%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.46%),
    radial-gradient(ellipse 394.74% 312.1px at 98.99% 314.1px, transparent 99.54%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.46%),
    radial-gradient(ellipse 235.39% 125.3px at 1.5% 127.3px, transparent 98.84%, #3E7A4E 99.32%, #3E7A4E 100.68%, transparent 101.16%),
    radial-gradient(ellipse 235.39% 125.3px at 98.5% -112.2px, transparent 98.84%, #3E7A4E 99.32%, #3E7A4E 100.68%, transparent 101.16%),
    radial-gradient(ellipse 443.5% 305.6px at 1.16% -296.1px, transparent 99.53%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.47%),
    radial-gradient(ellipse 443.5% 305.6px at 98.84% 307.6px, transparent 99.53%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.47%) !important;
  background-size: 1px 6.2px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 1px 6px, 4.4px 2.7px, 9.1px 12.9px, 1.5px 5.3px, 4.4px 2.7px, 9.1px 12.9px, 1px 4.7px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 1.6px 7.5px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.6px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 5px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 5.7px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 6.8px, 4.4px 2.7px, 9.1px 12.9px, 9.2% 13.8px, 9.2% 13.8px, 8.08% 13px, 8.08% 13px, 8.8% 14.9px, 8.8% 14.9px, 7.91% 13.8px, 7.91% 13.8px, 7.91% 13.8px, 7.91% 13.8px, 5.32% 15.1px, 5.32% 15.1px, 6.89% 11.5px, 6.89% 11.5px !important;
  background-position: 3.19% 28.4px, 3.09% 34.7px, 2.93% 36.4px, 12.95% 15px, 12.74% 19.7px, 12.4% 21.2px, 20.33% 20.1px, 20.22% 26.1px, 20.07% 27.8px, 29.89% 32.8px, 29.94% 38px, 30.03% 39.5px, 41.27% 16.5px, 41.28% 21.2px, 41.28% 22.9px, 51.01% 13.2px, 50.92% 18px, 50.77% 19.6px, 60.53% 29.8px, 60.67% 37.3px, 60.86% 38.9px, 69.95% 22.6px, 70.01% 29.3px, 70.05% 31px, 77.26% 11.5px, 77.41% 16.4px, 77.64% 18.1px, 86.67% 31.8px, 86.68% 37.4px, 86.69% 39px, 98.23% 21.2px, 98.47% 28px, 98.81% 29.6px, -4.28% 22.5px, 5.68% 12.8px, 15.45% 12.8px, 24.06% 21.8px, 32.93% 19.9px, 42.41% 9.1px, 51.39% 9.1px, 59.81% 18.9px, 68.23% 19px, 76.64% 9.2px, 82.73% 9.2px, 88.18% 20.4px, 95.21% 24px, 102.44% 16.5px !important;
}

#outer #main.dashboard.readings-index > h2.heading:before,
#outer #main.dashboard.readings-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 3.36% 66.8px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 3.36% 66.8px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 3.22% 64.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 12.75% 51.7px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 12.75% 51.7px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 12.61% 49.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 20.34% bottom 65.7px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 20.34% bottom 65.7px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 20.21% bottom 67.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 30.21% bottom 54px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 30.21% bottom 54px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 30.07% bottom 56.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 41.36% 53.4px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 41.36% 53.4px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 41.23% 51.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 50.76% bottom 74px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 50.76% bottom 74px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 50.63% bottom 76.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 60.76% 69.3px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 60.76% 69.3px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 60.63% 67.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 69.86% 61.4px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 69.86% 61.4px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 69.73% 59.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 77.38% bottom 75.5px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 77.38% bottom 75.5px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 77.25% bottom 77.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 86.35% bottom 54.6px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 86.35% bottom 54.6px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 86.22% bottom 56.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 98.36% 60.1px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 98.36% 60.1px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 98.23% 58px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0 !important;
}

#outer #main.dashboard.readings-index > h2.heading:hover:before,
#outer #main.dashboard.readings-index .primary.header h2.heading:hover:before {
  background-size: 100% 118.2px, 100% 118.2px, 100% 118.2px, 100% 84.4px, 100% 84.4px, 100% 84.4px, 100% 413.1px, 100% 413.1px, 100% 413.1px, 100% 137px, 100% 137px, 100% 137px, 100% 254.8px, 100% 254.8px, 100% 254.8px, 100% 626.9px, 100% 626.9px, 100% 626.9px, 100% 999px, 100% 999px, 100% 999px, 100% 233.9px, 100% 233.9px, 100% 233.9px, 100% 97.5px, 100% 97.5px, 100% 97.5px, 100% 114.1px, 100% 114.1px, 100% 114.1px, 100% 193px, 100% 193px, 100% 193px !important;
}

#outer #main.dashboard.subscriptions-index > h2.heading:after,
#outer #main.dashboard.subscriptions-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom right, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 23%, #3E7A4E 40%, #3E7A4E 60%, transparent 77%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 28%, #3E7A4E 41%, #3E7A4E 59%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 23%, #3E7A4E 40%, #3E7A4E 60%, transparent 77%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 33%, #3E7A4E 44%, #3E7A4E 56%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 277.55% 193.8px at 1.15% -179.4px, transparent 99.25%, #3E7A4E 99.56%, #3E7A4E 100.44%, transparent 100.75%),
    radial-gradient(ellipse 277.55% 193.8px at 98.85% 195.8px, transparent 99.25%, #3E7A4E 99.56%, #3E7A4E 100.44%, transparent 100.75%),
    radial-gradient(ellipse 447.81% 391.4px at 0.92% 393.4px, transparent 99.63%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.37%),
    radial-gradient(ellipse 447.81% 391.4px at 99.08% -379.8px, transparent 99.63%, #3E7A4E 99.78%, #3E7A4E 100.22%, transparent 100.37%),
    radial-gradient(ellipse 480.13% 435.7px at 0.88% -424.5px, transparent 99.67%, #3E7A4E 99.8%, #3E7A4E 100.2%, transparent 100.33%),
    radial-gradient(ellipse 480.13% 435.7px at 99.12% 437.7px, transparent 99.67%, #3E7A4E 99.8%, #3E7A4E 100.2%, transparent 100.33%),
    radial-gradient(ellipse 351.5% 253.5px at 1.11% 255.5px, transparent 99.43%, #3E7A4E 99.66%, #3E7A4E 100.34%, transparent 100.57%),
    radial-gradient(ellipse 351.5% 253.5px at 98.89% -241.5px, transparent 99.43%, #3E7A4E 99.66%, #3E7A4E 100.34%, transparent 100.57%),
    radial-gradient(ellipse 508.16% 403.6px at 1.01% -394.1px, transparent 99.64%, #3E7A4E 99.79%, #3E7A4E 100.21%, transparent 100.36%),
    radial-gradient(ellipse 508.16% 403.6px at 98.99% 405.6px, transparent 99.64%, #3E7A4E 99.79%, #3E7A4E 100.21%, transparent 100.36%),
    radial-gradient(ellipse 306.43% 163.8px at 1.5% 165.8px, transparent 99.11%, #3E7A4E 99.48%, #3E7A4E 100.52%, transparent 100.89%),
    radial-gradient(ellipse 306.43% 163.8px at 98.5% -153.4px, transparent 99.11%, #3E7A4E 99.48%, #3E7A4E 100.52%, transparent 100.89%),
    radial-gradient(ellipse 355.58% 313.7px at 0.91% -299.5px, transparent 99.54%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.46%),
    radial-gradient(ellipse 355.58% 313.7px at 99.09% 315.7px, transparent 99.54%, #3E7A4E 99.73%, #3E7A4E 100.27%, transparent 100.46%) !important;
  background-size: 1.1px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.8px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 4.7px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 6.3px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 5.7px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.9px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.2px, 4.4px 2.7px, 9.1px 12.9px, 0.6px 5.6px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 6.6px, 4.4px 2.7px, 9.1px 12.9px, 2px 7.4px, 4.4px 2.7px, 9.1px 12.9px, 6.98% 16.4px, 6.98% 16.4px, 8.74% 13.5px, 8.74% 13.5px, 9.07% 13.2px, 9.07% 13.2px, 7.21% 14px, 7.21% 14px, 7.94% 11.6px, 7.94% 11.6px, 5.35% 12.4px, 5.35% 12.4px, 8.82% 16.2px, 8.82% 16.2px !important;
  background-position: 5.65% 16.5px, 5.42% 21.3px, 5.06% 22.9px, 15.07% 15.8px, 14.95% 21.6px, 14.76% 23.3px, 22.91% 29.2px, 22.73% 33.8px, 22.42% 35.3px, 32.42% 27.7px, 32.27% 33.9px, 32.04% 35.5px, 40.75% 14.7px, 40.8% 20.4px, 40.89% 22px, 48.83% 16px, 48.81% 22px, 48.74% 23.7px, 59.79% 32.7px, 59.89% 38.8px, 60% 40.5px, 65.73% 27px, 65.83% 32.6px, 65.98% 34.3px, 76.38% 18.7px, 76.53% 23.4px, 76.76% 25.1px, 84.37% 34.4px, 84.37% 41px, 84.38% 42.6px, 95.91% 16.8px, 96.15% 24.2px, 96.55% 25.7px, -4.2% 22.6px, 3.14% 10.1px, 10.67% 10.1px, 20.08% 19.7px, 29.58% 20px, 39.39% 10.8px, 48.21% 10.8px, 55.81% 20.8px, 63.91% 23.2px, 72.37% 15.6px, 78.6% 15.6px, 84.08% 24px, 92.97% 20.3px, 102.47% 8.1px !important;
}

#outer #main.dashboard.subscriptions-index > h2.heading:before,
#outer #main.dashboard.subscriptions-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at left 5.47% bottom 70.7px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 5.47% bottom 70.7px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 5.33% bottom 72.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 15.08% bottom 70.2px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 15.08% bottom 70.2px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 14.95% bottom 72.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 22.68% bottom 58.3px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 22.68% bottom 58.3px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 22.54% bottom 60.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 32.2% bottom 58.1px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 32.2% bottom 58.1px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 32.07% bottom 60.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 40.97% 52.5px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 40.97% 52.5px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 40.84% 50.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 48.75% bottom 69.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 48.75% bottom 69.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 48.61% bottom 72px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 59.91% 71px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 59.91% 71px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 59.78% 68.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 65.84% 64.7px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 65.84% 64.7px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 65.7% 62.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 76.51% 55.5px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 76.51% 55.5px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 76.38% 53.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 84.07% 73px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 84.07% 73px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 83.93% 70.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 96.12% bottom 67.8px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 96.12% bottom 67.8px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 95.99% bottom 69.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.subscriptions-index > h2.heading:hover:before,
#outer #main.dashboard.subscriptions-index .primary.header h2.heading:hover:before {
  background-size: 100% 225.1px, 100% 225.1px, 100% 225.1px, 100% 122.5px, 100% 122.5px, 100% 122.5px, 100% 98.5px, 100% 98.5px, 100% 98.5px, 100% 79.8px, 100% 79.8px, 100% 79.8px, 100% 215.8px, 100% 215.8px, 100% 215.8px, 100% 488.6px, 100% 488.6px, 100% 488.6px, 100% 184px, 100% 184px, 100% 184px, 100% 559.3px, 100% 559.3px, 100% 559.3px, 100% 872px, 100% 872px, 100% 872px, 100% 326.1px, 100% 326.1px, 100% 326.1px, 100% 140.3px, 100% 140.3px, 100% 140.3px !important;
}

#outer #main.dashboard.challenge_signups-index > h2.heading:after,
#outer #main.dashboard.challenge_signups-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom right, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 33%, #3E7A4E 44%, #3E7A4E 56%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 342.9% 334.9px at 0.82% -318.8px, transparent 99.57%, #3E7A4E 99.75%, #3E7A4E 100.25%, transparent 100.43%),
    radial-gradient(ellipse 342.9% 334.9px at 99.18% 336.9px, transparent 99.57%, #3E7A4E 99.75%, #3E7A4E 100.25%, transparent 100.43%),
    radial-gradient(ellipse 418.32% 342.3px at 0.98% 344.3px, transparent 99.58%, #3E7A4E 99.75%, #3E7A4E 100.25%, transparent 100.42%),
    radial-gradient(ellipse 418.32% 342.3px at 99.02% -330.7px, transparent 99.58%, #3E7A4E 99.75%, #3E7A4E 100.25%, transparent 100.42%),
    radial-gradient(ellipse 425.85% 296.7px at 1.15% -286.8px, transparent 99.51%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.49%),
    radial-gradient(ellipse 425.85% 296.7px at 98.85% 298.7px, transparent 99.51%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.49%),
    radial-gradient(ellipse 351.37% 283.3px at 0.99% 285.3px, transparent 99.49%, #3E7A4E 99.7%, #3E7A4E 100.3%, transparent 100.51%),
    radial-gradient(ellipse 351.37% 283.3px at 99.01% -270px, transparent 99.49%, #3E7A4E 99.7%, #3E7A4E 100.3%, transparent 100.51%),
    radial-gradient(ellipse 279.31% 167.4px at 1.34% -154.9px, transparent 99.13%, #3E7A4E 99.49%, #3E7A4E 100.51%, transparent 100.87%),
    radial-gradient(ellipse 279.31% 167.4px at 98.66% 169.4px, transparent 99.13%, #3E7A4E 99.49%, #3E7A4E 100.51%, transparent 100.87%),
    radial-gradient(ellipse 322.12% 212.2px at 1.21% 214.2px, transparent 99.32%, #3E7A4E 99.6%, #3E7A4E 100.4%, transparent 100.68%),
    radial-gradient(ellipse 322.12% 212.2px at 98.79% -200.3px, transparent 99.32%, #3E7A4E 99.6%, #3E7A4E 100.4%, transparent 100.68%),
    radial-gradient(ellipse 524.38% 449px at 0.93% -439px, transparent 99.68%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.32%),
    radial-gradient(ellipse 524.38% 449px at 99.07% 451px, transparent 99.68%, #3E7A4E 99.81%, #3E7A4E 100.19%, transparent 100.32%) !important;
  background-size: 1.3px 5.4px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.1px, 4.4px 2.7px, 9.1px 12.9px, 1.6px 6px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.4px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.8px, 4.4px 2.7px, 9.1px 12.9px, 0.7px 6.2px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.6px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 5.3px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.8px, 4.4px 2.7px, 9.1px 12.9px, 1px 5px, 4.4px 2.7px, 9.1px 12.9px, 1.9px 7.5px, 4.4px 2.7px, 9.1px 12.9px, 9.77% 18.1px, 9.77% 18.1px, 8.18% 13.5px, 8.18% 13.5px, 6.97% 11.9px, 6.97% 11.9px, 8.06% 15.2px, 8.06% 15.2px, 5.99% 14.5px, 5.99% 14.5px, 6.59% 14px, 6.59% 14px, 8.56% 11.9px, 8.56% 11.9px !important;
  background-position: 3.15% 30.7px, 2.91% 36.1px, 2.52% 37.6px, 13.29% 10.4px, 13.16% 16.5px, 12.96% 18.2px, 25.28% 22.4px, 25.32% 28.3px, 25.38% 29.8px, 31.78% 28.6px, 31.64% 34px, 31.43% 35.6px, 42.18% 14.4px, 42.15% 21.2px, 42.09% 22.9px, 47.87% 13.9px, 47.91% 20.1px, 47.98% 21.8px, 61.6% 35.2px, 61.7% 41.8px, 61.81% 43.5px, 67.21% 23.8px, 67.18% 29.1px, 67.1% 30.6px, 75.58% 16.1px, 75.6% 22.9px, 75.63% 24.6px, 88.47% 33.4px, 88.65% 38.4px, 88.89% 40.1px, 92.95% 28.6px, 93.18% 36.1px, 93.56% 37.6px, -3.99% 21.6px, 6.66% 7.5px, 17.01% 7.5px, 25.75% 17.1px, 34.03% 18.7px, 41.35% 10.8px, 49.24% 10.8px, 57.84% 22px, 64.97% 22.8px, 71.17% 12.3px, 77.87% 12.3px, 84.76% 22.3px, 93.61% 24.3px, 102.8% 16.4px !important;
}

#outer #main.dashboard.challenge_signups-index > h2.heading:before,
#outer #main.dashboard.challenge_signups-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 2.95% 68.1px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 2.95% 68.1px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 2.82% 66px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 13.3% 48.7px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 13.3% 48.7px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 13.16% 46.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 25.6% bottom 63.7px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 25.6% bottom 63.7px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 25.47% bottom 65.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 31.6% 66.1px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 31.6% 66.1px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 31.47% 64px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 42.16% 53.4px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 42.16% 53.4px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 42.02% 51.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 48% 52.2px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 48% 52.2px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 47.87% 50.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 61.7% bottom 50px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 61.7% bottom 50px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 61.56% bottom 52.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 66.95% bottom 62.9px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 66.95% bottom 62.9px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 66.81% bottom 65px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 75.39% 55px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 75.39% 55px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 75.26% 52.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 88.53% 70.5px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 88.53% 70.5px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 88.4% 68.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 93.16% bottom 55.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 93.16% bottom 55.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 93.03% bottom 58px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.challenge_signups-index > h2.heading:hover:before,
#outer #main.dashboard.challenge_signups-index .primary.header h2.heading:hover:before {
  background-size: 100% 140px, 100% 140px, 100% 140px, 100% 434.2px, 100% 434.2px, 100% 434.2px, 100% 167px, 100% 167px, 100% 167px, 100% 102.8px, 100% 102.8px, 100% 102.8px, 100% 77.2px, 100% 77.2px, 100% 77.2px, 100% 283px, 100% 283px, 100% 283px, 100% 336.4px, 100% 336.4px, 100% 336.4px, 100% 244.8px, 100% 244.8px, 100% 244.8px, 100% 104px, 100% 104px, 100% 104px, 100% 225px, 100% 225px, 100% 225px, 100% 751.5px, 100% 751.5px, 100% 751.5px !important;
}

#outer #main.dashboard.challenge_assignments-index > h2.heading:after,
#outer #main.dashboard.challenge_assignments-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom right, transparent 23%, #3E7A4E 40%, #3E7A4E 60%, transparent 77%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 25%, #3E7A4E 40%, #3E7A4E 60%, transparent 75%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 260.38% 158px at 1.32% -144.5px, transparent 99.08%, #3E7A4E 99.46%, #3E7A4E 100.54%, transparent 100.92%),
    radial-gradient(ellipse 260.38% 158px at 98.68% 160px, transparent 99.08%, #3E7A4E 99.46%, #3E7A4E 100.54%, transparent 100.92%),
    radial-gradient(ellipse 328.03% 221px at 1.19% 223px, transparent 99.34%, #3E7A4E 99.62%, #3E7A4E 100.38%, transparent 100.66%),
    radial-gradient(ellipse 328.03% 221px at 98.81% -209px, transparent 99.34%, #3E7A4E 99.62%, #3E7A4E 100.38%, transparent 100.66%),
    radial-gradient(ellipse 296.39% 196.9px at 1.2% -183.9px, transparent 99.26%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.74%),
    radial-gradient(ellipse 296.39% 196.9px at 98.8% 198.9px, transparent 99.26%, #3E7A4E 99.57%, #3E7A4E 100.43%, transparent 100.74%),
    radial-gradient(ellipse 285.01% 214.4px at 1.06% 216.4px, transparent 99.32%, #3E7A4E 99.6%, #3E7A4E 100.4%, transparent 100.68%),
    radial-gradient(ellipse 285.01% 214.4px at 98.94% -199.4px, transparent 99.32%, #3E7A4E 99.6%, #3E7A4E 100.4%, transparent 100.68%),
    radial-gradient(ellipse 433.91% 465.2px at 0.75% -451px, transparent 99.69%, #3E7A4E 99.82%, #3E7A4E 100.18%, transparent 100.31%),
    radial-gradient(ellipse 433.91% 465.2px at 99.25% 467.2px, transparent 99.69%, #3E7A4E 99.82%, #3E7A4E 100.18%, transparent 100.31%),
    radial-gradient(ellipse 287.13% 174px at 1.32% 176px, transparent 99.17%, #3E7A4E 99.51%, #3E7A4E 100.49%, transparent 100.83%),
    radial-gradient(ellipse 287.13% 174px at 98.68% -161.7px, transparent 99.17%, #3E7A4E 99.51%, #3E7A4E 100.49%, transparent 100.83%),
    radial-gradient(ellipse 458.03% 474.9px at 0.77% -461.8px, transparent 99.69%, #3E7A4E 99.82%, #3E7A4E 100.18%, transparent 100.31%),
    radial-gradient(ellipse 458.03% 474.9px at 99.23% 476.9px, transparent 99.69%, #3E7A4E 99.82%, #3E7A4E 100.18%, transparent 100.31%) !important;
  background-size: 0.7px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 0.9px 5.3px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.2px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.5px, 4.4px 2.7px, 9.1px 12.9px, 0.9px 6.7px, 4.4px 2.7px, 9.1px 12.9px, 1px 4.9px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 6px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 5.9px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 6.3px, 4.4px 2.7px, 9.1px 12.9px, 0.6px 5.2px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 7.2px, 4.4px 2.7px, 9.1px 12.9px, 6.07% 15.5px, 6.07% 15.5px, 6.74% 14px, 6.74% 14px, 6.64% 15px, 6.64% 15px, 7.52% 17px, 7.52% 17px, 10.72% 16.1px, 10.72% 16.1px, 6.06% 14.3px, 6.06% 14.3px, 10.37% 15.1px, 10.37% 15.1px !important;
  background-position: 5.88% 12.5px, 5.66% 17.3px, 5.36% 19px, 13.01% 19.9px, 12.94% 25.1px, 12.88% 26.8px, 23.73% 29.1px, 23.7% 34.3px, 23.64% 36px, 32.64% 10.2px, 32.58% 17.7px, 32.46% 19.5px, 40.71% 23.2px, 40.74% 30px, 40.79% 31.6px, 50.66% 35.4px, 50.58% 40.3px, 50.44% 41.9px, 57.33% 26.7px, 57.26% 32.7px, 57.15% 34.2px, 67.09% 12.3px, 67.04% 18.2px, 66.97% 19.8px, 75.32% 23.3px, 75.32% 29.6px, 75.32% 31.3px, 88.74% 26.2px, 88.93% 31.4px, 89.2% 33px, 98.13% 11.4px, 98.19% 18.6px, 98.29% 20.3px, -5.04% 21.5px, 1.25% 10.1px, 7.6% 10.1px, 14.65% 20.1px, 21.68% 19.1px, 28.62% 8.1px, 35.91% 8.1px, 43.87% 21.2px, 53.69% 22.1px, 65.52% 9.9px, 73.51% 9.9px, 79.79% 20.2px, 90.21% 19.4px, 101.6% 8.3px !important;
}

#outer #main.dashboard.challenge_assignments-index > h2.heading:before,
#outer #main.dashboard.challenge_assignments-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at left 5.76% bottom 74.6px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 5.76% bottom 74.6px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 5.63% bottom 76.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 13.22% bottom 66.8px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 13.22% bottom 66.8px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 13.08% bottom 68.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 23.88% 66.4px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 23.88% 66.4px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 23.74% 64.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 32.62% bottom 74.1px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 32.62% bottom 74.1px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 32.48% bottom 76.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 40.88% 62.1px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 40.88% 62.1px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 40.74% 60px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 50.44% bottom 51.7px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 50.44% bottom 51.7px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 50.3% bottom 53.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 57.08% 64.7px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 57.08% 64.7px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 56.94% 62.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 66.81% bottom 73.8px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 66.81% bottom 73.8px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 66.67% bottom 75.9px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 75.09% 61.7px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 75.09% 61.7px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 74.95% 59.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 88.84% bottom 60.5px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 88.84% bottom 60.5px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 88.71% bottom 62.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 97.85% bottom 73.3px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 97.85% bottom 73.3px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 97.71% bottom 75.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.challenge_assignments-index > h2.heading:hover:before,
#outer #main.dashboard.challenge_assignments-index .primary.header h2.heading:hover:before {
  background-size: 100% 129.9px, 100% 129.9px, 100% 129.9px, 100% 208.2px, 100% 208.2px, 100% 208.2px, 100% 141.3px, 100% 141.3px, 100% 141.3px, 100% 475.2px, 100% 475.2px, 100% 475.2px, 100% 151.4px, 100% 151.4px, 100% 151.4px, 100% 209.4px, 100% 209.4px, 100% 209.4px, 100% 99.3px, 100% 99.3px, 100% 99.3px, 100% 941.2px, 100% 941.2px, 100% 941.2px, 100% 83.6px, 100% 83.6px, 100% 83.6px, 100% 311.8px, 100% 311.8px, 100% 311.8px, 100% 690.4px, 100% 690.4px, 100% 690.4px !important;
}

#outer #main.dashboard.challenge_claims-index > h2.heading:after,
#outer #main.dashboard.challenge_claims-index .primary.header h2.heading:after {
  background-image: linear-gradient(to bottom left, transparent 33%, #3E7A4E 43%, #3E7A4E 57%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 25%, #3E7A4E 40%, #3E7A4E 60%, transparent 75%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 29%, #3E7A4E 42%, #3E7A4E 58%, transparent 71%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 26%, #3E7A4E 41%, #3E7A4E 59%, transparent 74%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 880.39% 809px at 0.87% -801.9px, transparent 99.82%, #3E7A4E 99.89%, #3E7A4E 100.11%, transparent 100.18%),
    radial-gradient(ellipse 880.39% 809px at 99.13% 811px, transparent 99.82%, #3E7A4E 99.89%, #3E7A4E 100.11%, transparent 100.18%),
    radial-gradient(ellipse 565.74% 526.8px at 0.86% 528.8px, transparent 99.72%, #3E7A4E 99.84%, #3E7A4E 100.16%, transparent 100.28%),
    radial-gradient(ellipse 565.74% 526.8px at 99.14% -516.8px, transparent 99.72%, #3E7A4E 99.84%, #3E7A4E 100.16%, transparent 100.28%),
    radial-gradient(ellipse 317.18% 216px at 1.17% -203.5px, transparent 99.33%, #3E7A4E 99.61%, #3E7A4E 100.39%, transparent 100.67%),
    radial-gradient(ellipse 317.18% 216px at 98.83% 218px, transparent 99.33%, #3E7A4E 99.61%, #3E7A4E 100.39%, transparent 100.67%),
    radial-gradient(ellipse 385.36% 297.9px at 1.03% 299.9px, transparent 99.51%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.49%),
    radial-gradient(ellipse 385.36% 297.9px at 98.97% -286.2px, transparent 99.51%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.49%),
    radial-gradient(ellipse 286.48% 184.8px at 1.24% -171.8px, transparent 99.22%, #3E7A4E 99.54%, #3E7A4E 100.46%, transparent 100.78%),
    radial-gradient(ellipse 286.48% 184.8px at 98.76% 186.8px, transparent 99.22%, #3E7A4E 99.54%, #3E7A4E 100.46%, transparent 100.78%),
    radial-gradient(ellipse 260.44% 181.2px at 1.15% 183.2px, transparent 99.2%, #3E7A4E 99.53%, #3E7A4E 100.47%, transparent 100.8%),
    radial-gradient(ellipse 260.44% 181.2px at 98.85% -166px, transparent 99.2%, #3E7A4E 99.53%, #3E7A4E 100.47%, transparent 100.8%),
    radial-gradient(ellipse 383.73% 294.4px at 1.04% -282.7px, transparent 99.51%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.49%),
    radial-gradient(ellipse 383.73% 294.4px at 98.96% 296.4px, transparent 99.51%, #3E7A4E 99.71%, #3E7A4E 100.29%, transparent 100.49%) !important;
  background-size: 0.8px 7.5px, 4.4px 2.7px, 9.1px 12.9px, 0.8px 5.6px, 4.4px 2.7px, 9.1px 12.9px, 1.2px 6.3px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 5px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 6.1px, 4.4px 2.7px, 9.1px 12.9px, 1.6px 6.9px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.2px, 4.4px 2.7px, 9.1px 12.9px, 0.8px 5.5px, 4.4px 2.7px, 9.1px 12.9px, 1px 5px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.7px, 4.4px 2.7px, 9.1px 12.9px, 0.8px 5.5px, 4.4px 2.7px, 9.1px 12.9px, 9.19% 9.1px, 9.19% 9.1px, 9.31% 12px, 9.31% 12px, 6.81% 14.5px, 6.81% 14.5px, 7.73% 13.8px, 7.73% 13.8px, 6.45% 15px, 6.45% 15px, 6.96% 17.2px, 6.96% 17.2px, 7.67% 13.7px, 7.67% 13.7px !important;
  background-position: 2.96% 25.1px, 2.84% 32.6px, 2.68% 34.3px, 12.89% 18.7px, 12.82% 24.3px, 12.74% 26px, 25.12% 30.7px, 25.12% 36.9px, 25.13% 38.5px, 30.92% 34.7px, 30.76% 39.7px, 30.49% 41.2px, 41.9% 15.7px, 41.78% 21.8px, 41.59% 23.3px, 47.59% 15px, 47.46% 21.9px, 47.29% 23.5px, 60.7% 33.2px, 60.74% 38.4px, 60.79% 40.1px, 65.49% 25px, 65.49% 30.5px, 65.47% 32.1px, 76.05% 14.3px, 76.22% 19.3px, 76.48% 20.9px, 86.85% 37.6px, 86.97% 44.3px, 87.15% 46px, 94.9% 25.1px, 95% 30.6px, 95.12% 32.2px, -5.32% 21.7px, 4.62% 16.7px, 14.58% 16.7px, 24.67% 24.7px, 33.83% 22.2px, 40.97% 11.7px, 48.58% 11.7px, 56.79% 21.5px, 64.1% 20.3px, 70.83% 9.2px, 77.97% 9.2px, 85.28% 22.5px, 93.3% 25.9px, 101.44% 16.2px !important;
}

#outer #main.dashboard.challenge_claims-index > h2.heading:before,
#outer #main.dashboard.challenge_claims-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 3.12% 64.8px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 3.12% 64.8px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 2.98% 62.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 13.08% bottom 67.6px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 13.08% bottom 67.6px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 12.94% bottom 69.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 25.36% bottom 55px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 25.36% bottom 55px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 25.23% bottom 57.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 30.66% 71.6px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 30.66% 71.6px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 30.53% 69.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 41.67% bottom 70.2px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 41.67% bottom 70.2px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 41.53% bottom 72.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 47.32% 53.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 47.32% 53.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 47.18% 51.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 60.69% bottom 53.4px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 60.69% bottom 53.4px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 60.56% bottom 55.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 65.32% bottom 61.4px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 65.32% bottom 61.4px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 65.19% bottom 63.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 76.24% bottom 72.6px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 76.24% bottom 72.6px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 76.1% bottom 74.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 86.81% 76.5px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 86.81% 76.5px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 86.67% 74.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 94.7% bottom 61.3px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 94.7% bottom 61.3px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 94.57% bottom 63.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100% !important;
}

#outer #main.dashboard.challenge_claims-index > h2.heading:hover:before,
#outer #main.dashboard.challenge_claims-index .primary.header h2.heading:hover:before {
  background-size: 100% 632.9px, 100% 632.9px, 100% 632.9px, 100% 964.9px, 100% 964.9px, 100% 964.9px, 100% 207.5px, 100% 207.5px, 100% 207.5px, 100% 498.2px, 100% 498.2px, 100% 498.2px, 100% 309.8px, 100% 309.8px, 100% 309.8px, 100% 123.8px, 100% 123.8px, 100% 123.8px, 100% 97.6px, 100% 97.6px, 100% 97.6px, 100% 164px, 100% 164px, 100% 164px, 100% 212.7px, 100% 212.7px, 100% 212.7px, 100% 104.3px, 100% 104.3px, 100% 104.3px, 100% 94.9px, 100% 94.9px, 100% 94.9px !important;
}

#outer #main.dashboard.gifts-index > h2.heading:after,
#outer #main.dashboard.gifts-index .primary.header h2.heading:after {
  background-image: linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 27%, #3E7A4E 41%, #3E7A4E 59%, transparent 73%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 28%, #3E7A4E 41%, #3E7A4E 59%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 33%, #3E7A4E 44%, #3E7A4E 56%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 28%, #3E7A4E 42%, #3E7A4E 58%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 25%, #3E7A4E 40%, #3E7A4E 60%, transparent 75%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 28%, #3E7A4E 41%, #3E7A4E 59%, transparent 72%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    radial-gradient(ellipse 442.07% 300px at 1.18% 302px, transparent 99.52%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.48%),
    radial-gradient(ellipse 442.07% 300px at 98.82% -290.6px, transparent 99.52%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.48%),
    radial-gradient(ellipse 368.04% 269.9px at 1.09% -258.2px, transparent 99.46%, #3E7A4E 99.69%, #3E7A4E 100.31%, transparent 100.54%),
    radial-gradient(ellipse 368.04% 269.9px at 98.91% 271.9px, transparent 99.46%, #3E7A4E 99.69%, #3E7A4E 100.31%, transparent 100.54%),
    radial-gradient(ellipse 321.07% 242.2px at 1.06% 244.2px, transparent 99.4%, #3E7A4E 99.65%, #3E7A4E 100.35%, transparent 100.6%),
    radial-gradient(ellipse 321.07% 242.2px at 98.94% -228.6px, transparent 99.4%, #3E7A4E 99.65%, #3E7A4E 100.35%, transparent 100.6%),
    radial-gradient(ellipse 371.12% 299.6px at 0.99% -286.9px, transparent 99.52%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.48%),
    radial-gradient(ellipse 371.12% 299.6px at 99.01% 301.6px, transparent 99.52%, #3E7A4E 99.72%, #3E7A4E 100.28%, transparent 100.48%),
    radial-gradient(ellipse 381.6% 279.9px at 1.09% 281.9px, transparent 99.48%, #3E7A4E 99.7%, #3E7A4E 100.3%, transparent 100.52%),
    radial-gradient(ellipse 381.6% 279.9px at 98.91% -268.5px, transparent 99.48%, #3E7A4E 99.7%, #3E7A4E 100.3%, transparent 100.52%),
    radial-gradient(ellipse 336.9% 261.8px at 1.03% -248.5px, transparent 99.45%, #3E7A4E 99.68%, #3E7A4E 100.32%, transparent 100.55%),
    radial-gradient(ellipse 336.9% 261.8px at 98.97% 263.8px, transparent 99.45%, #3E7A4E 99.68%, #3E7A4E 100.32%, transparent 100.55%),
    radial-gradient(ellipse 458.5% 425.4px at 0.86% 427.4px, transparent 99.66%, #3E7A4E 99.8%, #3E7A4E 100.2%, transparent 100.34%),
    radial-gradient(ellipse 458.5% 425.4px at 99.14% -413.6px, transparent 99.66%, #3E7A4E 99.8%, #3E7A4E 100.2%, transparent 100.34%) !important;
  background-size: 1px 5.8px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.5px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 6.4px, 4.4px 2.7px, 9.1px 12.9px, 1.4px 6.3px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 5.5px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 5.7px, 4.4px 2.7px, 9.1px 12.9px, 1px 7.1px, 4.4px 2.7px, 9.1px 12.9px, 1.6px 7.6px, 4.4px 2.7px, 9.1px 12.9px, 1.6px 5.7px, 4.4px 2.7px, 9.1px 12.9px, 1px 5px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 5.7px, 4.4px 2.7px, 9.1px 12.9px, 6.79% 11.4px, 6.79% 11.4px, 7.33% 13.7px, 7.33% 13.7px, 7.54% 15.5px, 7.54% 15.5px, 8.07% 14.6px, 8.07% 14.6px, 7.33% 13.4px, 7.33% 13.4px, 7.77% 15.3px, 7.77% 15.3px, 9.28% 13.9px, 9.28% 13.9px !important;
  background-position: 2.75% 22.3px, 2.58% 28.2px, 2.31% 29.9px, 15.41% 25.2px, 15.36% 30.7px, 15.31% 32.4px, 23.51% 11.5px, 23.33% 17.8px, 23.05% 19.4px, 33.1% 27.2px, 32.95% 33.5px, 32.72% 35px, 41.67% 33.2px, 41.55% 38.7px, 41.36% 40.3px, 51.23% 15.3px, 51.15% 21px, 51.03% 22.6px, 60.23% 18.3px, 60.33% 25.4px, 60.42% 27.1px, 67.8% 31.4px, 67.96% 39px, 68.19% 40.6px, 75.16% 25px, 75.12% 30.6px, 75.05% 32.1px, 84.01% 9.3px, 84.21% 14.3px, 84.5% 15.9px, 96.7% 24.8px, 96.74% 30.4px, 96.81% 32px, -3.64% 14px, 3.47% 21.4px, 10.64% 19.1px, 18.38% 9.4px, 26.18% 9.4px, 34.17% 20.9px, 42.4% 21.8px, 51% 11.2px, 59.14% 11.2px, 66.88% 20.5px, 74.98% 18.6px, 83.23% 7.3px, 93% 7.3px, 103.05% 17.1px !important;
}

#outer #main.dashboard.gifts-index > h2.heading:before,
#outer #main.dashboard.gifts-index .primary.header h2.heading:before {
  background-image: radial-gradient(ellipse 15.6px 17.5px at 2.75% 60.3px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 2.75% 60.3px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 2.61% 58.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 15.63% 62.8px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 15.63% 62.8px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 15.49% 60.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 23.3% bottom 74.2px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 23.3% bottom 74.2px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 23.16% bottom 76.3px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 32.87% bottom 58.5px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 32.87% bottom 58.5px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 32.74% bottom 60.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 41.44% bottom 53.3px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 41.44% bottom 53.3px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 41.3% bottom 55.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 51.02% 53.1px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 51.02% 53.1px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 50.88% 51px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 60.32% 57.5px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 60.32% 57.5px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 60.19% 55.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 68.02% bottom 52.9px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 68.02% bottom 52.9px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 67.88% bottom 55px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 74.82% bottom 61.5px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 74.82% bottom 61.5px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 74.68% bottom 63.6px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 84.19% bottom 77.6px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 84.19% bottom 77.6px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 84.05% bottom 79.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 96.38% 62.5px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 96.38% 62.5px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 96.25% 60.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0 !important;
}

#outer #main.dashboard.gifts-index > h2.heading:hover:before,
#outer #main.dashboard.gifts-index .primary.header h2.heading:hover:before {
  background-size: 100% 127.4px, 100% 127.4px, 100% 127.4px, 100% 999px, 100% 999px, 100% 999px, 100% 103.9px, 100% 103.9px, 100% 103.9px, 100% 207.7px, 100% 207.7px, 100% 207.7px, 100% 98.9px, 100% 98.9px, 100% 98.9px, 100% 83.6px, 100% 83.6px, 100% 83.6px, 100% 152.6px, 100% 152.6px, 100% 152.6px, 100% 173.9px, 100% 173.9px, 100% 173.9px, 100% 559.6px, 100% 559.6px, 100% 559.6px, 100% 448.4px, 100% 448.4px, 100% 448.4px, 100% 302.1px, 100% 302.1px, 100% 302.1px !important;
}

#outer #main #workskin div.preface.group > h2.title.heading {
  position: relative !important;
  padding: 114px 0 0 !important;
  text-shadow: none !important;
  color: #D9D3C1 !important;
  background-color: transparent !important;
  background-image: radial-gradient(ellipse 80px 130px at 6.65% 61.9px, rgba(255, 255, 255, 1) 0, rgba(246, 184, 181, 0.85) 30%, rgba(241, 143, 138, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 22.46% 57px, rgba(255, 255, 255, 1) 0, rgba(182, 231, 198, 0.85) 30%, rgba(140, 217, 166, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 32% 68.7px, rgba(255, 255, 255, 1) 0, rgba(250, 228, 199, 0.85) 30%, rgba(247, 213, 166, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 41.64% 74.8px, rgba(255, 255, 255, 1) 0, rgba(186, 212, 246, 0.85) 30%, rgba(146, 188, 241, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 54.17% 64.9px, rgba(255, 255, 255, 1) 0, rgba(255, 250, 238, 0.85) 30%, rgba(255, 247, 228, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 67.37% 56.9px, rgba(255, 255, 255, 1) 0, rgba(246, 184, 181, 0.85) 30%, rgba(241, 143, 138, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 83.04% 65.6px, rgba(255, 255, 255, 1) 0, rgba(182, 231, 198, 0.85) 30%, rgba(140, 217, 166, 0.3) 62%, transparent 100%),
    radial-gradient(ellipse 80px 130px at 91.51% 58.7px, rgba(255, 255, 255, 1) 0, rgba(250, 228, 199, 0.85) 30%, rgba(247, 213, 166, 0.3) 62%, transparent 100%),
    linear-gradient(#E6DECB, #E6DECB) !important;
  background-size: 100% 100% !important;
  background-position: 0 0 !important;
  background-repeat: no-repeat !important;
  -webkit-background-clip: text !important;
  background-clip: text !important;
  -webkit-text-fill-color: #D9D3C1 !important;
  transition: -webkit-text-fill-color 1.2s ease !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:hover {
  -webkit-text-fill-color: transparent !important;
  transition: -webkit-text-fill-color 1.6s ease 0.2s !important;
}

#outer #main #workskin div.preface.group > h2.title.heading img {
  opacity: 0.7 !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:before,
#outer #main #workskin div.preface.group > h2.title.heading:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: 0 !important;
  right: 0 !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background-color: transparent !important;
  background-repeat: no-repeat !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:after {
  top: 24px !important;
  height: 76px !important;
  z-index: 0 !important;
  background-image: linear-gradient(to bottom right, transparent 31%, #3E7A4E 43%, #3E7A4E 57%, transparent 69%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 33%, #3E7A4E 44%, #3E7A4E 56%, transparent 67%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #2F5D86 0, #274E6A 58%, #1F3F4D 94%, transparent 100%),
    linear-gradient(to bottom left, transparent 32%, #3E7A4E 43%, #3E7A4E 57%, transparent 68%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #8D907B 0, #6C7362 58%, #4B5748 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 30%, #3E7A4E 42%, #3E7A4E 58%, transparent 70%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #81362D 0, #633229 58%, #452D24 94%, transparent 100%),
    linear-gradient(#3E7A4E, #3E7A4E),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #297645 0, #23603A 58%, #1D4B2F 94%, transparent 100%),
    linear-gradient(to bottom right, transparent 24%, #3E7A4E 40%, #3E7A4E 60%, transparent 76%),
    linear-gradient(#2C4437, #2C4437),
    radial-gradient(ellipse 3.6px 5.5px at 50% 50%, #867246 0, #675E3B 58%, #484930 94%, transparent 100%),
    radial-gradient(ellipse 578% 570.6px at 0.81% -560.3px, transparent 99.75%, #3E7A4E 99.85%, #3E7A4E 100.15%, transparent 100.25%),
    radial-gradient(ellipse 578% 570.6px at 99.19% 572.6px, transparent 99.75%, #3E7A4E 99.85%, #3E7A4E 100.15%, transparent 100.25%),
    radial-gradient(ellipse 657.13% 890.5px at 0.59% 892.5px, transparent 99.84%, #3E7A4E 99.9%, #3E7A4E 100.1%, transparent 100.16%),
    radial-gradient(ellipse 657.13% 890.5px at 99.41% -878.4px, transparent 99.84%, #3E7A4E 99.9%, #3E7A4E 100.1%, transparent 100.16%),
    radial-gradient(ellipse 560.97% 604.5px at 0.74% -593.1px, transparent 99.76%, #3E7A4E 99.86%, #3E7A4E 100.14%, transparent 100.24%),
    radial-gradient(ellipse 560.97% 604.5px at 99.26% 606.5px, transparent 99.76%, #3E7A4E 99.86%, #3E7A4E 100.14%, transparent 100.24%),
    radial-gradient(ellipse 683.36% 543.2px at 1.01% 545.2px, transparent 99.73%, #3E7A4E 99.84%, #3E7A4E 100.16%, transparent 100.27%),
    radial-gradient(ellipse 683.36% 543.2px at 98.99% -535.6px, transparent 99.73%, #3E7A4E 99.84%, #3E7A4E 100.16%, transparent 100.27%),
    radial-gradient(ellipse 1001.71% 1167.1px at 0.69% -1159.4px, transparent 99.88%, #3E7A4E 99.93%, #3E7A4E 100.07%, transparent 100.12%),
    radial-gradient(ellipse 1001.71% 1167.1px at 99.31% 1169.1px, transparent 99.88%, #3E7A4E 99.93%, #3E7A4E 100.07%, transparent 100.12%) !important;
  background-size: 0.9px 6.7px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 7.2px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 7.6px, 4.4px 2.7px, 9.1px 12.9px, 1px 6.8px, 4.4px 2.7px, 9.1px 12.9px, 1.3px 7.2px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 6.5px, 4.4px 2.7px, 9.1px 12.9px, 1px 5.6px, 4.4px 2.7px, 9.1px 12.9px, 1.1px 4.8px, 4.4px 2.7px, 9.1px 12.9px, 9.87% 12.3px, 9.87% 12.3px, 13.55% 14.1px, 13.55% 14.1px, 10.78% 13.4px, 10.78% 13.4px, 7.95% 9.6px, 7.95% 9.6px, 11.65% 9.7px, 11.65% 9.7px !important;
  background-position: 6.76% 23.1px, 6.55% 29.7px, 6.25% 31.4px, 22.21% 17.7px, 22.21% 24.9px, 22.21% 26.5px, 31.81% 29px, 31.82% 36.6px, 31.84% 38.3px, 41.64% 35.8px, 41.61% 42.6px, 41.56% 44.4px, 53.96% 25.7px, 54.07% 32.9px, 54.21% 34.5px, 67.59% 18.2px, 67.56% 24.8px, 67.53% 26.4px, 83.09% 27.8px, 83.2% 33.4px, 83.34% 35.1px, 91.79% 22px, 91.84% 26.7px, 91.89% 28.3px, -3.85% 21.9px, 6.93% 13.6px, 18.46% 13.6px, 33.95% 23.7px, 47.9% 24.5px, 59.8% 15.1px, 69.5% 15.1px, 77.96% 20.7px, 90.04% 20.6px, 103.05% 14.9px !important;
  filter: brightness(1) !important;
  transition: filter 0.9s ease !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:before {
  top: 0 !important;
  height: 124px !important;
  z-index: 1 !important;
  background-image: radial-gradient(ellipse 15.6px 17.5px at left 6.65% bottom 62.1px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 6.65% bottom 62.1px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 6.52% bottom 64.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 22.46% bottom 67px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 22.46% bottom 67px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 22.32% bottom 69.1px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 32% bottom 55.3px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 32% bottom 55.3px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 31.87% bottom 57.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 41.64% 74.8px, rgba(74, 143, 231, 0.7) 0, rgba(74, 143, 231, 0.26) 38%, rgba(74, 143, 231, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 41.64% 74.8px, #FFFFFF 0, #A4C7F3 24%, #4A8FE7 58%, #3D75BD 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 41.5% 72.7px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 54.17% bottom 59.1px, rgba(255, 241, 210, 0.7) 0, rgba(255, 241, 210, 0.26) 38%, rgba(255, 241, 210, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 54.17% bottom 59.1px, #FFFFFF 0, #FFF8E8 24%, #FFF1D2 58%, #D1C6AC 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 54.03% bottom 61.2px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 67.37% 56.9px, rgba(232, 69, 60, 0.7) 0, rgba(232, 69, 60, 0.26) 38%, rgba(232, 69, 60, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 67.37% 56.9px, #FFFFFF 0, #F4A29E 24%, #E8453C 58%, #BE3931 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 67.23% 54.8px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at 83.04% 65.6px, rgba(63, 191, 106, 0.7) 0, rgba(63, 191, 106, 0.26) 38%, rgba(63, 191, 106, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at 83.04% 65.6px, #FFFFFF 0, #9FDFB4 24%, #3FBF6A 58%, #349D57 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at 82.9% 63.5px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 15.6px 17.5px at left 91.51% bottom 65.3px, rgba(242, 185, 107, 0.7) 0, rgba(242, 185, 107, 0.26) 38%, rgba(242, 185, 107, 0) 100%),
    radial-gradient(ellipse 4.1px 6px at left 91.51% bottom 65.3px, #FFFFFF 0, #F8DCB5 24%, #F2B96B 58%, #C69858 92%, transparent 100%),
    radial-gradient(ellipse 1.1px 2px at left 91.37% bottom 67.4px, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0) 100%) !important;
  background-size: 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0, 100% 0 !important;
  background-position: 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 100% !important;
  filter: drop-shadow(0 0 2px rgba(255, 255, 255, 0.35)) !important;
  transition: background-size 1s linear -0.5s !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:hover:after {
  filter: brightness(1.35) !important;
  transition: filter 1.4s ease 0.3s !important;
}

#outer #main #workskin div.preface.group > h2.title.heading:hover:before {
  background-size: 100% 999px, 100% 999px, 100% 999px, 100% 487.9px, 100% 487.9px, 100% 487.9px, 100% 197.3px, 100% 197.3px, 100% 197.3px, 100% 183.8px, 100% 183.8px, 100% 183.8px, 100% 303.1px, 100% 303.1px, 100% 303.1px, 100% 81.7px, 100% 81.7px, 100% 81.7px, 100% 115.3px, 100% 115.3px, 100% 115.3px, 100% 146.8px, 100% 146.8px, 100% 146.8px !important;
  transition: background-size 1.8s ease-in -0.31s !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even) {
  border-left-color: rgba(62, 122, 78, 0.9) !important;
}

#outer #main.filtered .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters,
#outer #main .filters {
  border-left-color: rgba(62, 122, 78, 0.55) !important;
}

#outer #main li.blurb:nth-of-type(5n+1):not(.draft):not(.unread):not(.mystery):before {
  background-image: radial-gradient(circle at 38% 32%, #F6B8B5 0, #E8453C 55%, #872823 100%) !important;
}

#outer #main li.blurb:nth-of-type(5n+1):hover:before {
  background-image: radial-gradient(circle at 38% 32%, #FFFFFF 0, #FAD6D4 28%, #EF7D76 58%, #E8453C 100%) !important;
  box-shadow: 0 0 26px 10px rgba(232, 69, 60, 0.8),
    0 0 70px 40px rgba(232, 69, 60, 0.35),
    0 0 120px 120px rgba(232, 69, 60, 0.12) !important;
}

#outer #main li.blurb:nth-of-type(5n+1):hover:after {
  background: #F8C7C4 !important;
  box-shadow: 0 0 8px 2px rgba(232, 69, 60, 0.7) !important;
}

#outer #main ol.index > li.blurb:nth-of-type(5n+1):hover,
#outer #main ul.index > li.blurb:nth-of-type(5n+1):hover,
#outer #main li.blurb:nth-of-type(5n+1):hover {
  background-image: radial-gradient(520px 150px at 1px 108px, rgba(232, 69, 60, 0.18) 0, rgba(232, 69, 60, 0.06) 45%, rgba(232, 69, 60, 0) 78%) !important;
}

#outer #main li.blurb:nth-of-type(5n+1) > .header:before,
#outer #main li.blurb:nth-of-type(5n+1) > .header.module:before {
  background-image: linear-gradient(180deg, rgba(248, 199, 196, 0) 0, rgba(248, 199, 196, 0.03) 10%, rgba(248, 199, 196, 0.09) 20%, rgba(248, 199, 196, 0.2) 29%, rgba(248, 199, 196, 0.4) 37%, rgba(248, 199, 196, 0.68) 44%, rgba(248, 199, 196, 0.94) 49%, rgba(248, 199, 196, 1) 50%, rgba(248, 199, 196, 0.94) 51%, rgba(248, 199, 196, 0.68) 56%, rgba(248, 199, 196, 0.4) 63%, rgba(248, 199, 196, 0.2) 71%, rgba(248, 199, 196, 0.09) 80%, rgba(248, 199, 196, 0.03) 90%, rgba(248, 199, 196, 0) 100%),
    radial-gradient(ellipse 50% 50% at 50% 50%, rgba(232, 69, 60, 0.5) 0, rgba(232, 69, 60, 0.28) 30%, rgba(232, 69, 60, 0.1) 60%, rgba(232, 69, 60, 0.02) 85%, rgba(232, 69, 60, 0) 100%) !important;
}

#outer #main li.blurb:nth-of-type(5n+1):hover h5.fandoms a,
#outer #main li.blurb:nth-of-type(5n+1):hover .tags li.relationships a.tag {
  color: #F5ABA7 !important;
}

#outer #main li.blurb:nth-of-type(5n+2):not(.draft):not(.unread):not(.mystery):before {
  background-image: radial-gradient(circle at 38% 32%, #B6E7C6 0, #3FBF6A 55%, #256F3D 100%) !important;
}

#outer #main li.blurb:nth-of-type(5n+2):hover:before {
  background-image: radial-gradient(circle at 38% 32%, #FFFFFF 0, #D5F1DE 28%, #79D297 58%, #3FBF6A 100%) !important;
  box-shadow: 0 0 26px 10px rgba(63, 191, 106, 0.8),
    0 0 70px 40px rgba(63, 191, 106, 0.35),
    0 0 120px 120px rgba(63, 191, 106, 0.12) !important;
}

#outer #main li.blurb:nth-of-type(5n+2):hover:after {
  background: #C5ECD2 !important;
  box-shadow: 0 0 8px 2px rgba(63, 191, 106, 0.7) !important;
}

#outer #main ol.index > li.blurb:nth-of-type(5n+2):hover,
#outer #main ul.index > li.blurb:nth-of-type(5n+2):hover,
#outer #main li.blurb:nth-of-type(5n+2):hover {
  background-image: radial-gradient(520px 150px at 1px 108px, rgba(63, 191, 106, 0.18) 0, rgba(63, 191, 106, 0.06) 45%, rgba(63, 191, 106, 0) 78%) !important;
}

#outer #main li.blurb:nth-of-type(5n+2) > .header:before,
#outer #main li.blurb:nth-of-type(5n+2) > .header.module:before {
  background-image: linear-gradient(180deg, rgba(197, 236, 210, 0) 0, rgba(197, 236, 210, 0.03) 10%, rgba(197, 236, 210, 0.09) 20%, rgba(197, 236, 210, 0.2) 29%, rgba(197, 236, 210, 0.4) 37%, rgba(197, 236, 210, 0.68) 44%, rgba(197, 236, 210, 0.94) 49%, rgba(197, 236, 210, 1) 50%, rgba(197, 236, 210, 0.94) 51%, rgba(197, 236, 210, 0.68) 56%, rgba(197, 236, 210, 0.4) 63%, rgba(197, 236, 210, 0.2) 71%, rgba(197, 236, 210, 0.09) 80%, rgba(197, 236, 210, 0.03) 90%, rgba(197, 236, 210, 0) 100%),
    radial-gradient(ellipse 50% 50% at 50% 50%, rgba(63, 191, 106, 0.5) 0, rgba(63, 191, 106, 0.28) 30%, rgba(63, 191, 106, 0.1) 60%, rgba(63, 191, 106, 0.02) 85%, rgba(63, 191, 106, 0) 100%) !important;
}

#outer #main li.blurb:nth-of-type(5n+2):hover h5.fandoms a,
#outer #main li.blurb:nth-of-type(5n+2):hover .tags li.relationships a.tag {
  color: #A9E2BC !important;
}

#outer #main li.blurb:nth-of-type(5n+3):not(.draft):not(.unread):not(.mystery):before {
  background-image: radial-gradient(circle at 38% 32%, #FAE4C7 0, #F2B96B 55%, #8C6B3E 100%) !important;
}

#outer #main li.blurb:nth-of-type(5n+3):hover:before {
  background-image: radial-gradient(circle at 38% 32%, #FFFFFF 0, #FCF0DE 28%, #F6CE97 58%, #F2B96B 100%) !important;
  box-shadow: 0 0 26px 10px rgba(242, 185, 107, 0.8),
    0 0 70px 40px rgba(242, 185, 107, 0.35),
    0 0 120px 120px rgba(242, 185, 107, 0.12) !important;
}

#outer #main li.blurb:nth-of-type(5n+3):hover:after {
  background: #FBEAD3 !important;
  box-shadow: 0 0 8px 2px rgba(242, 185, 107, 0.7) !important;
}

#outer #main ol.index > li.blurb:nth-of-type(5n+3):hover,
#outer #main ul.index > li.blurb:nth-of-type(5n+3):hover,
#outer #main li.blurb:nth-of-type(5n+3):hover {
  background-image: radial-gradient(520px 150px at 1px 108px, rgba(242, 185, 107, 0.18) 0, rgba(242, 185, 107, 0.06) 45%, rgba(242, 185, 107, 0) 78%) !important;
}

#outer #main li.blurb:nth-of-type(5n+3) > .header:before,
#outer #main li.blurb:nth-of-type(5n+3) > .header.module:before {
  background-image: linear-gradient(180deg, rgba(251, 234, 211, 0) 0, rgba(251, 234, 211, 0.03) 10%, rgba(251, 234, 211, 0.09) 20%, rgba(251, 234, 211, 0.2) 29%, rgba(251, 234, 211, 0.4) 37%, rgba(251, 234, 211, 0.68) 44%, rgba(251, 234, 211, 0.94) 49%, rgba(251, 234, 211, 1) 50%, rgba(251, 234, 211, 0.94) 51%, rgba(251, 234, 211, 0.68) 56%, rgba(251, 234, 211, 0.4) 63%, rgba(251, 234, 211, 0.2) 71%, rgba(251, 234, 211, 0.09) 80%, rgba(251, 234, 211, 0.03) 90%, rgba(251, 234, 211, 0) 100%),
    radial-gradient(ellipse 50% 50% at 50% 50%, rgba(242, 185, 107, 0.5) 0, rgba(242, 185, 107, 0.28) 30%, rgba(242, 185, 107, 0.1) 60%, rgba(242, 185, 107, 0.02) 85%, rgba(242, 185, 107, 0) 100%) !important;
}

#outer #main li.blurb:nth-of-type(5n+3):hover h5.fandoms a,
#outer #main li.blurb:nth-of-type(5n+3):hover .tags li.relationships a.tag {
  color: #F9E0BC !important;
}

#outer #main li.blurb:nth-of-type(5n+4):not(.draft):not(.unread):not(.mystery):before {
  background-image: radial-gradient(circle at 38% 32%, #BAD4F6 0, #4A8FE7 55%, #2B5386 100%) !important;
}

#outer #main li.blurb:nth-of-type(5n+4):hover:before {
  background-image: radial-gradient(circle at 38% 32%, #FFFFFF 0, #D7E6FA 28%, #80B1EE 58%, #4A8FE7 100%) !important;
  box-shadow: 0 0 26px 10px rgba(74, 143, 231, 0.8),
    0 0 70px 40px rgba(74, 143, 231, 0.35),
    0 0 120px 120px rgba(74, 143, 231, 0.12) !important;
}

#outer #main li.blurb:nth-of-type(5n+4):hover:after {
  background: #C9DDF8 !important;
  box-shadow: 0 0 8px 2px rgba(74, 143, 231, 0.7) !important;
}

#outer #main ol.index > li.blurb:nth-of-type(5n+4):hover,
#outer #main ul.index > li.blurb:nth-of-type(5n+4):hover,
#outer #main li.blurb:nth-of-type(5n+4):hover {
  background-image: radial-gradient(520px 150px at 1px 108px, rgba(74, 143, 231, 0.18) 0, rgba(74, 143, 231, 0.06) 45%, rgba(74, 143, 231, 0) 78%) !important;
}

#outer #main li.blurb:nth-of-type(5n+4) > .header:before,
#outer #main li.blurb:nth-of-type(5n+4) > .header.module:before {
  background-image: linear-gradient(180deg, rgba(201, 221, 248, 0) 0, rgba(201, 221, 248, 0.03) 10%, rgba(201, 221, 248, 0.09) 20%, rgba(201, 221, 248, 0.2) 29%, rgba(201, 221, 248, 0.4) 37%, rgba(201, 221, 248, 0.68) 44%, rgba(201, 221, 248, 0.94) 49%, rgba(201, 221, 248, 1) 50%, rgba(201, 221, 248, 0.94) 51%, rgba(201, 221, 248, 0.68) 56%, rgba(201, 221, 248, 0.4) 63%, rgba(201, 221, 248, 0.2) 71%, rgba(201, 221, 248, 0.09) 80%, rgba(201, 221, 248, 0.03) 90%, rgba(201, 221, 248, 0) 100%),
    radial-gradient(ellipse 50% 50% at 50% 50%, rgba(74, 143, 231, 0.5) 0, rgba(74, 143, 231, 0.28) 30%, rgba(74, 143, 231, 0.1) 60%, rgba(74, 143, 231, 0.02) 85%, rgba(74, 143, 231, 0) 100%) !important;
}

#outer #main li.blurb:nth-of-type(5n+4):hover h5.fandoms a,
#outer #main li.blurb:nth-of-type(5n+4):hover .tags li.relationships a.tag {
  color: #AECDF4 !important;
}

#outer #main li.blurb:nth-of-type(5n+5):not(.draft):not(.unread):not(.mystery):before {
  background-image: radial-gradient(circle at 38% 32%, #FFFAEE 0, #FFF1D2 55%, #948C7A 100%) !important;
}

#outer #main li.blurb:nth-of-type(5n+5):hover:before {
  background-image: radial-gradient(circle at 38% 32%, #FFFFFF 0, #FFFCF5 28%, #FFF5E0 58%, #FFF1D2 100%) !important;
  box-shadow: 0 0 26px 10px rgba(255, 241, 210, 0.8),
    0 0 70px 40px rgba(255, 241, 210, 0.35),
    0 0 120px 120px rgba(255, 241, 210, 0.12) !important;
}

#outer #main li.blurb:nth-of-type(5n+5):hover:after {
  background: #FFFBF2 !important;
  box-shadow: 0 0 8px 2px rgba(255, 241, 210, 0.7) !important;
}

#outer #main ol.index > li.blurb:nth-of-type(5n+5):hover,
#outer #main ul.index > li.blurb:nth-of-type(5n+5):hover,
#outer #main li.blurb:nth-of-type(5n+5):hover {
  background-image: radial-gradient(520px 150px at 1px 108px, rgba(255, 241, 210, 0.18) 0, rgba(255, 241, 210, 0.06) 45%, rgba(255, 241, 210, 0) 78%) !important;
}

#outer #main li.blurb:nth-of-type(5n+5) > .header:before,
#outer #main li.blurb:nth-of-type(5n+5) > .header.module:before {
  background-image: linear-gradient(180deg, rgba(255, 251, 242, 0) 0, rgba(255, 251, 242, 0.03) 10%, rgba(255, 251, 242, 0.09) 20%, rgba(255, 251, 242, 0.2) 29%, rgba(255, 251, 242, 0.4) 37%, rgba(255, 251, 242, 0.68) 44%, rgba(255, 251, 242, 0.94) 49%, rgba(255, 251, 242, 1) 50%, rgba(255, 251, 242, 0.94) 51%, rgba(255, 251, 242, 0.68) 56%, rgba(255, 251, 242, 0.4) 63%, rgba(255, 251, 242, 0.2) 71%, rgba(255, 251, 242, 0.09) 80%, rgba(255, 251, 242, 0.03) 90%, rgba(255, 251, 242, 0) 100%),
    radial-gradient(ellipse 50% 50% at 50% 50%, rgba(255, 241, 210, 0.5) 0, rgba(255, 241, 210, 0.28) 30%, rgba(255, 241, 210, 0.1) 60%, rgba(255, 241, 210, 0.02) 85%, rgba(255, 241, 210, 0) 100%) !important;
}

#outer #main li.blurb:nth-of-type(5n+5):hover h5.fandoms a,
#outer #main li.blurb:nth-of-type(5n+5):hover .tags li.relationships a.tag {
  color: #FFF9EB !important;
}

#outer #main .blurb dl.stats dd.kudos,
#outer #main .blurb dl.stats dd.kudos a,
#outer #main dl.meta dl.stats dd.kudos,
#outer #main.stats-index dl.stats dd.kudos,
#outer #main .blurb .required-tags .complete-yes:after,
#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag,
#outer #main p.kudos:before,
#outer #main .filters .expander:before,
#outer #main #work-filters .expander:before {
  color: #F2B96B !important;
  border-color: #F2B96B !important;
}

#outer #main .blurb h5.fandoms a:hover,
#outer #main .blurb dl.stats dd.kudos a:hover {
  color: #F7CD92 !important;
}

#outer #main .filters input:checked + .indicator + span,
#outer #main .filters input:checked ~ span,
#outer #main #inbox-filters input:checked ~ span {
  color: #F7CD92 !important;
}

#outer #main ol.index > li.blurb:nth-of-type(5n+2):hover,
#outer #main ul.index > li.blurb:nth-of-type(5n+2):hover,
#outer #main li.blurb:nth-of-type(5n+2):hover {
  background-image: radial-gradient(520px 150px at 1px 108px, rgba(196, 255, 218, 0.2) 0, rgba(196, 255, 218, 0.07) 45%, rgba(196, 255, 218, 0) 78%) !important;
}

#outer #main li.blurb:nth-of-type(5n+2):hover:before {
  background-image: radial-gradient(circle at 38% 32%, #FFFFFF 0, #E8FFEF 26%, #9BEBB8 56%, #3FBF6A 100%) !important;
  box-shadow: 0 0 26px 10px rgba(126, 232, 166, 0.85),
    0 0 74px 44px rgba(126, 232, 166, 0.4),
    0 0 124px 124px rgba(126, 232, 166, 0.14) !important;
}

#outer #main li.blurb:nth-of-type(5n+2):hover:after {
  background: #E8FFEF !important;
  box-shadow: 0 0 8px 2px rgba(126, 232, 166, 0.8) !important;
}

body {
  background-color: #0E1F18 !important;
  background-image: url(https://i.imgur.com/BJFwEvd.png),
    radial-gradient(60em 36em at 50% -10em, rgba(235, 98, 87, 0.09), rgba(235, 98, 87, 0) 64%),
    radial-gradient(44em 30em at 50% 0, rgba(63, 191, 106, 0.14), rgba(63, 191, 106, 0) 70%),
    linear-gradient(180deg, rgba(16, 18, 24, 0) 0%, rgba(16, 18, 24, 0.9) 100%) !important;
  background-size: 128px 128px, auto, auto, auto !important;
  background-repeat: repeat, no-repeat, no-repeat, no-repeat !important;
}

#header .menu,
#header ul.menu,
#header .primary .menu,
#header .dropdown .menu,
#header #user_nav .menu,
#header #greeting .menu,
#small_login,
#header .search [role="tooltip"],
#header .search .tip,
#outer #dashboard .secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul,
#outer #main .expandable.secondary,
#outer #main ul.expandable.secondary,
#outer #main #chapter_index,
#outer #main .navigation.actions .secondary,
.autocomplete .dropdown,
.autocomplete div.dropdown,
div.autocomplete.dropdown,
#outer #main .autocomplete .dropdown,
#outer #main form.filters.filtering,
#outer #main .filtering form.filters,
#outer #main .filtering .filters,
#outer #main.stats-index dl.statistics,
#outer #main.subscriptions-index dl.subscription.index,
#outer #main.works-navigate ol.chapter.index,
#outer #main.home .browse ul,
#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content,
#modal .content {
  background-color: #15281F !important;
  background-image: url(https://example.com/grain.png) !important;
  background-size: 128px 128px !important;
  background-repeat: repeat !important;
}

#header .search input[type="submit"]:hover,
#header #search .button:hover,
#header .menu a:hover,
#header ul.menu a:hover,
#header ul.menu a:focus,
#header .dropdown .menu a:hover,
#header .dropdown .menu a:focus,
#small_login input[type="submit"]:hover,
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
#outer #main a#go_to_filters:hover,
#outer #main .actions .selected,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .navigation .current a,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main .current,
#outer #main a.current,
#outer #main .html.form a.current,
#outer #main #kudo_submit:hover,
#outer #main .kudos_button:hover,
.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
div.autocomplete.dropdown ul li:hover,
div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown ul li.selected,
#outer #main div.autocomplete.dropdown ul li:hover,
#outer #main div.autocomplete.dropdown ul li.selected,
#modal .action:hover,
#modal .actions a:hover,
#modal button:hover {
  background-image: url(https://example.com/grain.png) !important;
  background-size: 128px 128px !important;
  background-repeat: repeat !important;
}