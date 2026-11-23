```css

html {
  min-height: 100% !important;
  background: #D8E1DB !important;
  background-image: none !important;
  scrollbar-color: #AAB8B0 #DCE4DF !important;
  color-scheme: light !important;
}

body {
  background: transparent !important;
  background-image: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 15px !important;
  line-height: 1.5 !important;
  accent-color: #E0432F !important;
}

html,
body {
  overflow-x: hidden !important;
  max-width: 100% !important;
}

::selection {
  background: #F2BEB2 !important;
  color: #1E2A25 !important;
}

#outer,
#outer *,
#outer *:before,
#outer *:after,
#header,
#header *,
#footer,
#footer *,
#modal,
#modal *,
#tos_prompt,
#tos_prompt *,
.autocomplete .dropdown,
.autocomplete .dropdown * {
  border-radius: 0 !important;
  text-shadow: none !important;
  box-shadow: none !important;
}

#outer,
#outer.wrapper,
#inner,
#outer #inner,
#outer #inner.wrapper {
  float: none !important;
  width: auto !important;
}

#outer,
#outer .wrapper,
#inner,
#outer #inner,
#outer .region,
#outer .group,
#outer .module,
#outer .index,
#outer .userstuff,
#outer .toggled,
#outer .dynamic,
#outer .expandable,
#outer .secondary,
#outer .own,
#outer .picture,
#outer .thread,
#outer .even,
#outer .odd,
#outer .hidden,
#outer .hideme,
#outer .landmark,
#outer .navigation,
#outer .splash,
#outer .system,
#outer .announcement,
#outer .userstuff blockquote,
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
#outer .own {
  background-color: transparent !important;
  border-color: transparent !important;
}

#outer #main .wrapper,
#outer #main div.wrapper {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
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
#outer #main h4.viewed {
  background: transparent !important;
  background-image: none !important;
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

#outer h1,
#outer h2,
#outer h3,
#outer h4,
#outer h5,
#outer h6,
#outer .heading,
#outer input,
#outer textarea,
#outer select,
#outer button,
#outer optgroup,
#outer option,
#outer legend,
#outer label,
#outer caption,
#outer th,
#outer td {
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
}

#outer h4,
#outer h5,
#outer h6,
#outer .heading {
  color: #1E2A25 !important;
}

#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #1E2A25 !important;
  text-decoration: none !important;
  border-bottom: none !important;
}

#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #1E2A25 !important;
  text-decoration: none !important;
  background: transparent !important;
}

#outer .secondary,
#outer .dropdown,
#outer .toggled form,
#outer .dynamic form,
#outer #main .secondary,
#outer #main .dropdown,
#outer #header .secondary,
#outer #header .dropdown,
#outer #dashboard .secondary {
  color: #1E2A25 !important;
}

#outer a:focus-visible,
#outer button:focus-visible,
#outer input:focus-visible,
#outer select:focus-visible,
#outer textarea:focus-visible,
#outer summary:focus-visible,
#outer [tabindex]:focus-visible,
#modal a:focus-visible,
#modal button:focus-visible {
  outline: 2px solid #E0432F !important;
  outline-offset: 3px !important;
}

#outer #skiplinks,
#outer #header .landmark,
#outer #header p.landmark.skip,
#outer #dashboard .landmark,
#outer #dashboard .landmark.heading,
#outer #dashboard h3.landmark.heading,
#outer #dashboard h4.landmark.heading,
#outer #footer .landmark,
#outer #footer h4.landmark.heading,
#outer #footer h3.landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  white-space: nowrap !important;
}

#outer #skiplinks:focus-within {
  position: fixed !important;
  top: 14px !important;
  left: 14px !important;
  z-index: 999 !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 10px 18px !important;
  overflow: visible !important;
  clip: auto !important;
  list-style: none !important;
  background: #DCE4DF !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.9), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.55), inset -1.5px -3px 5px -2px rgba(22, 56, 46, 0.12), inset 0 -1px 0 rgba(22, 56, 46, 0.1), 0 0 0 0.5px rgba(22, 56, 46, 0.16), 3px 7px 10px -2px rgba(22, 56, 46, 0.12), 9px 20px 32px -4px rgba(22, 56, 46, 0.16), 22px 50px 80px -16px rgba(24, 52, 54, 0.34) !important;
}

#outer #main .landmark,
#outer #main h2.landmark,
#outer #main h3.landmark,
#outer #main h4.landmark,
#outer #main h5.landmark,
#outer #main h6.landmark,
#outer #main .landmark.heading,
#outer #main .userstuff .landmark,
#outer #main .userstuff h3.landmark,
#outer #main li.blurb .landmark,
#outer #main li.blurb > h6.landmark,
#outer #main .actions .landmark,
#outer #main form .landmark,
#outer #main label.landmark,
#outer #main dt.landmark,
#outer #main ul.landmark.skip {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  white-space: nowrap !important;
  float: none !important;
  clear: none !important;
}

#outer #main img,
#outer #main table {
  max-width: 100% !important;
}

#outer #main pre,
#outer #main .userstuff pre {
  overflow-x: auto !important;
}

#outer #main .splash .news,
#outer #main .splash .news.module,
#outer #main .splash ul.news,
#outer #main .splash .social,
#outer #main .splash .social.module,
#outer #main .splash .follow,
#outer #main.home .news,
#outer #main.home .social,
#outer #main.home .follow,
#outer #main.homes-index .news,
#outer #main.homes-index .social,
#outer #main p.muted.notice,
#outer #main .notice.muted,
#outer p.muted.notice {
  display: none !important;
}

#outer {
  box-sizing: border-box !important;
  max-width: 1200px !important;
  margin: 0 auto !important;
  padding: 0 2.5% !important;
  background: transparent !important;
  background-image: none !important;
}

#outer #inner,
#inner {
  display: block !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 0 48px !important;
}

#outer #inner:after {
  content: "" !important;
  display: block !important;
  clear: both !important;
}

#outer #main,
#outer #main.region,
#outer #inner > #main {
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 8px 0 40px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main:after {
  content: "" !important;
  display: block !important;
  clear: both !important;
}

#outer #main.dashboard,
#outer #dashboard ~ #main,
#outer #inner > #main.dashboard {
  float: none !important;
  width: auto !important;
  margin-left: 0 !important;
}

#outer #header,
#outer #header.region {
  position: relative !important;
  z-index: 50 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 30px 0 44px !important;
  padding: 22px 26px 24px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 40px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2.5px 5px 6px -2px rgba(255, 253, 247, 0.6), inset -2.5px -5px 7px -3px rgba(22, 56, 46, 0.17), inset 0 -1px 0 rgba(22, 56, 46, 0.14), 0 0 5px rgba(12, 50, 34, 0.12), 0 3px 4px rgba(12, 50, 34, 0.22), 6px 13px 22px rgba(22, 56, 46, 0.17), 15px 34px 62px -14px rgba(24, 52, 54, 0.32) !important;
  color: #1E2A25 !important;
}

#outer #header .primary,
#outer #header .user,
#outer #header .actions,
#outer #header .navigation,
#outer #header .search,
#outer #header #site_search,
#outer #header li,
#outer #header p,
#outer #header fieldset,
#outer #header form,
#outer #header .dropdown {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #header h1.heading,
#outer #header #greeting,
#outer #header #login,
#outer #header nav,
#outer #header ul.primary,
#outer #header h2.collections {
  position: relative !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
}

#outer #header .clear {
  display: none !important;
}

#outer #header h1.heading {
  order: 1 !important;
  flex: 0 1 auto !important;
  height: auto !important;
  min-height: 0 !important;
  margin: 0 28px 0 0 !important;
  padding: 0 !important;
  line-height: 1 !important;
  background: none !important;
  border: none !important;
}

#outer #header h1.heading a img,
#outer #header img.logo,
#outer #header .logo,
#outer #header h1.heading sup,
#outer #header .heading sup {
  display: none !important;
}

#outer #header h1.heading a {
  position: relative !important;
  display: flex !important;
  align-items: center !important;
  min-height: 56px !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  text-indent: 0 !important;
  text-decoration: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 23px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1 !important;
}

#outer #header h1.heading a span {
  position: static !important;
  display: block !important;
  max-width: 5.8em !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  color: #1E2A25 !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.8), 0 -1px 0 rgba(22, 56, 46, 0.07) !important;
  transition: color 0.4s ease !important;
}

#outer #header h1.heading a:hover span,
#outer #header h1.heading a:focus span {
  color: #1E2A25 !important;
}

#outer #header h1.heading:after {
  content: none !important;
}

#outer #header #greeting,
#outer #header #login {
  order: 2 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-end !important;
  z-index: 30 !important;
  margin: 6px 0 6px auto !important;
  padding: 0 !important;
  overflow: visible !important;
}

#outer #header #greeting p.icon,
#outer #header p.icon {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 46px !important;
  height: 46px !important;
  margin: 0 14px 0 0 !important;
  padding: 4px !important;
  border-radius: 50% !important;
  background: transparent !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.5), inset -1px -2px 2px -1px rgba(22, 56, 46, 0.14), inset 0 -1px 0 rgba(22, 56, 46, 0.1), 0 0 2.5px rgba(12, 50, 34, 0.13), 0 1px 1px rgba(12, 50, 34, 0.22), 1.5px 3.5px 5px rgba(22, 56, 46, 0.16), 4px 9px 14px -4px rgba(24, 52, 54, 0.2) !important;
}

#outer #header #greeting p.icon a,
#outer #header p.icon a {
  display: block !important;
  width: 38px !important;
  height: 38px !important;
  margin: 0 !important;
  padding: 0 !important;
  border-radius: 50% !important;
  overflow: hidden !important;
}

#outer #header #greeting p.icon img,
#outer #header #greeting p.icon img.icon,
#outer #header p.icon img {
  display: block !important;
  width: 38px !important;
  height: 38px !important;
  max-width: none !important;
  margin: 0 !important;
  border: none !important;
  border-radius: 50% !important;
}

#outer #header #greeting ul.user,
#outer #header #login ul.user,
#outer #header ul.user,
#outer #header #login p.user,
#outer #header #login p.user.actions {
  flex: 1 1 0px !important;
  min-width: 0 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-start !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  opacity: 1 !important;
  overflow: visible !important;
  list-style: none !important;
}

#outer #header ul.user > li {
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  margin: 4px 0 4px 12px !important;
  padding: 0 !important;
}

#outer #header ul.user > li + li:before {
  content: none !important;
}

#outer #header ul.user > li > a,
#outer #header #greeting ul.user > li > a,
#outer #header #login p.user > a,
#outer #header #login a#login-dropdown,
#outer #header #login .user a {
  display: inline-flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  min-height: 40px !important;
  margin: 0 !important;
  padding: 0 18px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
  white-space: nowrap !important;
  transition: box-shadow 0.32s ease, color 0.32s ease !important;
}

#outer #header ul.user > li.dropdown > a:after,
#outer #header #login a#login-dropdown:after {
  content: "\25BE" !important;
  margin: 0 0 0 7px !important;
  color: #3F4E47 !important;
  font-size: 11px !important;
}

#outer #header ul.user > li > a:hover,
#outer #header ul.user > li > a:focus,
#outer #header ul.user > li.dropdown:hover > a,
#outer #header #login a#login-dropdown:hover,
#outer #header #login .user a:hover {
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #header ul.user > li > a:active,
#outer #header ul.user > li.open > a,
#outer #header ul.user > li.open:hover > a,
#outer #header #login a#login-dropdown:active,
#outer #header #login.open a#login-dropdown,
#outer #header #login .user a.open {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #header nav {
  order: 3 !important;
  flex: 1 1 100% !important;
}

#outer #header ul.primary,
#outer #header .primary {
  order: 3 !important;
  flex: 1 1 100% !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  z-index: 20 !important;
  margin: 22px 0 0 !important;
  padding: 7px !important;
  list-style: none !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 30px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #header ul.primary > li {
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  margin: 0 4px 0 0 !important;
  padding: 0 !important;
}

#outer #header ul.primary > li + li:before {
  content: none !important;
}

#outer #header ul.primary > li > a,
#outer #header .primary > li > a {
  display: block !important;
  margin: 0 !important;
  padding: 11px 20px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: none !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 15px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.2 !important;
  text-transform: none !important;
  text-decoration: none !important;
  transition: box-shadow 0.32s ease, color 0.32s ease, background-color 0.32s ease !important;
}

#outer #header ul.primary > li > a:hover,
#outer #header ul.primary > li > a:focus,
#outer #header .primary .dropdown:hover > a,
#outer #header .primary .open > a {
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  text-decoration: none !important;
}

#outer #header ul.primary > li > a:active {
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #header li.search,
#outer #header ul.primary > li.search {
  flex: 0 1 380px !important;
  min-width: 0 !important;
  margin: 0 0 0 auto !important;
}

#outer #header li.search form,
#outer #header li.search fieldset,
#outer #header li.search p,
#outer #header #search fieldset {
  display: flex !important;
  align-items: center !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header li.search fieldset,
#outer #header li.search p:first-child,
#outer #header li.search fieldset > p:first-of-type {
  flex: 1 1 auto !important;
}

#outer #header .search .tip,
#outer #header .search [role="tooltip"],
#outer #header #site_search_tooltip {
  display: none !important;
}

#outer #header .search input,
#outer #header #site_search,
#outer #header .search input[type="text"],
#outer #header .search input[type="search"],
#outer #header input#site_search,
#outer #header .search input.text {
  box-sizing: border-box !important;
  flex: 1 1 auto !important;
  width: 100% !important;
  min-width: 0 !important;
  height: 42px !important;
  margin: 0 !important;
  padding: 0 18px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 15px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-align: left !important;
}

#outer #header .search input::placeholder {
  color: #45544D !important;
}

#outer #header .search input[type="text"]:focus,
#outer #header #site_search:focus,
#outer #header input#site_search:focus {
  background: rgba(16, 84, 58, 0.06) !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), 0 0 0 3px rgba(224, 67, 47, 0.16) !important;
  outline: none !important;
}

#outer #header .search .submit,
#outer #header .search span.submit,
#outer #header .search p.submit,
#outer #header .search .submit.actions,
#outer #header #search .submit {
  display: flex !important;
  flex: 0 0 auto !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #header .search input[type="submit"],
#outer #header #site_search input[type="submit"],
#outer #header .search input[type="button"],
#outer #header .search .button,
#outer #header input.button[type="submit"],
#outer #header #search_submit {
  appearance: none !important;
  position: static !important;
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: 42px !important;
  margin: 0 !important;
  padding: 0 20px !important;
  background-color: transparent !important;
  background-image: radial-gradient(circle at 7px 7px, #FFE3D8 0, #F2694F 1.2px, #E0432F 2.6px, rgba(150, 30, 15, 0.7) 3.2px, rgba(224, 67, 47, 0.28) 3.8px, rgba(224, 67, 47, 0) 7px), radial-gradient(circle at 7px 7px, rgba(0, 0, 0, 0) 3.6px, rgba(255, 253, 247, 0.7) 4.1px, rgba(255, 253, 247, 0) 4.8px), radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
  transition: box-shadow 0.32s ease !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
  background-size: 14px 14px, 14px 14px, 100% 100%, 100% 100% !important;
  background-position: left 13px center, left 13px top 50%, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  padding-left: 36px !important;
}

#outer #header .search input[type="submit"]:hover,
#outer #header .search .button:hover,
#outer #header input.button[type="submit"]:hover,
#outer #header #search_submit:hover {
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #header .search input[type="submit"]:active,
#outer #header #search_submit:active {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #header h2.collections,
#outer #header .collections.heading {
  order: 4 !important;
  flex: 1 1 100% !important;
  display: block !important;
  margin: 22px 0 0 !important;
  padding: 0 6px !important;
  background: transparent !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 24px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.2 !important;
  text-transform: none !important;
  text-align: left !important;
}

#outer #header h2.collections a {
  color: #1E2A25 !important;
}

#outer #header .donate,
#outer #header .banner,
#outer #header .announcement,
#outer #admin-banner,
#outer .admin-banner,
#outer #header #admin-banner {
  order: 5 !important;
  flex: 1 1 100% !important;
  position: relative !important;
  z-index: 1 !important;
  box-sizing: border-box !important;
  margin: 20px 0 0 !important;
  padding: 14px 52px 14px 44px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  line-height: 1.5 !important;
}

#outer #header .announcement:before,
#outer #admin-banner:before,
#outer .admin-banner:before,
#outer #header .banner:before {
  content: "" !important;
  position: absolute !important;
  top: 21px !important;
  left: 20px !important;
  width: 9px !important;
  height: 9px !important;
  border-radius: 50% !important;
  background: #E8A90E !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 5px 2px rgba(232, 169, 14, 0.65), 0 0 14px 2px rgba(232, 169, 14, 0.22) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #header .announcement blockquote,
#outer #header .announcement .userstuff,
#outer #admin-banner blockquote,
#outer #admin-banner .userstuff {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
}

#outer #header .announcement p,
#outer #admin-banner p {
  margin: 0 0 0.4em !important;
}

#outer #admin-banner a,
#outer .admin-banner a,
#outer #header .announcement a {
  color: #1E2A25 !important;
  text-decoration: underline !important;
}

#outer #header .announcement form,
#outer #admin-banner form {
  position: absolute !important;
  top: 10px !important;
  right: 10px !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header .announcement form input[type="submit"],
#outer #header .announcement form button,
#outer #admin-banner form input[type="submit"],
#outer #admin-banner form button {
  appearance: none !important;
  width: 32px !important;
  height: 32px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 50% !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  color: #3F4E47 !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  cursor: pointer !important;
}

#outer #header li.dropdown,
#outer #header ul.user > li.dropdown,
#outer #header ul.primary > li.dropdown {
  position: relative !important;
}

#outer #header .menu,
#outer #header ul.menu,
#outer #header .dropdown .menu,
#outer #header #user_nav .menu,
#outer #header #small_login,
#outer #small_login {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  bottom: auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 15em !important;
  max-width: 24em !important;
  margin: 14px 0 0 !important;
  padding: 8px !important;
  overflow: visible !important;
  z-index: 200 !important;
  list-style: none !important;
  background: #DCE4DF !important;
  background-image: linear-gradient(175deg, rgba(255, 253, 247, 0.35), rgba(255, 253, 247, 0) 140px) !important;
  border: none !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.9), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.55), inset -1.5px -3px 5px -2px rgba(22, 56, 46, 0.12), inset 0 -1px 0 rgba(22, 56, 46, 0.1), 0 0 0 0.5px rgba(22, 56, 46, 0.16), 3px 7px 10px -2px rgba(22, 56, 46, 0.12), 9px 20px 32px -4px rgba(22, 56, 46, 0.16), 22px 50px 80px -16px rgba(24, 52, 54, 0.34) !important;
  text-align: left !important;
}

#outer #header ul.user > li.dropdown > .menu,
#outer #header #greeting li.dropdown > .menu,
#outer #header #login #small_login,
#outer #header #login > .menu {
  left: auto !important;
  right: 0 !important;
}

#outer #header .menu li,
#outer #header ul.menu li {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #header .menu a,
#outer #header ul.menu a,
#outer #header #greeting .menu a,
#outer #header #login .menu a {
  display: block !important;
  margin: 0 !important;
  padding: 10px 14px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 14px !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.35 !important;
  text-transform: none !important;
  text-decoration: none !important;
  white-space: nowrap !important;
}

#outer #header .menu a:hover,
#outer #header .menu a:focus,
#outer #header ul.menu a:hover,
#outer #header ul.menu a:focus,
#outer #header #greeting .menu a:hover,
#outer #header #login .menu a:hover {
  background: transparent !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #header #small_login,
#outer #small_login {
  width: 20em !important;
  padding: 18px 18px 14px !important;
}

#outer #header #small_login form,
#outer #header #small_login fieldset,
#outer #header #small_login dl,
#outer #header #small_login dt,
#outer #header #small_login dd,
#outer #header #small_login p {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #1E2A25 !important;
  text-align: left !important;
}

#outer #header #small_login label {
  color: #3F4E47 !important;
  font-size: 13px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
}

#outer #header #small_login input[type="text"],
#outer #header #small_login input[type="password"],
#outer #header #small_login input[type="email"] {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: 40px !important;
  padding: 0 14px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  border: none !important;
  border-radius: 14px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #1E2A25 !important;
  font-size: 15px !important;
}

#outer #header #small_login input[type="text"]:focus,
#outer #header #small_login input[type="password"]:focus {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), 0 0 0 3px rgba(224, 67, 47, 0.16) !important;
  outline: none !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #header #small_login input[type="submit"] {
  appearance: none !important;
  display: block !important;
  width: 100% !important;
  height: 42px !important;
  margin: 6px 0 0 !important;
  padding: 0 18px !important;
  background-color: transparent !important;
  background-image: radial-gradient(circle at 7px 7px, #FFE3D8 0, #F2694F 1.2px, #E0432F 2.6px, rgba(150, 30, 15, 0.7) 3.2px, rgba(224, 67, 47, 0.28) 3.8px, rgba(224, 67, 47, 0) 7px), radial-gradient(circle at 7px 7px, rgba(0, 0, 0, 0) 3.6px, rgba(255, 253, 247, 0.7) 4.1px, rgba(255, 253, 247, 0) 4.8px), radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
  background-size: 14px 14px, 14px 14px, 100% 100%, 100% 100% !important;
  background-position: left 13px center, left 13px top 50%, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  padding-left: 36px !important;
}

#outer #header #small_login .submit,
#outer #header #small_login p.submit {
  text-align: left !important;
}

#outer #header #small_login a {
  color: #1E2A25 !important;
  font-size: 13px !important;
  font-weight: 500 !important;
}

#outer #header #small_login label.action,
#outer #header #small_login .actions label {
  display: inline !important;
  margin: 0 8px 0 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-size: 13.5px !important;
  font-weight: 500 !important;
  cursor: pointer !important;
}

#outer #header #small_login p.submit.actions {
  margin: 4px 0 0 !important;
}

#outer #header #small_login ul.footnote,
#outer #header #small_login ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  margin: 12px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #header #small_login ul.footnote li,
#outer #header #small_login ul.actions li {
  margin: 0 16px 4px 0 !important;
  padding: 0 !important;
}

#outer #header #small_login .actions a,
#outer #header #small_login ul.footnote a {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-size: 13px !important;
  font-weight: 700 !important;
}

#outer #header #small_login .actions a:hover {
  text-decoration: underline !important;
  text-underline-offset: 3px !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  content: none !important;
  display: none !important;
}

#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own,
#outer #dashboard.module,
#dashboard,
#dashboard.own {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 0 40px !important;
  padding: 16px 18px 6px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 30px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.actions,
#outer #dashboard > ul.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}

#outer #dashboard > ul + ul:before,
#outer #dashboard > ul + h4 + ul:before,
#outer #dashboard > ul + h3 + ul:before,
#outer #dashboard > ul.navigation + h4.landmark + ul.navigation:before {
  content: "" !important;
  display: block !important;
  width: 4px !important;
  height: 28px !important;
  margin: 0 18px 10px 6px !important;
  border-radius: 4px !important;
  background: transparent !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #dashboard ul li,
#outer #dashboard ul.navigation li,
#outer #dashboard ul.navigation.actions li {
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  min-width: 0 !important;
  margin: 0 10px 10px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #dashboard a,
#outer #dashboard li a,
#outer #dashboard .actions a,
#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard .actions .current,
#outer #dashboard ul.navigation.actions > li > span {
  display: inline-flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  min-height: 36px !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 15px !important;
  background: transparent !important;
  background-image: radial-gradient(120% 100% at 72% 100%, rgba(255, 253, 247, 0.5), rgba(255, 253, 247, 0) 62%), linear-gradient(155deg, rgba(22, 56, 46, 0.1), rgba(22, 56, 46, 0) 45%) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.25 !important;
  text-transform: none !important;
  text-decoration: none !important;
  white-space: normal !important;
  overflow-wrap: anywhere !important;
  transition: box-shadow 0.32s ease, color 0.32s ease !important;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus,
#outer #dashboard .actions a:hover {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  background-image: radial-gradient(120% 100% at 72% 100%, rgba(255, 253, 247, 0.5), rgba(255, 253, 247, 0) 62%), linear-gradient(155deg, rgba(22, 56, 46, 0.1), rgba(22, 56, 46, 0) 45%) !important;
}

#outer #dashboard a:active {
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard .actions .current,
#outer #dashboard li.current > a,
#outer #dashboard li.current > span {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #dashboard .current:before,
#outer #dashboard span.current:before,
#outer #dashboard li.current > a:before,
#outer #dashboard li.current > span:before {
  content: "" !important;
  display: inline-block !important;
  flex: 0 0 7px !important;
  width: 7px !important;
  height: 7px !important;
  margin: 0 8px 0 0 !important;
  border-radius: 50% !important;
  background: #E0432F !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(224, 67, 47, 0.52), 0 0 13px 2px rgba(224, 67, 47, 0.17) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #dashboard li.current {
  background: transparent !important;
  box-shadow: none !important;
}

#outer #dashboard .current a,
#outer #dashboard span.current a {
  display: inline !important;
  min-height: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  color: inherit !important;
  font-family: inherit !important;
  font-size: inherit !important;
  font-weight: inherit !important;
}

#outer #dashboard .heading,
#outer #dashboard h3.heading:not(.landmark),
#outer #dashboard h4.heading:not(.landmark),
#outer #dashboard h5.heading:not(.landmark) {
  flex: 1 1 100% !important;
  margin: 4px 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
  font-weight: 700 !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul,
#outer #dashboard .dropdown .menu,
#outer #dashboard ul.menu {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  z-index: 60 !important;
  box-sizing: border-box !important;
  min-width: 13em !important;
  margin: 10px 0 0 !important;
  padding: 8px !important;
  list-style: none !important;
  background: #DCE4DF !important;
  border: none !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.9), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.55), inset -1.5px -3px 5px -2px rgba(22, 56, 46, 0.12), inset 0 -1px 0 rgba(22, 56, 46, 0.1), 0 0 0 0.5px rgba(22, 56, 46, 0.16), 3px 7px 10px -2px rgba(22, 56, 46, 0.12), 9px 20px 32px -4px rgba(22, 56, 46, 0.16), 22px 50px 80px -16px rgba(24, 52, 54, 0.34) !important;
  text-align: left !important;
}

#outer #dashboard ul.secondary li,
#outer #dashboard ul.menu li,
#outer #dashboard li ul li {
  margin: 0 !important;
}

#outer #dashboard ul.secondary a,
#outer #dashboard ul.menu a,
#outer #dashboard li ul a {
  display: block !important;
  min-height: 0 !important;
  padding: 9px 13px !important;
  background: transparent !important;
  border-radius: 13px !important;
  box-shadow: none !important;
  font-weight: 500 !important;
  white-space: nowrap !important;
}

#outer #dashboard ul.secondary a:hover,
#outer #dashboard ul.menu a:hover,
#outer #dashboard li ul a:hover {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main h2.heading,
#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #1E2A25 !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark),
#outer #main > div > h2.heading:not(.landmark) {
  position: relative !important;
  clear: both !important;
  display: block !important;
  margin: 6px 4px 28px !important;
  padding: 0 !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 34px !important;
  font-weight: 700 !important;
  line-height: 1.12 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-align: left !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.8), 0 -1px 0 rgba(22, 56, 46, 0.07) !important;
  overflow-wrap: break-word !important;
}

#outer #main h2.heading a.tag {
  display: inline-block !important;
  margin: 0 0 0 4px !important;
  padding: 3px 16px 5px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  line-height: 1.15 !important;
  vertical-align: baseline !important;
  text-shadow: none !important;
}

#outer #main h2.heading a.tag:hover {
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a:visited {
  background: none !important;
  border: none !important;
  font-family: inherit !important;
  font-size: inherit !important;
  font-weight: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  color: #1E2A25 !important;
}

#outer #main h2.heading a:hover {
  color: #E0432F !important;
}

#outer #main h2.heading .action,
#outer #main h3.heading .action,
#outer #main .heading .action,
#outer #main .heading a.action {
  vertical-align: middle !important;
  margin-left: 12px !important;
}

#outer #main > h3.heading:not(.landmark),
#outer #main > .wrapper > h3.heading:not(.landmark),
#outer #main > h4.heading:not(.landmark),
#outer #main .dashboard h3.heading:not(.landmark) {
  margin: 36px 4px 18px !important;
  padding: 0 !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 22px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.25 !important;
  text-transform: none !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
}

#outer #main h5.heading:not(.landmark):not(.fandoms):not(.byline),
#outer #main h6.heading:not(.landmark):not(.meta) {
  margin: 16px 0 8px !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  font-weight: 700 !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
}

#outer #main .preface .byline,
#outer #main .byline a,
#outer #main h4.byline a,
#outer #main h5.byline a,
#outer #main h6.byline a,
#outer #main .blurb h5.byline a,
#outer #main li.comment h4.byline a {
  font-size: inherit !important;
  font-family: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  line-height: inherit !important;
}

#outer #main ul.actions,
#outer #main p.actions,
#outer #main ol.actions,
#outer #main li.actions,
#outer #main dd.actions,
#outer #main .navigation.actions,
#outer #main fieldset.actions,
#outer #main .submit.actions,
#outer #main p.submit {
  float: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  text-align: left !important;
  list-style: none !important;
}

#outer #main ul.actions,
#outer #main ol.actions,
#outer #main ul.navigation.actions,
#outer #main p.actions:not(.narrow-shown) {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-start !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
  padding: 0 !important;
}

#outer #main ul.navigation.actions > li:not(.narrow-shown),
#outer #main ul.actions > li:not(.narrow-shown),
#outer #main ol.actions > li:not(.narrow-shown) {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main ul.navigation.actions > li,
#outer #main ul.actions > li,
#outer #main ol.actions > li,
#outer #main ul.chapter.actions li,
#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li,
#outer #main fieldset.actions ul li,
#outer #main .feedback .actions li {
  position: relative !important;
  margin: 0 12px 12px 0 !important;
}

#outer #main p.actions > a,
#outer #main p.actions > input,
#outer #main p.actions > form,
#outer #main p.actions > span {
  margin: 0 12px 12px 0 !important;
}

#outer #main > ul.navigation.actions,
#outer #main > .navigation.actions.module > ul.navigation.actions {
  margin: 0 0 22px !important;
  padding: 4px 0 0 4px !important;
}

#outer #main > .navigation.actions.module {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .actions li form,
#outer #main ul.actions li form,
#outer #main li.comment ul.actions form,
#outer #main .inbox .actions form {
  display: inline-block !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions button,
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]):not([type="email"]):not([type="password"]):not([type="submit"]),
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main button,
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .navigation a,
#outer #main .navigation button,
#outer #main .expandable > .action,
#outer #main .button,
#outer #main .narrow-shown a,
#outer #main p.narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter,
#outer #main .actions label,
#outer #main .work.navigation input[type="submit"],
#outer #main ul.work.navigation.actions input[type="submit"],
#outer #main ul.actions:not(.submit) > li > input[type="submit"],
#outer #main ul.actions:not(.submit) > li > form input[type="submit"],
#outer #main ul.actions:not(.submit) button[type="submit"],
#outer #main ol.actions:not(.submit) button[type="submit"],
#outer #main .navigation button[type="submit"] {
  appearance: none !important;
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-height: 38px !important;
  max-height: none !important;
  margin: 0 !important;
  padding: 0 17px !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.25 !important;
  text-align: center !important;
  text-transform: none !important;
  text-decoration: none !important;
  white-space: normal !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transform: none !important;
  transition: box-shadow 0.32s ease, color 0.32s ease !important;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions button:hover,
#outer #main .actions button:focus,
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="submit"]):hover,
#outer #main .action:hover,
#outer #main .action:focus,
#outer #main button:hover,
#outer #main button:focus,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation a:focus,
#outer #main .navigation button:hover,
#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover,
#outer #main .actions label:hover,
#outer #main .work.navigation input[type="submit"]:hover,
#outer #main ul.work.navigation.actions input[type="submit"]:hover,
#outer #main ul.actions:not(.submit) > li > input[type="submit"]:hover,
#outer #main ul.actions:not(.submit) > li > form input[type="submit"]:hover,
#outer #main ul.actions:not(.submit) button[type="submit"]:hover,
#outer #main .navigation button[type="submit"]:hover {
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  text-decoration: none !important;
}

#outer #main .actions a:active,
#outer #main .actions button:active,
#outer #main .action:active,
#outer #main button:active,
#outer #main .navigation a:active,
#outer #main .actions label:active,
#outer #main .work.navigation input[type="submit"]:active,
#outer #main ul.actions:not(.submit) > li > input[type="submit"]:active,
#outer #main ul.actions:not(.submit) > li > form input[type="submit"]:active,
#outer #main ul.actions:not(.submit) button[type="submit"]:active {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main .actions .selected,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .actions span.current,
#outer #main .navigation .current,
#outer #main .navigation span.current,
#outer #main .navigation li.current a,
#outer #main .navigation .current a,
#outer #main .actions a.open,
#outer #main .actions .expanded,
#outer #main ul.navigation.actions > li.current > a,
#outer #main ul.navigation.actions > li.current > span,
#outer #main ul.actions > li.current > a,
#outer #main ul.actions > li.current > span {
  display: inline-flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  min-height: 38px !important;
  padding: 0 17px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  text-transform: none !important;
}

#outer #main .actions .selected a,
#outer #main .navigation .current a,
#outer #main .actions .current a {
  min-height: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  color: inherit !important;
  font-family: inherit !important;
  font-size: inherit !important;
  font-weight: inherit !important;
}

#outer #main ul.navigation.actions > li.current,
#outer #main ul.actions > li.current,
#outer #main ol.actions > li.current {
  background: transparent !important;
  box-shadow: none !important;
}

#outer #main button:disabled,
#outer #main input[type="submit"]:disabled,
#outer #main input[type="button"]:disabled,
#outer #main .actions input:disabled,
#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover,
#outer #main .actions .disabled,
#outer #main .actions .disabled:hover,
#outer #main .actions span.disabled {
  display: inline-flex !important;
  align-items: center !important;
  min-height: 38px !important;
  padding: 0 17px !important;
  opacity: 1 !important;
  cursor: default !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #45544D !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  text-transform: none !important;
}

#outer #main input[type="submit"],
#outer #main button[type="submit"],
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main .submit.actions button,
#outer #main fieldset .submit input,
#outer #main dd.submit input,
#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  appearance: none !important;
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-height: 42px !important;
  margin: 0 !important;
  padding: 0 24px !important;
  background-color: transparent !important;
  background-image: radial-gradient(circle at 7px 7px, #FFE3D8 0, #F2694F 1.2px, #E0432F 2.6px, rgba(150, 30, 15, 0.7) 3.2px, rgba(224, 67, 47, 0.28) 3.8px, rgba(224, 67, 47, 0) 7px), radial-gradient(circle at 7px 7px, rgba(0, 0, 0, 0) 3.6px, rgba(255, 253, 247, 0.7) 4.1px, rgba(255, 253, 247, 0) 4.8px), radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 15px !important;
  font-weight: 700 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.2 !important;
  text-transform: none !important;
  text-decoration: none !important;
  white-space: normal !important;
  cursor: pointer !important;
  transform: none !important;
  transition: box-shadow 0.32s ease, filter 0.32s ease !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
  background-size: 14px 14px, 14px 14px, 100% 100%, 100% 100% !important;
  background-position: left 13px center, left 13px top 50%, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  padding-left: 36px !important;
}

#outer #main input[type="submit"]:hover,
#outer #main input[type="submit"]:focus,
#outer #main button[type="submit"]:hover,
#outer #main button[type="submit"]:focus,
#outer #main p.submit input:hover,
#outer #main .submit.actions input:hover,
#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover,
#outer #main .kudos_button:hover {
  background-color: transparent !important;
  background-image: radial-gradient(circle at 7px 7px, #FFE3D8 0, #F2694F 1.2px, #E0432F 2.6px, rgba(150, 30, 15, 0.7) 3.2px, rgba(224, 67, 47, 0.28) 3.8px, rgba(224, 67, 47, 0) 7px), radial-gradient(circle at 7px 7px, rgba(240, 90, 64, 0.3) 3.6px, rgba(240, 90, 64, 0) 9px), radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
  background-size: 14px 14px, 14px 14px, 100% 100%, 100% 100% !important;
  background-position: left 13px center, left 13px top 50%, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  padding-left: 36px !important;
}

#outer #main input[type="submit"]:active,
#outer #main button[type="submit"]:active,
#outer #main p.submit input:active,
#outer #main .submit.actions input:active,
#outer #main #kudo_submit:active {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main .work.navigation input[type="submit"],
#outer #main ul.work.navigation.actions input[type="submit"],
#outer #main ul.actions:not(.submit) > li > input[type="submit"],
#outer #main ul.actions:not(.submit) > li > form input[type="submit"],
#outer #main ul.actions:not(.submit) > li > form button[type="submit"],
#outer #main ul.actions:not(.submit) button[type="submit"],
#outer #main ol.actions:not(.submit) button[type="submit"],
#outer #main .navigation button[type="submit"],
#outer #main li.blurb ul.actions input[type="submit"],
#outer #main li.blurb ul.actions button[type="submit"] {
  min-height: 38px !important;
  padding: 0 17px !important;
  background-color: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-size: 14px !important;
  font-weight: 500 !important;
}

#outer #main .work.navigation input[type="submit"]:hover,
#outer #main ul.work.navigation.actions input[type="submit"]:hover,
#outer #main ul.actions:not(.submit) > li > input[type="submit"]:hover,
#outer #main ul.actions:not(.submit) > li > form input[type="submit"]:hover,
#outer #main ul.actions:not(.submit) > li > form button[type="submit"]:hover,
#outer #main ul.actions:not(.submit) button[type="submit"]:hover,
#outer #main li.blurb ul.actions input[type="submit"]:hover {
  background-color: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  color: #1E2A25 !important;
}

#outer #main .work.navigation input[type="submit"]:active,
#outer #main ul.actions:not(.submit) > li > form input[type="submit"]:active,
#outer #main ul.actions:not(.submit) button[type="submit"]:active {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main #kudo_submit,
#outer #main input#kudo_submit {
  min-height: 46px !important;
  padding: 0 28px !important;
  font-size: 16px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
}

#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover {
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main ul.pagination,
#outer #main ol.pagination.actions,
#outer #main ol.pagination.actions.pagy {
  clear: both !important;
  float: none !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  width: auto !important;
  margin: 10px 0 26px !important;
  padding: 6px 0 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .pagination li,
#outer #main ol.pagination > li {
  display: block !important;
  float: none !important;
  margin: 0 5px 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .pagination a,
#outer #main .pagination li a,
#outer #main .pagination li a:link,
#outer #main .pagination li a:visited,
#outer #main .pagination .current,
#outer #main .pagination li .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current,
#outer #main .pagination .disabled,
#outer #main .pagination li .disabled,
#outer #main .pagination span.disabled,
#outer #main .pagination em.current,
#outer #main .pagination span {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  min-width: 40px !important;
  height: 40px !important;
  min-height: 40px !important;
  margin: 0 !important;
  padding: 0 12px !important;
  background: transparent !important;
  background-image: radial-gradient(120% 100% at 72% 100%, rgba(255, 253, 247, 0.5), rgba(255, 253, 247, 0) 62%), linear-gradient(155deg, rgba(22, 56, 46, 0.1), rgba(22, 56, 46, 0) 45%) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-style: normal !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1 !important;
  text-transform: none !important;
  text-decoration: none !important;
  transition: box-shadow 0.32s ease, color 0.32s ease !important;
}

#outer #main .pagination a:hover,
#outer #main .pagination a:focus {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  background-image: radial-gradient(120% 100% at 72% 100%, rgba(255, 253, 247, 0.5), rgba(255, 253, 247, 0) 62%), linear-gradient(155deg, rgba(22, 56, 46, 0.1), rgba(22, 56, 46, 0) 45%) !important;
}

#outer #main .pagination a:active {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main .pagination .current,
#outer #main .pagination li .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current,
#outer #main .pagination em.current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  min-width: 40px !important;
  height: 40px !important;
  border-radius: 999px !important;
  background: transparent !important;
}

#outer #main .pagination .disabled,
#outer #main .pagination li .disabled,
#outer #main .pagination span.disabled {
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #45544D !important;
  font-weight: 500 !important;
}

#outer #main .pagination .previous a,
#outer #main .pagination .next a,
#outer #main .pagination .previous span,
#outer #main .pagination .next span {
  padding: 0 18px !important;
  font-weight: 500 !important;
}

#outer #main .pagination .gap,
#outer #main .pagination li.gap {
  min-width: 0 !important;
  padding: 0 4px !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #3F4E47 !important;
  font-weight: 700 !important;
}

#outer #main .navigation.actions .expandable,
#outer #main .navigation.actions .secondary,
#outer #main ul.actions .expandable,
#outer #main ul.actions .secondary,
#outer #main .actions ul.expandable,
#outer #main .actions div.expandable,
#outer #main ul.expandable.secondary,
#outer #main li.download ul,
#outer #main li.chapter ul,
#outer #main li.share .expandable,
#outer #main .dropdown ul.menu,
#outer #main ul.menu,
#outer #main .download ul,
#outer #main #chapter_index {
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 15em !important;
  max-width: 30em !important;
  height: auto !important;
  margin: 0 !important;
  padding: 8px !important;
  overflow: visible !important;
  list-style: none !important;
  z-index: 40 !important;
  background: #DCE4DF !important;
  background-image: linear-gradient(175deg, rgba(255, 253, 247, 0.35), rgba(255, 253, 247, 0) 140px) !important;
  border: none !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.9), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.55), inset -1.5px -3px 5px -2px rgba(22, 56, 46, 0.12), inset 0 -1px 0 rgba(22, 56, 46, 0.1), 0 0 0 0.5px rgba(22, 56, 46, 0.16), 3px 7px 10px -2px rgba(22, 56, 46, 0.12), 9px 20px 32px -4px rgba(22, 56, 46, 0.16), 22px 50px 80px -16px rgba(24, 52, 54, 0.34) !important;
  text-align: left !important;
}

#outer #main ul.expandable.secondary,
#outer #main ul.actions .expandable,
#outer #main ul.menu,
#outer #main #chapter_index {
  display: block !important;
}

#outer #main .work.navigation .secondary,
#outer #main .work.navigation ul.expandable.secondary,
#outer #main .work.navigation .expanded + .secondary,
#outer #main .navigation.actions li > ul.expandable {
  position: absolute !important;
  top: 100% !important;
  right: auto !important;
  left: 0 !important;
  margin-top: 12px !important;
}

#outer #main .work.navigation li > .secondary,
#outer #main .work.navigation li > ul.expandable.secondary,
#outer #main .work.navigation li.download .secondary,
#outer #main .work.navigation li.download ul.expandable.secondary {
  left: 50% !important;
  right: auto !important;
  width: 15em !important;
  min-width: 0 !important;
  margin-left: -7.5em !important;
}

#outer #main .work.navigation li > ul#chapter_index,
#outer #main .work.navigation li.chapter > ul.expandable.secondary {
  width: 21em !important;
  margin-left: -10.5em !important;
}

#outer #main ul#chapter_index,
#outer ul#chapter_index,
#outer #main li.chapter ul.expandable.secondary,
#outer #main .navigation.actions li.chapter .expandable {
  width: 21em !important;
  min-width: 0 !important;
  max-width: 21em !important;
}

#outer #main ul.expandable.secondary > li,
#outer #main #chapter_index > li,
#outer #main li.download ul > li,
#outer #main li.chapter ul > li,
#outer #main .dropdown ul.menu > li,
#outer #main ul.menu > li,
#outer #main .navigation.actions .expandable li,
#outer #main .navigation.actions .secondary li,
#outer #main ul.actions .expandable li,
#outer #main ul.actions .secondary li {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}

#outer #main ul.expandable.secondary li a,
#outer #main ul.expandable.secondary li .action,
#outer #main #chapter_index li a,
#outer #main #chapter_index a,
#outer #main li.download ul li a,
#outer #main li.chapter ul li a,
#outer #main .dropdown ul.menu li a,
#outer #main ul.menu li a,
#outer #main .navigation.actions .expandable a,
#outer #main .navigation.actions .secondary a,
#outer #main ul.actions .expandable a,
#outer #main ul.actions .secondary a,
#outer #main .actions .expandable a {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 10px 14px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 14px !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  line-height: 1.35 !important;
  text-align: left !important;
  text-transform: none !important;
  text-decoration: none !important;
  white-space: normal !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main ul.expandable.secondary li a:focus,
#outer #main #chapter_index li a:hover,
#outer #main #chapter_index a:hover,
#outer #main li.download ul li a:hover,
#outer #main li.chapter ul li a:hover,
#outer #main .dropdown ul.menu li a:hover,
#outer #main ul.menu li a:hover,
#outer #main .navigation.actions .expandable a:hover,
#outer #main ul.actions .expandable a:hover,
#outer #main .actions .expandable a:hover {
  background: transparent !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #main .actions .expandable form,
#outer #main .actions .expandable fieldset,
#outer #main .actions .expandable dl,
#outer #main .actions .expandable dd,
#outer #main .actions .expandable dt,
#outer #main ul.expandable.secondary form,
#outer #main ul.expandable.secondary fieldset,
#outer #main ul.expandable.secondary dl,
#outer #main #chapter_index form,
#outer #main #chapter_index fieldset,
#outer #main #chapter_index dl,
#outer #main li.chapter ul form,
#outer #main li.chapter form,
#outer #main li.chapter fieldset,
#outer #main li.chapter p,
#outer #main li.chapter div,
#outer #main li.chapter dl,
#outer #main li.chapter dd,
#outer #main #chapter_index p,
#outer #main #chapter_index div {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .actions .expandable form p,
#outer #main ul.expandable.secondary form p,
#outer #main #chapter_index form p,
#outer #main li.chapter ul form p {
  padding: 6px !important;
}

#outer #main .actions .expandable label.landmark,
#outer #main ul.expandable.secondary form label.landmark,
#outer #main #chapter_index form label.landmark {
  display: none !important;
}

#outer #main .actions .expandable input[type="submit"],
#outer #main .actions .expandable button,
#outer #main ul.expandable.secondary input[type="submit"],
#outer #main #chapter_index input[type="submit"],
#outer #main li.chapter ul input[type="submit"] {
  display: flex !important;
  width: 100% !important;
  margin: 8px 0 0 !important;
  min-height: 40px !important;
  background-color: transparent !important;
  background-image: radial-gradient(circle at 7px 7px, #FFE3D8 0, #F2694F 1.2px, #E0432F 2.6px, rgba(150, 30, 15, 0.7) 3.2px, rgba(224, 67, 47, 0.28) 3.8px, rgba(224, 67, 47, 0) 7px), radial-gradient(circle at 7px 7px, rgba(0, 0, 0, 0) 3.6px, rgba(255, 253, 247, 0.7) 4.1px, rgba(255, 253, 247, 0) 4.8px), radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-weight: 700 !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
  background-size: 14px 14px, 14px 14px, 100% 100%, 100% 100% !important;
  background-position: left 13px center, left 13px top 50%, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  padding-left: 36px !important;
}

#outer #main .navigation.actions .secondary .submit,
#outer #main .navigation.actions .secondary span.actions,
#outer #main .navigation.actions .secondary .submit.actions,
#outer #main #chapter_index .submit,
#outer #main #chapter_index span.actions {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  clear: both !important;
  margin: 10px 0 18px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: center !important;
}

#outer #main .narrow-shown a,
#outer #main p.narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  visibility: visible !important;
  max-width: 100% !important;
  clip: auto !important;
  text-indent: 0 !important;
  opacity: 1 !important;
  margin: 0 auto !important;
}

#outer #main #leave_filters,
#outer #main .filters #leave_filters,
#outer #main a#leave_filters {
  background: transparent !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
  line-height: 0 !important;
}

#outer #main a.bookmark_form_placement_close[style*="display: none"],
#outer #main a.bookmark_form_placement_close[style*="display:none"] {
  display: none !important;
}

#outer #main ul.index,
#outer #main ol.index,
#outer #main dl.index {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox,
#outer #main li.listbox,
#outer #main .listbox.group {
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 0 34px !important;
  padding: 20px 22px 18px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 28px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox .heading {
  margin: 0 4px 14px !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 19px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.25 !important;
  text-transform: none !important;
}

#outer #main .listbox .heading a {
  color: #1E2A25 !important;
}

#outer #main .listbox .heading a:hover {
  color: #1E2A25 !important;
}

#outer #main .listbox > .index,
#outer #main .listbox > ul:not(.actions),
#outer #main .listbox > ol:not(.actions) {
  margin: 0 !important;
  padding: 12px 16px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 18px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main .listbox .index li,
#outer #main .listbox ul li {
  margin: 0 !important;
  padding: 4px 0 !important;
  background: transparent !important;
  border: none !important;
  color: #3F4E47 !important;
  font-size: 14px !important;
  line-height: 1.45 !important;
}

#outer #main .listbox .index li a {
  color: #1E2A25 !important;
  font-weight: 500 !important;
}

#outer #main .listbox .index li a:hover {
  color: #1E2A25 !important;
}

#outer #main .listbox .actions,
#outer #main .listbox p.actions {
  margin: 16px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main ul.media.fandom.index,
#outer #main ol.alphabet.fandom.index {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  margin: 0 -14px 0 0 !important;
}

#outer #main ul.media.fandom.index li.medium.listbox,
#outer #main ol.alphabet.fandom.index li.letter.listbox,
#outer #main ul.fandom.index > li.listbox {
  flex: 1 1 280px !important;
  min-width: 0 !important;
  margin: 0 30px 34px 0 !important;
}

#outer #main dl.index dt {
  margin: 14px 0 4px !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
  font-weight: 700 !important;
  text-transform: none !important;
}

#outer #main dl.index dd {
  margin: 0 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .module,
#outer #main .primary.header,
#outer #main .primary.header.module {
  float: none !important;
  width: auto !important;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  min-height: 0 !important;
  margin: 0 0 30px !important;
  padding: 4px 4px 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .primary.header p.icon,
#outer #main .primary.header div.icon {
  order: -1 !important;
  position: static !important;
  float: none !important;
  flex: 0 0 auto !important;
  box-sizing: border-box !important;
  width: 92px !important;
  height: 92px !important;
  margin: 0 22px 12px 0 !important;
  padding: 7px !important;
  overflow: visible !important;
  background: transparent !important;
  border: none !important;
  border-radius: 28px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.5), inset -1px -2px 2px -1px rgba(22, 56, 46, 0.14), inset 0 -1px 0 rgba(22, 56, 46, 0.1), 0 0 2.5px rgba(12, 50, 34, 0.13), 0 1px 1px rgba(12, 50, 34, 0.22), 1.5px 3.5px 5px rgba(22, 56, 46, 0.16), 4px 9px 14px -4px rgba(24, 52, 54, 0.2) !important;
}

#outer #main .primary.header p.icon a,
#outer #main .primary.header div.icon a {
  display: block !important;
  width: 78px !important;
  height: 78px !important;
  border-radius: 21px !important;
  overflow: hidden !important;
}

#outer #main .primary.header p.icon img,
#outer #main .primary.header div.icon img,
#outer #main .primary.header p.icon img.icon,
#outer #main .primary.header div.icon img.icon {
  display: block !important;
  width: 78px !important;
  height: 78px !important;
  max-width: none !important;
  max-height: none !important;
  margin: 0 !important;
  border: none !important;
  border-radius: 21px !important;
}

#outer #main .primary.header .heading,
#outer #main .primary.header h2.heading {
  flex: 1 1 260px !important;
  min-width: 0 !important;
  min-height: 0 !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 32px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.15 !important;
  text-transform: none !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.8), 0 -1px 0 rgba(22, 56, 46, 0.07) !important;
  overflow-wrap: anywhere !important;
}

#outer #main .primary.header .heading a {
  color: #1E2A25 !important;
}

#outer #main .primary.header > *:not(.icon):not(.heading) {
  flex: 1 1 100% !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even),
#outer #main ul.series.index li.blurb,
#outer #main li.series.blurb {
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  min-height: 0 !important;
  margin: 0 0 34px !important;
  padding: 24px 24px 26px !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 32px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
  color: #1E2A25 !important;
  list-style: none !important;
}

#outer #main li.blurb:before {
  content: none !important;
}

#outer #main li.blurb:after {
  content: "" !important;
  display: block !important;
  clear: both !important;
  height: 0 !important;
  visibility: hidden !important;
}

#outer #main li.blurb > * {
  box-sizing: border-box !important;
  min-width: 0 !important;
  max-width: 100% !important;
}

#outer #main li.blurb > h6.landmark,
#outer #main li.blurb > .landmark,
#outer #main li.blurb > h4.landmark,
#outer #main li.blurb > h5.landmark {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #main li.blurb > .header,
#outer #main li.blurb > .header.module,
#outer #main li.work.blurb > .header,
#outer #main li.bookmark.blurb > .header,
#outer #main li.series.blurb > .header {
  position: static !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main li.blurb > .header .heading,
#outer #main li.blurb h4.heading,
#outer #main li.blurb h5.fandoms {
  min-height: 0 !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
  padding-left: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .blurb .required-tags,
#outer #main .blurb .required-tags * {
  position: static !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: none !important;
  background-image: none !important;
  border: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  transform: none !important;
}

#outer #main li.blurb ul.required-tags,
#outer #main .blurb ul.required-tags {
  order: 1 !important;
  flex: 1 1 auto !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 0 0 4px !important;
  padding: 0 !important;
  list-style: none !important;
  line-height: 1 !important;
  white-space: normal !important;
  background: transparent !important;
}

#outer #main .blurb ul.required-tags li {
  display: block !important;
  margin: 0 8px 10px 0 !important;
  padding: 0 !important;
  line-height: 1 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}

#outer #main .blurb ul.required-tags li a,
#outer #main .blurb ul.required-tags li a.symbol,
#outer #main .blurb ul.required-tags li a.question,
#outer #main .blurb ul.required-tags li a.help {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  border-radius: 999px !important;
  text-decoration: none !important;
}

#outer #main .blurb .required-tags .text {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags .rating,
#outer #main .blurb .required-tags .warnings,
#outer #main .blurb .required-tags .category,
#outer #main .blurb .required-tags .iswip {
  display: inline-flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  height: 28px !important;
  margin: 0 !important;
  padding: 0 12px 0 10px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #1E2A25 !important;
  font-size: 0 !important;
  line-height: 1 !important;
  white-space: nowrap !important;
  transition: box-shadow 0.32s ease !important;
}

#outer #main .blurb .required-tags li a:hover span,
#outer #main .blurb .required-tags li a:focus span {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before {
  content: "" !important;
  display: block !important;
  flex: 0 0 8px !important;
  width: 8px !important;
  height: 8px !important;
  margin: 0 7px 0 0 !important;
  border-radius: 50% !important;
  background: #BAC6BF !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.3), inset 0 -1px 1px rgba(255, 253, 247, 0.35), 0 0 0 1px rgba(22, 56, 46, 0.12), 0 1px 0 1px rgba(255, 253, 247, 0.55) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 40%, rgba(0, 0, 0, 0) 40%, rgba(22, 56, 46, 0.2)) !important;
}

#outer #main .blurb .required-tags .rating:after,
#outer #main .blurb .required-tags .warnings:after,
#outer #main .blurb .required-tags .category:after,
#outer #main .blurb .required-tags .iswip:after {
  display: block !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 12.5px !important;
  font-style: normal !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  line-height: 1 !important;
  text-transform: none !important;
}

#outer #main .blurb .required-tags .rating-general-audience:after {
  content: "General" !important;
}

#outer #main .blurb .required-tags .rating-teen:after {
  content: "Teen" !important;
}

#outer #main .blurb .required-tags .rating-mature:after {
  content: "Mature" !important;
}

#outer #main .blurb .required-tags .rating-explicit:after {
  content: "Explicit" !important;
}

#outer #main .blurb .required-tags .rating-notrated:after {
  content: "Not rated" !important;
}

#outer #main .blurb .required-tags .rating-none:after {
  content: "Not rated" !important;
}

#outer #main .blurb .required-tags .warning-yes:after {
  content: "Warnings" !important;
}

#outer #main .blurb .required-tags .warning-no:after {
  content: "No warnings" !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:after {
  content: "Warnings unknown" !important;
}

#outer #main .blurb .required-tags .external-work:after {
  content: "External" !important;
}

#outer #main .blurb .required-tags .category-gen:after {
  content: "Gen" !important;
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
  content: "Multi" !important;
}

#outer #main .blurb .required-tags .category-other:after {
  content: "Other" !important;
}

#outer #main .blurb .required-tags .category-none:after {
  content: "No category" !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  content: "Complete" !important;
}

#outer #main .blurb .required-tags .complete-no:after {
  content: "In progress" !important;
}

#outer #main .blurb .required-tags .rating-notrated:after,
#outer #main .blurb .required-tags .rating-none:after,
#outer #main .blurb .required-tags .warning-no:after,
#outer #main .blurb .required-tags .category-none:after {
  color: #3F4E47 !important;
  font-weight: 500 !important;
}

#outer #main .blurb .required-tags .rating-general-audience:before,
#outer #main .blurb .required-tags .category-gen:before,
#outer #main .blurb .required-tags .complete-yes:before {
  background: #23A061 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(35, 160, 97, 0.6), 0 0 13px 2px rgba(35, 160, 97, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .blurb .required-tags .rating-teen:before,
#outer #main .blurb .required-tags .complete-no:before {
  background: #E8A90E !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(232, 169, 14, 0.65), 0 0 13px 2px rgba(232, 169, 14, 0.22) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .blurb .required-tags .rating-mature:before,
#outer #main .blurb .required-tags .warning-choosenotto:before {
  background: #EE7A1C !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(238, 122, 28, 0.6), 0 0 13px 2px rgba(238, 122, 28, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .blurb .required-tags .rating-explicit:before,
#outer #main .blurb .required-tags .warning-yes:before {
  background: #E5392A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 5px 2px rgba(229, 57, 42, 0.6), 0 0 14px 2px rgba(229, 57, 42, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .blurb .required-tags .category-slash:before,
#outer #main .blurb .required-tags .external-work:before {
  background: #3568E8 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(53, 104, 232, 0.55), 0 0 13px 2px rgba(53, 104, 232, 0.18) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .blurb .required-tags .category-het:before {
  background: #8D4FE0 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(141, 79, 224, 0.55), 0 0 13px 2px rgba(141, 79, 224, 0.18) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .blurb .required-tags .category-femslash:before {
  background: #E0367A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(224, 54, 122, 0.55), 0 0 13px 2px rgba(224, 54, 122, 0.18) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .blurb .required-tags .category-multi:before {
  background: #8D4FE0 !important;
  background-image: linear-gradient(135deg, #E5392A 0%, #E8A90E 30%, #23A061 55%, #3568E8 80%, #8D4FE0 100%) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(141, 79, 224, 0.55), 0 0 13px 2px rgba(141, 79, 224, 0.18) !important;
}

#outer #main .blurb .required-tags .category-other:before {
  background: #33403A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 3px 1px rgba(51, 64, 58, 0.4), 0 0 12px 2px rgba(51, 64, 58, 0.12) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main li.blurb > .header > .datetime,
#outer #main li.blurb > .header > p.datetime,
#outer #main li.work.blurb > .header .datetime,
#outer #main li.bookmark.blurb > .header .datetime,
#outer #main li.series.blurb > .header .datetime {
  order: 2 !important;
  position: static !important;
  float: none !important;
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 10px auto !important;
  padding: 7px 13px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 12.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  line-height: 1 !important;
  text-align: right !important;
  text-transform: none !important;
  white-space: nowrap !important;
}

#outer #main li.blurb > .header h4.heading,
#outer #main li.blurb > .header.module h4.heading {
  order: 3 !important;
  flex: 1 1 100% !important;
  margin: 10px 0 0 !important;
  padding: 0 !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.5 !important;
  text-transform: none !important;
  overflow-wrap: anywhere !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type {
  display: block !important;
  margin: 0 0 4px !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 23px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.2 !important;
  text-transform: none !important;
  overflow-wrap: anywhere !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:visited {
  color: #1E2A25 !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:hover,
#outer #main .blurb > .header h4.heading a:first-of-type:focus {
  color: #1E2A25 !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a:not(:first-of-type) {
  display: inline !important;
  color: #1E2A25 !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover,
#outer #main .blurb h4.heading a:not(:first-of-type):hover {
  text-decoration: underline !important;
  text-decoration-thickness: 2px !important;
  text-underline-offset: 3px !important;
}

#outer #main .blurb h4.heading img {
  display: inline-block !important;
  width: 14px !important;
  height: 14px !important;
  margin: 0 4px 0 0 !important;
  vertical-align: -2px !important;
  opacity: 0.7 !important;
}

#outer #main .blurb h5.fandoms,
#outer #main li.blurb > .header h5.fandoms {
  order: 4 !important;
  flex: 1 1 100% !important;
  margin: 6px 0 0 !important;
  padding: 0 !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.5 !important;
  text-transform: none !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-size: 14px !important;
  font-weight: 700 !important;
}

#outer #main .blurb h5.fandoms a:hover {
  color: #1E2A25 !important;
}

#outer #main .blurb h5.fandoms:before,
#outer #main .blurb h5.fandoms a + a:before,
#outer #main .blurb h5.fandoms a + a.tag:before {
  content: none !important;
}

#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main .blurb ul.tags.commas {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
  overflow-wrap: anywhere !important;
  font-size: 13px !important;
  line-height: 1 !important;
}

#outer #main .blurb .tags li,
#outer #main dl.meta dd ul.commas li,
#outer #main ul.tags.commas li {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .blurb .tags li:after,
#outer #main .blurb .tags li:not(:last-child):after,
#outer #main dl.meta dd ul.commas li:after,
#outer #main dl.meta dd ul.commas li:not(:last-child):after,
#outer #main ul.tags.commas li:after,
#outer #main ul.tags.commas li:not(:last-child):after,
#outer #main .commas li:after {
  content: none !important;
}

#outer #main .blurb .tags li.relationships:first-child:before,
#outer #main .blurb .tags li:not(.relationships) + li.relationships:before,
#outer #main .blurb .tags li:not(.characters) + li.characters:before,
#outer #main .blurb .tags li:not(.freeforms) + li.freeforms:before {
  content: "" !important;
  display: block !important;
  height: 0 !important;
  margin: 0 !important;
}

#outer a.tag,
#outer a.tag:visited,
#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag,
#outer #main dl.meta dd.tags a,
#outer #main dl.meta dd a.tag,
#outer #main ul.tags a.tag,
#outer #main .blurb .tags li.warnings strong a {
  display: inline-block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 0 7px 9px 0 !important;
  padding: 5px 11px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.3 !important;
  text-transform: none !important;
  text-decoration: none !important;
  overflow-wrap: anywhere !important;
  vertical-align: top !important;
  transition: box-shadow 0.32s ease, color 0.32s ease !important;
}

#outer #main .blurb .tags li.warnings strong {
  font-weight: inherit !important;
}

#outer #main .blurb .tags li.relationships a,
#outer #main .blurb .tags li.relationships a.tag {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main .blurb .tags li.characters a,
#outer #main .blurb .tags li.characters a.tag {
  color: #1E2A25 !important;
  font-weight: 500 !important;
}

#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.freeforms a.tag {
  color: #3F4E47 !important;
  font-weight: 500 !important;
}

#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong a {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="No%20Archive%20Warnings"],
#outer #main .blurb .tags li.warnings a[href*="No%20Archive%20Warnings"] {
  color: #3F4E47 !important;
  font-weight: 500 !important;
}

#outer a.tag:hover,
#outer a.tag:focus,
#outer #main .blurb .tags a:hover,
#outer #main .blurb .tags a.tag:hover,
#outer #main .blurb .tags a.tag:focus,
#outer #main dl.meta dd a.tag:hover,
#outer #main ul.tags a.tag:hover {
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  text-decoration: none !important;
  outline: none !important;
}

#outer a.tag:active,
#outer #main .blurb .tags a.tag:active {
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary,
#outer #main .blurb blockquote.userstuff.summary {
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 42em !important;
  margin: 8px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p,
#outer #main .blurb blockquote {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 16.5px !important;
  font-style: normal !important;
  line-height: 1.6 !important;
  text-align: left !important;
}

#outer #main .blurb blockquote.summary p,
#outer #main .blurb .summary p,
#outer #main li.blurb .user.module blockquote.userstuff p,
#outer #main .bookmark .user blockquote.userstuff p {
  margin: 0 0 0.7em !important;
}

#outer #main .blurb blockquote.summary p:last-child,
#outer #main .blurb .summary p:last-child,
#outer #main li.blurb .user.module blockquote.userstuff p:last-child,
#outer #main .bookmark .user blockquote.userstuff p:last-child {
  margin-bottom: 0 !important;
}

#outer #main .blurb .summary a,
#outer #main .blurb blockquote.userstuff a {
  color: #1E2A25 !important;
  text-decoration: underline !important;
  text-underline-offset: 3px !important;
}

#outer #main li.blurb > ul.series,
#outer #main .blurb ul.series {
  position: static !important;
  float: none !important;
  clear: both !important;
  display: block !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 14px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-align: left !important;
  line-height: 1.5 !important;
}

#outer #main li.blurb > ul.series li {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main li.blurb > ul.series li + li:before {
  content: none !important;
}

#outer #main li.blurb > ul.series strong {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main li.blurb > ul.series a {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main .blurb dl.stats,
#outer #main li.blurb > dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 18px 0 0 !important;
  padding: 10px 18px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border: none !important;
  border-radius: 18px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  line-height: 2 !important;
  text-align: left !important;
  text-transform: none !important;
  letter-spacing: 0.01em !important;
  white-space: nowrap !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dt.kudos,
#outer #main .blurb dl.stats dd.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  letter-spacing: 0 !important;
  line-height: 2 !important;
  text-align: left !important;
  text-transform: none !important;
  vertical-align: baseline !important;
  white-space: nowrap !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dt.kudos {
  margin: 0 4px 0 0 !important;
  color: #3F4E47 !important;
  font-size: 12.5px !important;
  font-weight: 500 !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos {
  margin: 0 16px 0 0 !important;
  color: #1E2A25 !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
}

#outer #main .blurb dl.stats dd:after,
#outer #main .blurb dl.stats dd.kudos:after {
  content: " " !important;
  display: inline !important;
  white-space: normal !important;
}

#outer #main .blurb dl.stats dd a,
#outer #main .blurb dl.stats dd a:link,
#outer #main .blurb dl.stats dd a:visited,
#outer #main .blurb dl.stats dd.kudos a {
  color: #1E2A25 !important;
  font-size: inherit !important;
  font-weight: 700 !important;
  text-decoration: none !important;
}

#outer #main .blurb dl.stats dd a:hover {
  text-decoration: underline !important;
  text-underline-offset: 3px !important;
}

#outer #main .blurb dl.stats dd span,
#outer #main .blurb dl.stats dd strong {
  color: #1E2A25 !important;
  font-size: inherit !important;
  font-weight: 700 !important;
}

#outer #main .blurb dl.stats dt:before,
#outer #main .blurb dl.stats dd:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before,
#outer #main dl.stats .kudos:before,
#outer #main dl.stats dt.kudos:before,
#outer #main dl.stats dd.kudos:before,
#outer #main dl.statistics .kudos:before,
#outer #main dl.statistics dt.kudos:before,
#outer #main dl.statistics dd.kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos,
#outer #main.stats-index .kudos,
#outer #main dl.statistics .kudos {
  background-image: none !important;
  border-left: none !important;
  padding-left: 0 !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions,
#outer #main li.blurb .actions {
  float: none !important;
  clear: both !important;
  margin: 20px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions {
  margin-bottom: -12px !important;
}

#outer #main li.blurb > div.new.dynamic,
#outer #main li.blurb > div.dynamic {
  clear: both !important;
  float: none !important;
}

#outer #main p.status,
#outer #main .bookmark p.status,
#outer #main li.bookmark.blurb > p.status,
#outer #main li.blurb > p.status {
  position: static !important;
  float: none !important;
  clear: both !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 6px !important;
  padding: 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  outline: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
}

#outer #main p.status a,
#outer #main .bookmark p.status a {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  font-size: 0 !important;
}

#outer #main p.status a > span,
#outer #main p.status > span:not(.count),
#outer #main .bookmark p.status a > span {
  position: static !important;
  display: inline-flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: 28px !important;
  margin: 0 8px 10px 0 !important;
  padding: 0 12px 0 10px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  text-indent: 0 !important;
  font-size: 0 !important;
  overflow: visible !important;
}

#outer #main p.status a > span:before,
#outer #main .bookmark p.status a > span:before {
  content: "" !important;
  display: block !important;
  flex: 0 0 8px !important;
  width: 8px !important;
  height: 8px !important;
  margin: 0 7px 0 0 !important;
  border-radius: 50% !important;
  background: #BAC6BF !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.3), inset 0 -1px 1px rgba(255, 253, 247, 0.35), 0 0 0 1px rgba(22, 56, 46, 0.12), 0 1px 0 1px rgba(255, 253, 247, 0.55) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 40%, rgba(0, 0, 0, 0) 40%, rgba(22, 56, 46, 0.2)) !important;
}

#outer #main p.status a > span.rec:before,
#outer #main .bookmark p.status a > span.rec:before {
  background: #E5392A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 5px 2px rgba(229, 57, 42, 0.6), 0 0 14px 2px rgba(229, 57, 42, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main p.status a > span.public:before,
#outer #main .bookmark p.status a > span.public:before {
  background: #23A061 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(35, 160, 97, 0.6), 0 0 13px 2px rgba(35, 160, 97, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main p.status a > span.private:before,
#outer #main .bookmark p.status a > span.private:before {
  background: #33403A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 3px 1px rgba(51, 64, 58, 0.4), 0 0 11px 2px rgba(51, 64, 58, 0.12) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main p.status .text,
#outer #main .bookmark p.status .text {
  position: static !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 12.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  line-height: 1 !important;
  text-transform: none !important;
  white-space: nowrap !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text {
  color: #1E2A25 !important;
}

#outer #main p.status span.count,
#outer #main .bookmark p.status span.count,
#outer #main li.bookmark.blurb > p.status span.count,
#outer #main li.blurb > p.status span.count {
  display: none !important;
}

#outer #main .bookmark div.user,
#outer #main .bookmark div.user.module,
#outer #main li.bookmark div.user,
#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module {
  position: relative !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 20px 0 0 !important;
  padding: 16px 20px 6px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main .bookmark .user .byline,
#outer #main .bookmark .user h5.byline,
#outer #main li.blurb .user.module h5.byline,
#outer #main li.blurb .user.module .byline.heading {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .bookmark .user .byline a,
#outer #main li.blurb .user.module h5.byline a {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main .bookmark .user .datetime,
#outer #main .bookmark div.user .datetime,
#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb .user.module p.datetime {
  position: static !important;
  float: none !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 2px 0 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 12.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.4 !important;
  text-transform: none !important;
}

#outer #main li.blurb h6.meta.heading,
#outer #main li.blurb .user.module h6.meta.heading {
  display: block !important;
  margin: 12px 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 12.5px !important;
  font-weight: 700 !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
}

#outer #main li.blurb .user.module ul.meta,
#outer #main li.blurb .user.module ul.meta.tags {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
}

#outer #main li.blurb .user.module ul.meta li {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main li.blurb .user.module ul.meta li:after,
#outer #main li.blurb .user.module ul.meta li:not(:last-child):after,
#outer #main li.blurb .user.module ul.meta:after,
#outer #main .bookmark .user ul.meta:after {
  content: none !important;
  display: none !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p,
#outer #main li.blurb .user.module blockquote.userstuff {
  max-width: 42em !important;
  margin: 6px 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 15.5px !important;
  line-height: 1.6 !important;
  text-align: left !important;
}

#outer #main li.blurb .user.module ul.actions,
#outer #main .bookmark .user ul.actions {
  margin: 12px 0 0 !important;
}

#outer #main li.blurb.draft,
#outer #main li.draft {
  box-shadow: inset 0 2px 3px rgba(22, 56, 46, 0.26), inset 5px 11px 20px rgba(22, 56, 46, 0.2), inset -4px -7px 13px rgba(255, 253, 247, 0.6), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(22, 56, 46, 0.1) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main div.new.dynamic:not(:empty),
#outer #main li.blurb div.dynamic:not(:empty),
#outer #main #dynamic-bookmark:not(:empty) {
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 18px 0 0 !important;
  padding: 20px 22px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 24px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #1E2A25 !important;
}

#outer #main li.user.blurb,
#outer #main li.pseud.blurb,
#outer #main li.collection.blurb,
#outer #main li.skin.blurb,
#outer #main li.tag.blurb,
#outer #main li.prompt.blurb,
#outer #main li.signup.blurb {
  padding: 22px 26px !important;
  border-radius: 28px !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module {
  position: relative !important;
  display: block !important;
  min-height: 60px !important;
  margin: 0 !important;
  padding: 2px 0 0 80px !important;
  border: none !important;
}

#outer #main li.user.blurb .header p.icon,
#outer #main li.user.blurb .header div.icon,
#outer #main li.pseud.blurb .header p.icon,
#outer #main li.pseud.blurb .header div.icon,
#outer #main li.collection.blurb .header p.icon,
#outer #main li.collection.blurb .header div.icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 62px !important;
  height: 62px !important;
  margin: 0 !important;
  padding: 5px !important;
  overflow: visible !important;
  background: transparent !important;
  border: none !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.5), inset -1px -2px 2px -1px rgba(22, 56, 46, 0.14), inset 0 -1px 0 rgba(22, 56, 46, 0.1), 0 0 2.5px rgba(12, 50, 34, 0.13), 0 1px 1px rgba(12, 50, 34, 0.22), 1.5px 3.5px 5px rgba(22, 56, 46, 0.16), 4px 9px 14px -4px rgba(24, 52, 54, 0.2) !important;
}

#outer #main li.user.blurb .header p.icon a,
#outer #main li.user.blurb .header div.icon a,
#outer #main li.pseud.blurb .header p.icon a,
#outer #main li.pseud.blurb .header div.icon a,
#outer #main li.collection.blurb .header p.icon a,
#outer #main li.collection.blurb .header div.icon a {
  display: block !important;
  width: 52px !important;
  height: 52px !important;
  border-radius: 15px !important;
  overflow: hidden !important;
}

#outer #main li.user.blurb .header p.icon img,
#outer #main li.user.blurb .header div.icon img,
#outer #main li.pseud.blurb .header p.icon img,
#outer #main li.pseud.blurb .header div.icon img,
#outer #main li.collection.blurb .header p.icon img,
#outer #main li.collection.blurb .header div.icon img {
  display: block !important;
  width: 52px !important;
  height: 52px !important;
  max-width: none !important;
  max-height: none !important;
  border: none !important;
  border-radius: 15px !important;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading {
  margin: 0 0 4px !important;
  padding: 0 !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main li.user.blurb .header .heading a,
#outer #main li.pseud.blurb .header .heading a,
#outer #main li.collection.blurb .header .heading a {
  color: #1E2A25 !important;
  font-size: 20px !important;
  font-weight: 700 !important;
}

#outer #main li.user.blurb .header .heading a:hover,
#outer #main li.collection.blurb .header .heading a:hover {
  color: #1E2A25 !important;
}

#outer #main li.skin.blurb .header,
#outer #main li.skin.blurb .header.module {
  display: block !important;
  position: relative !important;
  min-height: 0 !important;
  padding: 0 !important;
}

#outer #main li.skin.blurb .header p.icon,
#outer #main li.skin.blurb .header div.icon,
#outer #main .skins li.blurb .header p.icon,
#outer #main .skins p.icon,
#outer #main .skins div.icon {
  position: static !important;
  float: none !important;
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  height: auto !important;
  margin: 0 0 16px !important;
  padding: 8px !important;
  overflow: visible !important;
  background: transparent !important;
  border: none !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main li.skin.blurb .header .icon img,
#outer #main .skins li.blurb .header .icon img,
#outer #main .skins .icon img,
#outer #main .skin .icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: none !important;
  margin: 0 !important;
  border: none !important;
  border-radius: 15px !important;
}

#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb {
  padding: 18px 24px 14px !important;
  border-radius: 24px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  margin: 0 0 26px !important;
}

#outer #main li.user.short.blurb:before {
  content: none !important;
}

#outer #main li.user.short.blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  align-items: flex-start !important;
  position: relative !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  overflow: visible !important;
}

#outer #main li.user.short.blurb .header.module h5.byline,
#outer #main li.user.short.blurb .header.module .byline {
  order: 2 !important;
  margin: 0 !important;
  padding: 0 !important;
  color: #1E2A25 !important;
  font-size: 15px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main li.user.short.blurb .header.module .byline a {
  color: #1E2A25 !important;
}

#outer #main li.user.short.blurb p.status,
#outer #main li.user.short.blurb .header.module p.status {
  order: 1 !important;
  margin: 0 0 4px !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb .header .datetime,
#outer #main li.user.short.blurb p.datetime {
  position: static !important;
  float: none !important;
  order: 3 !important;
  width: auto !important;
  height: auto !important;
  margin: 4px 0 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #3F4E47 !important;
  font-size: 12.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
  text-align: left !important;
}

#outer #main li.user.short.blurb > blockquote.summary,
#outer #main li.user.short.blurb > .summary,
#outer #main li.user.short.blurb blockquote.userstuff,
#outer #main li.user.short.blurb blockquote.userstuff.summary,
#outer #main li.user.short.blurb .notes {
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 42em !important;
  margin: 10px 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main ol.index > li.user.short.blurb,
#outer #main ul.index > li.user.short.blurb,
#outer #main ol.bookmark.index > li.user.short.blurb {
  border-bottom: none !important;
}

#outer #main .prompt .blurb,
#outer #main .signup .blurb,
#outer #main dl.prompt {
  background-color: transparent !important;
}

#outer #main dl.prompt dt,
#outer #main dl.prompt dd {
  border: none !important;
}

#outer #main ul.series.index li,
#outer #main .series .index li {
  background-color: transparent !important;
}

#outer #main.works-show dl.meta,
#outer #main.chapters-show dl.meta,
#outer #main.works-show ul.chapter.actions,
#outer #main.chapters-show ul.chapter.actions,
#outer #main.works-show > ul.work.navigation.actions,
#outer #main.chapters-show > ul.work.navigation.actions,
#outer #main .work > ul.work.navigation.actions,
#outer #main #feedback,
#outer #main .feedback,
#outer #main #comments_placeholder,
#outer #main #add_comment_placeholder,
#outer #main #kudos,
#outer #main #add_comment {
  box-sizing: border-box !important;
  max-width: none !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 0 44px !important;
  padding: 26px 30px 16px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 32px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt,
#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  margin: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  flex: 0 0 150px !important;
  margin: 0 18px 0 0 !important;
  padding: 7px 0 0 !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  font-weight: 700 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.4 !important;
  text-transform: none !important;
  overflow-wrap: normal !important;
}

#outer #main dl.meta > dt a,
#outer #main dl.work.meta > dt a {
  color: inherit !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  flex: 1 1 75% !important;
  padding: 0 0 6px !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  line-height: 1.55 !important;
  overflow-wrap: break-word !important;
}

#outer #main dl.meta > dd:after,
#outer #main dl.meta > dd:before {
  content: none !important;
}

#outer #main dl.meta dd blockquote,
#outer #main dl.meta dd blockquote.userstuff {
  margin: 0 !important;
  padding: 7px 0 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 15.5px !important;
  line-height: 1.6 !important;
}

#outer #main dl.meta dd ul,
#outer #main dl.meta dd ul.commas {
  display: block !important;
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
  border: none !important;
}

#outer #main dl.meta dd.relationship a.tag,
#outer #main dl.meta dd.fandom a.tag {
  font-weight: 700 !important;
}

#outer #main dl.meta dd.freeform a.tag {
  color: #3F4E47 !important;
}

#outer #main dl.meta dd.warning a.tag {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main dl.meta dd.rating a.tag:before,
#outer #main dl.meta dd.warning a.tag:before,
#outer #main dl.meta dd.category a.tag:before {
  content: "" !important;
  display: inline-block !important;
  width: 8px !important;
  height: 8px !important;
  margin: 0 8px 0 0 !important;
  vertical-align: 1px !important;
  border-radius: 50% !important;
  background: #E5392A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(229, 57, 42, 0.6), 0 0 13px 2px rgba(229, 57, 42, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main dl.meta dd.rating a.tag[href*="General"]:before,
#outer #main dl.meta dd.category a.tag[href*="/Gen/"]:before {
  background: #23A061 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(35, 160, 97, 0.6), 0 0 13px 2px rgba(35, 160, 97, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main dl.meta dd.rating a.tag[href*="Teen"]:before {
  background: #E8A90E !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(232, 169, 14, 0.65), 0 0 13px 2px rgba(232, 169, 14, 0.22) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main dl.meta dd.rating a.tag[href*="Mature"]:before,
#outer #main dl.meta dd.warning a.tag[href*="Choose"]:before,
#outer #main dl.meta dd.warning a.tag[href*="Chose"]:before {
  background: #EE7A1C !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(238, 122, 28, 0.6), 0 0 13px 2px rgba(238, 122, 28, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main dl.meta dd.rating a.tag[href*="Not%20Rated"]:before,
#outer #main dl.meta dd.warning a.tag[href*="No%20Archive"]:before {
  background: #BAC6BF !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.3), inset 0 -1px 1px rgba(255, 253, 247, 0.35), 0 0 0 1px rgba(22, 56, 46, 0.12), 0 1px 0 1px rgba(255, 253, 247, 0.55) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 40%, rgba(0, 0, 0, 0) 40%, rgba(22, 56, 46, 0.2)) !important;
}

#outer #main dl.meta dd.warning a.tag[href*="No%20Archive"],
#outer #main dl.meta dd.warning a.tag[href*="Choose"],
#outer #main dl.meta dd.warning a.tag[href*="Chose"] {
  color: #1E2A25 !important;
  font-weight: 500 !important;
}

#outer #main dl.meta dd.category a.tag[href*="M*s*M"]:before {
  background: #3568E8 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(53, 104, 232, 0.55), 0 0 13px 2px rgba(53, 104, 232, 0.18) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main dl.meta dd.category a.tag[href*="F*s*M"]:before {
  background: #8D4FE0 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(141, 79, 224, 0.55), 0 0 13px 2px rgba(141, 79, 224, 0.18) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main dl.meta dd.category a.tag[href*="F*s*F"]:before {
  background: #E0367A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(224, 54, 122, 0.55), 0 0 13px 2px rgba(224, 54, 122, 0.18) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main dl.meta dd.category a.tag[href*="/Multi/"]:before {
  background-image: linear-gradient(135deg, #E5392A 0%, #E8A90E 30%, #23A061 55%, #3568E8 80%, #8D4FE0 100%) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(141, 79, 224, 0.55), 0 0 13px 2px rgba(141, 79, 224, 0.18) !important;
}

#outer #main dl.meta dd.category a.tag[href*="/Other/"]:before {
  background: #33403A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 3px 1px rgba(51, 64, 58, 0.4), 0 0 11px 2px rgba(51, 64, 58, 0.12) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main dl.meta dd.language,
#outer #main dl.meta dd.series,
#outer #main dl.meta dd.collections,
#outer #main dl.meta dd.published,
#outer #main dl.meta dd.status {
  padding-top: 7px !important;
  padding-bottom: 12px !important;
}

#outer #main dl.meta dd.series a,
#outer #main dl.meta dd.collections a {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main dl.meta dd.series span.series {
  display: inline-flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 0 12px 6px 0 !important;
}

#outer #main dl.meta dd.series span.series .divider {
  display: inline-block !important;
  width: 10px !important;
}

#outer #main dl.meta dd.series span.series .divider:before,
#outer #main dl.meta dd.series span.series .divider:after {
  content: none !important;
}

#outer #main dl.meta dd.series a.previous,
#outer #main dl.meta dd.series a.next {
  display: inline-flex !important;
  align-items: center !important;
  min-height: 30px !important;
  margin: 0 8px 0 0 !important;
  padding: 0 12px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  color: #1E2A25 !important;
  font-size: 12.5px !important;
  font-weight: 700 !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dd.series a.previous:hover,
#outer #main dl.meta dd.series a.next:hover {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer #main dl.work.meta dd.stats,
#outer #main dl.meta dd.stats {
  padding: 4px 0 10px !important;
}

#outer #main dl.meta dl.stats,
#outer #main dl.work.meta dl.stats,
#outer #main dl.series.meta dl.stats {
  display: block !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 10px 18px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border: none !important;
  border-radius: 18px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  font-size: 13px !important;
  line-height: 2 !important;
  white-space: nowrap !important;
  column-width: auto !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd,
#outer #main dl.work.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dd {
  display: inline !important;
  float: none !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  letter-spacing: 0 !important;
  line-height: 2 !important;
  text-transform: none !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dt {
  margin: 0 4px 0 0 !important;
  color: #3F4E47 !important;
  font-size: 12.5px !important;
  font-weight: 500 !important;
}

#outer #main dl.meta dl.stats dd,
#outer #main dl.work.meta dl.stats dd {
  margin: 0 16px 0 0 !important;
  color: #1E2A25 !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
}

#outer #main dl.meta dl.stats dd:after,
#outer #main dl.work.meta dl.stats dd:after {
  content: " " !important;
  display: inline !important;
  white-space: normal !important;
}

#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd a:visited {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-size: inherit !important;
  font-weight: 700 !important;
}

#outer #main .profile .meta,
#outer #main .user.home dl.meta {
  max-width: none !important;
}

#outer #main .work > ul.work.navigation.actions,
#outer #main.works-show > ul.work.navigation.actions,
#outer #main.chapters-show > ul.work.navigation.actions,
#outer #main ul.work.navigation.actions {
  margin: 0 0 30px !important;
  padding: 4px 0 0 4px !important;
  border: none !important;
}

#outer #main .work.navigation li,
#outer #main ul.work.navigation.actions > li,
#outer #main .work.navigation li.download,
#outer #main .work.navigation .download {
  position: relative !important;
  display: block !important;
  margin: 0 12px 12px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .work.navigation .download h4.heading,
#outer #main .work.navigation li.download h4 {
  display: none !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: center !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 820px !important;
  margin: 0 auto 18px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: block !important;
}

#outer #main #workskin {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  background: transparent !important;
  border: none !important;
}

#outer #main #workskin:before,
#outer #main #workskin:after {
  content: none !important;
}

#outer #main #workskin .module,
#outer #main #workskin div.userstuff.module,
#outer #main #workskin .chapter .module,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  background-image: none !important;
  border: none !important;
}

#outer #main div.preface,
#outer #main div.afterword,
#outer #main .chapter .preface,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 820px !important;
  margin: 0 auto !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main div.preface .notes,
#outer #main div.preface .summary,
#outer #main div.preface .series,
#outer #main div.preface .children,
#outer #main div.preface .module,
#outer #main #workskin .preface .module {
  min-height: 0 !important;
  float: none !important;
  width: auto !important;
}

#outer #main #workskin > .preface:first-child,
#outer #main #workskin .preface.group:first-of-type {
  margin: 0 auto 10px !important;
  padding: 4px 0 0 !important;
  text-align: center !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading {
  max-width: 18em !important;
  margin: 0 auto !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 42px !important;
  font-weight: 700 !important;
  line-height: 1.1 !important;
  letter-spacing: 0 !important;
  text-align: center !important;
  text-transform: none !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.8), 0 -1px 0 rgba(22, 56, 46, 0.07) !important;
  overflow-wrap: break-word !important;
}

#outer #main #workskin h2.title.heading img {
  width: 20px !important;
  height: 20px !important;
  vertical-align: middle !important;
  opacity: 0.7 !important;
}

#outer #main #workskin > .preface > .byline,
#outer #main #workskin .preface h3.byline {
  margin: 18px 0 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 16px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-align: center !important;
  text-transform: none !important;
}

#outer #main #workskin > .preface > .byline:before {
  content: "by " !important;
  color: #3F4E47 !important;
  font-weight: 500 !important;
}

#outer #main #workskin > .preface > .byline a {
  color: #1E2A25 !important;
}

#outer #main #workskin > .preface > .byline a:hover {
  text-decoration: underline !important;
  text-underline-offset: 3px !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .preface .module,
#outer #main #workskin .afterword .module,
#outer #main #workskin .children.module,
#outer #main #workskin .series.module,
#outer #main #workskin .end.notes {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 760px !important;
  margin: 26px auto 0 !important;
  padding: 18px 26px 20px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 26px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  text-align: left !important;
}

#outer #main #workskin .summary.module:after,
#outer #main #workskin .notes.module:after,
#outer #main #workskin .preface .module:after,
#outer #main #workskin .afterword .module:after,
#outer #main #workskin .children.module:after,
#outer #main #workskin .series.module:after {
  content: none !important;
}

#outer #main #workskin .summary.module h3.heading,
#outer #main #workskin .notes.module h3.heading,
#outer #main #workskin .preface .module h3.heading,
#outer #main #workskin .afterword h3.heading,
#outer #main #workskin .children.module h3.heading,
#outer #main #workskin .series.module h3.heading {
  display: block !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  font-weight: 700 !important;
  letter-spacing: 0.01em !important;
  text-align: left !important;
  text-transform: none !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .summary blockquote,
#outer #main #workskin .module blockquote.userstuff {
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 16.5px !important;
  font-style: normal !important;
  line-height: 1.65 !important;
}

#outer #main #workskin .summary.module blockquote p,
#outer #main #workskin .notes.module blockquote p,
#outer #main #workskin .preface .module blockquote p,
#outer #main #workskin .afterword .module blockquote p {
  margin: 0 0 0.8em !important;
}

#outer #main #workskin .summary.module blockquote p:last-child,
#outer #main #workskin .notes.module blockquote p:last-child,
#outer #main #workskin .preface .module blockquote p:last-child,
#outer #main #workskin .afterword .module blockquote p:last-child {
  margin-bottom: 0 !important;
}

#outer #main #workskin .children.module ul,
#outer #main #workskin .series.module ul,
#outer #main #workskin .preface .module > ul,
#outer #main #workskin .preface .module > p,
#outer #main #workskin .afterword .module > ul,
#outer #main #workskin .afterword .module > p,
#outer #main #workskin .notes.module > p {
  max-width: none !important;
  margin: 10px 0 0 !important;
  padding: 0 !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  line-height: 1.55 !important;
  list-style: none !important;
}

#outer #main #workskin .notes.module p.jump,
#outer #main #workskin p.jump {
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  font-style: normal !important;
}

#outer #main #workskin .notes.module p.jump a,
#outer #main #workskin .children.module a,
#outer #main #workskin .series.module a,
#outer #main #workskin .afterword .module > ul a {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main #workskin #chapters,
#outer #main #chapters {
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #workskin .chapter,
#outer #main .chapter {
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter h3.title {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 760px !important;
  margin: 56px auto 6px !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 27px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  letter-spacing: 0 !important;
  text-align: center !important;
  text-transform: none !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.8), 0 -1px 0 rgba(22, 56, 46, 0.07) !important;
  overflow-wrap: break-word !important;
}

#outer #main .chapter .title:after {
  content: none !important;
}

#outer #main .chapter .title a,
#outer #main #workskin .chapter .title a {
  color: #1E2A25 !important;
  border: none !important;
}

#outer #main #workskin .userstuff.module,
#outer #main #workskin div.userstuff[role="article"],
#outer #main #workskin .chapter > .userstuff,
#outer #main #workskin #chapters > .userstuff {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 820px !important;
  margin: 36px auto 34px !important;
  padding: 56px 7% 52px !important;
  background: #EEF2ED !important;
  background-image: linear-gradient(175deg, rgba(255, 255, 255, 0.4), rgba(255, 255, 255, 0) 480px) !important;
  border: none !important;
  border-radius: 12px !important;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.9), inset 0 -1px 0 rgba(22, 56, 46, 0.05), 0 0 0 0.5px rgba(22, 56, 46, 0.16), 0 1px 1px rgba(22, 56, 46, 0.16), 1px 3px 6px rgba(22, 56, 46, 0.1), 6px 14px 30px -8px rgba(22, 56, 46, 0.2) !important;
}

#outer #main #workskin .chapter .preface + .userstuff,
#outer #main #workskin .chapter .preface.group + div.userstuff {
  margin-top: 30px !important;
}

#outer #main #workskin .userstuff,
#outer #main #workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main #workskin .userstuff dd,
#outer #main .chapter .userstuff p {
  background-color: transparent !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 18.5px !important;
  line-height: 1.75 !important;
}

#outer #main #workskin .userstuff p {
  margin: 0 0 1.1em !important;
}

#outer #main #workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#outer #main #workskin div.userstuff.module > p:first-of-type:first-letter,
#outer #main #workskin div.userstuff blockquote p:first-of-type:first-letter,
#outer #main #workskin div.userstuff li p:first-of-type:first-letter,
#outer #main #workskin div.userstuff td p:first-of-type:first-letter {
  float: none !important;
  font-size: inherit !important;
  line-height: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
  color: inherit !important;
  background: none !important;
  border: none !important;
}

#outer #main #workskin .afterword.preface {
  margin-bottom: 40px !important;
}

#outer #main .userstuff {
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
}

#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  background-color: transparent !important;
  color: #1E2A25 !important;
  line-height: 1.7 !important;
}

#outer #main .userstuff a,
#outer #main #workskin .userstuff a,
#outer #main #workskin .userstuff a:visited {
  color: #1E2A25 !important;
  text-decoration: underline !important;
  text-decoration-thickness: 1px !important;
  text-underline-offset: 3px !important;
  border-bottom: none !important;
}

#outer #main .userstuff a:hover,
#outer #main #workskin .userstuff a:hover {
  color: #E0432F !important;
  text-decoration-thickness: 2px !important;
  background: transparent !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  margin: 1.4em 0 !important;
  padding: 0.9em 1.3em !important;
  background: transparent !important;
  border: none !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #1E2A25 !important;
  font-style: normal !important;
}

#outer #main .userstuff blockquote p:last-child,
#outer #main #workskin .userstuff blockquote p:last-child {
  margin-bottom: 0 !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  display: block !important;
  width: 120px !important;
  height: 6px !important;
  margin: 2.4em auto !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-radius: 6px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #main .userstuff pre,
#outer #main .userstuff code,
#outer #main .userstuff kbd,
#outer #main .userstuff samp,
#outer #main .userstuff tt,
#outer #main #workskin .userstuff pre,
#outer #main #workskin .userstuff code,
#outer #main #workskin .userstuff kbd,
#outer #main #workskin .userstuff samp {
  padding: 0.1em 0.45em !important;
  background: rgba(16, 84, 58, 0.06) !important;
  border: none !important;
  border-radius: 8px !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 0.86em !important;
}

#outer #main .userstuff pre,
#outer #main #workskin .userstuff pre {
  padding: 1em 1.2em !important;
  border-radius: 16px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  overflow-x: auto !important;
  white-space: pre-wrap !important;
  overflow-wrap: break-word !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main .userstuff table,
#outer #main .userstuff td,
#outer #main .userstuff th,
#outer #main #workskin .userstuff table,
#outer #main #workskin .userstuff td,
#outer #main #workskin .userstuff th {
  background-color: transparent !important;
  color: #1E2A25 !important;
  border-color: rgba(22, 56, 46, 0.2) !important;
}

#outer #main #workskin .userstuff img,
#outer #main .userstuff img {
  max-width: 100% !important;
  height: auto !important;
  border-radius: 14px !important;
}

#outer #main #workskin,
#outer #main #workskin .preface,
#outer #main #workskin .chapter,
#outer #main #workskin .userstuff {
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main .userstuff h1,
#outer #main .userstuff h2,
#outer #main .userstuff h3,
#outer #main .userstuff h4,
#outer #main .userstuff h5,
#outer #main .userstuff h6,
#outer #main #workskin .userstuff h1,
#outer #main #workskin .userstuff h2,
#outer #main #workskin .userstuff h3,
#outer #main #workskin .userstuff h4,
#outer #main #workskin .userstuff h5,
#outer #main #workskin .userstuff h6 {
  margin: 1.4em 0 0.6em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.3 !important;
  text-transform: none !important;
}

#outer #main .userstuff h3.landmark,
#outer #main #workskin .userstuff h3.landmark {
  margin: -1px !important;
}

#outer #main #feedback,
#outer #main .feedback {
  clear: both !important;
  max-width: 820px !important;
  margin: 60px auto 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main #feedback > ul.actions,
#outer #main .feedback > ul.actions {
  justify-content: center !important;
  margin: 0 0 16px !important;
}

#outer #main #kudos,
#outer #main div#kudos {
  margin: 18px 0 30px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main p.kudos,
#outer #main #kudos p.kudos,
#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: none !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 18px 24px 18px 50px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border: none !important;
  border-radius: 24px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  line-height: 1.7 !important;
}

#outer #main p.kudos:before,
#outer #main #kudos p.kudos:before {
  content: "" !important;
  position: absolute !important;
  top: 26px !important;
  left: 24px !important;
  display: block !important;
  width: 9px !important;
  height: 9px !important;
  margin: 0 !important;
  border-radius: 50% !important;
  background: #E0432F !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 5px 2px rgba(224, 67, 47, 0.52), 0 0 14px 2px rgba(224, 67, 47, 0.17) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander,
#outer #main #kudos p.kudos a {
  padding: 0 !important;
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#outer #main p.kudos a:hover,
#outer #main p.kudos a:focus,
#outer #main .kudos_expander:hover {
  color: #1E2A25 !important;
  text-decoration: underline !important;
  text-underline-offset: 3px !important;
  background: transparent !important;
}

#outer #main #comments_placeholder,
#outer #main #feedback #comments_placeholder,
#outer #main #add_comment_placeholder,
#outer #main #feedback #add_comment_placeholder,
#outer #main #feedback > ol.thread,
#outer #main #feedback > .thread,
#outer #main #bookmark_form_placement,
#outer #main #collection_item_form_placement {
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main #feedback,
#outer #main .feedback,
#outer #main #comments_placeholder,
#outer #main #add_comment,
#outer #main #add_comment_placeholder,
#outer #main .comment_form,
#outer #main .commentbox,
#outer #main .odd,
#outer #main .even,
#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main .dynamic .toggled,
#outer #main .toggled form,
#outer #main form.comment,
#outer #main form.new_comment,
#outer #main .comment.form,
#outer #main .inbox .comment {
  clear: both !important;
  background-image: none !important;
  border: none !important;
}

#outer #main ol.thread,
#outer #main ul.thread,
#outer #main .thread,
#outer #main .thread li,
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd,
#outer #main ul.thread li.even,
#outer #main ul.thread li.odd {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  margin: 0 0 0 18px !important;
  padding: 2px 0 0 26px !important;
  box-shadow: inset 3px 0 0 rgba(22, 56, 46, 0.2), inset 4px 0 0 rgba(255, 253, 247, 0.8) !important;
}

#outer #main li.comment,
#outer #main ol.thread li.comment,
#outer #main ul.thread li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment,
#outer #main ol.comment.index > li {
  position: relative !important;
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  min-height: 92px !important;
  margin: 0 0 26px !important;
  padding: 20px 24px 8px 96px !important;
  overflow: visible !important;
  list-style: none !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 28px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #main li.comment:before,
#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment h4.heading.byline,
#outer #main li.comment .byline,
#outer #main div.comment h4.heading {
  clear: none !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.45 !important;
  text-transform: none !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: #1E2A25 !important;
  font-size: 15.5px !important;
  font-weight: 700 !important;
}

#outer #main li.comment .byline a:hover {
  color: #E0432F !important;
  text-decoration: none !important;
  background: transparent !important;
}

#outer #main li.comment .byline .parent,
#outer #main li.comment h4.heading span.parent {
  color: #3F4E47 !important;
  font-size: 13.5px !important;
}

#outer #main li.comment .byline .parent a {
  color: #1E2A25 !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main .comment h4.byline .posted,
#outer #main .comment h4.byline .datetime {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 3px 0 0 !important;
  padding: 0 !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 12.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  text-align: left !important;
  text-transform: none !important;
}

#outer #main li.comment .posted abbr,
#outer #main li.comment .datetime abbr {
  border: none !important;
  text-decoration: none !important;
}

#outer #main li.comment div.icon,
#outer #main div.comment div.icon,
#outer #main .inbox div.icon,
#outer #main ol.comment.index > li div.icon {
  position: absolute !important;
  top: 20px !important;
  left: 22px !important;
  float: none !important;
  display: block !important;
  box-sizing: border-box !important;
  width: 56px !important;
  height: 56px !important;
  margin: 0 !important;
  padding: 5px !important;
  overflow: visible !important;
  background: transparent !important;
  border: none !important;
  border-radius: 50% !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.5), inset -1px -2px 2px -1px rgba(22, 56, 46, 0.14), inset 0 -1px 0 rgba(22, 56, 46, 0.1), 0 0 2.5px rgba(12, 50, 34, 0.13), 0 1px 1px rgba(12, 50, 34, 0.22), 1.5px 3.5px 5px rgba(22, 56, 46, 0.16), 4px 9px 14px -4px rgba(24, 52, 54, 0.2) !important;
}

#outer #main li.comment div.icon a,
#outer #main div.comment div.icon a,
#outer #main .inbox div.icon a {
  display: block !important;
  width: 46px !important;
  height: 46px !important;
  border-radius: 50% !important;
  overflow: hidden !important;
}

#outer #main li.comment div.icon img,
#outer #main div.comment div.icon img,
#outer #main .inbox div.icon img,
#outer #main li.comment div.icon img.icon {
  display: block !important;
  width: 46px !important;
  height: 46px !important;
  max-width: none !important;
  max-height: none !important;
  margin: 0 !important;
  border: none !important;
  border-radius: 50% !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main div.comment blockquote.userstuff {
  margin: 0 0 14px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 16.5px !important;
  font-style: normal !important;
  line-height: 1.65 !important;
}

#outer #main li.comment .userstuff p {
  margin: 0 0 0.75em !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 16.5px !important;
  line-height: 1.65 !important;
}

#outer #main li.comment .userstuff p:last-child {
  margin-bottom: 0 !important;
}

#outer #main li.comment > ul.actions,
#outer #main li.comment ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  clear: both !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li {
  display: block !important;
  float: none !important;
  margin: 0 10px 12px 0 !important;
  padding: 0 !important;
}

#outer #main li.comment ul.actions a,
#outer #main li.comment ul.actions input[type="submit"],
#outer #main li.comment ul.actions button,
#outer #main li.comment ul.actions label,
#outer #main .inbox ul.actions a,
#outer #main .inbox ul.actions label,
#outer #main ol.comment.index ul.actions a,
#outer #main ol.comment.index ul.actions label {
  min-height: 32px !important;
  padding: 0 14px !important;
  font-size: 13px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
}

#outer #main li.comment ul.actions a:hover,
#outer #main li.comment ul.actions label:hover,
#outer #main .inbox ul.actions a:hover,
#outer #main .inbox ul.actions label:hover {
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer #main li.comment ul.actions label input[type="checkbox"],
#outer #main .inbox ul.actions label input[type="checkbox"],
#outer #main ol.comment.index ul.actions label input[type="checkbox"] {
  margin: 0 8px 0 0 !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main .comment .actions .frozen,
#outer #main li.comment .unread,
#outer #main li.comment .replied,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions span.unread,
#outer #main .actions .replied,
#outer #main .actions .frozen,
#outer #main .actions span.defaulted {
  display: inline-flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  min-height: 32px !important;
  margin: 0 !important;
  padding: 0 14px 0 12px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 12.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.2 !important;
  text-transform: none !important;
}

#outer #main .actions span.unread:before,
#outer #main .actions .replied:before,
#outer #main .actions .frozen:before {
  content: "" !important;
  display: block !important;
  width: 7px !important;
  height: 7px !important;
  margin: 0 7px 0 0 !important;
  border-radius: 50% !important;
  background: #E5392A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(229, 57, 42, 0.6), 0 0 13px 2px rgba(229, 57, 42, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .actions .replied:before {
  background: #23A061 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(35, 160, 97, 0.6), 0 0 13px 2px rgba(35, 160, 97, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .actions .frozen:before {
  background: #3568E8 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(53, 104, 232, 0.55), 0 0 13px 2px rgba(53, 104, 232, 0.18) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main li.comment.unread:after,
#outer #main .inbox li.unread:after,
#outer #main li.comment.unreviewed:after {
  content: "" !important;
  position: absolute !important;
  top: 22px !important;
  right: 22px !important;
  display: block !important;
  width: 9px !important;
  height: 9px !important;
  border-radius: 50% !important;
  background: #E5392A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 6px 2px rgba(229, 57, 42, 0.6), 0 0 15px 2px rgba(229, 57, 42, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main li.comment.unreviewed:after {
  background: #E8A90E !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 6px 2px rgba(232, 169, 14, 0.65), 0 0 15px 2px rgba(232, 169, 14, 0.22) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main #comments_placeholder ol.pagination,
#outer #main #comments_placeholder .pagination {
  margin: 0 0 22px !important;
}

#outer #main #comments_placeholder > h3.heading,
#outer #main #comments_placeholder h3.heading:not(.landmark) {
  margin: 0 0 16px !important;
  color: #1E2A25 !important;
  font-size: 20px !important;
  font-weight: 700 !important;
}

#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main #add_comment_placeholder .post.comment,
#outer #main div.comment.form {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 30px 0 34px !important;
  padding: 24px 26px 22px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 30px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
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
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .post.comment legend,
#outer #main form.new_comment legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #main .post.comment h4.heading,
#outer #main .post.comment > form > fieldset > h4.heading,
#outer #main form.new_comment h4.heading {
  display: block !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #3F4E47 !important;
  font-size: 15px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .post.comment h4.heading .byline,
#outer #main form.new_comment h4.heading .byline {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main .post.comment p,
#outer #main .post.comment p.footnote {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .post.comment textarea,
#outer #main .comment_form textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-height: 10em !important;
  margin: 4px 0 0 !important;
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
#outer #main form.new_comment p.submit.actions,
#outer #main .comment_form p.submit {
  display: flex !important;
  flex-wrap: wrap !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
  justify-content: flex-start !important;
}

#outer #main .post.comment p.character_counter,
#outer #main .comment_form p.character_counter,
#outer #main form.new_comment p.character_counter {
  display: block !important;
  clear: both !important;
  margin: 8px 4px 0 !important;
  text-align: right !important;
}

#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form ~ p,
#outer #main .observe_textlength ~ span {
  color: #3F4E47 !important;
}

#outer #main fieldset {
  min-width: 0 !important;
}

#outer #main fieldset,
#outer #main form dl,
#outer #main fieldset fieldset,
#outer #main fieldset dl dl,
#outer #main form dl dt,
#outer #main form dl dd,
#outer #main dd.hideme,
#outer #main .toggled form,
#outer #main .dynamic form,
#outer #main form blockquote.userstuff {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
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
  width: 100% !important;
  max-width: none !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters,
#outer #main form.filters,
#outer #main .dynamic form,
#outer #main form.new_comment,
#outer #main li.blurb form,
#outer #main ul.expandable.secondary form,
#outer #main #chapter_index form,
#outer #main .listbox form,
#outer #main .actions form,
#outer #footer form {
  max-width: 100% !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset,
#outer #main form.search > fieldset,
#outer #main #work-form > fieldset,
#outer #main #bookmark-form fieldset:first-of-type,
#outer #main form.simple > fieldset {
  position: relative !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  margin: 0 0 36px !important;
  padding: 24px 28px 18px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 30px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #main form.post fieldset fieldset,
#outer #main form.verbose fieldset fieldset,
#outer #main form.search fieldset fieldset,
#outer #main #work-form fieldset fieldset {
  margin: 10px 0 14px !important;
  padding: 16px 20px 10px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main fieldset legend,
#outer #main form legend {
  float: left !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 0 16px !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 21px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.3 !important;
  text-transform: none !important;
}

#outer #main fieldset > legend ~ *,
#outer #main form legend ~ * {
  clear: both !important;
}

#outer #main fieldset fieldset legend {
  margin: 0 0 10px !important;
  color: #3F4E47 !important;
  font-size: 14px !important;
  font-weight: 700 !important;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link,
#outer #main fieldset legend .action:visited {
  min-height: 30px !important;
  margin-left: 12px !important;
  padding: 0 12px !important;
  font-size: 12.5px !important;
  vertical-align: middle !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  margin: 4px 0 !important;
  padding: 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dt {
  flex: 0 0 200px !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  margin: 0 24px 0 0 !important;
  padding: 11px 0 6px !important;
  text-align: left !important;
  overflow-wrap: normal !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dd {
  flex: 1 1 70% !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 0 16px !important;
  padding: 0 !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.4 !important;
  text-transform: none !important;
}

#outer #main form dl dd label,
#outer #main form dl dd li,
#outer #main form dl dd p,
#outer #main form dl dd span {
  color: #1E2A25 !important;
}

#outer #main .post .meta dd ul li,
#outer #main dd.warning ul li,
#outer #main dd.category ul li,
#outer #main dd.permissions ul li,
#outer #main dd fieldset ul li,
#outer #main form dd > ul:not(.autocomplete) > li {
  display: flex !important;
  align-items: center !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
}

#outer #main form dd > ul:not(.autocomplete) {
  margin: 6px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main fieldset .submit,
#outer #main fieldset p.submit,
#outer #main p.submit.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 14px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main p.submit.actions > input,
#outer #main p.submit.actions > button,
#outer #main p.submit.actions > a {
  margin: 0 12px 12px 0 !important;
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
#outer #main .navigation select,
#outer #main .actions select,
#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  min-height: 44px !important;
  margin: 0 !important;
  padding: 10px 16px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 16px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 15px !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  transition: box-shadow 0.32s ease !important;
}

#outer #main textarea {
  min-height: 8em !important;
  padding: 16px 18px !important;
  border-radius: 22px !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 16.5px !important;
  line-height: 1.65 !important;
  resize: vertical !important;
}

#outer #main input::placeholder,
#outer #main textarea::placeholder {
  color: #45544D !important;
  opacity: 1 !important;
}

#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus {
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), 0 0 0 3px rgba(224, 67, 47, 0.16) !important;
  outline: none !important;
}

#outer #main input[type="text"]:focus-visible,
#outer #main textarea:focus-visible,
#outer #main select:focus-visible {
  outline: 2px solid #E0432F !important;
  outline-offset: 2px !important;
}

#outer #main form dd > input[type="text"]:not(.number),
#outer #main form dd > input[type="email"],
#outer #main form dd > input[type="url"],
#outer #main form dd > input[type="password"],
#outer #main form dd > textarea,
#outer #main form dd > select,
#outer #main form dd > p > input[type="text"],
#outer #main form dd > p > textarea {
  width: 100% !important;
}

#outer #main input.number,
#outer #main form dd > input.number {
  width: 5em !important;
}

#outer #main select,
#outer #main .filters select,
#outer #main #work-filters select,
#outer #main #bookmark-filters select,
#outer #main select#work_search_sort_column,
#outer #main select#bookmark_search_sort_column,
#outer #main #chapter_index select,
#outer #main select#selected_id,
#outer #main .actions .expandable select,
#outer #main ul.expandable.secondary select,
#outer #main li.chapter ul select {
  appearance: none !important;
  max-width: 100% !important;
  padding: 10px 42px 10px 16px !important;
  background-color: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(45deg, transparent 50%, #3F4E47 50%), linear-gradient(135deg, #3F4E47 50%, transparent 50%) !important;
  background-position: right 22px top 50%, right 17px top 50% !important;
  background-size: 5px 5px, 5px 5px !important;
  background-repeat: no-repeat !important;
  cursor: pointer !important;
}

#outer #main select:focus,
#outer #main .filters select:focus,
#outer #main #chapter_index select:focus,
#outer #main select#selected_id:focus {
  background-color: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(45deg, transparent 50%, #E0432F 50%), linear-gradient(135deg, #E0432F 50%, transparent 50%) !important;
}

#outer #main #chapter_index select,
#outer #main select#selected_id,
#outer #main .actions .expandable select,
#outer #main ul.expandable.secondary select,
#outer #main li.chapter ul select {
  display: block !important;
  width: 100% !important;
  min-width: 0 !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #DCE4DF !important;
  color: #1E2A25 !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked:after,
#outer #main input[type="radio"]:checked:after,
#outer #main input[type="checkbox"]:after,
#outer #main input[type="radio"]:after {
  content: none !important;
}

#outer #main input[type="file"] {
  padding: 8px 12px !important;
  border-radius: 999px !important;
  cursor: pointer !important;
}

#outer #main input[type="file"]::file-selector-button {
  appearance: none !important;
  margin: 0 14px 0 0 !important;
  padding: 7px 16px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  font-weight: 700 !important;
  cursor: pointer !important;
}

#outer #main input[type="file"]::file-selector-button:hover {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required,
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading) label,
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label.required,
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) span.required {
  color: #1E2A25 !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete {
  color: #1E2A25 !important;
  font-weight: 500 !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  position: relative !important;
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0 0 18px !important;
  padding: 9px 16px 9px 34px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
}

#outer #main p.required.notice:before,
#outer #main p.notice.required:before {
  content: "" !important;
  position: absolute !important;
  top: 50% !important;
  left: 15px !important;
  width: 8px !important;
  height: 8px !important;
  margin: -4px 0 0 !important;
  border-radius: 50% !important;
  background: #E5392A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(229, 57, 42, 0.6), 0 0 13px 2px rgba(229, 57, 42, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main form p.note,
#outer #main form p.footnote,
#outer #main form p.important.footnote,
#outer #main form .rtf-html-instructions,
#outer #main p.character_counter,
#outer #main .character_counter,
#outer #main .character_counter .value,
#outer #main form dd p.informational,
#outer #main p.footnote {
  background: transparent !important;
  border: none !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  font-style: normal !important;
  font-weight: 500 !important;
  line-height: 1.55 !important;
}

#outer #main p.character_counter {
  margin: 8px 4px 4px !important;
  padding: 0 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-align: right !important;
}

#outer #main .character_counter .value {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main form p.footnote a,
#outer #main form p.note a {
  color: #1E2A25 !important;
  font-weight: 500 !important;
}

#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error,
#outer #main dd.required span.error,
#outer #main .LV_invalid {
  color: #1E2A25 !important;
  background: transparent !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), 0 0 0 2px #E0432F !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer span.LV_validation_message,
#outer .LV_validation_message.LV_valid,
#outer #main .LV_validation_message.LV_valid,
#outer .LV_valid {
  display: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer .LV_validation_message.LV_invalid,
#outer #main .LV_validation_message.LV_invalid {
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 10px 0 0 !important;
  padding: 9px 16px 9px 34px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 16px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  font-weight: 700 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.45 !important;
  text-align: left !important;
  text-transform: none !important;
}

#outer .LV_validation_message:after,
#outer #main .LV_validation_message:after {
  content: none !important;
  display: none !important;
}

#outer .LV_validation_message.LV_invalid:before,
#outer #main .LV_validation_message.LV_invalid:before {
  content: "" !important;
  position: absolute !important;
  top: 15px !important;
  left: 15px !important;
  display: block !important;
  width: 8px !important;
  height: 8px !important;
  border-radius: 50% !important;
  background: #E5392A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(229, 57, 42, 0.6), 0 0 13px 2px rgba(229, 57, 42, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer .LV_validation_message:empty {
  display: none !important;
}

#outer #main ul.autocomplete {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .autocomplete li.added,
#outer #main .autocomplete li.added.tag,
#outer #main li.added.tag {
  display: inline-flex !important;
  align-items: center !important;
  float: none !important;
  margin: 0 8px 10px 0 !important;
  padding: 6px 8px 6px 14px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.3 !important;
}

#outer #main .autocomplete li.added .delete,
#outer #main .autocomplete li.added span.delete {
  display: inline-flex !important;
  margin: 0 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .autocomplete li.added .delete a,
#outer #main .autocomplete li.added span.delete a {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  width: 22px !important;
  height: 22px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-radius: 50% !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #1E2A25 !important;
  font-size: 13px !important;
  font-weight: 700 !important;
  line-height: 1 !important;
  text-decoration: none !important;
}

#outer #main .autocomplete li.input {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .autocomplete input,
#outer #main .autocomplete li.input input {
  width: 100% !important;
  min-width: 10em !important;
}

#outer .autocomplete .dropdown,
#outer .autocomplete div.dropdown,
#outer div.autocomplete.dropdown,
#outer #main .autocomplete .dropdown,
#outer #main div.autocomplete.dropdown {
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 8px 0 0 !important;
  padding: 8px !important;
  overflow: hidden !important;
  z-index: 70 !important;
  background: #DCE4DF !important;
  background-image: linear-gradient(175deg, rgba(255, 253, 247, 0.35), rgba(255, 253, 247, 0) 140px) !important;
  border: none !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.9), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.55), inset -1.5px -3px 5px -2px rgba(22, 56, 46, 0.12), inset 0 -1px 0 rgba(22, 56, 46, 0.1), 0 0 0 0.5px rgba(22, 56, 46, 0.16), 3px 7px 10px -2px rgba(22, 56, 46, 0.12), 9px 20px 32px -4px rgba(22, 56, 46, 0.16), 22px 50px 80px -16px rgba(24, 52, 54, 0.34) !important;
}

#outer .autocomplete .dropdown ul,
#outer .autocomplete div.dropdown ul,
#outer .autocomplete.dropdown ul,
#outer div.autocomplete.dropdown ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
  color: #1E2A25 !important;
}

#outer .autocomplete .dropdown ul li,
#outer .autocomplete div.dropdown ul li.odd,
#outer .autocomplete div.dropdown ul li.even,
#outer .autocomplete.dropdown ul li,
#outer div.autocomplete.dropdown ul li,
#outer div.autocomplete.dropdown ul li.odd,
#outer div.autocomplete.dropdown ul li.even {
  display: block !important;
  margin: 0 !important;
  padding: 9px 14px !important;
  background: transparent !important;
  border-radius: 13px !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.35 !important;
  text-transform: none !important;
  cursor: pointer !important;
}

#outer .autocomplete .dropdown ul li:hover,
#outer .autocomplete .dropdown ul li.selected,
#outer .autocomplete div.dropdown li.selected,
#outer .autocomplete.dropdown ul li:hover,
#outer .autocomplete.dropdown ul li.selected,
#outer div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown ul li.selected {
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #1E2A25 !important;
}

#outer .autocomplete .dropdown p.notice,
#outer .autocomplete div.dropdown .notice,
#outer .autocomplete.dropdown p.notice,
#outer .autocomplete .notice {
  margin: 0 !important;
  padding: 8px 14px !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
}

#outer #main .tox-tinymce,
#outer #main .tox.tox-tinymce {
  overflow: hidden !important;
  border: none !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main .tox .tox-toolbar,
#outer #main .tox .tox-toolbar__overflow,
#outer #main .tox .tox-toolbar__primary,
#outer #main .tox .tox-toolbar-overlord,
#outer #main .tox .tox-menubar,
#outer #main .tox .tox-statusbar,
#outer #main .tox .tox-editor-header,
#outer #main .tox:not([dir="rtl"]) {
  background: #DCE4DF !important;
  background-image: none !important;
  border-color: rgba(22, 56, 46, 0.2) !important;
}

#outer #main .tox .tox-edit-area,
#outer #main .tox .tox-toolbar__group {
  border-color: rgba(22, 56, 46, 0.2) !important;
}

#outer #main .tox .tox-tbtn,
#outer #main .tox button.tox-tbtn {
  display: inline-flex !important;
  width: 34px !important;
  height: 34px !important;
  min-height: 0 !important;
  margin: 3px 2px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-radius: 11px !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #1E2A25 !important;
}

#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus,
#outer #main .tox button.tox-tbtn:hover {
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  color: #1E2A25 !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover,
#outer #main .tox .tox-tbtn:active,
#outer #main .tox button.tox-tbtn--enabled {
  background: transparent !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #main .tox .tox-tbtn--enabled svg,
#outer #main .tox .tox-tbtn--enabled:hover svg,
#outer #main .tox .tox-tbtn:active svg {
  fill: #1E2A25 !important;
}

#outer #main .tox .tox-tbtn--disabled svg,
#outer #main .tox .tox-tbtn--disabled:hover svg,
#outer #main .tox .tox-tbtn__select-chevron svg,
#outer #main .tox .tox-statusbar__resize-handle svg {
  fill: #3F4E47 !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: #3F4E47 !important;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar,
#outer .mce-edit-area {
  background: #DCE4DF !important;
  background-image: none !important;
  border-color: rgba(22, 56, 46, 0.2) !important;
}

#outer .mce-btn button,
#outer .mce-btn:hover,
#outer .mce-menubtn button {
  background: transparent !important;
  border: none !important;
  color: #1E2A25 !important;
}

#outer #main ul.rtf-html-switch,
#outer #main .rtf-html-switch {
  margin: 0 0 12px !important;
}

#outer #main.filtered,
#outer #inner > #main.filtered {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
  column-gap: 34px !important;
}

#outer #main.filtered > * {
  flex: 0 0 100% !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index {
  flex: 3 1 520px !important;
  float: none !important;
  width: auto !important;
}

#outer #main.filtered > form.filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters {
  flex: 1 1 250px !important;
  float: none !important;
  width: auto !important;
  max-width: 100% !important;
  margin-left: 0 !important;
}

#outer #main.filtered > .landmark,
#outer #main.filtered > h3.landmark,
#outer #main.filtered > h4.landmark {
  flex: 0 0 auto !important;
}

#outer #main.filtered .filters,
#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin-top: 0 !important;
  margin-bottom: 34px !important;
  padding: 22px 22px 16px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 30px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
  color: #1E2A25 !important;
}

#outer #main .filters #work-filters,
#outer #main .filters #bookmark-filters,
#outer #main .filters form,
#outer #main.filtered .filters form {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters h3,
#outer #main .filters h4,
#outer #main .filters h5,
#outer #main .filters p,
#outer #main .filters li,
#outer #main .filters ul,
#outer #main .filters a,
#outer #main #work-filters dt,
#outer #main #work-filters dd,
#outer #main #work-filters h3,
#outer #main #work-filters h4,
#outer #main #work-filters p,
#outer #main #work-filters li,
#outer #main #work-filters ul,
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd,
#outer #main #bookmark-filters h3,
#outer #main #bookmark-filters h4,
#outer #main #bookmark-filters p,
#outer #main #bookmark-filters li,
#outer #main #bookmark-filters ul {
  background-color: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #1E2A25 !important;
}

#outer #main .filters fieldset,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  float: none !important;
  width: auto !important;
  margin: 0 0 14px !important;
  padding: 0 !important;
  color: #1E2A25 !important;
  font-size: 18px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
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
  max-width: 100% !important;
  margin-left: 0 !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
  text-align: left !important;
}

#outer #main .filters dt.heading,
#outer #main #work-filters dt.heading,
#outer #main #bookmark-filters dt.heading {
  margin: 22px 0 10px !important;
  padding: 0 !important;
  color: #1E2A25 !important;
  font-size: 15px !important;
  font-weight: 700 !important;
}

#outer #main .filters dt.heading h4.heading,
#outer #main #work-filters dt.heading h4.heading,
#outer #main #bookmark-filters dt.heading h4.heading,
#outer #main .filters dt.heading h3.heading {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  font-size: 15px !important;
}

#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main .filters dt.filter-toggle > button,
#outer #main .filters dt.filter-toggle > a,
#outer #main #work-filters dt.filter-toggle > button,
#outer #main #bookmark-filters dt.filter-toggle > button {
  appearance: none !important;
  display: flex !important;
  align-items: center !important;
  justify-content: space-between !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-height: 40px !important;
  margin: 0 !important;
  padding: 0 16px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-align: left !important;
  text-transform: none !important;
  cursor: pointer !important;
}

#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle,
#outer #main #bookmark-filters dt.filter-toggle {
  margin: 0 0 12px !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
}

#outer #main .filters dt.filter-toggle:after,
#outer #main .filters dt.expanded:after,
#outer #main .filters dd.expanded:after {
  content: none !important;
}

#outer #main .filters .expander:after,
#outer #main .filters dt.filter-toggle > button:after {
  content: "+" !important;
  margin: 0 0 0 10px !important;
  color: #3F4E47 !important;
  font-size: 16px !important;
  font-weight: 700 !important;
}

#outer #main .filters button.expanded:after,
#outer #main .filters a.expanded:after,
#outer #main .filters .expander[aria-expanded="true"]:after,
#outer #main .filters dt.filter-toggle.expanded > button:after {
  content: "\2013" !important;
}

#outer #main .filters .expander:hover,
#outer #main .filters dt.filter-toggle > button:hover {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer #main .filters button.expanded,
#outer #main .filters a.expanded,
#outer #main .filters .expander[aria-expanded="true"],
#outer #main .filters dt.filter-toggle.expanded > button {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main .filters dd.expandable,
#outer #main #work-filters dd.expandable,
#outer #main #bookmark-filters dd.expandable {
  margin: 0 0 14px !important;
  padding: 12px 14px 6px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main .filters dd.expandable ul,
#outer #main #work-filters dd.expandable ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .filters dd.expandable li,
#outer #main #work-filters dd.expandable li {
  margin: 0 0 9px !important;
  font-size: 13px !important;
  line-height: 1.35 !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label,
#outer #main #work-filters label,
#outer #main #bookmark-filters label {
  display: inline-flex !important;
  align-items: center !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
}

#outer #main .filters input[type="radio"],
#outer #main .filters input[type="checkbox"],
#outer #main #inbox-filters input[type="radio"],
#outer #main #inbox-filters input[type="checkbox"] {
  position: relative !important;
  width: 20px !important;
  height: 20px !important;
  min-width: 20px !important;
  min-height: 20px !important;
  max-width: 20px !important;
  max-height: 20px !important;
  margin: 0 10px 0 0 !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
}

#outer #main .filters .indicator,
#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count,
#outer #main .count,
#outer #main span.count {
  color: #3F4E47 !important;
  font-size: 12.5px !important;
}

#outer #main .filters a,
#outer #main .filters a:link,
#outer #main .filters a:visited,
#outer #main #work-filters a,
#outer #main #bookmark-filters a,
#outer #main #inbox-filters a {
  color: #1E2A25 !important;
}

#outer #main .filters a:hover,
#outer #main #work-filters a:hover,
#outer #main #bookmark-filters a:hover {
  color: #1E2A25 !important;
  background: transparent !important;
}

#outer #main .filters dt.autocomplete.search label,
#outer #main .filters dt.search label,
#outer #main .filters dt.sort label,
#outer #main .filters dt.language label,
#outer #main .filters dl.range dt label,
#outer #main .filters dl dt label,
#outer #main #work-filters dl dt label,
#outer #main #bookmark-filters dl dt label {
  display: block !important;
  margin: 14px 0 8px !important;
  color: #1E2A25 !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
}

#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters input[type="text"],
#outer #main .filters select {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  min-height: 42px !important;
  font-size: 14px !important;
}

#outer #main .filters dl.range,
#outer #main #work-filters dl.range {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: space-between !important;
}

#outer #main .filters dl.range dt,
#outer #main .filters dl.range dd {
  display: block !important;
  flex: 0 0 46% !important;
  width: auto !important;
  margin: 0 !important;
}

#outer #main .filters dl.range dt {
  order: 0 !important;
}

#outer #main .filters .submit.actions,
#outer #main #work-filters .submit.actions,
#outer #main .filters dd.submit {
  margin: 6px 0 16px !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main .filters dd.submit.actions input[type="submit"],
#outer #main #work-filters dd.submit input[type="submit"],
#outer #main .filters input[type="submit"] {
  display: flex !important;
  width: 100% !important;
  margin: 0 !important;
}

#outer #main .filters p.footnote,
#outer #main #work-filters p.footnote {
  margin: 4px 0 6px !important;
  text-align: center !important;
}

#outer #main .filters p.footnote a,
#outer #main #work-filters p.footnote a {
  color: #1E2A25 !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
}

#outer #main #inbox-filters,
#outer #main .inbox .filters,
#outer #main form#inbox-filters {
  margin: 0 0 28px !important;
  padding: 16px 20px 6px !important;
  border-radius: 26px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #main #inbox-filters dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
}

#outer #main #inbox-filters dt,
#outer #main #inbox-filters dd {
  margin: 0 14px 10px 0 !important;
}

#outer #main #inbox-filters dd ul {
  display: flex !important;
  flex-wrap: wrap !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #inbox-filters dd li {
  margin: 0 14px 0 0 !important;
}

#outer #main fieldset.actions,
#outer #main form.inbox fieldset.actions {
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 10px 0 26px !important;
  padding: 16px 20px 6px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 26px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main fieldset.actions ul li,
#outer #main form.inbox fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 12px 10px 0 !important;
  padding: 0 !important;
}

#outer #main fieldset.actions legend,
#outer #main form.inbox fieldset.actions legend {
  margin: 0 0 10px !important;
  padding: 0 !important;
  color: #3F4E47 !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
}

#outer #main fieldset.actions ul li input[type="submit"],
#outer #main fieldset.actions ul li button {
  min-height: 38px !important;
  padding: 0 17px !important;
  background-color: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-size: 14px !important;
  font-weight: 500 !important;
}

#outer #main fieldset.actions ul li input[type="submit"]:hover,
#outer #main fieldset.actions ul li button:hover {
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  color: #1E2A25 !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer #main div.comment,
#outer #main .inbox li {
  overflow: visible !important;
}

#outer #main table,
#outer #main table.index {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 0 34px !important;
  background: transparent !important;
  border: none !important;
  border-collapse: separate !important;
  border-spacing: 0 !important;
  color: #1E2A25 !important;
}

#outer #main caption {
  padding: 0 4px 12px !important;
  color: #3F4E47 !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-align: left !important;
  text-transform: none !important;
}

#outer #main thead,
#outer #main tfoot {
  border: none !important;
}

#outer #main th,
#outer #main thead td {
  padding: 12px 14px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(22, 56, 46, 0.2) !important;
  box-shadow: 0 1px 0 rgba(255, 253, 247, 0.8) !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
  font-weight: 700 !important;
  letter-spacing: 0.01em !important;
  text-align: left !important;
  text-transform: none !important;
}

#outer #main td {
  padding: 12px 14px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(22, 56, 46, 0.2) !important;
  box-shadow: 0 1px 0 rgba(255, 253, 247, 0.8) !important;
  font-size: 14px !important;
}

#outer .flash,
#outer #main .notice,
#outer #main .caution,
#outer #main p.error,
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
#outer .system.messages {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 0 0 26px !important;
  padding: 15px 22px 15px 46px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14.5px !important;
  line-height: 1.6 !important;
}

#outer .flash:before,
#outer #main .notice:before,
#outer #main .caution:before,
#outer #main div.error:before,
#outer #main p.error:before,
#outer #main .comment_notice:before,
#outer #main .kudos_notice:before,
#outer #main .comment_error:before,
#outer #main .kudos_error:before,
#outer .system.messages:before {
  content: "" !important;
  position: absolute !important;
  top: 22px !important;
  left: 21px !important;
  display: block !important;
  width: 9px !important;
  height: 9px !important;
  border-radius: 50% !important;
  background: #23A061 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 5px 2px rgba(35, 160, 97, 0.6), 0 0 14px 2px rgba(35, 160, 97, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .caution:before,
#outer #main .flash.caution:before {
  background: #E8A90E !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 5px 2px rgba(232, 169, 14, 0.65), 0 0 14px 2px rgba(232, 169, 14, 0.22) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer .flash.error,
#outer .flash.alert,
#outer #main p.error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main .alert.flash {
  color: #1E2A25 !important;
}

#outer .flash.error:before,
#outer .flash.alert:before,
#outer #main p.error:before,
#outer #main .comment_error:before,
#outer #main .kudos_error:before,
#outer #main div.error:before,
#outer #main .alert.flash:before {
  background: #E5392A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 5px 2px rgba(229, 57, 42, 0.6), 0 0 14px 2px rgba(229, 57, 42, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .error h3,
#outer #main .error h4,
#outer .flash.error h3 {
  margin: 0 0 6px !important;
  color: #1E2A25 !important;
  font-size: 15px !important;
  font-weight: 700 !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #1E2A25 !important;
  font-weight: 700 !important;
  text-decoration: underline !important;
  text-underline-offset: 3px !important;
}

#outer #main .error ul,
#outer #main .error li,
#outer .flash ul,
#outer .flash li {
  background: transparent !important;
  border: none !important;
  color: inherit !important;
}

#outer #main .error ul,
#outer .flash ul {
  margin: 4px 0 0 !important;
  padding: 0 0 0 18px !important;
}

#outer .flash:empty,
#outer #main .notice:empty,
#outer #main .caution:empty,
#outer #main div.error:empty,
#outer #main p.error:empty {
  display: none !important;
  padding: 0 !important;
  box-shadow: none !important;
}

#outer #main li.blurb p.notice,
#outer #main li.comment p.notice,
#outer #main .blurb .notice {
  display: block !important;
  margin: 14px 0 0 !important;
  padding: 10px 16px 10px 36px !important;
  border-radius: 16px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  font-size: 13.5px !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main li.blurb p.notice:before,
#outer #main li.comment p.notice:before,
#outer #main .blurb .notice:before {
  top: 16px !important;
  left: 16px !important;
  width: 8px !important;
  height: 8px !important;
  background: #E8A90E !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(232, 169, 14, 0.65), 0 0 13px 2px rgba(232, 169, 14, 0.22) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main ul.notes {
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 18px 0 !important;
  padding: 16px 22px 16px 24px !important;
  list-style: none !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #1E2A25 !important;
}

#outer #main ul.notes li {
  margin: 0 0 6px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #1E2A25 !important;
  font-size: 14px !important;
  line-height: 1.65 !important;
}

#outer #main ul.notes li a,
#outer #main ul.notes li a:link,
#outer #main ul.notes li a:visited {
  color: #1E2A25 !important;
  font-weight: 700 !important;
  text-decoration: underline !important;
  text-underline-offset: 3px !important;
}

#outer #main ul.notes li a img,
#outer #main ul.notes img.icon {
  border: none !important;
  vertical-align: middle !important;
}

#modal-bg,
div#modal-bg {
  background: rgba(30, 42, 37, 0.45) !important;
}

#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#tos_prompt {
  box-sizing: border-box !important;
  padding: 26px 28px !important;
  background: #DCE4DF !important;
  background-image: linear-gradient(175deg, rgba(255, 253, 247, 0.35), rgba(255, 253, 247, 0) 140px) !important;
  border: none !important;
  border-radius: 32px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.9), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.55), inset -1.5px -3px 5px -2px rgba(22, 56, 46, 0.12), inset 0 -1px 0 rgba(22, 56, 46, 0.1), 0 0 0 0.5px rgba(22, 56, 46, 0.2), 5px 11px 16px -3px rgba(22, 56, 46, 0.14), 14px 32px 50px -6px rgba(22, 56, 46, 0.18), 32px 74px 120px -24px rgba(24, 52, 54, 0.45) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
}

#modal .content,
#outer #tos_prompt .content {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
}

#modal .heading,
#modal h2,
#modal h3,
#outer #tos_prompt .heading,
#tos_prompt .heading {
  margin: 0 0 14px !important;
  padding: 0 !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 21px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#modal .userstuff,
#modal p,
#modal li {
  color: #1E2A25 !important;
  font-size: 15px !important;
  line-height: 1.65 !important;
}

#outer #tos_prompt a,
#modal a {
  color: #1E2A25 !important;
  font-weight: 500 !important;
  text-decoration: underline !important;
  text-underline-offset: 3px !important;
}

#modal .footer,
#modal div.footer {
  margin: 18px 0 0 !important;
  padding: 14px 0 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: 0 -1px 0 rgba(22, 56, 46, 0.2), 0 -2px 0 rgba(255, 253, 247, 0.8) !important;
}

#modal .action,
#modal a.action,
#modal .actions a,
#modal a.modal-closer,
#modal .modal-closer,
#outer #tos_prompt .actions a,
#outer #tos_prompt input[type="submit"],
#outer #tos_prompt button {
  appearance: none !important;
  display: inline-flex !important;
  align-items: center !important;
  min-height: 38px !important;
  margin: 0 10px 0 0 !important;
  padding: 0 17px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#outer #tos_prompt input[type="submit"],
#outer #tos_prompt button[type="submit"] {
  background-color: transparent !important;
  background-image: radial-gradient(circle at 7px 7px, #FFE3D8 0, #F2694F 1.2px, #E0432F 2.6px, rgba(150, 30, 15, 0.7) 3.2px, rgba(224, 67, 47, 0.28) 3.8px, rgba(224, 67, 47, 0) 7px), radial-gradient(circle at 7px 7px, rgba(0, 0, 0, 0) 3.6px, rgba(255, 253, 247, 0.7) 4.1px, rgba(255, 253, 247, 0) 4.8px), radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  color: #1E2A25 !important;
  font-weight: 700 !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
  background-size: 14px 14px, 14px 14px, 100% 100%, 100% 100% !important;
  background-position: left 13px center, left 13px top 50%, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  padding-left: 36px !important;
}

#outer #main span.symbol.question,
#outer #main .symbol.question > span.symbol,
#outer #main a.help.symbol.question {
  background-image: none !important;
  border: none !important;
  text-decoration: none !important;
}

#outer #main span.symbol.question,
#outer #main a.help.symbol.question {
  display: inline-flex !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  vertical-align: middle !important;
}

#outer #main span.symbol.question > span {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: 20px !important;
  height: 20px !important;
  margin: 0 0 0 4px !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 50% !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 11.5px !important;
  font-weight: 700 !important;
  line-height: 1 !important;
}

#outer #main a.help:hover span.symbol.question > span,
#outer #main a.question:hover span.symbol > span {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer .symbol img,
#outer span.question img,
#outer .symbol.question a img {
  filter: grayscale(1) !important;
  opacity: 0.6 !important;
}

#outer #main img[src*="lockblue"],
#outer #main img[alt="(Restricted)"] {
  filter: grayscale(1) !important;
  opacity: 0.55 !important;
}

#outer #main .autocomplete .notice,
#outer #main .autocomplete p.notice,
#outer #main .dropdown .notice {
  margin: 0 !important;
  padding: 8px 14px !important;
  background: transparent !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
}

#outer #main .autocomplete .notice:before,
#outer #main .dropdown .notice:before {
  content: none !important;
  display: none !important;
}

#outer #main.stats-index > h3.heading:not(.landmark),
#outer #main.stats-index > h4.heading:not(.landmark),
#outer #main.stats-index > form h3.heading,
#outer #main.stats-index legend,
#outer #main.stats-index .sorting .heading {
  margin: 26px 4px 12px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #3F4E47 !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main.stats-index > form,
#outer #main.stats-index > p {
  margin: 0 0 18px !important;
}

#outer #main.stats-index dl.statistics,
#outer #main dl.statistics.meta,
#outer #main.stats-index div.wrapper > dl.statistics.meta {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 0 34px !important;
  padding: 10px 26px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 28px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dt.kudos,
#outer #main dl.statistics.meta > dt {
  flex: 1 1 55% !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 14px 12px 14px 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: inset 0 -1px 0 rgba(255, 253, 247, 0.75), inset 0 -2px 0 rgba(22, 56, 46, 0.16) !important;
  color: #3F4E47 !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.3 !important;
  text-align: left !important;
  text-transform: none !important;
}

#outer #main.stats-index dl.statistics dd,
#outer #main.stats-index dl.statistics dd.kudos,
#outer #main dl.statistics.meta > dd {
  flex: 1 1 40% !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 10px 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: inset 0 -1px 0 rgba(255, 253, 247, 0.75), inset 0 -2px 0 rgba(22, 56, 46, 0.16) !important;
  color: #1E2A25 !important;
  font-size: 24px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.2 !important;
  text-align: right !important;
}

#outer #main.stats-index dl.statistics dd.kudos {
  color: #1E2A25 !important;
}

#outer #main.stats-index dl.statistics dt:nth-last-of-type(1),
#outer #main.stats-index dl.statistics dd:nth-last-of-type(1) {
  box-shadow: none !important;
}

#outer #main.stats-index dl.statistics.meta dt:after,
#outer #main.stats-index dl.statistics.meta dd:after,
#outer #main.stats-index dl.statistics.meta dd:before {
  content: none !important;
}

#outer #stat_chart,
#outer #main #stat_chart,
#outer #main.stats-index #stat_chart {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 10px 0 40px !important;
  padding: 18px !important;
  overflow: hidden !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 28px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #main #stat_chart svg,
#outer #main.stats-index #stat_chart svg {
  max-width: 100% !important;
  height: auto !important;
}

#outer #stat_chart svg rect[fill="#993333"],
#outer #main #stat_chart svg rect[fill="#993333"] {
  fill: #E0432F !important;
}

#outer #stat_chart svg g rect:not([fill="#993333"]):not([fill="#ffffff"]),
#outer #main #stat_chart svg g rect:not([fill="#993333"]):not([fill="#ffffff"]) {
  fill: rgba(22, 56, 46, 0.2) !important;
}

#outer #stat_chart svg text,
#outer #main #stat_chart svg text {
  fill: #3F4E47 !important;
}

#outer #stat_chart svg > rect,
#outer #main #stat_chart svg > rect,
#outer #stat_chart svg rect[fill="#ffffff"],
#outer #stat_chart svg rect[fill="#FFFFFF"],
#outer #stat_chart svg rect[fill="#fff"],
#outer #stat_chart svg rect[fill="white"],
#outer #stat_chart svg rect[fill="none"] {
  display: none !important;
}

#outer #main.stats-index .index,
#outer #main.stats-index ul.statistics,
#outer #main.stats-index ul {
  list-style: none !important;
  background-color: transparent !important;
  border: none !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom,
#outer #main.stats-index ul.statistics.index > li.listbox,
#outer #main ul.statistics.index > li.fandom.listbox,
#outer #main .statistics.index > li.fandom.listbox {
  margin: 0 0 30px !important;
}

#outer #main.stats-index li.fandom ul.index > li,
#outer #main.stats-index .listbox ul.index > li {
  margin: 0 !important;
  padding: 12px 2px !important;
  box-shadow: inset 0 -1px 0 rgba(255, 253, 247, 0.75), inset 0 -2px 0 rgba(22, 56, 46, 0.16) !important;
  font-size: 15px !important;
}

#outer #main.stats-index li.fandom ul.index > li:last-child,
#outer #main.stats-index .listbox ul.index > li:last-child {
  box-shadow: none !important;
}

#outer #main.stats-index .index li > dl:not(.stats) {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index .index li > dl:not(.stats) > dt {
  flex: 1 1 260px !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 18px 6px 0 !important;
  padding: 0 !important;
  border: none !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
}

#outer #main.stats-index li.fandom ul.index > li > dl > dt a,
#outer #main.stats-index .index li > dl > dt a {
  color: #1E2A25 !important;
  font-size: 15px !important;
  font-weight: 700 !important;
}

#outer #main.stats-index .index li > dl:not(.stats) > dd {
  flex: 0 1 auto !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main.stats-index dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main.stats-index dl.stats dt,
#outer #main.stats-index .index dl.stats dt {
  display: block !important;
  float: none !important;
  margin: 0 5px 0 0 !important;
  padding: 0 !important;
  border: none !important;
  color: #3F4E47 !important;
  font-size: 12.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index .index dl.stats dd {
  display: block !important;
  float: none !important;
  margin: 0 16px 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #1E2A25 !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
}

#outer #main.stats-index li.fandom ul.index .heading,
#outer #main.stats-index li.listbox ul.index .heading {
  border: none !important;
}

#outer #main.subscriptions-index > ul.navigation.actions {
  margin-bottom: 0 !important;
  padding-bottom: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 22px 0 0 !important;
  padding: 10px 26px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 30px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #main.subscriptions-index dl.subscription.index dt,
#outer #main.subscriptions-index dl.subscription.index dd {
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  margin: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: inset 0 -1px 0 rgba(255, 253, 247, 0.75), inset 0 -2px 0 rgba(22, 56, 46, 0.16) !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  flex: 1 1 60% !important;
  display: block !important;
  align-self: stretch !important;
  padding: 24px 16px 22px 0 !important;
  color: #3F4E47 !important;
  font-size: 14px !important;
  line-height: 1.5 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  flex: 0 0 auto !important;
  position: relative !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  padding: 18px 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt:nth-last-of-type(1),
#outer #main.subscriptions-index dl.subscription.index dd:nth-last-of-type(1) {
  box-shadow: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dd:after {
  content: "Unsubscribe" !important;
  display: inline-flex !important;
  align-items: center !important;
  min-height: 36px !important;
  padding: 0 16px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
  font-weight: 500 !important;
  white-space: nowrap !important;
}

#outer #main.subscriptions-index dl.subscription.index dd:hover:after,
#outer #main.subscriptions-index dl.subscription.index dd:focus-within:after {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer #main.subscriptions-index dl.subscription.index dd:active:after {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  margin: 0 !important;
  color: #1E2A25 !important;
  font-size: 16px !important;
  font-weight: 700 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #1E2A25 !important;
  font-size: 14px !important;
  font-weight: 700 !important;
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
  border: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"],
#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"]:hover,
#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"]:focus {
  position: absolute !important;
  top: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  left: 0 !important;
  z-index: 2 !important;
  width: 100% !important;
  height: 100% !important;
  min-height: 0 !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  opacity: 0 !important;
  cursor: pointer !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  font-size: 0 !important;
}

#outer #main.works-navigate ol.chapter.index {
  margin: 4px 0 0 !important;
  padding: 10px !important;
  list-style: none !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 30px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  margin: 0 !important;
  padding: 13px 18px !important;
  background: transparent !important;
  border: none !important;
  border-radius: 20px !important;
}

#outer #main.works-navigate ol.chapter.index li:hover {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  margin: 0 12px 0 0 !important;
  color: #1E2A25 !important;
  font-size: 16px !important;
  font-weight: 700 !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #1E2A25 !important;
}

#outer #main.works-navigate .datetime {
  color: #3F4E47 !important;
  font-size: 13px !important;
  font-weight: 500 !important;
}

#outer #main .reading h4.viewed,
#outer #main .reading .deleted h4.viewed,
#outer #main h4.viewed {
  display: block !important;
  box-sizing: border-box !important;
  margin: 0 0 4px !important;
  padding: 0 !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.6 !important;
  text-align: left !important;
  text-transform: none !important;
}

#outer #main .reading h4.viewed span,
#outer #main h4.viewed span {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main .reading .user.module,
#outer #main li.reading .user.module {
  padding: 16px 20px 6px !important;
}

#outer #main .reading .user.module ul.actions {
  margin: 12px 0 0 !important;
}

#outer #main .collection .header,
#outer #main .collection .wrapper,
#outer #main .collection .module,
#outer #main .user.home .module,
#outer #main .profile .module {
  background-image: none !important;
  border: none !important;
}

#outer #main .profile .bio.module,
#outer #main .user.home .bio.module,
#outer #main .collection.home .intro.module,
#outer #main .collection .preface.module,
#outer #main .tag.home .module.parent,
#outer #main div.tag.home > .module {
  margin: 0 0 30px !important;
  padding: 20px 26px !important;
  background: transparent !important;
  border-radius: 28px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main .profile .bio.module h3.heading,
#outer #main .user.home .bio.module h3.heading,
#outer #main div.tag.home > .module h3.heading {
  margin: 0 0 10px !important;
  color: #3F4E47 !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
}

#outer #main .tag.home ul.tags,
#outer #main .tag.home .module ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .tag.home ul.tags li,
#outer #main .tag.home .module ul li {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .splash > .module,
#outer #main .splash > .favorite,
#outer #main .splash > .latest,
#outer #main .splash > .messages,
#outer #main .splash > .inbox,
#outer #main .splash > .unread,
#outer #main .splash > .random,
#outer #main .splash > .readings,
#outer #main .splash > .browse,
#outer #main .splash > .account {
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  margin: 0 0 34px !important;
  padding: 22px 24px 18px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 30px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite {
  order: 1 !important;
  flex: 1 1 320px !important;
  width: auto !important;
  margin-right: 34px !important;
}

#outer #main .splash > .latest,
#outer #main .splash > .latest.messages,
#outer #main .splash > .messages,
#outer #main .splash > .module.messages,
#outer #main .splash > .inbox,
#outer #main .splash > .unread {
  order: 2 !important;
  flex: 1 1 320px !important;
  width: auto !important;
}

#outer #main .splash > .random,
#outer #main .splash > .random.readings,
#outer #main .splash > .readings,
#outer #main .splash > .browse,
#outer #main .splash > .module.browse,
#outer #main .splash > .account {
  order: 3 !important;
  flex: 1 1 100% !important;
  width: auto !important;
}

#outer #main .splash .heading,
#outer #main .splash h3.heading,
#outer #main .splash h4.heading,
#outer #main.home .heading,
#outer #main.home h3.heading,
#outer #main.home h4.heading {
  margin: 0 0 14px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #1E2A25 !important;
  font-size: 19px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .splash .favorite ul,
#outer #main .splash .favorite ol {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .splash .favorite li {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .splash .favorite li a,
#outer #main .splash .favorite a.tag,
#outer #main .favorite.module a.tag,
#outer #main .favorite.module li a {
  display: inline-block !important;
  margin: 0 8px 10px 0 !important;
  padding: 7px 14px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  color: #1E2A25 !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  line-height: 1.3 !important;
}

#outer #main .splash .favorite li a:hover {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer #main .splash li a {
  color: #1E2A25 !important;
  font-weight: 500 !important;
}

#outer #main .splash li a:hover {
  color: #1E2A25 !important;
  background: transparent !important;
}

#outer #main.home .browse p,
#outer #main .splash .browse p {
  max-width: 40em !important;
  margin: 0 0 20px !important;
  color: #1E2A25 !important;
  font-size: 16px !important;
  line-height: 1.6 !important;
}

#outer #main.home .browse ul,
#outer #main .splash .browse ul {
  display: flex !important;
  flex-wrap: wrap !important;
  margin: 0 -18px 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
}

#outer #main.home .browse li,
#outer #main .splash .browse li {
  display: block !important;
  flex: 1 1 210px !important;
  float: none !important;
  width: auto !important;
  margin: 0 18px 18px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main.home .browse li a,
#outer #main .splash .browse li a {
  display: flex !important;
  align-items: center !important;
  box-sizing: border-box !important;
  min-height: 66px !important;
  padding: 16px 20px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  color: #1E2A25 !important;
  font-size: 16.5px !important;
  font-weight: 700 !important;
  line-height: 1.25 !important;
  text-decoration: none !important;
}

#outer #main.home .browse li a:hover,
#outer #main.home .browse li a:focus,
#outer #main .splash .browse li a:hover {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer #main.home .browse li a:active {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #footer,
#outer #footer.region,
#footer,
#footer.region {
  position: relative !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 10px 0 40px !important;
  padding: 30px 34px 12px !important;
  opacity: 1 !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 40px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2.5px 5px 6px -2px rgba(255, 253, 247, 0.6), inset -2.5px -5px 7px -3px rgba(22, 56, 46, 0.17), inset 0 -1px 0 rgba(22, 56, 46, 0.14), 0 0 5px rgba(12, 50, 34, 0.12), 0 3px 4px rgba(12, 50, 34, 0.22), 6px 13px 22px rgba(22, 56, 46, 0.17), 15px 34px 62px -14px rgba(24, 52, 54, 0.32) !important;
  color: #1E2A25 !important;
}

#outer #footer:before,
#outer #footer:after {
  content: none !important;
  display: none !important;
}

#outer #footer > ul,
#outer #footer ul.navigation,
#outer #footer > ul.module {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
}

#outer #footer li.module,
#outer #footer ul.navigation > li {
  flex: 1 1 190px !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  margin: 0 26px 22px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #footer .heading,
#outer #footer h3.heading:not(.landmark),
#outer #footer h4.heading:not(.landmark),
#footer .heading,
#footer h4.heading {
  margin: 0 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14.5px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #footer ul.menu {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  background: transparent !important;
  border: none !important;
}

#outer #footer li,
#outer #footer ul.menu li,
#footer li {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #footer a,
#outer #footer a:link,
#outer #footer a:visited,
#outer #footer .menu a,
#footer a,
#footer .menu a {
  display: inline-block !important;
  margin: 0 !important;
  padding: 3px 0 !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  color: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  line-height: 1.55 !important;
  text-transform: none !important;
  text-decoration: none !important;
}

#outer #footer a:hover,
#outer #footer a:focus,
#footer a:hover {
  background: transparent !important;
  color: #1E2A25 !important;
  text-decoration: none !important;
}

#outer #footer .menu li form.button_to,
#outer #footer ul li form.button_to,
#outer #footer form {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
  background: none !important;
  border: none !important;
}

#outer #footer .menu li button,
#outer #footer ul li form.button_to button,
#outer #footer button,
#footer .menu li button {
  appearance: none !important;
  display: inline-flex !important;
  align-items: center !important;
  min-height: 32px !important;
  margin: 0 0 8px !important;
  padding: 0 14px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
  font-weight: 500 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#outer #footer .menu li button:hover,
#footer .menu li button:hover {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
}

#outer #footer select {
  min-height: 36px !important;
  margin: 4px 6px 0 0 !important;
  padding: 0 14px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
}

#outer #footer input[type="submit"] {
  appearance: none !important;
  min-height: 36px !important;
  padding: 0 16px !important;
  background-color: transparent !important;
  background-image: radial-gradient(circle at 7px 7px, #FFE3D8 0, #F2694F 1.2px, #E0432F 2.6px, rgba(150, 30, 15, 0.7) 3.2px, rgba(224, 67, 47, 0.28) 3.8px, rgba(224, 67, 47, 0) 7px), radial-gradient(circle at 7px 7px, rgba(0, 0, 0, 0) 3.6px, rgba(255, 253, 247, 0.7) 4.1px, rgba(255, 253, 247, 0) 4.8px), radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
  cursor: pointer !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
  background-size: 14px 14px, 14px 14px, 100% 100%, 100% 100% !important;
  background-position: left 13px center, left 13px top 50%, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  padding-left: 36px !important;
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
#outer #main div[style*="display: none"],
#outer #main div[style*="display:none"],
#outer #main p[style*="display: none"],
#outer #main p[style*="display:none"],
#outer #main form[style*="display: none"],
#outer #main form[style*="display:none"],
#outer #main dd[style*="display: none"],
#outer #main dd[style*="display:none"],
#outer #main .actions a[style*="display: none"],
#outer #main .actions li[style*="display: none"],
#outer #main ul.actions li[style*="display: none"],
#outer #main ul.navigation.actions li[style*="display: none"],
#outer #header .menu[style*="display: none"],
#outer #header .menu[style*="display:none"] {
  display: none !important;
}

#outer #main > h3.heading:not(.landmark),
#outer #main > .wrapper > h3.heading:not(.landmark),
#outer #main #comments_placeholder > h3.heading:not(.landmark),
#outer #main .user.home > h3.heading:not(.landmark) {
  overflow: hidden !important;
  text-rendering: optimizeLegibility !important;
}

#outer #main > h3.heading:not(.landmark):after,
#outer #main > .wrapper > h3.heading:not(.landmark):after,
#outer #main #comments_placeholder > h3.heading:not(.landmark):after,
#outer #main .user.home > h3.heading:not(.landmark):after {
  content: "" !important;
  display: inline-block !important;
  width: 100% !important;
  height: 2px !important;
  margin: 0 -100% 0 18px !important;
  border-radius: 2px !important;
  background: rgba(22, 56, 46, 0.2) !important;
  box-shadow: 0 1px 0 rgba(255, 253, 247, 0.8) !important;
  vertical-align: middle !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main #workskin h2.title.heading,
#outer #main .chapter .title {
  text-rendering: optimizeLegibility !important;
}

#outer #main dl.stats,
#outer #main dl.statistics,
#outer #main .pagination,
#outer #main li.blurb .datetime,
#outer #main .character_counter,
#outer #main.works-navigate .datetime,
#outer #main dl.subscription.index {
  font-variant-numeric: tabular-nums !important;
}

#outer #main li.blurb > .header > .datetime,
#outer #main li.blurb > .header > p.datetime {
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
}

#outer #main li.blurb > ul.series strong {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  min-width: 26px !important;
  height: 24px !important;
  margin: 0 4px !important;
  padding: 0 8px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #1E2A25 !important;
  font-size: 12.5px !important;
  font-weight: 700 !important;
  font-variant-numeric: tabular-nums !important;
  line-height: 1 !important;
  vertical-align: 1px !important;
}

#outer #main .blurb .tags li.relationships a.tag,
#outer #main dl.meta dd.relationship a.tag {
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
}

#outer #main .blurb .tags li.freeforms a.tag,
#outer #main dl.meta dd.freeform a.tag {
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.9), inset 1px 1.5px 1px -1px rgba(255, 253, 247, 0.5), inset -1px -1.5px 2px -1px rgba(22, 56, 46, 0.14), inset 0 -1px 0 rgba(22, 56, 46, 0.09), 0 0 1px rgba(12, 50, 34, 0.16), 0 0.5px 1px rgba(12, 50, 34, 0.2), 0.5px 1.5px 2px rgba(22, 56, 46, 0.16), 1.5px 3.5px 5px -1px rgba(24, 52, 54, 0.14) !important;
}

#outer #main .blurb .tags li.relationships a.tag:hover,
#outer #main .blurb .tags li.freeforms a.tag:hover,
#outer #main dl.meta dd.relationship a.tag:hover,
#outer #main dl.meta dd.freeform a.tag:hover {
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #main .blurb .tags li.warnings a.tag:before {
  content: "" !important;
  display: inline-block !important;
  width: 7px !important;
  height: 7px !important;
  margin: 0 7px 0 0 !important;
  border-radius: 50% !important;
  background: #E5392A !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 3px 1px rgba(229, 57, 42, 0.6), 0 0 12px 2px rgba(229, 57, 42, 0.2) !important;
  vertical-align: 1px !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Chose"]:before,
#outer #main .blurb .tags li.warnings a.tag[href*="Choose"]:before {
  background: #EE7A1C !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 3px 1px rgba(238, 122, 28, 0.6), 0 0 12px 2px rgba(238, 122, 28, 0.2) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="No%20Archive"]:before {
  background: #BAC6BF !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.3), inset 0 -1px 1px rgba(255, 253, 247, 0.35), 0 0 0 1px rgba(22, 56, 46, 0.12), 0 1px 0 1px rgba(255, 253, 247, 0.55) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 40%, rgba(0, 0, 0, 0) 40%, rgba(22, 56, 46, 0.2)) !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Chose"],
#outer #main .blurb .tags li.warnings a.tag[href*="Choose"] {
  color: #1E2A25 !important;
  font-weight: 500 !important;
}

#outer #main li.blurb > .user.module,
#outer #main .bookmark div.user.module {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
}

#outer #main li.blurb > .user.module > *,
#outer #main .bookmark div.user.module > * {
  flex: 1 1 100% !important;
  min-width: 0 !important;
}

#outer #main li.blurb > .user.module > h5.byline,
#outer #main .bookmark div.user.module > h5.byline {
  flex: 1 1 auto !important;
}

#outer #main li.blurb > .user.module > p.datetime,
#outer #main .bookmark div.user.module > p.datetime {
  flex: 0 0 auto !important;
  margin: 0 0 0 16px !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta {
  position: relative !important;
}

#outer #main dl.work.meta > dt.language {
  padding-top: 26px !important;
}

#outer #main dl.work.meta > dt.language:before {
  content: "" !important;
  position: absolute !important;
  left: 30px !important;
  right: 30px !important;
  display: block !important;
  height: 2px !important;
  margin: -15px 0 0 !important;
  border-radius: 2px !important;
  background: rgba(22, 56, 46, 0.2) !important;
  box-shadow: 0 1px 0 rgba(255, 253, 247, 0.8) !important;
}

#outer #main form.post > fieldset > legend,
#outer #main form.verbose > fieldset > legend,
#outer #main form.search > fieldset > legend,
#outer #main #work-form > fieldset > legend,
#outer #main form.simple > fieldset > legend,
#outer #main .filters fieldset > legend {
  padding: 0 0 12px !important;
  box-shadow: inset 0 -1px 0 rgba(255, 253, 247, 0.75), inset 0 -2px 0 rgba(22, 56, 46, 0.16) !important;
}

#outer #footer .heading,
#outer #footer h4.heading:not(.landmark) {
  padding: 0 0 10px !important;
  margin: 0 0 12px !important;
  box-shadow: inset 0 -1px 0 rgba(255, 253, 247, 0.75), inset 0 -2px 0 rgba(22, 56, 46, 0.16) !important;
}

#outer #main form#new_kudo,
#outer #main #new_kudo {
  display: inline-flex !important;
  margin: 0 !important;
  padding: 6px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border: none !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main ol.thread ol.thread > li.comment:before,
#outer #main ul.thread ul.thread > li.comment:before {
  content: "" !important;
  position: absolute !important;
  top: 47px !important;
  left: -22px !important;
  display: block !important;
  width: 22px !important;
  height: 2px !important;
  background: rgba(22, 56, 46, 0.2) !important;
  box-shadow: 0 1px 0 rgba(255, 253, 247, 0.8) !important;
}

#outer #main .pagination .current,
#outer #main .pagination span.current,
#outer #main .pagination em.current {
  position: relative !important;
}

#outer #main .pagination span.current:after,
#outer #main .pagination em.current:after,
#outer #main .pagination li.current > span:after {
  content: "" !important;
  position: absolute !important;
  bottom: 6px !important;
  left: 50% !important;
  display: block !important;
  width: 4px !important;
  height: 4px !important;
  margin: 0 0 0 -2px !important;
  border-radius: 50% !important;
  background: #E0432F !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 3px 1px rgba(224, 67, 47, 0.52), 0 0 11px 2px rgba(224, 67, 47, 0.17) !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
}

#outer #main table {
  overflow: hidden !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border-radius: 26px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #main table caption {
  padding: 18px 20px 4px !important;
}

#outer #main th:first-child,
#outer #main td:first-child {
  padding-left: 22px !important;
}

#outer #main tbody tr:last-child td {
  border-bottom: none !important;
  box-shadow: none !important;
}

#outer #main .userstuff table {
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #main input[type="text"],
#outer #main input[type="password"],
#outer #main input[type="email"],
#outer #main input[type="url"],
#outer #main input[type="search"],
#outer #main input[type="tel"],
#outer #main input[type="number"],
#outer #main input[type="date"],
#outer #main textarea,
#outer #header .search input[type="text"],
#outer #header #site_search,
#outer #header #small_login input[type="text"],
#outer #header #small_login input[type="password"] {
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main input:focus,
#outer #main textarea:focus,
#outer #header .search input[type="text"]:focus,
#outer #header #site_search:focus {
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main select,
#outer #main .filters select,
#outer #main #work-filters select,
#outer #main #bookmark-filters select,
#outer #main select#work_search_sort_column,
#outer #main select#bookmark_search_sort_column,
#outer #main #chapter_index select,
#outer #main select#selected_id,
#outer #main .actions .expandable select,
#outer #main ul.expandable.secondary select,
#outer #main li.chapter ul select {
  background-image: linear-gradient(45deg, transparent 50%, #3F4E47 50%), linear-gradient(135deg, #3F4E47 50%, transparent 50%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  background-position: right 22px top 50%, right 17px top 50%, 0 0 !important;
  background-size: 5px 5px, 5px 5px, 100% 100% !important;
  background-repeat: no-repeat !important;
}

#outer #main select:focus,
#outer #main .filters select:focus,
#outer #main #chapter_index select:focus,
#outer #main select#selected_id:focus {
  background-image: linear-gradient(45deg, transparent 50%, #E0432F 50%), linear-gradient(135deg, #E0432F 50%, transparent 50%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
}

#outer #main textarea#skin_css,
#outer #main textarea[name*="css"],
#outer #main #skin_form textarea,
#outer #main .skin.form textarea {
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13.5px !important;
  line-height: 1.6 !important;
}

#outer #main #workskin .userstuff,
#outer #main .blurb blockquote.userstuff,
#outer #main li.comment blockquote.userstuff {
  hanging-punctuation: first !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  display: block !important;
  width: 7px !important;
  height: 7px !important;
  margin: 2.6em auto !important;
  padding: 0 !important;
  overflow: visible !important;
  background: rgba(22, 56, 46, 0.2) !important;
  border: none !important;
  border-radius: 50% !important;
  box-shadow: 0 1px 0 rgba(255, 253, 247, 0.8), -22px 0 0 rgba(22, 56, 46, 0.2), -22px 1px 0 rgba(255, 253, 247, 0.8), 22px 0 0 rgba(22, 56, 46, 0.2), 22px 1px 0 rgba(255, 253, 247, 0.8) !important;
}

#outer #main .userstuff li::marker {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #main #workskin .userstuff a,
#outer #main .userstuff a {
  text-decoration-color: rgba(30, 42, 37, 0.45) !important;
}

#outer #main #workskin .userstuff a:hover,
#outer #main .userstuff a:hover {
  text-decoration-color: #E0432F !important;
}

#modal textarea,
#modal input[type="text"] {
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 8px 0 !important;
  padding: 12px 14px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 16px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 13px !important;
  line-height: 1.5 !important;
}

#modal input[type="checkbox"] {
  accent-color: #E0432F !important;
}

#modal ul,
#modal ol {
  padding-left: 20px !important;
}

#outer #main form.search dl dt,
#outer #main #work-search-form dl dt {
  color: #1E2A25 !important;
}

#outer #main form.search p.submit,
#outer #main #work-search-form p.submit {
  margin-top: 6px !important;
}

#outer #main .tag.home .parent.module,
#outer #main .tag.home .synonym.module,
#outer #main .tag.home .child.module,
#outer #main .tag.home .meta.module,
#outer #main div.tag.home > .module {
  margin: 0 0 26px !important;
  padding: 18px 22px 10px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border-radius: 24px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main .tag.home .module h3.heading,
#outer #main .tag.home .module h4.heading {
  margin: 0 0 12px !important;
  color: #3F4E47 !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
}

#outer #main li.prompt.blurb .header .heading,
#outer #main li.signup.blurb .header .heading {
  color: #1E2A25 !important;
  font-size: 18px !important;
  font-weight: 700 !important;
}

#outer #main dl.prompt,
#outer #main .prompt dl {
  margin: 12px 0 0 !important;
  padding: 12px 18px !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border-radius: 18px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #main .collection .preface.group,
#outer #main .collection.home .intro.module,
#outer #main .collection.home .rules.module,
#outer #main .collection.home .faq.module {
  margin: 0 0 30px !important;
  padding: 22px 26px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border-radius: 28px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #main div.admin.news,
#outer #main.admin_posts-index .news,
#outer #main.admin_posts-show .news,
#outer #main div.admin_post {
  margin: 0 0 34px !important;
  padding: 26px 30px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border-radius: 30px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #main li.comment,
#outer #main ol.thread li.comment,
#outer #main ul.thread li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment,
#outer #main ol.comment.index > li {
  padding: 20px 24px 8px !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment h4.heading.byline,
#outer #main div.comment h4.heading,
#outer #main ol.comment.index > li h4.heading {
  box-sizing: border-box !important;
  min-height: 56px !important;
  margin: 0 0 14px !important;
  padding: 4px 0 0 74px !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main div.comment blockquote.userstuff {
  max-width: 44em !important;
}

body:before {
  content: "" !important;
  position: fixed !important;
  top: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  left: 0 !important;
  z-index: -1 !important;
  display: block !important;
  background-image: radial-gradient(1500px 1000px at 12% -10%, rgba(255, 253, 247, 0.7), rgba(255, 253, 247, 0.24) 45%, rgba(255, 253, 247, 0) 72%), radial-gradient(1400px 1000px at 105% 115%, rgba(22, 56, 46, 0.07), rgba(22, 56, 46, 0) 70%) !important;
}

#outer #header h1.heading a:before {
  content: "" !important;
  display: block !important;
  flex: 0 0 56px !important;
  width: 56px !important;
  height: 56px !important;
  margin: 0 16px 0 0 !important;
  border-radius: 50% !important;
  background-color: #DCE4DF !important;
  background-image: radial-gradient(circle 12px at 33px 34px, rgba(255, 253, 247, 0.6), rgba(255, 253, 247, 0)), radial-gradient(circle 12px at 23px 22px, rgba(22, 56, 46, 0.1), rgba(22, 56, 46, 0)), radial-gradient(circle 19.5px at 28px 28px, #E0E8E3, #D9E2DC 16px, #D2DBD5 19px, rgba(210, 219, 213, 0) 19.5px), radial-gradient(circle 21px at 27.5px 27px, rgba(255, 253, 247, 0.95) 18.5px, rgba(255, 253, 247, 0) 20.5px), radial-gradient(circle 21px at 28.5px 29.5px, rgba(22, 56, 46, 0.42) 18.5px, rgba(22, 56, 46, 0) 21px), repeating-conic-gradient(from 0deg at 28px 28px, rgba(255, 253, 247, 0.45) 0deg, rgba(22, 56, 46, 0.13) 4deg, rgba(255, 253, 247, 0.45) 8deg), linear-gradient(155deg, #EFF4F0, #D6DFD9 52%, #B8C5BD) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.85), inset 0 -1px 1px rgba(22, 56, 46, 0.25), inset 0 0 0 0.5px rgba(22, 56, 46, 0.1), inset 0 0 0 0 rgba(22, 56, 46, 0), 0 0 0 0.5px rgba(22, 56, 46, 0.26), 0 1px 1px rgba(22, 56, 46, 0.3), 2px 4px 7px rgba(22, 56, 46, 0.22), 6px 13px 22px -4px rgba(22, 56, 46, 0.26) !important;
  transition: box-shadow 0.48s ease !important;
}

#outer #header h1.heading a:hover:before,
#outer #header h1.heading a:focus:before {
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.9), inset 0 -1px 1px rgba(22, 56, 46, 0.25), inset 0 0 0 0.5px rgba(22, 56, 46, 0.1), inset 0 0 0 0 rgba(22, 56, 46, 0), 0 0 0 0.5px rgba(22, 56, 46, 0.26), 0 1px 1px rgba(22, 56, 46, 0.3), 2.5px 5px 8px rgba(22, 56, 46, 0.22), 7px 15px 24px -4px rgba(22, 56, 46, 0.28) !important;
}

#outer #header h1.heading a:after {
  content: "" !important;
  position: absolute !important;
  top: 16px !important;
  left: 16px !important;
  display: block !important;
  width: 6px !important;
  height: 6px !important;
  border-radius: 50% !important;
  background: #E0432F !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 3px 1px rgba(224, 67, 47, 0.52), 0 0 12px 2px rgba(224, 67, 47, 0.17) !important;
  transform: rotate(0deg) !important;
  transform-origin: 12px 12px !important;
  transition: transform 0.72s ease, box-shadow 0.48s ease !important;
}

#outer #header h1.heading a:hover:after,
#outer #header h1.heading a:focus:after {
  transform: rotate(80deg) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 6px 2px rgba(224, 67, 47, 0.52), 0 0 15px 2px rgba(224, 67, 47, 0.17) !important;
}

#outer #header p.icon a,
#outer #main .primary.header p.icon a,
#outer #main .primary.header div.icon a,
#outer #main li.user.blurb .header p.icon a,
#outer #main li.user.blurb .header div.icon a,
#outer #main li.pseud.blurb .header p.icon a,
#outer #main li.pseud.blurb .header div.icon a,
#outer #main li.collection.blurb .header p.icon a,
#outer #main li.collection.blurb .header div.icon a,
#outer #main li.comment div.icon a,
#outer #main div.comment div.icon a,
#outer #main .inbox div.icon a {
  position: relative !important;
}

#outer #header p.icon a:after,
#outer #main .primary.header p.icon a:after,
#outer #main .primary.header div.icon a:after,
#outer #main li.user.blurb .header p.icon a:after,
#outer #main li.user.blurb .header div.icon a:after,
#outer #main li.pseud.blurb .header p.icon a:after,
#outer #main li.pseud.blurb .header div.icon a:after,
#outer #main li.collection.blurb .header p.icon a:after,
#outer #main li.collection.blurb .header div.icon a:after,
#outer #main li.comment div.icon a:after,
#outer #main div.comment div.icon a:after,
#outer #main .inbox div.icon a:after {
  content: "" !important;
  position: absolute !important;
  top: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  left: 0 !important;
  display: block !important;
  border-radius: inherit !important;
  background-image: radial-gradient(70% 55% at 34% 22%, rgba(255, 255, 255, 0.5), rgba(255, 255, 255, 0.1) 55%, rgba(255, 255, 255, 0) 75%), radial-gradient(circle at 50% 50%, rgba(0, 0, 0, 0) 62%, rgba(10, 30, 22, 0.22)) !important;
  box-shadow: inset 0 2px 3px rgba(22, 56, 46, 0.35), inset 0 -1px 1px rgba(255, 253, 247, 0.45), inset 0 0 0 1px rgba(22, 56, 46, 0.18) !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"],
#outer #header #small_login input[type="checkbox"],
#modal input[type="checkbox"],
#modal input[type="radio"] {
  appearance: none !important;
  position: relative !important;
  display: inline-block !important;
  flex: 0 0 auto !important;
  box-sizing: border-box !important;
  width: 22px !important;
  height: 22px !important;
  min-width: 22px !important;
  min-height: 22px !important;
  max-width: 22px !important;
  max-height: 22px !important;
  margin: 0 10px 0 0 !important;
  padding: 0 !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 7px !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.24), inset 1px 2px 4px rgba(22, 56, 46, 0.16), inset -1px -2px 3px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.7), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(22, 56, 46, 0.1) !important;
  color: #1E2A25 !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transition: box-shadow 0.29s ease !important;
}

#outer #header #small_login input[type="checkbox"] {
  width: 18px !important;
  height: 18px !important;
  min-width: 18px !important;
  min-height: 18px !important;
  max-width: 18px !important;
  max-height: 18px !important;
  margin: 0 8px 0 0 !important;
  border-radius: 6px !important;
  vertical-align: -4px !important;
}

#outer #main input[type="radio"],
#modal input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:hover,
#outer #main input[type="radio"]:hover,
#outer #header #small_login input[type="checkbox"]:hover,
#modal input[type="checkbox"]:hover,
#modal input[type="radio"]:hover {
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.24), inset 1px 2px 4px rgba(22, 56, 46, 0.16), inset -1px -2px 3px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.7), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(22, 56, 46, 0.1), 0 0 0 3px rgba(224, 67, 47, 0.16) !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked,
#outer #header #small_login input[type="checkbox"]:checked,
#modal input[type="checkbox"]:checked,
#modal input[type="radio"]:checked {
  padding: 5px !important;
  background: transparent !important;
  background-image: radial-gradient(circle at 34% 26%, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0) 48%), linear-gradient(165deg, #F0644C, #C2321E), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  background-clip: content-box, content-box, padding-box !important;
  background-origin: content-box, content-box, padding-box !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.24), inset 1px 2px 4px rgba(22, 56, 46, 0.16), inset -1px -2px 3px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.7), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(22, 56, 46, 0.1), inset 0 0 7px rgba(224, 67, 47, 0.35), 0 0 10px rgba(224, 67, 47, 0.18) !important;
}

#outer #header #small_login input[type="checkbox"]:checked {
  padding: 4px !important;
}

#outer #main input[type="checkbox"]:disabled,
#outer #main input[type="radio"]:disabled {
  opacity: 0.55 !important;
  cursor: default !important;
}

#outer #main tbody tr:hover td {
  background: transparent !important;
  background-image: linear-gradient(180deg, rgba(255, 253, 247, 0.38), rgba(255, 253, 247, 0.2)) !important;
}

#outer #main #workskin .userstuff blockquote {
  margin: 1.6em 0 !important;
  padding: 0.9em 1.4em !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: none !important;
  border-radius: 4px !important;
  box-shadow: inset 3px 0 0 rgba(22, 56, 46, 0.2) !important;
}

#outer #main #workskin .userstuff hr {
  background: rgba(22, 56, 46, 0.32) !important;
  box-shadow: -22px 0 0 rgba(22, 56, 46, 0.32), 22px 0 0 rgba(22, 56, 46, 0.32) !important;
}

#outer #main dd div.autocomplete.dropdown ul li,
#outer #main dd .autocomplete .dropdown ul li {
  display: block !important;
  padding: 9px 14px !important;
}

#outer #header #greeting ul.user > li > a:hover,
#outer #header #greeting ul.user > li > a:focus,
#outer #header #greeting ul.user > li.dropdown:hover > a {
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #header #greeting ul.user > li > a:active,
#outer #header #greeting ul.user > li.open > a,
#outer #header #greeting ul.user > li.open:hover > a {
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main .pagination li a:link:hover,
#outer #main .pagination li a:visited:hover,
#outer #main .pagination li a:link:focus,
#outer #main .pagination li a:visited:focus {
  background-image: radial-gradient(120% 100% at 72% 100%, rgba(255, 253, 247, 0.5), rgba(255, 253, 247, 0) 62%), linear-gradient(155deg, rgba(22, 56, 46, 0.1), rgba(22, 56, 46, 0) 45%) !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #main .pagination li a:link:active,
#outer #main .pagination li a:visited:active {
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #main #work-filters .expander:hover,
#outer #main #bookmark-filters .expander:hover,
#outer #main #work-filters dt.filter-toggle > button:hover,
#outer #main #bookmark-filters dt.filter-toggle > button:hover {
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
}

#outer #main #work-filters .expander:active,
#outer #main #bookmark-filters .expander:active,
#outer #main #work-filters dt.filter-toggle > button:active,
#outer #main #bookmark-filters dt.filter-toggle > button:active {
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#modal a.action:hover,
#modal a.modal-closer:hover,
#modal .actions a:hover,
#outer #tos_prompt .actions a:hover {
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  color: #1E2A25 !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#modal a.action:active,
#modal a.modal-closer:active,
#modal .actions a:active,
#outer #tos_prompt .actions a:active {
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #header #small_login input[type="submit"]:hover,
#outer #header #small_login input[type="submit"]:focus {
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #header #small_login input[type="submit"]:active {
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

body {
  font-kerning: normal !important;
}

#outer #header h1.heading a {
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 24px !important;
  font-weight: 900 !important;
  letter-spacing: 0 !important;
}

#outer #header h1.heading a span {
  max-width: 6.4em !important;
}

#outer #header h1.heading a span:first-line {
  font-weight: 300 !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark),
#outer #main > div > h2.heading:not(.landmark),
#outer #main .primary.header .heading,
#outer #main .primary.header h2.heading {
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-weight: 900 !important;
  letter-spacing: 0 !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark),
#outer #main > div > h2.heading:not(.landmark) {
  font-size: 36px !important;
  line-height: 1.08 !important;
}

#outer #main.works-index > h2.heading:not(.landmark),
#outer #main.bookmarks-index > h2.heading:not(.landmark),
#outer #main.series-index > h2.heading:not(.landmark),
#outer #main.works-search > h2.heading:not(.landmark),
#outer #main.bookmarks-search > h2.heading:not(.landmark),
#outer #main.people-search > h2.heading:not(.landmark),
#outer #main.tags-search > h2.heading:not(.landmark),
#outer #main.collections-index > h2.heading:not(.landmark),
#outer #main.gifts-index > h2.heading:not(.landmark) {
  font-weight: 300 !important;
  letter-spacing: 0 !important;
}

#outer #main > h2.heading:not(.landmark) a,
#outer #main > .wrapper > h2.heading:not(.landmark) a,
#outer #main > div > h2.heading:not(.landmark) a {
  font-weight: 900 !important;
}

#outer #main li.blurb > .header h4.heading,
#outer #main li.blurb > .header.module h4.heading {
  font-weight: 300 !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type {
  letter-spacing: 0 !important;
}

#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.freeforms a.tag,
#outer #main dl.meta dd.freeform a.tag {
  font-weight: 400 !important;
}

#outer #main .blurb blockquote.userstuff.summary,
#outer #main .blurb blockquote.userstuff.summary p,
#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .summary.module blockquote p,
#outer #main #workskin .preface .summary blockquote,
#outer #main #workskin .preface .summary blockquote p {
  font-style: normal !important;
}

#outer #main .blurb blockquote.userstuff.summary,
#outer #main .blurb blockquote.userstuff.summary p,
#outer #main .blurb .summary,
#outer #main .blurb .summary p {
  font-size: 15.5px !important;
  line-height: 1.55 !important;
}

#outer #main .blurb .summary em,
#outer #main .blurb .summary i,
#outer #main #workskin .summary.module blockquote em,
#outer #main #workskin .summary.module blockquote i,
#outer #main #workskin .preface .summary blockquote em,
#outer #main #workskin .preface .summary blockquote i {
  font-style: normal !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dt.kudos,
#outer #main dl.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dt,
#outer #main.stats-index dl.stats dt,
#outer #main.stats-index .index dl.stats dt {
  font-weight: 400 !important;
}

#outer #main .blurb dl.stats dd,
#outer #main dl.meta dl.stats dd,
#outer #main.stats-index dl.stats dd {
  font-variant-numeric: tabular-nums !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading {
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 42px !important;
  font-weight: 900 !important;
  letter-spacing: 0 !important;
  line-height: 1.04 !important;
}

#outer #main #workskin > .preface > .byline:before {
  font-weight: 300 !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .summary blockquote,
#outer #main #workskin .module blockquote.userstuff {
  font-size: 16px !important;
  line-height: 1.6 !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter h3.title {
  font-size: 28px !important;
  font-weight: 300 !important;
  letter-spacing: 0 !important;
}

#outer #main .chapter .title a,
#outer #main #workskin .chapter .title a,
#outer #main #workskin .chapter h3.title a {
  font-weight: 700 !important;
}

#outer #main #workskin .userstuff,
#outer #main #workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main #workskin .userstuff dd,
#outer #main .chapter .userstuff p {
  font-size: 18px !important;
  line-height: 1.66 !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main div.comment blockquote.userstuff,
#outer #main li.comment .userstuff p {
  font-size: 16px !important;
  line-height: 1.6 !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p,
#outer #main li.blurb .user.module blockquote.userstuff,
#outer #main dl.meta dd blockquote,
#outer #main dl.meta dd blockquote.userstuff {
  font-size: 15px !important;
  line-height: 1.55 !important;
}

#outer #main textarea {
  font-size: 16px !important;
  line-height: 1.6 !important;
}

#outer #main.stats-index dl.statistics dd,
#outer #main.stats-index dl.statistics dd.kudos,
#outer #main dl.statistics.meta > dd {
  font-size: 30px !important;
  font-weight: 300 !important;
  letter-spacing: 0 !important;
  font-variant-numeric: tabular-nums !important;
}

#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dt.kudos,
#outer #main dl.statistics.meta > dt {
  font-weight: 400 !important;
}

#outer #footer a,
#outer #footer a:link,
#outer #footer a:visited,
#outer #footer .menu a,
#footer a,
#footer .menu a {
  font-weight: 400 !important;
}

#outer #main #workskin .userstuff.module,
#outer #main #workskin div.userstuff[role="article"],
#outer #main #workskin .chapter > .userstuff,
#outer #main #workskin #chapters > .userstuff {
  padding-right: 9.5% !important;
  padding-left: 9.5% !important;
}

#outer #inner #main .blurb ul.required-tags li a > span[class] {
  position: relative !important;
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: 30px !important;
  height: 30px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 8px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  font-size: 0 !important;
  transition: box-shadow 0.32s ease !important;
}

#outer #inner #main .blurb ul.required-tags li a:hover > span[class],
#outer #inner #main .blurb ul.required-tags li a:focus > span[class] {
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #inner #main .blurb ul.required-tags li a:active > span[class] {
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #inner #main .blurb ul.required-tags li a > span[class]:before {
  content: "" !important;
  position: absolute !important;
  top: 4px !important;
  right: 4px !important;
  display: block !important;
  flex: none !important;
  width: 5px !important;
  height: 5px !important;
  margin: 0 !important;
  border-radius: 50% !important;
}

#outer #inner #main .blurb ul.required-tags li a > span[class]:after {
  display: block !important;
  margin: 1px 0 0 !important;
  color: #1E2A25 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 12px !important;
  font-style: normal !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1 !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.85), 0 -1px 0 rgba(22, 56, 46, 0.1) !important;
}

#outer #inner #main .blurb ul.required-tags .rating-general-audience:after {
  content: "G" !important;
}

#outer #inner #main .blurb ul.required-tags .rating-teen:after {
  content: "T" !important;
}

#outer #inner #main .blurb ul.required-tags .rating-mature:after {
  content: "M" !important;
}

#outer #inner #main .blurb ul.required-tags .rating-explicit:after {
  content: "E" !important;
}

#outer #inner #main .blurb ul.required-tags .rating-notrated:after,
#outer #inner #main .blurb ul.required-tags .rating-none:after {
  content: "?" !important;
}

#outer #inner #main .blurb ul.required-tags .warning-yes:after {
  content: "!" !important;
  font-size: 14px !important;
}

#outer #inner #main .blurb ul.required-tags .warning-choosenotto:after {
  content: "?" !important;
}

#outer #inner #main .blurb ul.required-tags .external-work:after {
  content: "Ext" !important;
  font-size: 9.5px !important;
  letter-spacing: 0 !important;
}

#outer #inner #main .blurb ul.required-tags .category-gen:after {
  content: "Gen" !important;
  font-size: 9.5px !important;
  letter-spacing: 0 !important;
}

#outer #inner #main .blurb ul.required-tags .category-het:after {
  content: "FM" !important;
  font-size: 10.5px !important;
}

#outer #inner #main .blurb ul.required-tags .category-slash:after {
  content: "MM" !important;
  font-size: 10.5px !important;
}

#outer #inner #main .blurb ul.required-tags .category-femslash:after {
  content: "FF" !important;
  font-size: 10.5px !important;
}

#outer #inner #main .blurb ul.required-tags .category-multi:after {
  content: "+" !important;
  font-size: 16px !important;
  font-weight: 500 !important;
}

#outer #inner #main .blurb ul.required-tags .category-other:after {
  content: "O" !important;
  font-size: 11.5px !important;
}

#outer #inner #main .blurb ul.required-tags .warning-no:after,
#outer #inner #main .blurb ul.required-tags .category-none:after {
  content: "" !important;
  width: 9px !important;
  height: 2px !important;
  margin: 0 !important;
  border-radius: 1px !important;
  background: #1E2A25 !important;
  box-shadow: 0 1px 0 rgba(255, 253, 247, 0.85) !important;
}

#outer #inner #main .blurb ul.required-tags .complete-yes:after {
  content: "" !important;
  width: 5px !important;
  height: 10px !important;
  margin: -3px 0 0 !important;
  border-right: 2px solid #1E2A25 !important;
  border-bottom: 2px solid #1E2A25 !important;
  transform: rotate(45deg) !important;
}

#outer #inner #main .blurb ul.required-tags .complete-no:after {
  content: "" !important;
  width: 11px !important;
  height: 11px !important;
  margin: 0 !important;
  border-radius: 50% !important;
  background-image: conic-gradient(#1E2A25 0deg, #1E2A25 200deg, rgba(22, 56, 46, 0.14) 200deg) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.2), 0 1px 0 1px rgba(255, 253, 247, 0.8) !important;
}

#outer #inner #main li.work.blurb > .header,
#outer #inner #main li.bookmark.blurb > .header,
#outer #inner #main li.series.blurb > .header,
#outer #inner #main li.work.blurb > .header.module,
#outer #inner #main li.bookmark.blurb > .header.module,
#outer #inner #main li.series.blurb > .header.module {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  box-sizing: border-box !important;
  min-height: 66px !important;
  padding: 0 0 0 84px !important;
}

#outer #inner #main li.work.blurb > .header ul.required-tags,
#outer #inner #main li.bookmark.blurb > .header ul.required-tags,
#outer #inner #main li.series.blurb > .header ul.required-tags {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  width: 66px !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #inner #main li.work.blurb > .header ul.required-tags li,
#outer #inner #main li.bookmark.blurb > .header ul.required-tags li,
#outer #inner #main li.series.blurb > .header ul.required-tags li {
  display: block !important;
  flex: none !important;
  margin: 0 6px 6px 0 !important;
  padding: 0 !important;
}

#outer #inner #main li.work.blurb > .header ul.required-tags li:nth-child(2n),
#outer #inner #main li.bookmark.blurb > .header ul.required-tags li:nth-child(2n),
#outer #inner #main li.series.blurb > .header ul.required-tags li:nth-child(2n) {
  margin-right: 0 !important;
}

#outer #inner #main .blurb ul.required-tags li,
#outer #inner #main .blurb ul.required-tags li + li + li,
#outer #inner #main .blurb ul.required-tags li + li + li + li {
  position: static !important;
  top: auto !important;
  left: auto !important;
  width: auto !important;
  height: auto !important;
}

#outer #inner #main .blurb ul.required-tags li a {
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #inner #main li.work.blurb > .header h4.heading,
#outer #inner #main li.bookmark.blurb > .header h4.heading,
#outer #inner #main li.series.blurb > .header h4.heading {
  order: 1 !important;
  flex: 1 1 220px !important;
  margin: 0 !important;
  padding: 0 !important;
  color: #3F4E47 !important;
  font-size: 13.5px !important;
  font-weight: 300 !important;
  line-height: 1.45 !important;
}

#outer #inner #main li.work.blurb > .header h4.heading a:first-of-type,
#outer #inner #main li.bookmark.blurb > .header h4.heading a:first-of-type,
#outer #inner #main li.series.blurb > .header h4.heading a:first-of-type {
  display: block !important;
  margin: 0 0 3px !important;
  color: #1E2A25 !important;
  font-size: 21px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.15 !important;
}

#outer #inner #main li.work.blurb > .header h4.heading a:first-of-type:hover,
#outer #inner #main li.bookmark.blurb > .header h4.heading a:first-of-type:hover,
#outer #inner #main li.series.blurb > .header h4.heading a:first-of-type:hover,
#outer #inner #main li.work.blurb > .header h4.heading a:first-of-type:focus,
#outer #inner #main li.bookmark.blurb > .header h4.heading a:first-of-type:focus,
#outer #inner #main li.series.blurb > .header h4.heading a:first-of-type:focus {
  color: #1E2A25 !important;
}

#outer #inner #main li.work.blurb > .header h4.heading a[rel="author"],
#outer #inner #main li.bookmark.blurb > .header h4.heading a[rel="author"],
#outer #inner #main li.series.blurb > .header h4.heading a[rel="author"],
#outer #inner #main li.work.blurb > .header h4.heading a:not(:first-of-type),
#outer #inner #main li.bookmark.blurb > .header h4.heading a:not(:first-of-type),
#outer #inner #main li.series.blurb > .header h4.heading a:not(:first-of-type) {
  color: #1E2A25 !important;
  font-size: 13.5px !important;
  font-weight: 700 !important;
}

#outer #inner #main li.work.blurb > .header .datetime,
#outer #inner #main li.bookmark.blurb > .header .datetime,
#outer #inner #main li.series.blurb > .header .datetime,
#outer #inner #main li.work.blurb > .header p.datetime,
#outer #inner #main li.bookmark.blurb > .header p.datetime,
#outer #inner #main li.series.blurb > .header p.datetime {
  order: 2 !important;
  position: static !important;
  top: auto !important;
  right: auto !important;
  flex: 0 1 auto !important;
  min-width: 0 !important;
  white-space: normal !important;
  text-align: center !important;
  margin: 1px 0 8px 16px !important;
  padding: 6px 12px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #3F4E47 !important;
  font-size: 12px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  line-height: 1 !important;
}

#outer #inner #main li.work.blurb > .header h5.fandoms,
#outer #inner #main li.bookmark.blurb > .header h5.fandoms,
#outer #inner #main li.series.blurb > .header h5.fandoms {
  order: 3 !important;
  flex: 1 1 100% !important;
  margin: 5px 0 0 !important;
  padding: 0 !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
  font-weight: 400 !important;
  line-height: 1.45 !important;
}

#outer #inner #main li.blurb > ul.tags {
  margin-top: 18px !important;
}

#outer #inner #main li.blurb > blockquote.summary {
  font-size: 15px !important;
  line-height: 1.55 !important;
  text-align: left !important;
}

#outer #inner #main li.blurb dl.stats {
  display: flex !important;
  float: none !important;
  width: auto !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  margin: 18px 0 0 !important;
  padding: 4px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border-radius: 16px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #inner #main li.blurb dl.stats dt {
  flex: 0 0 auto !important;
  align-self: center !important;
  margin: 0 !important;
  padding: 0 0 0 12px !important;
  color: #3F4E47 !important;
  font-size: 11.5px !important;
}

#outer #inner #main li.blurb dl.stats dt.language,
#outer #inner #main li.blurb dl.stats dt.words,
#outer #inner #main li.blurb dl.stats dt.chapters,
#outer #inner #main li.blurb dl.stats dt.collections,
#outer #inner #main li.blurb dl.stats dt.comments,
#outer #inner #main li.blurb dl.stats dt.kudos,
#outer #inner #main li.blurb dl.stats dt.bookmarks,
#outer #inner #main li.blurb dl.stats dt.hits,
#outer #inner #main li.blurb dl.stats dt.works,
#outer #inner #main li.blurb dl.stats dt.prompts {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  white-space: nowrap !important;
}

#outer #inner #main li.blurb dl.stats dd {
  position: relative !important;
  display: block !important;
  flex: 1 1 74px !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 9px 6px 8px !important;
  background: transparent !important;
  border: none !important;
  box-shadow: inset 1px 0 0 rgba(22, 56, 46, 0.11), inset 2px 0 0 rgba(255, 253, 247, 0.55) !important;
  color: #1E2A25 !important;
  font-size: 15px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  text-align: center !important;
  white-space: nowrap !important;
  overflow: hidden !important;
  text-overflow: ellipsis !important;
}

#outer #inner #main li.blurb dl.stats dd:first-of-type {
  box-shadow: none !important;
}

#outer #inner #main li.blurb dl.stats dd a {
  color: #1E2A25 !important;
  font-weight: 700 !important;
  text-decoration: none !important;
}

#outer #inner #main li.blurb dl.stats dd a:hover,
#outer #inner #main li.blurb dl.stats dd a:focus {
  color: #1E2A25 !important;
}

#outer #inner #main li.blurb dl.stats dd:after {
  display: block !important;
  margin: 3px 0 0 !important;
  color: #3F4E47 !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.2 !important;
}

#outer #inner #main li.blurb dl.stats dd.language:after {
  content: "Language" !important;
}

#outer #inner #main li.blurb dl.stats dd.words:after {
  content: "Words" !important;
}

#outer #inner #main li.blurb dl.stats dd.chapters:after {
  content: "Chapters" !important;
}

#outer #inner #main li.blurb dl.stats dd.collections:after {
  content: "Collections" !important;
}

#outer #inner #main li.blurb dl.stats dd.comments:after {
  content: "Comments" !important;
}

#outer #inner #main li.blurb dl.stats dd.kudos:after {
  content: "Kudos" !important;
}

#outer #inner #main li.blurb dl.stats dd.bookmarks:after {
  content: "Bookmarks" !important;
}

#outer #inner #main li.blurb dl.stats dd.hits:after {
  content: "Hits" !important;
}

#outer #inner #main li.blurb dl.stats dd.works:after {
  content: "Works" !important;
}

#outer #inner #main li.blurb dl.stats dd.prompts:after {
  content: "Prompts" !important;
}

#outer #inner #main li.blurb dl.stats dd.language {
  font-weight: 500 !important;
}

#outer #inner #main h2.heading img[title="Restricted"],
#outer #inner #main h4.heading img[title="Restricted"],
#outer #inner #main li.blurb h4.heading img[title="Restricted"] {
  display: inline-block !important;
  box-sizing: content-box !important;
  width: 0 !important;
  height: 19px !important;
  margin: 0 2px 0 7px !important;
  padding: 0 0 0 16px !important;
  vertical-align: -3px !important;
  opacity: 1 !important;
  background-image: radial-gradient(circle at 50% 12.5px, #1E2A25 0, #1E2A25 1.6px, rgba(0, 0, 0, 0) 2px), linear-gradient(90deg, rgba(0, 0, 0, 0) 7.25px, #1E2A25 7.25px, #1E2A25 8.75px, rgba(0, 0, 0, 0) 8.75px), radial-gradient(120% 90% at 30% 10%, #FAFCFA, #DFE7E2 55%, #BCC9C1), radial-gradient(circle at 50% 8px, rgba(0, 0, 0, 0) 0, rgba(0, 0, 0, 0) 3.3px, #55625C 3.7px, #A9B5AF 4.6px, #DDE4E0 5.1px, #6F7C76 6.1px, rgba(111, 124, 118, 0) 6.5px) !important;
  background-size: 100% 100%, 100% 4px, 100% 11px, 100% 8px !important;
  background-position: 0 0, 0 13.5px, 0 100%, 0 0 !important;
  background-repeat: no-repeat !important;
  border-radius: 8px 8px 3px 3px !important;
  box-shadow: 1px 2px 2px -0.5px rgba(22, 56, 46, 0.32) !important;
}

#outer #inner #main h2.heading img[title="Restricted"] {
  margin: 0 4px 0 14px !important;
  vertical-align: 6px !important;
  transform: scale(1.45) !important;
  transform-origin: 50% 100% !important;
}

#outer #inner #main ol.pagination {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin: 18px auto 26px !important;
  padding: 12px 0 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  list-style: none !important;
  text-align: center !important;
}

#outer #inner #main ol.pagination > li {
  position: relative !important;
  display: block !important;
  flex: 0 0 auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: 62px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-size: 13px !important;
  line-height: 1 !important;
}

#outer #inner #main ol.pagination > li:not(.previous):not(.next) {
  width: auto !important;
  min-width: 46px !important;
  background-image: linear-gradient(180deg, rgba(0, 0, 0, 0) 17px, rgba(22, 56, 46, 0.34) 17px, rgba(22, 56, 46, 0.15) 20px, rgba(255, 253, 247, 0.9) 22px, rgba(0, 0, 0, 0) 23px), linear-gradient(90deg, rgba(22, 56, 46, 0.42) 50%, rgba(255, 253, 247, 0.7) 50%) !important;
  background-size: 100% 100%, 2px 6px !important;
  background-position: 0 0, center 27px !important;
  background-repeat: no-repeat !important;
}

#outer #inner #main ol.pagination > li > a,
#outer #inner #main ol.pagination > li > a:link,
#outer #inner #main ol.pagination > li > a:visited {
  position: absolute !important;
  top: 38px !important;
  left: 0 !important;
  right: 0 !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 3px 0 !important;
  background: transparent !important;
  border: none !important;
  border-radius: 6px !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-size: 13px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  line-height: 1 !important;
  text-align: center !important;
  text-decoration: none !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
  transition: color 0.24s ease !important;
}

#outer #inner #main ol.pagination > li > a:hover,
#outer #inner #main ol.pagination > li > a:focus {
  background: transparent !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
}

#outer #inner #main ol.pagination > li.gap {
  padding: 41px 0 0 !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
  text-align: center !important;
}

#outer #inner #main ol.pagination > li > span.gap {
  position: absolute !important;
  top: 41px !important;
  left: 0 !important;
  right: 0 !important;
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
  line-height: 1 !important;
  text-align: center !important;
}

#outer #inner #main ol.pagination span.current,
#outer #inner #main ol.pagination em.current,
#outer #inner #main ol.pagination li.current > span,
#outer #inner #main ol.pagination > li > a.current,
#outer #inner #main ol.pagination > li > a.current:hover,
#outer #inner #main ol.pagination > li > a.current:focus,
#outer #inner #main ol.pagination > li > a[aria-current="page"] {
  position: relative !important;
  z-index: 1 !important;
  top: -6px !important;
  left: auto !important;
  right: auto !important;
  display: block !important;
  box-sizing: border-box !important;
  width: max-content !important;
  height: 44px !important;
  min-width: 36px !important;
  margin: 0 auto !important;
  padding: 6px 8px 0 !important;
  background: transparent !important;
  background-color: #E7EEEA !important;
  background-image: linear-gradient(#E0432F, #E0432F), radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  background-size: 2px 12px, auto, auto !important;
  background-position: center 26px, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  border: none !important;
  border-radius: 10px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  color: #1E2A25 !important;
  font-size: 15px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1 !important;
  text-align: center !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
}

#outer #inner #main ol.pagination span.current:before,
#outer #inner #main ol.pagination span.current:after,
#outer #inner #main ol.pagination em.current:after,
#outer #inner #main ol.pagination li.current > span:after {
  content: none !important;
}

#outer #inner #main ol.pagination > li.previous,
#outer #inner #main ol.pagination > li.next {
  padding: 2px 10px 0 !important;
}

#outer #inner #main ol.pagination > li.previous > a,
#outer #inner #main ol.pagination > li.next > a,
#outer #inner #main ol.pagination > li.previous > span,
#outer #inner #main ol.pagination > li.next > span {
  position: static !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  height: 36px !important;
  margin: 0 !important;
  padding: 11px 15px 0 !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 11px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-size: 13.5px !important;
  font-weight: 500 !important;
  line-height: 1 !important;
  text-decoration: none !important;
  white-space: nowrap !important;
  transition: box-shadow 0.32s ease !important;
}

#outer #inner #main ol.pagination > li.previous > a:hover,
#outer #inner #main ol.pagination > li.next > a:hover,
#outer #inner #main ol.pagination > li.previous > a:focus,
#outer #inner #main ol.pagination > li.next > a:focus {
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  color: #1E2A25 !important;
}

#outer #inner #main ol.pagination > li.previous > span,
#outer #inner #main ol.pagination > li.next > span,
#outer #inner #main ol.pagination > li > span.disabled {
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #45544D !important;
}

#outer #inner #main li.bookmark.blurb {
  display: flex !important;
  flex-direction: column !important;
}

#outer #inner #main li.bookmark.blurb > p.status {
  order: 1 !important;
  position: relative !important;
  top: 50px !important;
  right: auto !important;
  z-index: 1 !important;
  display: flex !important;
  flex-wrap: nowrap !important;
  align-items: center !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: 20px !important;
  margin: 18px 0 -20px !important;
  padding: 0 0 0 20px !important;
  overflow: visible !important;
  white-space: nowrap !important;
}

#outer #inner #main li.bookmark.blurb > div.user.module.group {
  order: 2 !important;
  margin-top: 0 !important;
}

#outer #inner #main li.bookmark.blurb > p.status a,
#outer #inner #main li.bookmark.blurb > p.status a:hover {
  display: flex !important;
  width: auto !important;
  height: auto !important;
  align-items: center !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
}

#outer #inner #main li.bookmark.blurb > p.status a > span {
  display: inline-flex !important;
  align-items: center !important;
  width: auto !important;
  height: 20px !important;
  margin: 0 14px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #inner #main li.bookmark.blurb > p.status a > span:after {
  color: #3F4E47 !important;
  font-size: 12px !important;
  font-weight: 500 !important;
}

#outer #inner #main li.blurb div.user.module.group {
  position: relative !important;
  display: flow-root !important;
  float: none !important;
  width: auto !important;
  overflow: visible !important;
  box-sizing: border-box !important;
  margin: 18px 0 0 !important;
  padding: 14px 18px 16px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #inner #main li.bookmark.blurb div.user.module h5.byline.heading {
  display: block !important;
  float: none !important;
  flex: 0 0 auto !important;
  align-self: flex-start !important;
  box-sizing: border-box !important;
  width: max-content !important;
  max-width: 70% !important;
  height: 26px !important;
  margin: 0 0 40px !important;
  padding: 6px 11px 0 !important;
  overflow: hidden !important;
  background: transparent !important;
  background-color: #E6ECE8 !important;
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0) 55%, rgba(22, 56, 46, 0.05)) !important;
  border: none !important;
  border-radius: 6px !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.13), inset 0 1px 0 rgba(255, 255, 255, 0.95), 1px 2px 3px rgba(22, 56, 46, 0.2), 0 1px 0 1px rgba(255, 253, 247, 0.4) !important;
  color: #3F4E47 !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.2 !important;
  text-overflow: ellipsis !important;
  white-space: nowrap !important;
}

#outer #inner #main li.bookmark.blurb div.user.module h5.byline.heading a {
  margin: 0 0 0 2px !important;
  color: #1E2A25 !important;
  font-weight: 700 !important;
  text-decoration: none !important;
}

#outer #inner #main li.bookmark.blurb div.user.module h5.byline.heading a:hover {
  color: #1E2A25 !important;
}

#outer #inner #main li.blurb div.user.module > p.datetime {
  position: absolute !important;
  top: 19px !important;
  right: 18px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #3F4E47 !important;
  font-size: 12px !important;
  font-weight: 400 !important;
}

#outer #inner #main li.blurb div.user.module > h6.meta.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #inner #main li.blurb div.user.module > blockquote.userstuff {
  margin: 0 0 12px !important;
  padding: 0 !important;
  font-size: 15px !important;
  line-height: 1.55 !important;
}

#outer #inner #main li.blurb div.user.module > ul.meta.tags {
  display: block !important;
  margin: 0 0 12px !important;
  line-height: normal !important;
}

#outer #inner #main li.blurb div.user.module > ul.meta.tags:after {
  content: none !important;
}

#outer #inner #main li.blurb div.user.module > ul.actions {
  margin: 4px 0 0 !important;
}

#outer #inner #main dl.statistics.meta {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 0 30px !important;
  padding: 22px 20px 24px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 28px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 2px 4px 5px -2px rgba(255, 253, 247, 0.6), inset -2px -4px 6px -3px rgba(22, 56, 46, 0.16), inset 0 -1px 0 rgba(22, 56, 46, 0.13), 0 0 4px rgba(12, 50, 34, 0.12), 0 2px 3px rgba(12, 50, 34, 0.22), 4px 9px 15px rgba(22, 56, 46, 0.17), 11px 25px 44px -10px rgba(24, 52, 54, 0.3) !important;
}

#outer #inner #main dl.statistics.meta dt,
#outer #inner #main dl.statistics.meta dd {
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  flex: 0 0 48% !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 1% !important;
  background: rgba(16, 84, 58, 0.06) !important;
  border: none !important;
  text-align: left !important;
}

#outer #inner #main dl.statistics.meta dt {
  order: 1 !important;
  padding: 13px 30px 0 16px !important;
  border-radius: 16px 16px 0 0 !important;
  background-image: linear-gradient(180deg, rgba(255, 253, 247, 0.18), rgba(255, 253, 247, 0.12)) !important;
  box-shadow: inset 0 2px 3px rgba(22, 56, 46, 0.2), inset 1px 0 0 rgba(22, 56, 46, 0.08), inset -1px 0 0 rgba(255, 253, 247, 0.4) !important;
  color: #3F4E47 !important;
  font-size: 12.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.3 !important;
}

#outer #inner #main dl.statistics.meta dd {
  order: 2 !important;
  padding: 3px 16px 13px !important;
  border-radius: 0 0 16px 16px !important;
  background-image: linear-gradient(180deg, rgba(255, 253, 247, 0.12), rgba(255, 253, 247, 0.03)) !important;
  box-shadow: inset 0 -1px 0 rgba(255, 253, 247, 0.85), inset 1px 0 0 rgba(22, 56, 46, 0.08), inset -1px 0 0 rgba(255, 253, 247, 0.4), 0 1px 0 rgba(255, 253, 247, 0.9) !important;
  color: #1E2A25 !important;
  font-size: 30px !important;
  font-weight: 300 !important;
  letter-spacing: 0 !important;
  line-height: 1.15 !important;
  white-space: nowrap !important;
}

#outer #inner #main dl.statistics.meta dt:nth-of-type(n+3) {
  order: 3 !important;
  margin-top: 12px !important;
}

#outer #inner #main dl.statistics.meta dd:nth-of-type(n+3) {
  order: 4 !important;
}

#outer #inner #main dl.statistics.meta dt:nth-of-type(n+5) {
  order: 5 !important;
}

#outer #inner #main dl.statistics.meta dd:nth-of-type(n+5) {
  order: 6 !important;
}

#outer #inner #main dl.statistics.meta dt:nth-of-type(n+7) {
  order: 7 !important;
}

#outer #inner #main dl.statistics.meta dd:nth-of-type(n+7) {
  order: 8 !important;
}

#outer #inner #main dl.statistics.meta dt:nth-of-type(n+9) {
  order: 9 !important;
}

#outer #inner #main dl.statistics.meta dd:nth-of-type(n+9) {
  order: 10 !important;
}

#outer #inner #main dl.statistics.meta:before,
#outer #inner #main dl.statistics.meta:after {
  content: none !important;
  display: none !important;
}

#outer #inner #main dl.statistics.meta dt:nth-of-type(odd):last-of-type,
#outer #inner #main dl.statistics.meta dd:nth-of-type(odd):last-of-type {
  flex-basis: 98% !important;
}

#outer #inner #main dl.statistics.meta dd:before {
  content: none !important;
}

#outer #inner #main dl.statistics.meta dt:after {
  content: "" !important;
  position: absolute !important;
  top: 16px !important;
  right: 15px !important;
  display: block !important;
  width: 7px !important;
  height: 7px !important;
  border-radius: 50% !important;
  background: #BAC6BF !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 40%, rgba(0, 0, 0, 0) 40%, rgba(22, 56, 46, 0.2)) !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.3), inset 0 -1px 1px rgba(255, 253, 247, 0.35), 0 0 0 1px rgba(22, 56, 46, 0.12), 0 1px 0 1px rgba(255, 253, 247, 0.55) !important;
}

#outer #inner #main dl.statistics.meta dt.kudos:after {
  background: #E0432F !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(224, 67, 47, 0.52), 0 0 13px 2px rgba(224, 67, 47, 0.17) !important;
}

#outer #inner #main dl.statistics.meta dd.kudos {
  color: #1E2A25 !important;
}

#outer #inner #main #stat_chart {
  margin: 0 0 34px !important;
  padding: 18px 16px 10px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border-radius: 26px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #inner #main #stat_chart svg rect[fill="#993333"] {
  fill: #F1F5F2 !important;
  stroke: rgba(22, 56, 46, 0.3) !important;
  stroke-width: 1px !important;
  transition: fill 0.32s ease !important;
}

#outer #inner #main #stat_chart svg g[clip-path] g rect[fill="#993333"]:first-child {
  fill: #E0432F !important;
  stroke: rgba(120, 24, 10, 0.45) !important;
}

#outer #inner #main #stat_chart svg g[clip-path] g rect[fill="#993333"]:hover {
  fill: #E2523B !important;
}

#outer #inner #main #stat_chart svg rect[fill="#cccccc"] {
  fill: rgba(22, 56, 46, 0.13) !important;
}

#outer #inner #main #stat_chart svg rect[fill="#333333"] {
  fill: rgba(22, 56, 46, 0.42) !important;
}

#outer #inner #main #stat_chart svg text {
  fill: #3F4E47 !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
}

#outer #inner #main #stat_chart svg text[font-weight="bold"] {
  fill: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #inner #main ul.statistics.index > li.fandom.listbox {
  position: relative !important;
  display: block !important;
  box-sizing: border-box !important;
  margin: 0 0 22px !important;
  padding: 16px 46px 18px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 10px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #inner #main ul.statistics.index > li.fandom.listbox:before,
#outer #inner #main ul.statistics.index > li.fandom.listbox:after {
  content: "" !important;
  position: absolute !important;
  top: 1px !important;
  bottom: 1px !important;
  display: block !important;
  visibility: visible !important;
  width: 26px !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background-image: repeating-linear-gradient(90deg, rgba(255, 255, 255, 0.08) 0, rgba(255, 255, 255, 0.08) 1px, rgba(22, 56, 46, 0.03) 1px, rgba(22, 56, 46, 0.03) 2px), linear-gradient(160deg, #EFF4F1, #DAE2DD 55%, #CAD4CE) !important;
  background-size: 100% 100%, 100% 100% !important;
  background-position: 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
}

#outer #inner #main ul.statistics.index > li.fandom.listbox:before {
  left: 1px !important;
  border-radius: 9px 0 0 9px !important;
  box-shadow: inset -1px 0 0 rgba(22, 56, 46, 0.2), inset -2px 0 0 rgba(255, 253, 247, 0.7), inset 1px 1px 0 rgba(255, 253, 247, 0.9), inset 0 -1px 1px rgba(22, 56, 46, 0.12) !important;
}

#outer #inner #main ul.statistics.index > li.fandom.listbox:after {
  right: 1px !important;
  border-radius: 0 9px 9px 0 !important;
  box-shadow: inset 1px 0 0 rgba(255, 253, 247, 0.7), inset 2px 0 0 rgba(22, 56, 46, 0.18), inset 0 1px 0 rgba(255, 253, 247, 0.9), inset -1px -1px 1px rgba(22, 56, 46, 0.14) !important;
}

#outer #inner #main ul.statistics.index > li.fandom.listbox > h5.heading {
  display: flex !important;
  align-items: center !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-size: 15px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  line-height: 1.3 !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
  text-transform: none !important;
}

#outer #inner #main ul.statistics.index > li.fandom.listbox > h5.heading:before {
  content: "" !important;
  flex: none !important;
  width: 8px !important;
  height: 8px !important;
  margin: 0 10px 0 0 !important;
  border-radius: 50% !important;
  background: #23A061 !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 7px 1px rgba(35, 160, 97, 0.5) !important;
}

#outer #inner #main ul.statistics.index > li.fandom.listbox > ul.index {
  display: block !important;
  margin: 0 !important;
  padding: 2px 16px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 12px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #inner #main ul.statistics.index > li.fandom.listbox > ul.index > li {
  display: block !important;
  margin: 0 !important;
  padding: 12px 0 10px !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #inner #main ul.statistics.index > li.fandom.listbox > ul.index > li + li {
  box-shadow: inset 0 1px 0 rgba(22, 56, 46, 0.16), inset 0 2px 0 rgba(255, 253, 247, 0.75) !important;
}

#outer #inner #main ul.statistics.index li > dl {
  display: block !important;
  margin: 0 !important;
}

#outer #inner #main ul.statistics.index li > dl > dt {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  color: #45544D !important;
  font-size: 14px !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
}

#outer #inner #main ul.statistics.index li > dl > dt > a {
  margin: 0 8px 0 0 !important;
  color: #1E2A25 !important;
  font-weight: 700 !important;
  text-decoration: none !important;
}

#outer #inner #main ul.statistics.index li > dl > dt > a:hover {
  color: #1E2A25 !important;
}

#outer #inner #main ul.statistics.index li > dl > dt .words {
  color: #45544D !important;
  font-size: 12.5px !important;
  font-weight: 300 !important;
}

#outer #inner #main ul.statistics.index li > dl > dd {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #inner #main ul.statistics.index dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  margin: 0 -3px !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
}

#outer #inner #main ul.statistics.index dl.stats dt {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #inner #main ul.statistics.index dl.stats dd {
  position: relative !important;
  z-index: 0 !important;
  display: block !important;
  float: none !important;
  flex: 1 1 86px !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  max-width: 170px !important;
  margin: 0 4px 6px !important;
  padding: 6px 2px 21px !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  line-height: 1.2 !important;
  text-align: center !important;
  white-space: nowrap !important;
}

#outer #inner #main ul.statistics.index dl.stats dd:before {
  content: "" !important;
  position: absolute !important;
  display: block !important;
  z-index: -1 !important;
  top: 0 !important;
  left: 0 !important;
  right: 0 !important;
  height: 29px !important;
  border-radius: 8px !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #inner #main ul.statistics.index dl.stats dd:after {
  position: absolute !important;
  left: 0 !important;
  right: 0 !important;
  bottom: 2px !important;
  color: #3F4E47 !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.2 !important;
  overflow: hidden !important;
  text-overflow: ellipsis !important;
}

#outer #inner #main ul.statistics.index dl.stats dd.subscriptions:after {
  content: "Subscriptions" !important;
}

#outer #inner #main ul.statistics.index dl.stats dd.hits:after {
  content: "Hits" !important;
}

#outer #inner #main ul.statistics.index dl.stats dd.kudos:after {
  content: "Kudos" !important;
}

#outer #inner #main ul.statistics.index dl.stats dd.comments:after {
  content: "Comment Threads" !important;
}

#outer #inner #main ul.statistics.index dl.stats dd.bookmarks:after {
  content: "Bookmarks" !important;
}

#outer #inner #main .splash .favorite ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  margin: 0 !important;
  padding: 14px 0 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  list-style: none !important;
}

#outer #inner #main .splash .favorite ul > li {
  position: relative !important;
  display: block !important;
  float: none !important;
  flex: 0 0 48% !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  margin: 0 4% 26px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(2n) {
  margin-right: 0 !important;
}

#outer #inner #main .splash .favorite ul > li:before {
  content: "" !important;
  position: absolute !important;
  top: -12px !important;
  left: 50% !important;
  display: block !important;
  width: 6px !important;
  height: 6px !important;
  margin: 0 0 0 -3px !important;
  border-radius: 50% !important;
  background: #BAC6BF !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 40%, rgba(0, 0, 0, 0) 40%, rgba(22, 56, 46, 0.2)) !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.3), inset 0 -1px 1px rgba(255, 253, 247, 0.35), 0 0 0 1px rgba(22, 56, 46, 0.12), 0 1px 0 1px rgba(255, 253, 247, 0.55) !important;
  transition: background-color 0.32s ease, box-shadow 0.32s ease !important;
}

#outer #inner #main .splash .favorite ul > li:hover:before,
#outer #inner #main .splash .favorite ul > li:focus-within:before {
  background: #E0432F !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 7px 1px rgba(224, 67, 47, 0.42) !important;
}

#outer #inner #main .splash .favorite ul > li > a {
  position: relative !important;
  display: flex !important;
  align-items: flex-end !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-width: 0 !important;
  max-width: none !important;
  height: 100% !important;
  min-height: 78px !important;
  margin: 0 !important;
  padding: 34px 14px 13px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 13px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-size: 13px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.25 !important;
  text-align: left !important;
  text-decoration: none !important;
  white-space: normal !important;
  transition: box-shadow 0.32s ease, color 0.32s ease !important;
}

#outer #inner #main .splash .favorite ul > li > a:hover,
#outer #inner #main .splash .favorite ul > li > a:focus {
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  color: #1E2A25 !important;
}

#outer #inner #main .splash .favorite ul > li > a:active {
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #inner #main .splash .favorite ul > li > a:before {
  position: absolute !important;
  top: 11px !important;
  left: 14px !important;
  display: block !important;
  color: #45544D !important;
  font-size: 19px !important;
  font-weight: 300 !important;
  letter-spacing: 0 !important;
  line-height: 1 !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(1) > a:before {
  content: "1" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(2) > a:before {
  content: "2" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(3) > a:before {
  content: "3" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(4) > a:before {
  content: "4" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(5) > a:before {
  content: "5" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(6) > a:before {
  content: "6" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(7) > a:before {
  content: "7" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(8) > a:before {
  content: "8" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(9) > a:before {
  content: "9" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(10) > a:before {
  content: "10" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(11) > a:before {
  content: "11" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(12) > a:before {
  content: "12" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(13) > a:before {
  content: "13" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(14) > a:before {
  content: "14" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(15) > a:before {
  content: "15" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(16) > a:before {
  content: "16" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(17) > a:before {
  content: "17" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(18) > a:before {
  content: "18" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(19) > a:before {
  content: "19" !important;
}

#outer #inner #main .splash .favorite ul > li:nth-child(20) > a:before {
  content: "20" !important;
}

#outer #inner #main .splash .readings.module > h3.heading {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 0 0 4px !important;
}

#outer #inner #main .splash .readings.module > h3.heading:before {
  content: "" !important;
  flex: none !important;
  display: block !important;
  width: 30px !important;
  height: 30px !important;
  margin: 0 12px 0 0 !important;
  border-radius: 50% !important;
  background-image: linear-gradient(90deg, rgba(0, 0, 0, 0) 14px, #1E2A25 14px, #1E2A25 16px, rgba(0, 0, 0, 0) 16px), linear-gradient(0deg, rgba(0, 0, 0, 0) 14px, #E0432F 14px, #E0432F 16px, rgba(0, 0, 0, 0) 16px), radial-gradient(circle, #F5F8F6, #D8E1DB 70%) !important;
  background-size: 30px 15px, 11px 30px, 100% 100% !important;
  background-position: 0 0, 15px 0, 0 0 !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
}

#outer #inner #main .splash .readings.module > h3.heading span.title {
  margin: 0 auto 0 0 !important;
}

#outer #inner #main .splash .readings.module > h3.heading span.link,
#outer #inner #main .splash .messages.module > h3.heading span.link {
  font-size: 13px !important;
  font-weight: 500 !important;
  letter-spacing: 0.01em !important;
}

#outer #inner #main .splash .readings.module > h3.heading span.link a {
  display: inline-block !important;
  margin: 4px 0 !important;
  padding: 9px 14px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border-radius: 11px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  line-height: 1 !important;
  text-decoration: none !important;
}

#outer #inner #main .splash .readings.module > h3.heading span.link a:hover,
#outer #inner #main .splash .readings.module > h3.heading span.link a:focus {
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  color: #1E2A25 !important;
}

#outer #inner #main .splash .readings.module > p.note {
  margin: 0 0 16px 42px !important;
  color: #3F4E47 !important;
  font-size: 13.5px !important;
}

#outer #inner #main .splash .readings.module > ol.reading.index {
  position: relative !important;
  margin: 0 !important;
  padding: 16px 14px 0 30px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 26px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  list-style: none !important;
}

#outer #inner #main .splash .readings.module > ol.reading.index > li.blurb {
  margin: 0 0 16px !important;
  padding: 20px 20px 22px !important;
  border-radius: 26px !important;
}

#outer #inner #main .splash .readings.module > ol.reading.index > li.blurb:before {
  content: "" !important;
  position: absolute !important;
  top: 30px !important;
  left: -20px !important;
  display: block !important;
  width: 8px !important;
  height: 8px !important;
  border-radius: 50% !important;
  background: #BAC6BF !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 40%, rgba(0, 0, 0, 0) 40%, rgba(22, 56, 46, 0.2)) !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.3), inset 0 -1px 1px rgba(255, 253, 247, 0.35), 0 0 0 1px rgba(22, 56, 46, 0.12), 0 1px 0 1px rgba(255, 253, 247, 0.55) !important;
}

#outer #inner #main .splash .readings.module > ol.reading.index > li.blurb:first-child:before {
  background: #23A061 !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 4px 1px rgba(35, 160, 97, 0.6), 0 0 13px 2px rgba(35, 160, 97, 0.2) !important;
}

#outer #inner #main li.reading.blurb div.user.module h4.viewed.heading {
  margin: 0 0 10px !important;
  padding: 0 !important;
  color: #3F4E47 !important;
  font-size: 13.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  line-height: 1.45 !important;
}

#outer #inner #main li.reading.blurb div.user.module h4.viewed.heading span {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #inner #main li.reading.blurb div.user.module ul.actions {
  margin: 0 !important;
}

#outer #inner #main .splash .messages.module {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-end !important;
  padding: 20px 22px 80px !important;
  border-radius: 28px !important;
}

#outer #inner #main .splash .messages.module > h3.heading,
#outer #inner #main .splash .messages.module > div.flash,
#outer #inner #main .splash .messages.module > p.note,
#outer #inner #main .splash .messages.module > div.dynamic {
  order: 1 !important;
  flex: 0 0 100% !important;
}

#outer #inner #main .splash .messages.module > h3.heading {
  display: flex !important;
  align-items: center !important;
  margin: 0 0 14px !important;
}

#outer #inner #main .splash .messages.module > h3.heading span.title:before {
  content: "" !important;
  display: inline-block !important;
  width: 8px !important;
  height: 8px !important;
  margin: 0 10px 2px 2px !important;
  border-radius: 50% !important;
  background: #E0432F !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 8px 2px rgba(224, 67, 47, 0.42) !important;
  vertical-align: middle !important;
}

#outer #inner #main .splash .messages.module > h3.heading span.link {
  position: absolute !important;
  left: 22px !important;
  bottom: 22px !important;
}

#outer #inner #main .splash .messages.module > h3.heading span.link a {
  position: relative !important;
  display: inline-block !important;
  height: 42px !important;
  box-sizing: border-box !important;
  padding: 14px 18px 0 40px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border-radius: 12px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-size: 14px !important;
  line-height: 1 !important;
  text-decoration: none !important;
  transition: box-shadow 0.32s ease !important;
}

#outer #inner #main .splash .messages.module > h3.heading span.link a:before {
  content: "" !important;
  position: absolute !important;
  top: 15px !important;
  left: 17px !important;
  width: 0 !important;
  height: 0 !important;
  border-top: 6px solid rgba(0, 0, 0, 0) !important;
  border-bottom: 6px solid rgba(0, 0, 0, 0) !important;
  border-left: 10px solid #E0432F !important;
}

#outer #inner #main .splash .messages.module > h3.heading span.link a:hover,
#outer #inner #main .splash .messages.module > h3.heading span.link a:focus {
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  color: #1E2A25 !important;
}

#outer #inner #main .splash .messages.module > h3.heading span.link a:active {
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #inner #main .splash .messages.module:after {
  content: "" !important;
  order: 3 !important;
  display: block !important;
  visibility: visible !important;
  flex: 0 0 100px !important;
  width: 100px !important;
  height: 100px !important;
  margin: 0 0 0 24px !important;
  border-radius: 50% !important;
  background-color: rgba(22, 70, 52, 0.06) !important;
  background-image: radial-gradient(circle at 45% 42%, rgba(12, 28, 22, 0.78) 0, rgba(12, 28, 22, 0.66) 1.2px, rgba(12, 28, 22, 0) 1.9px), radial-gradient(circle at 58% 62%, rgba(255, 253, 247, 0.85) 0, rgba(255, 253, 247, 0.85) 1.4px, rgba(255, 253, 247, 0) 2px), radial-gradient(circle at 45% 42%, rgba(12, 28, 22, 0.78) 0, rgba(12, 28, 22, 0.66) 1.2px, rgba(12, 28, 22, 0) 1.9px), radial-gradient(circle at 58% 62%, rgba(255, 253, 247, 0.85) 0, rgba(255, 253, 247, 0.85) 1.4px, rgba(255, 253, 247, 0) 2px), radial-gradient(circle at 50% 50%, rgba(22, 56, 46, 0) 58%, rgba(22, 56, 46, 0.1) 70%) !important;
  background-size: 8px 7px, 8px 7px, 8px 7px, 8px 7px, 100% 100% !important;
  background-position: 2px 2px, 2px 2px, 6px 5.5px, 6px 5.5px, 0 0 !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), 0 0 0 6px rgba(226, 233, 229, 0.7), 0 0 0 7px rgba(22, 56, 46, 0.14), 0 1px 0 7px rgba(255, 253, 247, 0.75) !important;
}

#outer #inner #main .splash .messages.module > ul.comment {
  order: 2 !important;
  flex: 1 1 300px !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  margin: 6px !important;
  padding: 6px 16px !important;
  background: #CFDACB !important;
  background-image: linear-gradient(168deg, rgba(255, 255, 255, 0.42), rgba(255, 255, 255, 0.1) 34%, rgba(255, 255, 255, 0) 36%), linear-gradient(180deg, rgba(32, 54, 38, 0.12), rgba(32, 54, 38, 0) 24px), radial-gradient(130% 100% at 50% 40%, #D8E2D3, #C3D0BF) !important;
  border: none !important;
  border-radius: 10px !important;
  box-shadow: inset 0 2px 4px rgba(20, 44, 32, 0.32), inset 0 0 0 1px rgba(20, 44, 32, 0.22), 0 1px 0 rgba(255, 253, 247, 0.9), 0 0 0 5px rgba(232, 238, 234, 0.85), 0 0 0 6px rgba(22, 56, 46, 0.18), 0 2px 0 6px rgba(255, 253, 247, 0.55) !important;
  list-style: none !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment {
  position: relative !important;
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 11px 0 11px 18px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #17251D !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment + li.comment {
  box-shadow: inset 0 1px 0 rgba(23, 37, 29, 0.16), inset 0 2px 0 rgba(255, 255, 255, 0.25) !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment:before {
  content: "" !important;
  position: absolute !important;
  top: 17px !important;
  left: 1px !important;
  display: block !important;
  width: 7px !important;
  height: 7px !important;
  border-radius: 2px !important;
  background: #1B2B22 !important;
  background-image: none !important;
  box-shadow: 1px 1px 0 rgba(23, 37, 29, 0.14) !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment:after {
  content: none !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > div.icon {
  display: none !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > h4.heading {
  position: static !important;
  display: block !important;
  min-height: 0 !important;
  margin: 0 0 3px !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #2C3C33 !important;
  font-size: 12.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.4 !important;
  text-shadow: 1px 1px 0 rgba(23, 37, 29, 0.1) !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > h4.heading a {
  color: #17251D !important;
  font-weight: 700 !important;
  text-decoration: none !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > h4.heading a:hover {
  text-decoration: underline !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > h4.heading .datetime {
  display: inline !important;
  float: none !important;
  margin: 0 0 0 6px !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #3D4E44 !important;
  font-size: 11.5px !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > blockquote.userstuff {
  min-height: 0 !important;
  margin: 0 0 9px !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #17251D !important;
  font-size: 14px !important;
  line-height: 1.45 !important;
  text-shadow: 1px 1px 0 rgba(23, 37, 29, 0.1) !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > blockquote.userstuff p {
  margin: 0 !important;
  color: #17251D !important;
  font-size: 14px !important;
  line-height: 1.45 !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-start !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > ul.actions > li {
  display: block !important;
  margin: 0 6px 0 0 !important;
  padding: 0 !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > ul.actions form {
  display: block !important;
  margin: 0 !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > ul.actions a,
#outer #inner #main .splash .messages.module > ul.comment > li.comment > ul.actions input[type="submit"],
#outer #inner #main .splash .messages.module > ul.comment > li.comment > ul.actions button {
  display: inline-block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: 21px !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 8px !important;
  background: #24352B !important;
  background-image: none !important;
  border: none !important;
  border-radius: 4px !important;
  box-shadow: 1px 1px 0 rgba(23, 37, 29, 0.12) !important;
  color: #D3DECF !important;
  font-family: "Andale Mono", AndaleMono, Monaco, Menlo, Consolas, "DejaVu Sans Mono", "Courier New", monospace !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.02em !important;
  line-height: 21px !important;
  text-decoration: none !important;
  text-shadow: none !important;
  cursor: pointer !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > ul.actions a:hover,
#outer #inner #main .splash .messages.module > ul.comment > li.comment > ul.actions a:focus,
#outer #inner #main .splash .messages.module > ul.comment > li.comment > ul.actions input[type="submit"]:hover,
#outer #inner #main .splash .messages.module > ul.comment > li.comment > ul.actions input[type="submit"]:focus {
  background: #0F1C15 !important;
  color: #EEF4EC !important;
}

#outer #inner #main .splash {
  margin: 0 0 0 -34px !important;
}

#outer #inner #main .splash > * {
  margin: 0 0 34px 34px !important;
}

#outer #inner #main #inbox-form ol.comment.index ul.actions input[type="checkbox"],
#outer #inner #main #bookmark-form input[type="checkbox"],
#outer #inner #main form.filters input[type="checkbox"] {
  appearance: none !important;
  position: relative !important;
  display: inline-block !important;
  flex: none !important;
  box-sizing: border-box !important;
  width: 40px !important;
  height: 22px !important;
  min-width: 40px !important;
  min-height: 22px !important;
  max-width: 40px !important;
  max-height: 22px !important;
  margin: 0 10px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-color: rgba(22, 70, 52, 0.07) !important;
  background-image: radial-gradient(circle at 9px 8px, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0) 5px), radial-gradient(circle at 11px 11px, #F1F5F2 0, #E1E9E4 5px, #C4CFC8 8.5px, rgba(12, 50, 34, 0.4) 9.3px, rgba(12, 50, 34, 0) 10px), radial-gradient(circle at 12px 13.5px, rgba(12, 50, 34, 0.3) 7px, rgba(12, 50, 34, 0) 11px), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  background-position: 0 0, 0 0 !important;
  background-size: auto, auto !important;
  background-repeat: no-repeat !important;
  background-clip: border-box !important;
  border: none !important;
  border-radius: 11px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transition: background-position 0.32s ease, background-color 0.32s ease, box-shadow 0.32s ease !important;
}

#outer #inner #main #inbox-form ol.comment.index ul.actions input[type="checkbox"]:hover,
#outer #inner #main #bookmark-form input[type="checkbox"]:hover,
#outer #inner #main form.filters input[type="checkbox"]:hover {
  background-color: rgba(22, 70, 52, 0.1) !important;
}

#outer #inner #main #inbox-form ol.comment.index ul.actions input[type="checkbox"]:checked,
#outer #inner #main #bookmark-form input[type="checkbox"]:checked,
#outer #inner #main form.filters input[type="checkbox"]:checked {
  padding: 0 !important;
  background-color: rgba(35, 160, 97, 0.3) !important;
  background-position: 18px 0, 18px 0, 18px 0, 0 0 !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12), inset 0 0 6px rgba(35, 160, 97, 0.35) !important;
}

#outer #inner #main #bookmark-form input#bookmark_rec:checked,
#outer #inner #main form.filters dd.exclude input[type="checkbox"]:checked {
  background-color: rgba(224, 67, 47, 0.3) !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12), inset 0 0 6px rgba(224, 67, 47, 0.35) !important;
}

#outer #inner #main #inbox-form ol.comment.index ul.actions input[type="checkbox"]:before,
#outer #inner #main #inbox-form ol.comment.index ul.actions input[type="checkbox"]:after,
#outer #inner #main #bookmark-form input[type="checkbox"]:before,
#outer #inner #main #bookmark-form input[type="checkbox"]:after,
#outer #inner #main form.filters input[type="checkbox"]:before,
#outer #inner #main form.filters input[type="checkbox"]:after {
  content: none !important;
}

#outer #inner #main form.filters input[type="radio"] {
  appearance: none !important;
  position: relative !important;
  display: inline-block !important;
  flex: none !important;
  box-sizing: border-box !important;
  width: 22px !important;
  height: 22px !important;
  min-width: 22px !important;
  min-height: 22px !important;
  max-width: 22px !important;
  max-height: 22px !important;
  margin: 0 10px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-color: #E7EEEA !important;
  background-image: radial-gradient(circle, rgba(22, 56, 46, 0.18) 0, rgba(22, 56, 46, 0.18) 3px, rgba(22, 56, 46, 0) 4px), radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  background-clip: border-box !important;
  border: none !important;
  border-radius: 50% !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2) !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transition: box-shadow 0.32s ease !important;
}

#outer #inner #main form.filters input[type="radio"]:checked {
  padding: 0 !important;
  background-image: radial-gradient(circle, #B8F0D2 0, #23A061 3.4px, rgba(35, 160, 97, 0.4) 4.6px, rgba(35, 160, 97, 0) 8px), radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.95), inset 1px 2px 2px -1px rgba(255, 253, 247, 0.65), inset -1px -3px 3px -1.5px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.35), 0 0 2px rgba(12, 50, 34, 0.13), 0 0.5px 1px rgba(12, 50, 34, 0.24), 1px 2.5px 3.5px rgba(22, 56, 46, 0.18), 3px 6px 10px -3px rgba(24, 52, 54, 0.2), 0 0 6px rgba(35, 160, 97, 0.3) !important;
}

#outer #inner #main form.filters input[type="radio"]:before,
#outer #inner #main form.filters input[type="radio"]:after {
  content: none !important;
}

#outer #inner #main #inbox-form ol.comment.index {
  margin: 0 0 8px !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  list-style: none !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment {
  position: relative !important;
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-height: 96px !important;
  margin: 0 0 18px !important;
  padding: 18px 20px 12px 96px !important;
  background: transparent !important;
  background-image: linear-gradient(160deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0.02) 75%, rgba(22, 56, 46, 0.03)) !important;
  border: none !important;
  border-radius: 22px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment:before {
  content: "" !important;
  position: absolute !important;
  top: 16px !important;
  bottom: 16px !important;
  left: 14px !important;
  display: block !important;
  width: 6px !important;
  height: auto !important;
  margin: 0 !important;
  border-radius: 3px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: none !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment.unread:before {
  background: #F05A40 !important;
  background-image: linear-gradient(90deg, rgba(255, 255, 255, 0.55), rgba(255, 255, 255, 0) 60%) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.25), 0 0 9px 1px rgba(224, 67, 47, 0.5), 0 1px 0 1px rgba(255, 253, 247, 0.6) !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment:after {
  content: none !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > div.icon {
  position: absolute !important;
  top: 18px !important;
  left: 34px !important;
  float: none !important;
  margin: 0 !important;
  border: none !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > h4.heading {
  position: static !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
  font-weight: 300 !important;
  letter-spacing: 0 !important;
  line-height: 1.45 !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > h4.heading a {
  color: #1E2A25 !important;
  font-weight: 700 !important;
  text-decoration: none !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > h4.heading a:first-child {
  color: #1E2A25 !important;
  font-size: 14.5px !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > h4.heading a:hover {
  text-decoration: underline !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > h4.heading .datetime {
  display: table !important;
  float: none !important;
  margin: 6px 0 0 !important;
  padding: 4px 10px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #3F4E47 !important;
  font-size: 11.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.01em !important;
  line-height: 1.2 !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > blockquote.userstuff {
  min-height: 0 !important;
  margin: 12px 0 14px !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  font-size: 15.5px !important;
  line-height: 1.5 !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment.read > blockquote.userstuff,
#outer #inner #main #inbox-form ol.comment.index > li.comment.read > blockquote.userstuff p {
  color: #3F4E47 !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-start !important;
  margin: 0 !important;
  padding: 0 !important;
  float: none !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > ul.actions > li {
  display: block !important;
  margin: 0 10px 6px 0 !important;
  padding: 0 !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > ul.actions label {
  display: inline-flex !important;
  align-items: center !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
  font-weight: 500 !important;
  cursor: pointer !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > ul.actions span.unread,
#outer #inner #main #inbox-form ol.comment.index > li.comment > ul.actions span.replied {
  display: inline-flex !important;
  align-items: center !important;
  margin: 0 4px 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
  color: #3F4E47 !important;
  font-size: 12.5px !important;
  font-weight: 500 !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > ul.actions span.unread:before,
#outer #inner #main #inbox-form ol.comment.index > li.comment > ul.actions span.replied:before {
  content: "" !important;
  display: block !important;
  width: 7px !important;
  height: 7px !important;
  margin: 0 7px 0 0 !important;
  border-radius: 50% !important;
  background: #E0432F !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 6px 1px rgba(224, 67, 47, 0.42) !important;
}

#outer #inner #main #inbox-form ol.comment.index > li.comment > ul.actions span.replied:before {
  background: #23A061 !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 6px 1px rgba(35, 160, 97, 0.5) !important;
}

#outer #inner #main #bookmark-form p:not([class]) {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 6px 0 20px !important;
}

#outer #inner #main #bookmark-form p:not([class]) label {
  display: inline-block !important;
  margin: 6px 26px 6px 0 !important;
  color: #1E2A25 !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  cursor: pointer !important;
}

#outer #inner #main form.filters dd.sort {
  display: flex !important;
  align-items: center !important;
}

#outer #inner #main form.filters dd.sort:before {
  content: "" !important;
  flex: none !important;
  display: block !important;
  width: 36px !important;
  height: 36px !important;
  margin: 0 12px 0 0 !important;
  border-radius: 50% !important;
  background-color: #DCE4DF !important;
  background-image: linear-gradient(55deg, rgba(0, 0, 0, 0) 40%, #E0432F 40%, #E0432F 60%, rgba(0, 0, 0, 0) 60%), radial-gradient(circle closest-side, #E6EDE8 0, #DCE4DF 72%, rgba(0, 0, 0, 0) 75%), repeating-conic-gradient(from 0deg, rgba(255, 253, 247, 0.55) 0deg, rgba(22, 56, 46, 0.15) 6deg, rgba(255, 253, 247, 0.55) 12deg), linear-gradient(155deg, #EFF4F0, #B8C5BD) !important;
  background-size: 3px 10px, 100% 100%, 100% 100%, 100% 100% !important;
  background-position: 20px 6px, 0 0, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 0.85), inset 0 -1px 1px rgba(22, 56, 46, 0.25), inset 0 0 0 0.5px rgba(22, 56, 46, 0.1), inset 0 0 0 0 rgba(22, 56, 46, 0), 0 0 0 0.5px rgba(22, 56, 46, 0.26), 0 1px 1px rgba(22, 56, 46, 0.3), 2px 4px 7px rgba(22, 56, 46, 0.22), 6px 13px 22px -4px rgba(22, 56, 46, 0.26) !important;
}

#outer #inner #main form.filters dd.sort select {
  flex: 1 1 auto !important;
  min-width: 0 !important;
}

#outer #inner #main form.filters dd.tags.group,
#outer #inner #main form.filters dd.more.group {
  display: block !important;
  box-sizing: border-box !important;
  margin: 0 0 18px !important;
  padding: 6px 6px 2px !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 3px 7px 14px rgba(22, 56, 46, 0.2), inset -3px -5px 8px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #inner #main form.filters dt.exclude.heading,
#outer #inner #main form.filters dt.exclude.heading h4.heading {
  color: #1E2A25 !important;
}

#outer #inner #main ol.chapter.index {
  display: block !important;
  max-width: 820px !important;
  margin: 0 0 34px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  list-style: none !important;
}

#outer #inner #main ol.chapter.index:before,
#outer #inner #main ol.chapter.index:after {
  content: none !important;
  display: none !important;
}

#outer #inner #main ol.chapter.index > li {
  position: relative !important;
  display: block !important;
  float: none !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #inner #main ol.chapter.index > li > a {
  position: relative !important;
  display: block !important;
  box-sizing: border-box !important;
  min-height: 44px !important;
  margin: 0 !important;
  padding: 13px 132px 12px 38px !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 13px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: #1E2A25 !important;
  font-size: 14.5px !important;
  font-weight: 500 !important;
  line-height: 1.3 !important;
  text-decoration: none !important;
  transition: box-shadow 0.32s ease, color 0.32s ease !important;
}

#outer #inner #main ol.chapter.index > li > a:before {
  content: "" !important;
  position: absolute !important;
  top: 50% !important;
  left: 16px !important;
  display: block !important;
  width: 7px !important;
  height: 7px !important;
  margin: -3.5px 0 0 !important;
  border-radius: 50% !important;
  background: #BAC6BF !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 40%, rgba(0, 0, 0, 0) 40%, rgba(22, 56, 46, 0.2)) !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.3), inset 0 -1px 1px rgba(255, 253, 247, 0.35), 0 0 0 1px rgba(22, 56, 46, 0.12), 0 1px 0 1px rgba(255, 253, 247, 0.55) !important;
}

#outer #inner #main ol.chapter.index > li > a:hover,
#outer #inner #main ol.chapter.index > li > a:focus {
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
  color: #1E2A25 !important;
}

#outer #inner #main ol.chapter.index > li > a:hover:before,
#outer #inner #main ol.chapter.index > li > a:focus:before {
  background: #E0432F !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0.45) 16%, rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 58%, rgba(255, 255, 230, 0.45), rgba(255, 255, 230, 0) 52%), radial-gradient(circle at 50% 42%, rgba(0, 0, 0, 0) 48%, rgba(0, 0, 0, 0.24)) !important;
  box-shadow: 0 0 0 1px rgba(22, 56, 46, 0.26), 0 1px 0 1px rgba(255, 253, 247, 0.6), 0 0 6px 1px rgba(224, 67, 47, 0.42) !important;
}

#outer #inner #main ol.chapter.index > li > a:active {
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #inner #main ol.chapter.index > li > .datetime {
  position: absolute !important;
  top: 50% !important;
  right: 10px !important;
  display: block !important;
  margin: -12px 0 0 !important;
  padding: 5px 10px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border-radius: 999px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
  color: #3F4E47 !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  line-height: 1.2 !important;
  white-space: nowrap !important;
}

#outer #inner #main #workskin .userstuff.module,
#outer #inner #main #workskin div.userstuff[role="article"],
#outer #inner #main #workskin .chapter > .userstuff,
#outer #inner #main #workskin #chapters > .userstuff {
  background: #D5E0D9 !important;
  background-image: radial-gradient(130% 70% at 16% 0%, rgba(255, 253, 247, 0.38), rgba(255, 253, 247, 0.1) 46%, rgba(255, 253, 247, 0) 72%), linear-gradient(180deg, rgba(22, 56, 46, 0.05), rgba(22, 56, 46, 0) 140px) !important;
  border-radius: 26px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.3), inset 4px 10px 20px rgba(22, 56, 46, 0.2), inset -3px -5px 9px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), inset 0 0 0 1px rgba(22, 56, 46, 0.06) !important;
}

#outer #inner #main #workskin .userstuff,
#outer #inner #main #workskin .userstuff p,
#outer #inner #main #workskin .userstuff li,
#outer #inner #main #workskin .userstuff dd {
  color: #1B2A23 !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.35) !important;
}

#outer #inner #main #workskin .userstuff blockquote {
  margin: 1.6em 0 !important;
  padding: 0.9em 1.3em !important;
  background: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  border: none !important;
  border-radius: 14px !important;
  box-shadow: inset 0 1px 1px rgba(12, 50, 34, 0.28), inset 1px 2px 5px rgba(22, 56, 46, 0.18), inset -1px -1.5px 2px rgba(255, 253, 247, 0.5), inset 0 -1px 0 rgba(255, 253, 247, 0.75), 0 1px 0 rgba(255, 253, 247, 0.85), 0 -0.5px 0 rgba(12, 50, 34, 0.12) !important;
}

#outer #inner #main #workskin .userstuff hr {
  display: block !important;
  width: 140px !important;
  max-width: 50% !important;
  height: 2px !important;
  margin: 2em auto !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: inset 0 1px 0 rgba(22, 56, 46, 0.24), inset 0 -1px 0 rgba(255, 253, 247, 0.85) !important;
}

#outer #inner #main .flash,
#outer #inner #main .notice:not(.muted),
#outer #inner #main .comment_notice,
#outer #inner #main .kudos_notice {
  border-radius: 16px !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), inset 26px 0 24px -14px rgba(35, 160, 97, 0.22) !important;
}

#outer #inner #main .caution,
#outer #inner #main .flash.caution {
  border-radius: 16px !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), inset 26px 0 24px -14px rgba(232, 169, 14, 0.26) !important;
}

#outer #inner #main div.error,
#outer #inner #main p.error,
#outer #inner #main .flash.error,
#outer #inner #main .flash.alert,
#outer #inner #main .comment_error,
#outer #inner #main .kudos_error {
  border-radius: 16px !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), inset 26px 0 24px -14px rgba(229, 57, 42, 0.22) !important;
}

#outer #inner #main .flash:empty,
#outer #inner #main .notice:empty,
#outer #inner #main .caution:empty,
#outer #inner #main div.error:empty,
#outer #inner #main p.error:empty {
  display: none !important;
}

#outer #footer.region:after {
  content: "" !important;
  display: block !important;
  box-sizing: border-box !important;
  height: 46px !important;
  margin: 8px 0 20px !important;
  padding: 7px !important;
  border-radius: 18px !important;
  background-color: rgba(16, 84, 58, 0.06) !important;
  background-image: linear-gradient(100deg, rgba(255, 253, 247, 0.32), rgba(255, 253, 247, 0) 32%, rgba(255, 253, 247, 0.16) 64%, rgba(255, 253, 247, 0) 82%), repeating-linear-gradient(0deg, rgba(22, 56, 46, 0.08) 0, rgba(22, 56, 46, 0.08) 1px, rgba(255, 253, 247, 0.22) 1px, rgba(255, 253, 247, 0.22) 2px, rgba(255, 253, 247, 0) 2px, rgba(255, 253, 247, 0) 3px), repeating-linear-gradient(90deg, rgba(22, 56, 46, 0.07) 0, rgba(22, 56, 46, 0.07) 1px, rgba(255, 253, 247, 0.18) 1px, rgba(255, 253, 247, 0.18) 2px, rgba(255, 253, 247, 0) 2px, rgba(255, 253, 247, 0) 3px), linear-gradient(180deg, rgba(22, 56, 46, 0.06), rgba(22, 56, 46, 0.02)) !important;
  background-origin: border-box, content-box, content-box, content-box !important;
  background-clip: border-box, content-box, content-box, content-box !important;
  background-size: 100% 100%, auto, auto, 100% 100% !important;
  background-repeat: no-repeat, repeat, repeat, no-repeat !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), 0 0 0 5px rgba(226, 233, 229, 0.55), 0 0 0 6px rgba(22, 56, 46, 0.12), 0 1px 0 6px rgba(255, 253, 247, 0.7) !important;
}

#outer #inner #main #kudos p.kudos {
  position: relative !important;
  min-height: 0 !important;
  margin: 0 0 24px !important;
  padding: 15px 18px 15px 58px !important;
  background: transparent !important;
  background-image: linear-gradient(162deg, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0.08) 38%, rgba(255, 253, 247, 0) 62%), linear-gradient(180deg, rgba(16, 84, 58, 0.1), rgba(16, 84, 58, 0.04)) !important;
  border: none !important;
  border-radius: 16px !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
  color: #3F4E47 !important;
  font-size: 14px !important;
  line-height: 1.55 !important;
}

#outer #inner #main #kudos p.kudos a {
  color: #1E2A25 !important;
  font-weight: 700 !important;
  text-decoration: none !important;
}

#outer #inner #main #kudos p.kudos a:hover {
  color: #1E2A25 !important;
  text-decoration: underline !important;
}

#outer #inner #main #kudos p.kudos:before {
  content: "" !important;
  position: absolute !important;
  top: 10px !important;
  left: 12px !important;
  display: block !important;
  width: 36px !important;
  height: 34px !important;
  margin: 0 !important;
  background-color: transparent !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  background-image: radial-gradient(circle at 13.4px 12.4px, rgba(255, 255, 255, 0.92) 0, rgba(255, 255, 255, 0.35) 1.4px, rgba(255, 255, 255, 0) 2.6px), radial-gradient(circle at 18px 17.5px, rgba(255, 196, 176, 0.5) 0, rgba(255, 196, 176, 0) 6px), radial-gradient(circle at 14px 14.1px, #DF442E 0, #DF442E 5.66px, rgba(223, 68, 46, 0) 6.1px), radial-gradient(circle at 22px 14.1px, #DF442E 0, #DF442E 5.66px, rgba(223, 68, 46, 0) 6.1px), linear-gradient(to bottom left, #DF442E 49.4%, rgba(223, 68, 46, 0) 50.6%), linear-gradient(to bottom right, #DF442E 49.4%, rgba(223, 68, 46, 0) 50.6%), radial-gradient(closest-side, rgba(240, 80, 55, 0.36), rgba(240, 80, 55, 0.12) 60%, rgba(240, 80, 55, 0)) !important;
  background-size: 100% 100%, 100% 100%, 100% 100%, 100% 100%, 8.2px 8px, 8.2px 8px, 100% 100% !important;
  background-position: 0 0, 0 0, 0 0, 0 0, 10px 18.1px, 17.8px 18.1px, 0 0 !important;
  background-repeat: no-repeat !important;
}

#outer #inner #main #feedback ul.actions > li > a[href="#main"] {
  position: relative !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: 56px !important;
  height: 56px !important;
  padding: 0 !important;
  overflow: hidden !important;
  background: transparent !important;
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.72), rgba(255, 253, 247, 0.36) 32%, rgba(255, 253, 247, 0.08) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.1) 25%, rgba(22, 56, 46, 0.1)) !important;
  border: none !important;
  border-radius: 13px !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 3px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 4px -2px rgba(22, 56, 46, 0.22), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 2.5px rgba(12, 50, 34, 0.14), 0 1px 1px rgba(12, 50, 34, 0.26), 1.5px 3.5px 5px rgba(22, 56, 46, 0.2), 4px 9px 15px -4px rgba(24, 52, 54, 0.26) !important;
  color: transparent !important;
  font-size: 0 !important;
  line-height: 0 !important;
  text-decoration: none !important;
  vertical-align: middle !important;
}

#outer #inner #main #feedback ul.actions > li > a[href="#main"]:before {
  content: "" !important;
  position: absolute !important;
  top: 17px !important;
  left: 50% !important;
  display: block !important;
  width: 10px !important;
  height: 10px !important;
  margin: 0 0 0 -6px !important;
  border-left: 2.5px solid #1E2A25 !important;
  border-top: 2.5px solid #1E2A25 !important;
  transform: rotate(45deg) !important;
}

#outer #inner #main #feedback ul.actions > li > a[href="#main"]:after {
  content: "Top" !important;
  position: absolute !important;
  left: 0 !important;
  right: 0 !important;
  bottom: 9px !important;
  display: block !important;
  color: #3F4E47 !important;
  font-size: 11px !important;
  font-weight: 500 !important;
  letter-spacing: 0.02em !important;
  line-height: 1 !important;
  text-align: center !important;
  text-shadow: 0 1px 0 rgba(255, 253, 247, 0.75) !important;
}

#outer #inner #main #feedback ul.actions > li > a[href="#main"]:hover,
#outer #inner #main #feedback ul.actions > li > a[href="#main"]:focus {
  background-image: radial-gradient(85% 65% at 30% 14%, rgba(255, 253, 247, 0.84), rgba(255, 253, 247, 0.44) 32%, rgba(255, 253, 247, 0.1) 64%, rgba(255, 253, 247, 0) 84%), linear-gradient(175deg, rgba(255, 253, 247, 0.12) 25%, rgba(22, 56, 46, 0.08)) !important;
  box-shadow: inset 0 1px 0 rgba(255, 253, 247, 1), inset 1.5px 3px 4px -2px rgba(255, 253, 247, 0.8), inset -1.5px -4px 5px -2px rgba(22, 56, 46, 0.2), inset 0 -1px 0 rgba(255, 253, 247, 0.4), 0 0 3.5px rgba(12, 50, 34, 0.12), 0 1.5px 2px rgba(12, 50, 34, 0.24), 3px 6.5px 10px rgba(22, 56, 46, 0.19), 8px 18px 28px -7px rgba(24, 52, 54, 0.28) !important;
}

#outer #inner #main #feedback ul.actions > li > a[href="#main"]:hover:before,
#outer #inner #main #feedback ul.actions > li > a[href="#main"]:focus:before {
  border-color: #1E2A25 !important;
}

#outer #inner #main #feedback ul.actions > li > a[href="#main"]:active {
  background-image: radial-gradient(80% 60% at 45% 64%, rgba(255, 253, 247, 0.3), rgba(255, 253, 247, 0) 72%), linear-gradient(160deg, rgba(16, 84, 58, 0.12), rgba(16, 84, 58, 0.05) 55%, rgba(255, 253, 247, 0.16)) !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14) !important;
}

#outer #inner #main #bookmark-form form > fieldset {
  position: relative !important;
}

#outer #inner #main #bookmark-form p.close.actions {
  position: absolute !important;
  top: 18px !important;
  right: 18px !important;
  margin: 0 !important;
}

#outer #inner #main #bookmark-form fieldset fieldset {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}

#outer #inner #main #bookmark-form fieldset fieldset > legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #inner #main #bookmark-form h4.heading {
  margin: 2px 0 18px !important;
  color: #3F4E47 !important;
  font-size: 14px !important;
  font-weight: 400 !important;
}

#outer #inner #main #bookmark-form h4.heading .byline {
  color: #1E2A25 !important;
  font-weight: 700 !important;
}

#outer #inner #main form.filters dd.group dd.expandable {
  margin: 0 0 6px !important;
  padding: 4px 10px 6px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #inner #main .primary.header p.icon,
#outer #inner #main .primary.header div.icon,
#outer #inner #main .primary.header p.icon a,
#outer #inner #main .primary.header div.icon a,
#outer #inner #main .primary.header p.icon img,
#outer #inner #main .primary.header div.icon img,
#outer #inner #main li.user.blurb .header div.icon,
#outer #inner #main li.user.blurb .header p.icon,
#outer #inner #main li.user.blurb .header .icon a,
#outer #inner #main li.user.blurb .header .icon img,
#outer #inner #main li.pseud.blurb .header div.icon,
#outer #inner #main li.pseud.blurb .header p.icon,
#outer #inner #main li.pseud.blurb .header .icon a,
#outer #inner #main li.pseud.blurb .header .icon img {
  border-radius: 50% !important;
}

#outer fieldset,
#outer form dl,
#outer dl.meta,
#outer .listbox,
#outer .bookmark .user,
#outer form.inbox {
  overflow: visible !important;
}

#outer form dl,
#outer .listbox,
#outer form.inbox {
  display: flow-root !important;
}

#outer #header,
#outer #header.region {
  column-gap: 14px !important;
}

#outer #header > p.icon {
  order: 1 !important;
  flex: none !important;
  margin: 0 0 0 auto !important;
}

#outer #header nav#greeting {
  order: 2 !important;
  flex: 0 0 auto !important;
  max-width: 100% !important;
  margin: 6px 0 !important;
}

#outer #header #greeting ul.user {
  column-gap: 12px !important;
}

#outer #header #greeting ul.user > li {
  margin: 4px 0 !important;
}

#outer #dashboard > ul + ul:before,
#outer #dashboard > ul + h4 + ul:before,
#outer #dashboard > ul + h3 + ul:before,
#outer #dashboard > ul.navigation + h4.landmark + ul.navigation:before {
  content: none !important;
  display: none !important;
}

#outer #dashboard > ul + ul,
#outer #dashboard > ul + h4 + ul,
#outer #dashboard > ul + h3 + ul,
#outer #dashboard > ul.navigation + h4.landmark + ul.navigation {
  margin-top: 4px !important;
  padding-top: 14px !important;
  box-shadow: inset 0 1px 0 rgba(22, 56, 46, 0.16), inset 0 2px 0 rgba(255, 253, 247, 0.75) !important;
}

#outer #dashboard > ul {
  flex: 1 1 100% !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#outer #inner #main .splash .messages.module {
  align-items: center !important;
  justify-content: flex-start !important;
  padding: 22px 24px 84px !important;
}

#outer #inner #main .splash .messages.module > h3.heading {
  order: 1 !important;
  flex: 1 1 0px !important;
  min-width: 0 !important;
  margin: 0 !important;
}

#outer #inner #main .splash .messages.module:after {
  order: 2 !important;
  flex: 0 0 64px !important;
  width: 64px !important;
  height: 64px !important;
  margin: 0 4px 0 18px !important;
  background-color: #DCE4DF !important;
  background-image: radial-gradient(circle, #F4F8F5 0, #E2E9E4 5px, #C9D3CD 8px, rgba(201, 211, 205, 0) 9px), repeating-radial-gradient(circle, rgba(255, 253, 247, 0.85) 0, rgba(255, 253, 247, 0.85) 1px, rgba(22, 56, 46, 0.12) 1.5px, rgba(22, 56, 46, 0.12) 2.5px, rgba(255, 253, 247, 0.85) 3px), radial-gradient(circle, rgba(22, 56, 46, 0) 60%, rgba(22, 56, 46, 0.14) 100%) !important;
  background-size: 100% 100%, 100% 100%, 100% 100% !important;
  background-position: 0 0, 0 0, 0 0 !important;
  box-shadow: inset 0 1px 2px rgba(12, 50, 34, 0.32), inset 2px 4px 9px rgba(22, 56, 46, 0.2), inset -2px -3px 4px rgba(255, 253, 247, 0.55), inset 0 -1px 0 rgba(255, 253, 247, 0.85), 0 1px 0 rgba(255, 253, 247, 0.9), 0 -0.5px 0 rgba(12, 50, 34, 0.14), 0 0 0 5px rgba(226, 233, 229, 0.7), 0 0 0 6px rgba(22, 56, 46, 0.13), 0 1px 0 6px rgba(255, 253, 247, 0.75) !important;
}

#outer #inner #main .splash .messages.module > div.flash,
#outer #inner #main .splash .messages.module > p.note {
  order: 3 !important;
  flex: 0 0 100% !important;
  margin: 16px 0 0 !important;
}

#outer #inner #main .splash .messages.module > ul.comment {
  order: 4 !important;
  flex: 0 0 auto !important;
  width: 100% !important;
}

#outer #inner #main .splash .messages.module > div.dynamic {
  order: 5 !important;
  flex: 0 0 100% !important;
}

#outer #inner #main .splash .messages.module > ul.comment > li.comment > h4.heading .datetime {
  display: block !important;
  margin: 2px 0 0 !important;
  white-space: nowrap !important;
}

#outer #main .comment .userstuff,
#outer #main li.comment blockquote.userstuff,
#outer #main div.comment blockquote.userstuff {
  min-height: 0 !important;
}

#outer #inner #main li.blurb div.user.module > h6.meta.heading {
  position: static !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 8px !important;
  overflow: visible !important;
  clip: auto !important;
  color: #3F4E47 !important;
  font-size: 12px !important;
  font-weight: 700 !important;
}

#outer #inner #main li.blurb div.user.module > blockquote.userstuff,
#outer #inner #main li.blurb div.user.module > blockquote.userstuff p {
  max-width: none !important;
}

#outer #inner #main li.work.blurb > .header,
#outer #inner #main li.bookmark.blurb > .header,
#outer #inner #main li.series.blurb > .header {
  column-gap: 16px !important;
}

#outer #inner #main li.work.blurb > .header .datetime,
#outer #inner #main li.bookmark.blurb > .header .datetime,
#outer #inner #main li.series.blurb > .header .datetime,
#outer #inner #main li.work.blurb > .header p.datetime,
#outer #inner #main li.bookmark.blurb > .header p.datetime,
#outer #inner #main li.series.blurb > .header p.datetime {
  margin: 1px 0 8px !important;
}

#outer #inner #main .splash .readings.module > h3.heading span.link {
  margin-left: auto !important;
}

#outer #inner #main li.blurb dl.stats dd {
  flex: 1 0 72px !important;
  max-width: 25% !important;
}

#outer #inner #main ul.statistics.index dl.stats {
  margin: 0 !important;
}

#outer #inner #main ul.statistics.index dl.stats dd {
  flex: 0 0 auto !important;
  width: 18% !important;
  min-width: 104px !important;
  max-width: none !important;
  margin: 0 1.5% 8px 0 !important;
}

#outer #inner #main form.filters dd.tags.group,
#outer #inner #main form.filters dd.more.group {
  padding: 12px 12px 4px !important;
  border-radius: 22px !important;
}

#outer #inner #main form.filters dd.group dt.filter-toggle {
  margin: 0 0 14px !important;
}

#outer #inner #main form.filters dd.group dd.expandable {
  margin: -2px 0 14px !important;
  padding: 2px 6px 4px !important;
}

#outer #inner #main form.filters dd.group dt.autocomplete,
#outer #inner #main form.filters dd.group dt.search,
#outer #inner #main form.filters dd.group dt.language {
  margin: 4px 2px 8px !important;
}

#outer #inner #main form.filters dd.group dd.autocomplete,
#outer #inner #main form.filters dd.group dd.search,
#outer #inner #main form.filters dd.group dd.language {
  margin: 0 0 14px !important;
}

#outer #inner #main ul.work.navigation {
  position: relative !important;
}

#outer #inner #main ul.work.navigation > li.download,
#outer #inner #main ul.work.navigation > li.chapter {
  position: static !important;
}

#outer #inner #main ul.work.navigation > li > ul.expandable.secondary,
#outer #inner #main ul.work.navigation > li > .secondary,
#outer #inner #main ul.work.navigation > li.download > ul,
#outer #inner #main ul.work.navigation > li > ul#chapter_index {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: 0 !important;
  width: 15em !important;
  max-width: 100% !important;
  margin: 10px auto 0 !important;
}

#outer #inner #main ul.work.navigation > li > ul#chapter_index,
#outer #inner #main ul.work.navigation > li.chapter > ul.expandable.secondary {
  width: 21em !important;
}

#outer #main .actions li > .current,
#outer #main .actions li > span.current,
#outer #main .navigation li > span.current {
  margin-top: 0 !important;
  margin-bottom: 0 !important;
}

#outer #inner #main ol.pagination > li > span.gap {
  top: 37px !important;
}

#outer #inner #main ol.pagination > li.gap {
  padding-top: 37px !important;
}

#outer #inner #main .splash .readings.module > ol.reading.index {
  padding: 20px 12px 2px !important;
}

#outer #inner #main .splash .readings.module > ol.reading.index > li.blurb {
  margin: 0 0 20px !important;
  padding: 18px 18px 20px !important;
}

#outer #inner #main .splash .readings.module > ol.reading.index > li.blurb:before {
  top: -14px !important;
  left: 22px !important;
}

#outer #inner #main .splash .readings.module > p.note {
  margin: 0 0 16px 42px !important;
}

#outer #inner #main .splash .readings.module li.blurb dl.stats dd {
  flex: 1 0 60px !important;
  padding: 8px 4px 7px !important;
  font-size: 13.5px !important;
}

#outer #inner #main .splash .readings.module li.blurb dl.stats dd:after {
  font-size: 10px !important;
}

#outer #inner #main ul.statistics.index li > dl > dt {
  margin: 0 0 11px !important;
}

#outer #inner #main .splash .readings.module li.blurb dl.stats dd.language {
  font-size: 12.5px !important;
}

#outer #main .filters dl.range,
#outer #main #work-filters dl.range {
  align-items: center !important;
}

#outer #main .filters dl.range dt {
  flex: 0 0 28% !important;
  margin: 0 0 10px !important;
}

#outer #main .filters dl.range dd {
  flex: 0 0 68% !important;
  margin: 0 0 10px !important;
}

#outer #inner #main li.blurb dl.stats {
  padding-left: 0 !important;
  overflow: hidden !important;
}

#outer #inner #main li.blurb dl.stats dd,
#outer #inner #main li.blurb dl.stats dd:first-of-type {
  margin-left: -2px !important;
  box-shadow: inset 1px 0 0 rgba(22, 56, 46, 0.11), inset 2px 0 0 rgba(255, 253, 247, 0.55) !important;
}

#outer #header h1.heading {
  margin-right: 0 !important;
}

#outer #inner #main .splash {
  width: auto !important;
  max-width: none !important;
  margin: 0 0 0 -34px !important;
  padding: 0 !important;
  font-size: inherit !important;
}

#outer #header nav#greeting {
  margin-left: auto !important;
}

#outer #header nav#greeting ul.user {
  flex: 0 1 auto !important;
  justify-content: flex-end !important;
}

#outer #header nav#greeting > p.icon {
  order: 2 !important;
  flex: none !important;
  margin: 0 0 0 14px !important;
}

#outer #header > p.icon {
  order: 3 !important;
  margin: 0 0 0 14px !important;
}

#outer #header nav#greeting {
  flex-wrap: nowrap !important;
  align-items: flex-start !important;
}

#outer #header nav#greeting ul.user {
  min-width: 0 !important;
  flex-wrap: wrap !important;
}

#outer #header nav#greeting > p.icon {
  margin-top: -1px !important;
}

#outer #inner #main .splash .messages.module:after {
  flex: 0 0 76px !important;
  box-sizing: border-box !important;
  width: 76px !important;
  height: 76px !important;
  padding: 9px !important;
  margin: 0 2px 0 18px !important;
  border-radius: 50% !important;
  background-color: #DCE4DF !important;
  background-image: radial-gradient(closest-side, rgba(216, 224, 219, 0) 0, rgba(216, 224, 219, 0) 61%, rgba(22, 56, 46, 0.2) 62%, rgba(22, 56, 46, 0.12) 63.5%, #DDE5E0 64.5%, #F3F7F4 66.5%, #DCE4DF 69%, #D9E1DC 79%, rgba(217, 225, 220, 0) 100%), radial-gradient(circle at 1.75px 3px, #0B1611 0, #15231C 0.9px, #22322A 1.45px, rgba(34, 50, 42, 0) 1.85px), radial-gradient(circle at 5.25px 9px, #0B1611 0, #15231C 0.9px, #22322A 1.45px, rgba(34, 50, 42, 0) 1.85px), radial-gradient(circle at 2.2px 3.6px, rgba(255, 253, 247, 0.95) 0, rgba(255, 253, 247, 0.95) 1.45px, rgba(255, 253, 247, 0) 1.9px), radial-gradient(circle at 5.7px 9.6px, rgba(255, 253, 247, 0.95) 0, rgba(255, 253, 247, 0.95) 1.45px, rgba(255, 253, 247, 0) 1.9px), radial-gradient(circle at 1.4px 2.5px, rgba(22, 56, 46, 0.22) 0, rgba(22, 56, 46, 0.22) 1.6px, rgba(22, 56, 46, 0) 2.3px), radial-gradient(circle at 4.9px 8.5px, rgba(22, 56, 46, 0.22) 0, rgba(22, 56, 46, 0.22) 1.6px, rgba(22, 56, 46, 0) 2.3px), radial-gradient(circle at 34% 28%, #F2F6F3 0, #E1E8E3 42%, #CDD7D1 100%) !important;
  background-size: 100% 100%, 7px 12px, 7px 12px, 7px 12px, 7px 12px, 7px 12px, 7px 12px, 100% 100% !important;
  background-position: 0 0, center center, center center, center center, center center, center center, center center, 0 0 !important;
  background-repeat: no-repeat, repeat, repeat, repeat, repeat, repeat, repeat, no-repeat !important;
  background-origin: border-box, content-box, content-box, content-box, content-box, content-box, content-box, border-box !important;
  background-clip: border-box, content-box, content-box, content-box, content-box, content-box, content-box, border-box !important;
  box-shadow: inset 1px 2px 3px rgba(255, 253, 247, 0.8), inset -2px -3px 5px rgba(22, 56, 46, 0.14), 1px 2px 3px rgba(22, 56, 46, 0.18), 0 0 0 5px rgba(226, 233, 229, 0.75), 0 0 0 6px rgba(22, 56, 46, 0.13), 0 1px 0 6px rgba(255, 253, 247, 0.75), inset 0 0 0 9px rgba(255, 253, 247, 0.12) !important;
}

#outer #inner #main .splash .messages.module > ul.comment {
  margin-top: 18px !important;
}

#outer #inner #main.inbox-show {
  display: flex !important;
  flex-direction: column !important;
}

#outer #inner #main.inbox-show > * {
  order: 3 !important;
}

#outer #inner #main.inbox-show > h2.heading,
#outer #inner #main.inbox-show > h2.landmark,
#outer #inner #main.inbox-show > p.narrow-shown {
  order: 1 !important;
}

#outer #inner #main.inbox-show > form#inbox-filters {
  order: 2 !important;
  margin: 0 0 30px !important;
  padding: 18px 22px 14px !important;
}

#outer #inner #main #inbox-filters fieldset {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #inner #main #inbox-filters fieldset > legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #inner #main #inbox-filters dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 0 !important;
}

#outer #inner #main #inbox-filters dl > dt {
  flex: 0 0 30% !important;
  max-width: 200px !important;
  box-sizing: border-box !important;
  padding-right: 12px !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
  color: #3F4E47 !important;
  font-size: 13px !important;
  font-weight: 700 !important;
}

#outer #inner #main #inbox-filters dl > dd {
  flex: 1 0 66% !important;
  min-width: 0 !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
}

#outer #inner #main #inbox-filters dl > dd ul {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 24px !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #inner #main #inbox-filters dl > dd ul li {
  display: block !important;
  margin: 4px 0 !important;
  padding: 0 !important;
}

#outer #inner #main #inbox-filters dl > dt.landmark {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #inner #main #inbox-filters dl > dd.submit {
  flex: 1 1 100% !important;
  margin: 4px 0 6px !important;
}

#outer #inner #main #inbox-filters dl > dd.submit input[type="submit"] {
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding-right: 26px !important;
}

#outer #header .menu,
#outer #header ul.menu,
#outer #header .dropdown .menu,
#outer #header #user_nav .menu {
  margin: 6px 0 0 !important;
}

#outer #header .dropdown .menu:before,
#outer #header ul.menu:before {
  content: "" !important;
  position: absolute !important;
  top: -12px !important;
  left: 0 !important;
  right: 0 !important;
  display: block !important;
  height: 12px !important;
  background: transparent !important;
}

#outer #main.filtered,
#outer #inner > #main.filtered {
  flex-direction: row-reverse !important;
}

#outer #main.filtered > * {
  order: 0 !important;
}

#outer #main.filtered > form.filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters {
  order: 1 !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index {
  order: 2 !important;
}

#outer #main.filtered > form.filters ~ *,
#outer #main.filtered > #work-filters ~ *,
#outer #main.filtered > #bookmark-filters ~ * {
  order: 3 !important;
}

#outer #main.filtered > .landmark,
#outer #main.filtered > h3.landmark,
#outer #main.filtered > h4.landmark,
#outer #main.filtered:after {
  flex: 0 0 100% !important;
}

#outer #main.filtering,
#outer .filtering,
#outer.filtering,
.filtering #outer {
  right: auto !important;
  left: auto !important;
}

#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters {
  position: relative !important;
  top: auto !important;
  right: auto !important;
  left: auto !important;
  width: auto !important;
  max-width: 100% !important;
  margin-right: 0 !important;
}

#outer #main .filters dd.submit,
#outer #main .filters p.submit,
#outer #main .filters .submit.actions {
  text-align: left !important;
}

#outer #main .filters .submit input[type="submit"],
#outer #main #work-filters dd.submit input[type="submit"],
#outer #main #bookmark-filters dd.submit input[type="submit"] {
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  padding-right: 24px !important;
}

#outer #main #workskin .userstuff,
#outer #main #workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main #workskin .userstuff dd,
#outer #main #workskin .userstuff blockquote {
  font-size: 16px !important;
  line-height: 1.7 !important;
}

body.filtering,
html.filtering {
  right: auto !important;
  left: auto !important;
}

#outer #inner #main > h2.heading:not(.landmark) {
  font-size: 24px !important;
  line-height: 1.35 !important;
  letter-spacing: 0 !important;
}

#outer #inner #main > h2.heading a,
#outer #inner #main > h2.heading a.tag,
#outer #inner #main > h2.heading a:hover,
#outer #inner #main > h2.heading a.tag:hover {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #1E2A25 !important;
  font-size: inherit !important;
  font-weight: 700 !important;
  text-decoration: none !important;
}

#outer #inner #main > h2.heading a:hover,
#outer #inner #main > h2.heading a:focus {
  text-decoration: underline !important;
}

#outer #inner #main dl.meta dl.stats,
#outer #inner #main dl.work.meta dl.stats {
  white-space: normal !important;
  overflow-wrap: normal !important;
  word-break: normal !important;
  text-align: left !important;
  line-height: 2 !important;
}

#outer #inner #main dl.meta dl.stats dt,
#outer #inner #main dl.meta dl.stats dd {
  white-space: nowrap !important;
}

#outer #inner #main dl.meta dl.stats dd:after {
  content: " " !important;
  display: inline !important;
  white-space: normal !important;
}

#outer #inner #main dl.meta dl.stats dd {
  margin: 0 14px 0 0 !important;
}

#outer #inner #main dl.meta dl.stats dt {
  margin: 0 5px 0 0 !important;
}

#outer #inner #main dl.meta dd.stats {
  min-width: 0 !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer .icon a,
#outer p.icon a,
#outer div.icon a {
  position: relative !important;
}

#outer p.icon img,
#outer div.icon img,
#outer .icon a img,
#outer img.icon {
  position: static !important;
  top: auto !important;
  left: auto !important;
  right: auto !important;
  bottom: auto !important;
  display: block !important;
  margin: 0 !important;
}

#outer #inner #main li.work.blurb > .header ul.required-tags,
#outer #inner #main li.bookmark.blurb > .header ul.required-tags,
#outer #inner #main li.series.blurb > .header ul.required-tags {
  column-gap: 6px !important;
}

#outer #inner #main li.work.blurb > .header ul.required-tags li,
#outer #inner #main li.bookmark.blurb > .header ul.required-tags li,
#outer #inner #main li.series.blurb > .header ul.required-tags li,
#outer #inner #main li.work.blurb > .header ul.required-tags li:nth-child(2n),
#outer #inner #main li.bookmark.blurb > .header ul.required-tags li:nth-child(2n),
#outer #inner #main li.series.blurb > .header ul.required-tags li:nth-child(2n) {
  margin: 0 0 6px !important;
}

#outer #inner #main li.work.blurb > .header ul.required-tags li:nth-child(1),
#outer #inner #main li.bookmark.blurb > .header ul.required-tags li:nth-child(1),
#outer #inner #main li.series.blurb > .header ul.required-tags li:nth-child(1) {
  order: 1 !important;
}

#outer #inner #main li.work.blurb > .header ul.required-tags li:nth-child(3),
#outer #inner #main li.bookmark.blurb > .header ul.required-tags li:nth-child(3),
#outer #inner #main li.series.blurb > .header ul.required-tags li:nth-child(3) {
  order: 2 !important;
}

#outer #inner #main li.work.blurb > .header ul.required-tags li:nth-child(2),
#outer #inner #main li.bookmark.blurb > .header ul.required-tags li:nth-child(2),
#outer #inner #main li.series.blurb > .header ul.required-tags li:nth-child(2) {
  order: 3 !important;
}

#outer #inner #main li.work.blurb > .header ul.required-tags li:nth-child(4),
#outer #inner #main li.bookmark.blurb > .header ul.required-tags li:nth-child(4),
#outer #inner #main li.series.blurb > .header ul.required-tags li:nth-child(4) {
  order: 4 !important;
}

#outer #inner #main .splash .readings.module > h3.heading:before {
  width: 32px !important;
  height: 32px !important;
  border-radius: 50% !important;
  background-color: #DCE4DF !important;
  background-image: radial-gradient(circle at 16px 16px, #55635C 0, #2A3832 1.4px, #1E2A25 2.2px, rgba(30, 42, 37, 0) 2.7px), linear-gradient(150deg, rgba(0, 0, 0, 0) 4px, #1E2A25 4px, #1E2A25 5.7px, rgba(0, 0, 0, 0) 5.7px), linear-gradient(35deg, rgba(0, 0, 0, 0) 2.18px, #1E2A25 2.18px, #1E2A25 4.78px, rgba(0, 0, 0, 0) 4.78px), radial-gradient(circle at 12px 11px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 8px), radial-gradient(circle at 16px 16px, #EDF2EF 0, #E6ECE8 9px, #DFE6E2 11.6px, rgba(223, 230, 226, 0) 12px), radial-gradient(circle at 16px 16px, rgba(0, 0, 0, 0) 14px, rgba(22, 56, 46, 0.22) 14.4px, #E6ECE8 15px, #CCD6D0 16px), repeating-conic-gradient(from -3.5deg at 16px 16px, #1E2A25 0deg 7deg, rgba(0, 0, 0, 0) 7deg 90deg), repeating-conic-gradient(from -2deg at 16px 16px, rgba(30, 42, 37, 0.7) 0deg 4deg, rgba(0, 0, 0, 0) 4deg 30deg), radial-gradient(circle at 16px 16px, #DCE4DF 0, #DCE4DF 16px) !important;
  background-size: 100% 100%, 9.7px 5.6px, 6.06px 4.24px, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100% !important;
  background-position: 0 0, 16px 10.4px, 9.94px 11.76px, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  box-shadow: inset 1px 1px 1px rgba(255, 253, 247, 0.9), 1px 2px 3px rgba(12, 50, 34, 0.24), 3px 6px 10px -3px rgba(24, 52, 54, 0.22), 0 0 2px rgba(12, 50, 34, 0.14) !important;
}

#outer #inner #main ul.statistics.index dl.stats dd {
  padding-bottom: 25px !important;
}

#outer #inner #main ul.statistics.index dl.stats dd:after {
  bottom: 1px !important;
}

#outer #inner #main dl.statistics.meta dt.kudos:after {
  background: #BAC6BF !important;
  background-image: radial-gradient(circle at 34% 28%, rgba(255, 255, 255, 0.85), rgba(255, 255, 255, 0) 34%), radial-gradient(circle at 50% 40%, rgba(0, 0, 0, 0) 40%, rgba(22, 56, 46, 0.2)) !important;
  box-shadow: inset 0 1px 1px rgba(22, 56, 46, 0.3), inset 0 -1px 1px rgba(255, 253, 247, 0.35), 0 0 0 1px rgba(22, 56, 46, 0.12), 0 1px 0 1px rgba(255, 253, 247, 0.55) !important;
}

#outer #inner #main dl.statistics.meta dd.kudos {
  color: #1E2A25 !important;
}

#outer .icon img,
#outer img.icon {
  filter: grayscale(0.9) !important;
}

#outer #header p.icon a:after,
#outer #main .primary.header p.icon a:after,
#outer #main .primary.header div.icon a:after,
#outer #main li.user.blurb .header p.icon a:after,
#outer #main li.user.blurb .header div.icon a:after,
#outer #main li.pseud.blurb .header p.icon a:after,
#outer #main li.pseud.blurb .header div.icon a:after,
#outer #main li.comment div.icon a:after,
#outer #main div.comment div.icon a:after,
#outer #main .inbox div.icon a:after {
  background-color: rgba(96, 156, 128, 0.3) !important;
}

#outer img.icon[src*="icon_user"],
#outer .icon img[src*="icon_user"],
#outer #inner #main .icon img[src*="icon_user"],
#outer #header #greeting .icon img[src*="icon_user"],
#outer #header #greeting img.icon[src*="icon_user"],
#outer #header #greeting p.icon img.icon[src*="icon_user"],
#outer #header > p.icon img.icon[src*="icon_user"] {
  box-sizing: content-box !important;
  width: 0 !important;
  height: 0 !important;
  padding: 100% 0 0 100% !important;
  filter: none !important;
  background-color: #DFE6E2 !important;
  background-image: radial-gradient(18% 18% at 50% 39%, rgba(22, 56, 46, 0.34) 0, rgba(22, 56, 46, 0.34) 94%, rgba(22, 56, 46, 0) 100%), radial-gradient(36% 27% at 50% 93%, rgba(22, 56, 46, 0.34) 0, rgba(22, 56, 46, 0.34) 95%, rgba(22, 56, 46, 0) 100%), radial-gradient(18% 18% at 50% 40.5%, rgba(255, 253, 247, 0.95) 0, rgba(255, 253, 247, 0.95) 94%, rgba(255, 253, 247, 0) 100%), radial-gradient(36% 27% at 50% 94.5%, rgba(255, 253, 247, 0.95) 0, rgba(255, 253, 247, 0.95) 95%, rgba(255, 253, 247, 0) 100%), radial-gradient(90% 90% at 34% 26%, #F3F7F4 0, #E4EBE7 48%, #D3DCD7 100%) !important;
  background-size: 100% 100% !important;
  background-position: 0 0 !important;
  background-origin: padding-box !important;
  background-clip: padding-box !important;
  background-repeat: no-repeat !important;
  overflow: hidden !important;
}

#outer #main .comment div.icon:empty {
  background-color: #DFE6E2 !important;
  background-image: radial-gradient(16% 16% at 50% 39%, rgba(22, 56, 46, 0.32) 0, rgba(22, 56, 46, 0.32) 94%, rgba(22, 56, 46, 0) 100%), radial-gradient(32% 24% at 50% 90%, rgba(22, 56, 46, 0.32) 0, rgba(22, 56, 46, 0.32) 95%, rgba(22, 56, 46, 0) 100%), radial-gradient(90% 90% at 34% 26%, #F3F7F4 0, #E4EBE7 48%, #D3DCD7 100%) !important;
  background-repeat: no-repeat !important;
}

#outer #main .blurb .header .heading a:hover,
#outer #main .blurb .header .heading a:focus,
#outer #main .blurb .header .fandoms a:hover,
#outer #main .byline a:hover,
#outer #main .byline a:focus,
#outer #main h4.heading a:hover,
#outer #main h5.heading a:hover,
#outer #main dl.stats dd a:hover,
#outer #main dl.meta dd.series a:not(.previous):not(.next):hover,
#outer #main ul.statistics.index dt a:hover,
#outer #main .comment h4.byline a:hover,
#outer #main p.kudos a:hover,
#outer #main .datetime a:hover {
  text-decoration: underline !important;
  text-decoration-thickness: 1px !important;
  text-underline-offset: 3px !important;
}

#outer #inner #main #kudo_submit,
#outer #inner #main input#kudo_submit {
  padding-left: 40px !important;
  padding-right: 26px !important;
}

#outer #inner #main #stat_chart svg text {
  font-size: 10px !important;
}

#outer #inner #main #stat_chart svg text[text-anchor="middle"] {
  font-size: 9px !important;
}

#outer #inner #main #stat_chart svg text[font-weight="bold"] {
  font-size: 11.5px !important;
}

#outer #inner #main li.blurb > blockquote.summary,
#outer #inner #main li.blurb > .summary,
#outer #inner #main .blurb blockquote.userstuff.summary {
  max-width: none !important;
  width: auto !important;
}