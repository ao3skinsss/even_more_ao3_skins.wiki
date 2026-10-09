```css

#inner,
#outer .wrapper,
#outer #main .wrapper {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main .wrapper {
  display: flow-root !important;
  margin-bottom: 0 !important;
}

a,
a:link,
a:visited {
  text-decoration: none;
  border-bottom: none;
}

#outer a.tag,
#outer li.relationships a,
#outer #main abbr {
  border: none;
  text-decoration: none;
  background: none;
}

#header {
  position: relative;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  margin: 0;
  font-size: 0.875em;
}

#header .logo,
#header img.logo {
  display: none;
}

#header .heading {
  order: 2;
  float: none;
  margin: 0;
  padding: 0;
  text-align: center;
}

#header #greeting,
#header #login {
  flex: 1 1 100%;
  float: none;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  margin: 0;
  position: relative;
  z-index: 20;
}

#header .user {
  padding: 0;
}

#greeting p.icon {
  order: 2;
  float: none;
  padding: 0 0 0 0.4em;
}

#header > nav:last-of-type {
  flex: 1 1 100%;
  position: relative;
  z-index: 10;
}

#header .primary {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  float: none;
  width: auto;
  margin: 0 auto;
  padding: 0;
  background: transparent;
  background-image: none;
  box-shadow: none;
  border: none;
}

#header .primary > li,
#header .primary > li:first-of-type {
  float: none;
}

#header .search {
  float: none;
}

#header .search .tip {
  display: none;
}

#header .menu,
#header .dropdown .menu,
#header #greeting .menu {
  text-align: left;
}

#header .dropdown .menu {
  top: auto;
}

#header .dropdown .menu:before {
  content: "";
  position: absolute;
  left: -2px;
  right: -2px;
  background: transparent;
}

#header .dropdown:focus-within .menu {
  display: block;
}

#header .menu li {
  border: none;
}

#header #greeting .user > li > a,
#header .primary .dropdown > a {
  position: relative;
  display: block;
}

#main {
  max-width: 62em;
  margin: 0 auto;
}

#outer #main .navigation.actions,
#outer #main ul.user.navigation.actions {
  float: none;
  text-align: center;
}

#outer #main ol.pagination {
  text-align: center;
}

#outer #main ol.pagination li {
  display: inline-block;
  padding: 0;
}

#outer #main li.blurb {
  display: flow-root;
  overflow: visible;
}

#outer #main li.blurb:after {
  font-size: inherit;
  height: auto;
}

#outer #main li.blurb .header {
  display: flex;
  position: static;
  min-height: 0;
  margin: 0;
}

#outer #main li.blurb .header .heading,
#outer #main li.blurb .header ul,
#outer #main li.blurb h5.fandoms {
  margin: 0;
  padding: 0;
}

#outer #main .blurb ul.required-tags {
  position: static;
  display: flex;
  flex-wrap: wrap;
  top: auto;
  left: auto;
  width: auto;
  height: auto;
  padding: 0;
  list-style: none;
}

#outer #main .blurb ul.required-tags li,
#outer #main .blurb ul.required-tags li + li + li,
#outer #main .blurb ul.required-tags li + li + li + li {
  position: static;
  display: block;
  float: none;
  top: auto;
  left: auto;
  height: auto;
  background: none;
  border: none;
}

#outer #main .blurb ul.required-tags li > a {
  position: static;
  display: block;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0;
  border: none;
  background: none;
  box-shadow: none;
  overflow: visible;
}

#outer #main .blurb ul.required-tags li > a > span {
  position: relative;
  display: block;
  box-sizing: border-box;
  padding: 0;
  border: none;
  font-size: 0;
  line-height: 0;
  text-align: center;
  overflow: visible;
}

#outer #main .blurb ul.required-tags li > a > span:before,
#outer #main .blurb ul.required-tags li > a > span:after {
  position: absolute;
  display: block;
  box-sizing: border-box;
}

#outer #main .blurb ul.required-tags li > a > span > span.text {
  display: block;
  width: auto;
  height: auto;
  padding: 0;
  overflow: visible;
  clip: auto;
  border: none;
  color: transparent;
  font-size: 0;
  line-height: 0;
  text-indent: 0;
  visibility: visible;
}

#outer #main .blurb ul.required-tags li > a > span > span.text:before {
  display: block;
}

#outer #main .blurb ul.required-tags .rating-general-audience > span.text:before {
  content: "general";
}

#outer #main .blurb ul.required-tags .rating-teen > span.text:before {
  content: "teen";
}

#outer #main .blurb ul.required-tags .rating-mature > span.text:before {
  content: "mature";
}

#outer #main .blurb ul.required-tags .rating-explicit > span.text:before {
  content: "explicit";
}

#outer #main .blurb ul.required-tags .rating-notrated > span.text:before {
  content: "not rated";
}

#outer #main .blurb ul.required-tags .warning-no > span.text:before {
  content: "no warnings";
}

#outer #main .blurb ul.required-tags .warning-yes > span.text:before {
  content: "warnings";
}

#outer #main .blurb ul.required-tags .warning-choosenotto > span.text:before {
  content: "not warned";
}

#outer #main .blurb ul.required-tags .complete-yes > span.text:before {
  content: "complete";
}

#outer #main .blurb ul.required-tags .complete-no > span.text:before {
  content: "wip";
}

#outer #main .blurb ul.required-tags .external-work > span.text:before {
  content: "external";
}

#outer #main .blurb p.datetime {
  position: static;
}

#outer #main .blurb ul.tags {
  padding: 0;
}

#outer #main .blurb ul.tags li {
  display: inline-block;
  padding: 0;
}

#outer #main .blurb ul.tags li:after,
#outer #main .blurb ul.commas li:after {
  content: none;
}

#outer #main .blurb blockquote.summary,
#outer #main .blurb blockquote.summary p {
  text-align: left;
}

#outer #main .blurb dl.stats {
  float: none;
  clear: both;
}

#outer #main dl.stats {
  white-space: nowrap;
}

#outer #main dl.stats dd {
  white-space: normal;
}

#outer #main dl.stats dt,
#outer #main dl.stats dd {
  display: inline;
  float: none;
  margin: 0;
  padding: 0;
  border: none;
}

#outer #main dl.stats dd:after {
  content: " ";
}

#outer #main ul.work.navigation.actions {
  float: none;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  padding: 0;
}

#outer #main ul.work.navigation.actions li {
  padding: 0;
}

#outer #main ul.work.navigation.actions .hidden,
#outer #main #chapter_index.hidden,
#outer #main a.hidden,
#outer #main .actions a.hidden,
#outer #main li.hidden:not(.narrow-shown) {
  display: none !important;
}

#outer #main dl.work.meta {
  display: grid;
  grid-template-columns: auto 1fr;
  float: none;
  box-sizing: border-box;
  overflow: visible;
}

#outer #main dl.work.meta > dt {
  grid-column: 1;
  float: none;
  clear: none;
  width: auto;
  margin: 0;
}

#outer #main dl.work.meta > dd {
  grid-column: 2;
  float: none;
  clear: none;
  width: auto;
  margin: 0;
  overflow-wrap: break-word;
}

#outer #main dl.work.meta dd ul,
#outer #main dl.work.meta dd li {
  display: inline;
  margin: 0;
  padding: 0;
}

#outer #main dl.work.meta dl.stats {
  display: block;
  margin: 0;
  padding: 0;
  text-align: left;
}

#workskin {
  box-sizing: border-box;
}

#workskin .preface,
#workskin .chapter .preface {
  border: none;
  background: transparent;
}

#workskin .preface h3,
#workskin .chapter .preface h3,
#outer #main .notes h3.heading,
#outer #main .summary h3.heading {
  border: none;
}

#outer #main .notes blockquote,
#outer #main .summary blockquote {
  margin: 0;
  padding: 0;
  border: none;
  background: transparent;
  font-style: normal;
}

#outer #main #feedback .actions,
#outer #main .feedback .actions {
  float: none;
  text-align: center;
}

#outer #main #kudos a {
  border: none;
  text-decoration: none;
}

#outer #main .post.comment,
#outer #main #add_comment fieldset {
  background: transparent;
  border: none;
  box-shadow: none;
}

#outer #main #add_comment textarea,
#outer #main textarea {
  box-sizing: border-box;
  width: 100%;
  max-width: 100%;
}

#outer #main #add_comment .footnote {
  float: none;
  text-align: left;
}

#outer #main #add_comment p.submit {
  text-align: right;
}

#outer #main ol.thread,
#outer #main .thread li {
  background: transparent;
  border: none;
  box-shadow: none;
}

#outer #main li.comment div.icon {
  position: absolute;
  float: none;
  margin: 0;
  padding: 0;
  border: none;
  overflow: hidden;
}

#outer #main li.comment .icon img,
#outer #main li.comment .icon a {
  position: static;
  display: block;
  border: none;
}

#outer #main li.comment blockquote.userstuff {
  border: none;
  background: transparent;
  font-style: normal;
}

#outer #main li.comment ul.actions {
  float: none;
}

#footer {
  position: relative;
  float: none;
  box-sizing: border-box;
  width: 100%;
}

#footer ul.navigation {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  float: none;
}

#footer .module,
#footer li.module {
  float: none;
  flex: 1 1 10em;
  max-width: none;
  width: auto;
}

#footer .heading {
  word-break: normal;
  overflow-wrap: normal;
}

#footer a,
#footer button {
  background: none;
  background-image: none;
  border: none;
  box-shadow: none;
  padding: 0;
  text-decoration: none;
}

#footer li {
  background: transparent;
  border: none;
}

#footer .menu li form.button_to,
#footer ul li form.button_to {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  box-shadow: none !important;
}

#footer li button,
#footer li input[type="submit"] {
  display: inline !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  line-height: 2 !important;
  text-align: left !important;
  white-space: normal !important;
  cursor: pointer !important;
}

#outer #main .actions a,
#outer #main .actions button,
#outer #main .actions input[type="submit"],
#outer #main .action,
#outer #main button,
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .actions label,
#outer #main .button,
#outer #main .actions span.current,
#outer #main .actions .current {
  appearance: none;
  height: auto;
  text-shadow: none;
  cursor: pointer;
}

#outer #main .actions span.current,
#outer #main .actions .current {
  cursor: default;
}

#outer #main li.hidden:not(.narrow-shown),
#outer .actions a.hidden,
#outer a.hidden,
#outer #main .action.hidden,
#outer #main [style*="display: none"],
#outer #main [style*="display:none"],
#outer #main input[type="hidden"],
#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer .LV_valid,
#outer .LV_validation_message.LV_valid,
#outer .LV_validation_message:empty,
#outer #main .indicator,
#outer #main .filters .indicator,
#outer #main p.muted.notice,
#outer #main .skins .icon,
#outer #main li.skin .icon,
#outer #main .skins p.icon {
  display: none !important;
}

#outer .LV_validation_message.LV_invalid,
#outer #main .LV_validation_message.LV_invalid {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  white-space: normal !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after {
  display: none !important;
  content: none !important;
}

#outer #header h2.collections {
  flex: 1 1 100%;
  width: 100%;
}

#header #login,
#header #login.dropdown {
  background: transparent;
  background-image: none;
  box-shadow: none;
}

#header #login p.user {
  margin: 0;
  padding: 0;
  background: transparent;
}

#header #small_login {
  position: absolute;
  top: 100%;
  right: 0.6em;
  left: auto;
  z-index: 60;
  text-align: left;
}

#header #small_login form {
  margin-top: 0;
}

#header #small_login dl {
  margin: 0;
  padding: 0;
  background: transparent;
  border: none;
  box-shadow: none;
}

#header #small_login dt,
#header #small_login dd {
  float: none;
  width: auto;
  margin: 0;
  padding: 0.3em 0 0;
  border: none;
}

#header #small_login input[type="text"],
#header #small_login input[type="password"] {
  width: 100%;
}

#header #small_login p.submit {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  float: none;
  padding: 0.8em 0 0;
}

#header #small_login label.action {
  display: inline-flex;
  align-items: center;
  background: none;
  background-image: none;
  border: none;
  box-shadow: none;
  padding: 0;
}

#header #small_login .footnote {
  float: none;
  padding: 0.6em 0 0;
}

#header #small_login .footnote li {
  float: none;
  display: inline-block;
  margin-right: 0.8em;
}

#header #small_login .footnote a {
  padding: 0;
  border: none;
  background: none;
}

#outer #admin-banner,
#outer .announcement {
  position: relative;
  box-sizing: border-box;
  width: 92%;
  max-width: 58em;
}

#outer #admin-banner .userstuff {
  margin: 0;
  padding: 0;
  background: transparent;
  background-image: none;
  border: none;
  box-shadow: none;
}

#outer #admin-banner .userstuff p {
  margin: 0;
}

#outer #admin-banner p.submit {
  position: absolute;
  top: 0.5em;
  right: 0.6em;
  margin: 0;
  padding: 0;
}

#outer #admin-banner .showme.action,
#outer #admin-banner input.showme {
  margin: 0;
  padding: 0;
  border: none;
  cursor: pointer;
}

#outer #inner {
  display: flow-root;
  max-width: 80em;
  margin-left: auto;
  margin-right: auto;
}

#outer #main.dashboard:not(.filtered) {
  display: flow-root;
}

#outer #dashboard,
#dashboard {
  background-image: none !important;
  box-sizing: border-box !important;
}

#outer #dashboard:before,
#outer #dashboard:after,
#dashboard:before,
#dashboard:after {
  display: none !important;
  content: none !important;
}

#outer #dashboard .landmark,
#dashboard > h4.landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #dashboard ul,
#dashboard ul {
  margin: 0.5em 0 0 !important;
  padding: 0.5em 0 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left;
}

#outer #dashboard ul.navigation.actions:first-of-type,
#dashboard ul.navigation.actions:first-of-type {
  margin-top: 0 !important;
  padding-top: 0 !important;
}

#outer #dashboard li,
#dashboard li {
  background: transparent;
  border: none;
}

#outer #dashboard a,
#outer #dashboard span,
#dashboard a,
#dashboard span {
  background: transparent;
  border: none;
  line-height: 1.4;
  margin: 0.1em 0;
}

#outer #dashboard .secondary,
#dashboard .secondary {
  position: absolute;
  z-index: 60;
  min-width: 12em;
}

#outer #main :not(.splash) > .module,
#outer #main .primary.header,
#outer #main .primary.header.module {
  float: none;
  width: auto;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  position: relative;
  display: flow-root;
}

#outer #main .primary.header h2.heading {
  padding: 0 0 0.3em;
  border: none;
}

#outer #main .primary.header p.icon {
  position: absolute;
  float: none;
  margin: 0;
  background: transparent;
}

#outer #main .primary.header p.icon img {
  display: block;
  border: none;
}

#outer #main .primary.header ul.navigation.actions {
  float: none;
  margin: 0 0 0 90px;
  padding: 0;
}

#outer #main .home .header .userstuff,
#outer #main .home .header dl.stats {
  margin-left: 90px;
}

#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox,
#outer #main fieldset fieldset.listbox {
  display: flow-root;
  float: none;
  width: auto;
  margin: 1.6em 0;
  padding: 0;
  background: transparent !important;
  border: none !important;
  border-radius: 0;
  box-shadow: none !important;
  overflow: visible;
}

#outer #main .listbox > .heading,
#outer #main .listbox > h3.heading,
#outer #main .listbox > h4.heading,
#outer #main .listbox > h5.heading,
#outer #main ul.media .listbox > .heading {
  background: transparent !important;
  border: none !important;
}

#outer #main .listbox > .heading a,
#outer #main ul.media .listbox > .heading a {
  background: transparent !important;
  border: none;
}

#outer #main .listbox .index,
#outer #main .listbox .index > li:not(.blurb),
#outer #main .statistics .index li,
#outer #main .statistics .index li:nth-of-type(even) {
  background: transparent;
}

#outer #main .listbox .index {
  padding: 0;
  box-shadow: none;
}

#outer #main .listbox > p.actions,
#outer #main .listbox > ul.actions {
  float: none;
  text-align: right;
}

#outer #main ul.media {
  display: flex;
  flex-wrap: wrap;
  column-gap: 2em;
  margin: 0;
  padding: 0;
}

#outer #main .media .listbox {
  box-sizing: border-box;
  flex: 1 1 20em;
  float: none;
  width: auto;
  max-width: 30em;
  margin: 0 0 2em;
}

#outer a.tag[href*="*s*"] {
  font-weight: bold;
}

#outer a.tag[href*="Hurt*s*"],
#outer a.tag[href*="Comfort*s*"],
#outer a.tag[href*="Rape*s*"],
#outer a.tag[href*="Dom*s*"],
#outer a.tag[href*="Panic%20Attacks*s*"],
#outer a.tag[href*="Fate*s*"],
#outer a.tag[href*="AC*s*DC"] {
  font-weight: normal;
}

#outer #main ul.meta.tags,
#outer #main ul.meta.commas {
  margin: 0.2em 0 0.6em;
  padding: 0;
}

#outer #main h6.meta.heading {
  display: inline;
  margin: 0 0.4em 0 0;
}

#outer #main li.blurb .header,
#outer #main li.blurb .header.module,
#outer #main li.blurb .heading,
#outer #main li.blurb h5.heading,
#outer #main li.blurb h6.heading,
#outer #main li.blurb .module,
#outer #main li.blurb p,
#outer #main li.blurb p.icon,
#outer #main li.blurb p.stats,
#outer #main li.blurb .footer,
#outer #main li.blurb blockquote {
  border-top: none;
  border-right: none;
  border-left: none;
  box-shadow: none;
}

#outer #main li.blurb hr {
  display: none;
}

#outer #main li.blurb ul.actions,
#outer #main li.blurb .actions,
#outer #main li.blurb > form,
#outer #main li.blurb form.button_to {
  position: static;
  display: block;
  float: none;
  clear: both;
  width: auto;
  max-width: 100%;
  margin: 1.1em 0 0;
  padding: 0;
  text-align: right;
  background: transparent;
  border: none;
  box-sizing: border-box;
}

#outer #main li.blurb ul.actions li,
#outer #main li.blurb .actions li {
  position: static;
  float: none;
  display: inline-block;
  margin: 0.4em 0 0 0.4em;
  padding: 0;
  background: transparent;
  border: none;
  vertical-align: top;
}

#outer #main li.blurb ul.actions form,
#outer #main li.blurb .actions form {
  display: inline;
  margin: 0;
  padding: 0;
  background: transparent;
  border: none;
}

#outer #main li.blurb h4.viewed {
  margin: 0.2em 0 0;
  padding: 0;
  background: transparent;
  line-height: 1.8;
  text-align: left;
}

#outer #main li.blurb ul.series {
  margin: 0.8em 0 0;
  padding: 0;
}

#outer #main .blurb p.status,
#outer #main .bookmark p.status {
  position: static;
  display: block;
  float: none;
  width: auto;
  height: auto;
  margin: 0 0 0.6em;
  padding: 0;
  background: none;
  text-align: left;
  text-indent: 0;
  line-height: 1.4;
  overflow: visible;
}

#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span {
  position: static;
  display: inline;
  width: auto;
  height: auto;
  background: none;
  background-image: none;
  text-indent: 0;
  overflow: visible;
  border: none;
}

#outer #main .bookmark p.status span.text {
  display: inline-block;
  clip: auto;
  position: static;
  width: auto;
  height: auto;
  font-size: 10px;
}

#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user {
  clear: both;
  margin: 1.2em 0 0;
  padding: 1em 0 0;
  background: transparent;
  border-radius: 0;
  box-shadow: none;
}

#outer #main .bookmark .user h5.byline.heading {
  display: inline;
  margin: 0;
}

#outer #main .bookmark .user p.datetime,
#outer #main li.bookmark .user p.datetime {
  position: static;
  display: inline;
  float: none;
  margin: 0 0 0 0.6em;
}

#outer #main .bookmark .user.module > p.datetime {
  float: right;
  margin: 0.2em 0 0 0.8em;
}

#outer #main .bookmark .user.module > h6.meta.heading:first-of-type:before {
  content: "\A";
  white-space: pre;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p {
  margin: 0.6em 0 0;
  padding: 0;
  background: transparent;
  border: none;
}

#outer #main li.blurb .recent.module {
  margin: 1.2em 0 0;
  padding: 0;
  background: transparent;
  border: none;
}

#outer #main li.blurb li.blurb,
#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb {
  display: block;
  position: relative;
  margin: 0;
  padding: 0.9em 0 0.7em;
  background: transparent;
  border: none;
  border-radius: 0;
  box-shadow: none;
  transform: none;
  overflow: visible;
  max-width: 100%;
  box-sizing: border-box;
}

#outer #main li.blurb li.blurb:hover {
  transform: none;
  box-shadow: none;
}

#outer #main li.blurb li.blurb:before,
#outer #main li.blurb li.blurb:after {
  content: none;
  display: none;
}

#outer #main li.user.short.blurb .header.module {
  display: block;
  position: relative;
  min-height: 0;
  margin: 0;
  padding: 0 7.5em 0 0;
}

#outer #main li.user.short.blurb .header.module .datetime {
  position: absolute;
  top: 0.15em;
  right: 0;
  left: auto;
  margin: 0;
  white-space: nowrap;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module {
  display: block;
  position: relative;
  min-height: 52px;
  padding-left: 68px;
  max-width: 100%;
  box-sizing: border-box;
  overflow: visible;
}

#outer #main li.user.blurb .header .icon:not(img),
#outer #main li.pseud.blurb .header .icon:not(img),
#outer #main li.collection.blurb .header .icon:not(img),
#outer #main li.collection.blurb .header p.icon {
  position: absolute;
  top: 0;
  left: 0;
  float: none;
  width: 50px;
  height: 50px;
  margin: 0;
  padding: 0;
  overflow: hidden;
  border-radius: 50%;
  background: transparent;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img {
  display: block;
  width: 50px;
  height: 50px;
  max-width: 50px;
  max-height: 50px;
  border: none;
  border-radius: 50%;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading {
  margin-left: 0;
  padding-left: 0;
}

#outer #main dl.meta:not(.work) {
  display: flow-root;
}

#outer #main dl.meta:not(.work) > dt {
  clear: left;
}

#outer #main dl.meta:not(.work) > dd {
  overflow-wrap: break-word;
}

#outer #main dl.meta:not(.work) dl.stats,
#outer #main dl.meta:not(.work) dd.stats {
  display: block;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  background: transparent;
  border: none;
  text-align: left;
}

#outer #main dl.meta blockquote.userstuff {
  margin: 0;
  padding: 0;
  border: none;
  background: transparent;
}

#outer #main ul.expandable.secondary.hidden,
#outer #main #chapter_index.hidden {
  display: none !important;
}

#outer #main ul.expandable.secondary li,
#outer #main #chapter_index li {
  background: transparent !important;
  border: none !important;
}

#outer #main ul.chapter.actions {
  float: none;
  clear: both;
  display: flow-root;
  width: auto;
  text-align: right;
  margin: 0 0 2em;
  padding: 0;
  border: none;
}

#outer #main ul.chapter.actions li {
  float: none;
  display: inline-block;
  margin: 0;
}

#outer #main .comment_form:not(textarea),
#outer #main .commentbox,
#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main .dynamic .toggled,
#outer #main .toggled form,
#outer #main form.comment,
#outer #main .comment.form {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
}

#outer #main ol.comment.index,
#outer #main ul.comment.index,
#outer #main .comment.index,
#outer #main .inbox ol.comment,
#outer #main fieldset.comments,
#outer #main form.inbox fieldset,
#outer #main ol.thread,
#outer #main ul.thread,
#outer #main .thread .even,
#outer #main .thread .odd,
#outer #main ul.thread li {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main form.inbox fieldset.comments {
  padding: 0 !important;
}

#outer #main form.inbox fieldset.actions {
  padding: 0 !important;
  text-align: left;
}

#outer #main form.inbox fieldset.actions legend,
#outer #main form.inbox fieldset.comments legend {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(1px, 1px, 1px, 1px);
}

#outer #main form.inbox fieldset.actions ul {
  float: none;
}

#outer #main form.inbox fieldset.actions li {
  display: inline-block;
}

#outer #main .inbox li,
#outer #main div.comment {
  overflow: hidden;
}

#outer #main ul.abbreviated.comment {
  margin: 0;
  padding: 0;
}

#outer #main li.comment .icon .visitor,
#outer #main li.comment .icon .anonymous {
  display: block;
  width: 100%;
  height: 100%;
}

#outer #main .comment .actions label,
#outer #main li.comment .actions label {
  cursor: pointer;
}

fieldset,
form dl,
fieldset fieldset,
fieldset dl dl,
.toggled form,
.dynamic form {
  background: transparent;
  border: none;
  box-shadow: none;
}

#outer #main form fieldset fieldset,
#outer #main form fieldset dl:not(.stats),
#outer #main form dl:not(.stats),
#outer #main form dt,
#outer #main form dd,
#outer #main form .module,
#outer #main form .listbox,
#outer #main form .index,
#outer #main form .toggled,
#outer #main form .dynamic,
#outer #main form .expandable,
#outer #main form .footnote,
#outer #main form .required,
#outer #main form p,
#outer #main form ul:not(.autocomplete),
#outer #main form ol,
#outer #main form li:not(.blurb):not(.comment):not(.added),
#outer #main form blockquote,
#outer #main form .userstuff,
#outer #main .post fieldset fieldset,
#outer #main .post dl:not(.stats),
#outer #main .post dt,
#outer #main .post dd,
#outer #main .post .module,
#outer #main .post p,
#outer #main .post li:not(.blurb) {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
}

#outer #main form fieldset fieldset {
  border: none !important;
}

#outer #main form ul li {
  padding: 0.3em 0;
}

#outer #main form p.note {
  padding-left: 0;
}

#outer #main form .footnote,
#outer #main .footnote {
  float: none;
}

#outer #main ul.autocomplete,
#outer #main form ul.autocomplete {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  margin: 0;
  padding: 0.25em 0.35em;
}

#outer #main ul.autocomplete li.input {
  flex: 1 1 8em;
  min-width: 8em;
  margin: 0;
  padding: 0;
}

#outer #main ul.autocomplete li.input input,
#outer #main form ul.autocomplete li.input input,
#outer #main form ul.autocomplete li.input input[type="text"] {
  width: 100%;
  min-width: 0;
  margin: 0;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  outline: none;
}

#outer #main li.added.tag,
#outer #main form li.added.tag,
li.added.tag {
  display: inline-block;
  margin: 0.2em 0.3em 0.2em 0;
}

#outer #main li.added.tag .delete,
#outer #main li.added.tag span.delete {
  margin: 0;
  padding: 0;
  background: transparent;
  border: none;
  border-radius: 0;
  box-shadow: none;
}

#outer #main form input[type="text"],
#outer #main form input[type="password"],
#outer #main form input[type="email"],
#outer #main form input[type="url"],
#outer #main form input[type="search"],
#outer #main form input[type="number"],
#outer #main form input[type="date"],
#outer #main form textarea,
#outer #main form select {
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"],
#header #small_login input[type="checkbox"] {
  appearance: none !important;
  position: relative !important;
  top: auto !important;
  left: auto !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: 18px !important;
  height: 18px !important;
  min-width: 18px !important;
  min-height: 18px !important;
  max-width: 18px !important;
  max-height: 18px !important;
  margin: 0 0.6em 0 0 !important;
  padding: 0 !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
  vertical-align: middle !important;
  cursor: pointer !important;
}

#outer #main input[type="checkbox"]:checked:after,
#header #small_login input[type="checkbox"]:checked:after {
  content: "";
  display: block;
  position: absolute;
  top: 1px;
  left: 5px;
  width: 4px;
  height: 9px;
  border-style: solid;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

#outer #main input[type="checkbox"]:disabled,
#outer #main input[type="radio"]:disabled,
#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled {
  opacity: 0.4 !important;
  cursor: default !important;
  transform: none !important;
}

#outer #main input:checked + .indicator + span,
#outer #main .filters input:checked ~ span {
  font-weight: bold;
}

#outer input[type="file"],
#outer #main input[type="file"] {
  max-width: 100% !important;
  cursor: pointer !important;
}

#outer #main form dd.icon,
#outer #main form p.icon {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main.filtered {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  column-gap: 2em;
  overflow: visible;
  max-width: 84em;
}

#outer #main.filtered > * {
  flex: 0 0 100%;
  max-width: 100%;
  min-width: 0;
  box-sizing: border-box;
}

#outer #main.filtered:after {
  content: none;
  display: none;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index,
#outer #main.filtered > form.inbox {
  width: auto;
  max-width: 100%;
  min-width: 0;
  order: 2;
  float: none;
  padding-right: 0;
  box-sizing: border-box;
}

#outer #main.filtered > .filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters,
#outer #main.filtered > #inbox-filters,
#outer #main.filtered > form.filters {
  max-width: 100%;
  min-width: 0;
  order: 3;
  float: none;
}

#outer #main.filtered > .pagination,
#outer #main.filtered > ol.pagination,
#outer #main.filtered > h4.landmark {
  order: 4;
}

#outer #main.filtered > .pagination:first-of-type,
#outer #main.filtered > h4.landmark:first-of-type {
  order: 0;
}

#outer #main.filtered .filters fieldset,
#outer #main .filters fieldset,
#outer #main .filters fieldset fieldset,
#outer #main .filters dl,
#outer #main .filters dl.filters,
#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters dd.expandable,
#outer #main .filters ul,
#outer #main .filters li,
#outer #main .filters .group,
#outer #main .filters .module,
#outer #main .filters .actions,
#outer #main .filters .submit,
#outer #main #work-filters fieldset,
#outer #main #work-filters dl,
#outer #main #bookmark-filters fieldset,
#outer #main #bookmark-filters dl,
#outer #main #inbox-filters fieldset,
#outer #main #inbox-filters dl {
  float: none !important;
  width: auto !important;
  max-width: 100% !important;
  min-width: 0 !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
  background: transparent !important;
  background-color: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  box-sizing: border-box !important;
}

#outer #main .filters fieldset {
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .filters fieldset legend {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(1px, 1px, 1px, 1px);
}

#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander {
  display: block;
  position: relative;
  width: 100% !important;
  margin: 0.2em 0 0;
  padding: 0.45em 0 0.45em 1.4em !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  text-align: left;
  text-transform: none !important;
  cursor: pointer;
  transform: none !important;
}

#outer #main .filters ul li,
#outer #main #inbox-filters ul li {
  display: block;
}

#outer #main .filters input[type="text"],
#outer #main .filters select {
  width: 100% !important;
  margin: 0.3em 0 0 !important;
}

#outer #main .filters .range dt,
#outer #main .filters .range dd {
  display: inline-block !important;
  width: auto !important;
  vertical-align: middle;
}

#outer #main .filters .range dd {
  width: 32% !important;
  margin-right: 0.6em !important;
}

#outer #main .filters dd.submit.actions,
#outer #main .filters p.filtered.actions {
  text-align: center;
  margin: 0.8em 0 !important;
}

#outer #main .filters dd.submit input[type="submit"] {
  width: 100% !important;
  margin: 0 !important;
}

#outer #main .filters p.footnote {
  text-align: center;
}

#outer #main .narrow-shown,
#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  text-align: center;
}

#outer #main a#go_to_filters,
#outer #main a#leave_filters,
#outer #main .narrow-shown a {
  display: inline-block;
}

#outer #main.stats-index > .navigation.actions,
#outer #main.stats-index > .module.actions,
#outer #main.stats-index ol.year.actions,
#outer #main.stats-index > h3.heading {
  display: none !important;
}

#outer #main.stats-index dl.statistics {
  grid-template-columns: auto 1fr !important;
  float: none;
  width: 100% !important;
  max-width: 100% !important;
  margin: 1.4em 0 0 !important;
  box-sizing: border-box !important;
  overflow: visible !important;
}

#outer #main.stats-index dl.statistics dt {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  border: none !important;
}

#outer #main.stats-index dl.statistics dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  text-align: right !important;
}

#outer #main.stats-index .statistics.index,
#outer #main.stats-index ul.statistics {
  margin: 2em 0 0;
  padding: 0;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main.stats-index .index ul.index dl > dt {
  float: none;
  margin: 0;
}

#outer #main.stats-index .index ul.index dl > dd {
  float: none;
  margin: 0.3em 0 0;
}

#outer #main.stats-index dl.stats {
  float: none !important;
  clear: both !important;
  display: block !important;
  width: 100% !important;
  margin: 0.3em 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#stat_chart {
  display: block;
  position: relative;
  box-sizing: border-box;
  width: 100%;
  margin: 1.8em 0 0;
  padding: 0;
  overflow: hidden;
}

#stat_chart svg > rect {
  display: none;
}

#outer #main .splash {
  display: flow-root;
  max-width: none;
}

.logged-in #outer #main .splash {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  justify-content: space-between;
}

#outer #main .splash > .module,
#outer #main .splash > div.module {
  box-sizing: border-box;
  float: none;
  min-width: 0;
  margin-top: 0;
  margin-bottom: 2em;
}

.logged-in #outer #main .splash > .module,
.logged-in #outer #main .splash > div.module {
  float: none;
  clear: none;
  margin-left: 0;
  margin-right: 0;
}

#outer #main .splash > .favorite.module,
#outer #main .splash > .browse.module {
  order: 1;
}

#outer #main .splash > .latest.messages.module {
  order: 2;
}

#outer #main .splash > .random.readings.module {
  order: 3;
}

#outer #main .splash > .module.social {
  order: 4;
}

#outer #main .splash > .latest.news.module {
  order: 5;
}

.logged-in .splash > .news,
.logged-in .splash > .readings,
.logged-in .splash > .social {
  width: 100%;
}

.logged-in .splash:not(:has(> .messages)) > .favorite,
.logged-in .splash:not(:has(> .messages)) > .browse {
  width: 100%;
}

#outer #main .splash > .latest.messages.module {
  display: flow-root;
}

.logged-in #outer #main .splash > .favorite.module,
.logged-in #outer #main .splash > .browse.module,
.logged-in #outer #main .splash > .latest.messages.module {
  align-self: stretch;
  margin-top: 0;
  margin-bottom: 0;
}

.logged-in #outer #main .splash > .random.readings.module {
  margin-bottom: 0;
}

.logged-in #outer #main .splash > .module.social,
.logged-in #outer #main .splash > .latest.news.module {
  margin-top: 2em;
  margin-bottom: 0;
}

.logged-in #outer #main .splash > .latest.news.module {
  margin-bottom: 2em;
}

.logged-in .splash > .favorite,
.logged-in .splash > .browse,
.logged-in .splash > .messages {
  width: 50%;
}

#outer #main .splash > .module.social li {
  margin: 0.2em 0.4em;
}

.logged-out .splash > .module {
  float: none;
  clear: both;
  width: auto;
}

#outer #main .social,
#outer #main .follow {
  display: none !important;
}

#outer #main .splash > .module.social {
  display: block !important;
}

#outer #main .splash > .module > .heading,
#outer #main .splash > .module > h3.heading {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  justify-content: space-between;
  margin: 0 0 0.6em;
  padding: 0 0 0.4em;
  border: none;
}

#outer #main .splash .favorite ul {
  margin: 0;
  padding: 0;
  list-style: none;
}

#outer #main .splash .favorite li {
  display: inline-block;
  padding: 0;
  background: transparent;
}

#outer #main .splash .browse ul {
  display: block;
  columns: 2 11em;
  column-gap: 1.6em;
  margin: 0;
  padding: 0;
  list-style: none;
}

#outer #main .splash .browse li {
  display: block;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  background: transparent;
  border: none;
  page-break-inside: avoid;
}

#outer #main .splash .browse li a {
  display: block;
  position: relative;
  background: none;
}

#outer #main .splash .random.readings ol.index {
  margin: 0;
  padding: 0;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid;
  grid-template-columns: 1fr auto;
  width: 100%;
  margin: 1.6em 0 0;
}

#outer #main dl.index dd {
  background: transparent;
  box-shadow: none;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1;
  display: block;
  float: none;
  width: auto;
  margin: 0;
  padding: 1em 1.5em 1em 0;
  background: transparent;
  border: none;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  grid-column: 2;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  float: none;
  width: auto;
  margin: 0;
  padding: 1em 0;
  background: transparent;
  border: none;
}

#outer #main.subscriptions-index form,
#outer #main.subscriptions-index form.edit_subscription,
#outer #main.subscriptions-index dl.subscription.index dd form {
  margin: 0;
  padding: 0;
  background: transparent;
  border: none;
  box-shadow: none;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  white-space: nowrap;
}

#outer #main.works-navigate ol.chapter.index {
  margin: 1.2em 0 0;
  list-style: none;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block;
  margin: 0;
  padding: 0.9em 0;
  background: transparent;
}

#outer #main table {
  width: 100%;
  margin: 1.4em 0;
  border-collapse: collapse;
  background: transparent;
  border: none;
}

#outer #main table caption {
  margin-bottom: 0.4em;
  text-align: left;
}

#workskin .userstuff pre {
  overflow-x: auto;
}

#workskin .userstuff pre code {
  border: none;
}

#outer .symbol.question,
#outer .symbol.question a,
#outer span.question {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer .symbol.question span {
  display: inline-block;
  width: 1.3em;
  height: 1.3em;
  border-radius: 50%;
  font-size: 0.75em;
  font-weight: bold;
  line-height: 1.3em;
  text-align: center;
}

#outer .symbol.question span span {
  display: inline;
  border: none;
  width: auto;
  height: auto;
  font-size: 1em;
  background: transparent;
  box-shadow: none;
}

#outer .symbol.question a img,
#outer span.question img {
  filter: brightness(0);
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar {
  background-image: none !important;
  box-shadow: none !important;
}

#outer .mce-btn button,
#outer .mce-menubtn button {
  background: transparent !important;
  border: none !important;
}

#outer #main #inbox-form ol.comment.index {
  margin-top: 0.4em;
}

html,
body,
html body,
body.javascript {
  background: #ff9a6a !important;
}

body {
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
}

#outer,
#outer.wrapper {
  background-color: #f2649f !important;
  background-image: radial-gradient(circle at 12% 0, #ffffff 0, #fffef4 46px, rgba(255, 252, 226, 0.92) 80px, rgba(255, 240, 170, 0.55) 170px, rgba(255, 226, 120, 0) 380px),
    linear-gradient(180deg, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 10px, rgba(255, 255, 255, 0.08) 11px, rgba(255, 255, 255, 0) 13px),
    linear-gradient(180deg, #fff4d2 0, #ffe28a 20%, #ffc163 42%, #ff9c63 64%, #ff7b7f 84%, #f2649f 100%) !important;
  background-size: 100% 400px, 100% 13px, 100% 2800px !important;
  background-repeat: no-repeat, repeat-y, no-repeat !important;
  color: #0b3b4f;
}

a,
a:link,
a:visited {
  color: #0d6f8f;
}

a:hover,
a:focus {
  color: #d01f5c;
}

h1,
h2,
h3,
h4,
h5,
h6,
.heading {
  color: #0b3b4f;
}

::selection {
  background: rgba(255, 225, 77, 0.7);
  color: #0b3b4f;
}

#outer a:focus-visible,
#outer button:focus-visible,
#outer input:focus-visible,
#outer select:focus-visible,
#outer textarea:focus-visible,
#modal a:focus-visible {
  outline: 3px solid #0d6f8f;
  outline-offset: 2px;
}

body {
  --ice: radial-gradient(circle farthest-corner at 20% 15%, #ffffff 0, rgba(255, 255, 255, 0.85) 2.5%, rgba(255, 255, 255, 0) 7%), linear-gradient(180deg, rgba(255, 255, 255, 0.6) 0, rgba(250, 254, 255, 0.36) 9%, rgba(255, 255, 255, 0.95) 11.5%, rgba(255, 255, 255, 0.28) 14%, rgba(255, 255, 255, 0) 18%), linear-gradient(90deg, rgba(255, 255, 255, 0) 56%, rgba(255, 255, 255, 0.8) 59%, rgba(255, 255, 255, 0.14) 61%, rgba(255, 255, 255, 0) 62.5%), linear-gradient(90deg, rgba(30, 85, 115, 0) 61%, rgba(30, 85, 115, 0.22) 62.8%, rgba(30, 85, 115, 0) 65.5%), radial-gradient(ellipse 46% 30% at 12% 98%, rgba(255, 255, 255, 0) 92%, rgba(255, 255, 255, 0.62) 96%, rgba(40, 100, 130, 0.2) 98.5%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.2% 3.4% at 47% 61%, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 45%, rgba(255, 255, 255, 0.85) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.4% 2.6% at 52% 71%, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 45%, rgba(255, 255, 255, 0.8) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 20% 16% at 44% 67%, rgba(255, 255, 255, 0.5) 0, rgba(255, 255, 255, 0.2) 50%, rgba(255, 255, 255, 0) 100%), linear-gradient(112deg, rgba(255, 255, 255, 0) 33%, rgba(255, 255, 255, 0.45) 35%, rgba(255, 255, 255, 0.08) 37.5%, rgba(255, 255, 255, 0) 40%), linear-gradient(90deg, rgba(255, 255, 255, 0) 8%, rgba(255, 255, 255, 0.3) 18%, rgba(255, 255, 255, 0.08) 30%, rgba(255, 255, 255, 0) 38%), radial-gradient(ellipse 70% 66% at 42% 44%, rgba(255, 255, 255, 0) 52%, rgba(246, 252, 255, 0.32) 86%, rgba(255, 255, 255, 0.55) 100%), linear-gradient(90deg, rgba(110, 165, 195, 0) 60%, rgba(110, 165, 195, 0.16) 63%, rgba(120, 175, 205, 0.1) 85%, rgba(90, 150, 186, 0.26) 100%), linear-gradient(180deg, rgba(246, 252, 255, 0.3) 0, rgba(226, 243, 251, 0.26) 100%);
  --ice-shadow: inset 0 0 0 0.7px rgba(255, 255, 255, 0.85), inset 1.3px 1.3px 0 rgba(255, 255, 255, 0.85), inset -1.2px -1.4px 0 rgba(35, 85, 115, 0.34), inset 3px 3px 4px rgba(255, 255, 255, 0.4), inset -3px -4px 6px rgba(30, 85, 115, 0.2);
  --lemon: radial-gradient(ellipse 30% 16% at 34% 26%, rgba(255, 255, 255, 0.8) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle closest-side at 50% 50%, #fffbe8 0, #fffbe8 9%, rgba(255, 251, 232, 0) 13%),
    radial-gradient(circle closest-side at 50% 50%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 76%, #fff7cc 78%, #fff7cc 84%, #ffd23f 86%, #f2b300 97%, rgba(242, 179, 0, 0) 100%),
    repeating-conic-gradient(from 8deg at 50% 50%, #ffe46b 0, #ffe46b 40deg, #fff9dc 40deg, #fff9dc 45deg);
  --frosted: linear-gradient(180deg, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 55%);
  --frosted-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.95), inset 0 -3px 6px rgba(13, 111, 143, 0.14), 0 6px 14px -6px rgba(170, 60, 40, 0.42);
  --pane-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1.5px rgba(255, 255, 255, 0.75), 0 18px 34px -16px rgba(150, 40, 50, 0.45), 0 3px 8px rgba(150, 40, 50, 0.08);
}

#skiplinks a {
  border-radius: 999px;
  background: #ffe14d;
  color: #0b3b4f;
  font-weight: 700;
}

#outer #main [hidden],
#outer #main .wrapper[hidden],
#outer #main .actions a[hidden] {
  display: none !important;
}

#header {
  padding: 0 1em 20px;
  background: transparent;
  box-shadow: none;
}

#header #greeting,
#header #login {
  order: 0;
  padding: 14px 0.6em 0;
}

#header > nav:last-of-type {
  order: 1;
  margin: 18px 0 0;
}

#outer #header h1.heading {
  order: 2;
}

#header:after {
  content: "";
  position: absolute;
  z-index: 0;
  left: 0;
  right: 0;
  bottom: 0;
}

#header #greeting .user > li > a,
#header .user a,
#header #login p.user a {
  margin: 0 0.2em;
  padding: 0 0.8em;
  border-radius: 999px;
  background-color: rgba(246, 253, 255, 0.72);
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.9), inset 0 -2px 4px rgba(13, 111, 143, 0.12), 0 4px 10px -3px rgba(160, 60, 40, 0.35);
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.04em;
  font-style: italic;
  font-weight: 400;
}

#header #greeting .user > li > a:hover,
#header #greeting .dropdown:hover > a,
#header #greeting .open > a,
#header #login p.user a:hover {
  background-color: #ffe14d !important;
  color: #0b3b4f !important;
}

#greeting img.icon {
  width: 2.4em;
  height: 2.4em;
  border-radius: 50%;
  box-shadow: 0 0 0 2px rgba(255, 255, 255, 0.95), 0 0 0 5px rgba(255, 255, 255, 0.45), 0 6px 12px -2px rgba(160, 60, 40, 0.4);
}

#outer #header h1.heading {
  position: relative;
  z-index: 1;
  margin: 56px 0 0;
  padding: 0;
  border-top-left-radius: 100px 9px;
  border-top-right-radius: 100px 9px;
  border-bottom-right-radius: 100px 11px;
  border-bottom-left-radius: 100px 11px;
  background-image: radial-gradient(ellipse 98.5px 11px at 100px 11px, rgba(255, 196, 218, 0) 0, rgba(255, 196, 218, 0) 89%, rgba(255, 224, 236, 0.85) 96%, rgba(255, 224, 236, 0) 100%), radial-gradient(ellipse 93.5px 7.6px at 100px 9px, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 60%, rgba(255, 246, 250, 0.6) 88%, rgba(255, 255, 255, 0.2) 97%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 98.5px 9px at 100px 10px, #ff9fc1 0, #ffa6c5 50%, #ffb8d0 80%, #ffd8e5 92%, #fff3f7 97.5%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4px 74px at 50% 50%, rgba(255, 232, 241, 0.7) 0, rgba(255, 232, 241, 0.3) 55%, rgba(255, 232, 241, 0) 100%), radial-gradient(ellipse 18px 76px at 50% 50%, rgba(255, 232, 242, 0.42) 0, rgba(255, 232, 242, 0.18) 55%, rgba(255, 232, 242, 0) 100%), radial-gradient(ellipse 20px 80px at 50% 50%, rgba(150, 0, 60, 0.2) 0, rgba(150, 0, 60, 0.1) 55%, rgba(150, 0, 60, 0) 100%), linear-gradient(90deg, rgba(130, 0, 60, 0.62) 0%, rgba(150, 10, 70, 0.4) 2.2%, rgba(170, 20, 80, 0.2) 6%, rgba(180, 25, 85, 0.07) 13%, rgba(180, 25, 85, 0) 24%, rgba(180, 25, 85, 0) 76%, rgba(180, 25, 85, 0.07) 87%, rgba(170, 20, 80, 0.2) 94%, rgba(150, 10, 70, 0.4) 97.8%, rgba(130, 0, 60, 0.62) 100%), radial-gradient(ellipse 98.5px 11px at 98.5px 0px, rgba(180, 25, 85, 0) 52%, rgba(180, 25, 85, 0.07) 74%, rgba(170, 20, 80, 0.2) 88%, rgba(150, 10, 70, 0.4) 95.6%, rgba(130, 0, 60, 0.62) 99.4%, rgba(130, 0, 60, 0) 100%), linear-gradient(180deg, #ffc8db 0%, #ffa4c4 16%, #ff82b0 40%, #f8629a 72%, #e84482 100%), radial-gradient(ellipse 98.5px 11px at 98.5px 0px, #e84482 0, #e84482 99.3%, rgba(232, 68, 130, 0) 100%), radial-gradient(ellipse 98.5px 11px at 100px 0, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 95.5%, rgba(255, 255, 255, 0.95) 98%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 97px 7px at 100px 0, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 88%, rgba(255, 255, 255, 0.7) 95%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 30px 3px at 50% 50%, rgba(255, 255, 255, 0.8) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 96px 8px at 100px 0, rgba(80, 50, 70, 0) 0, rgba(80, 50, 70, 0) 88%, rgba(80, 50, 70, 0.22) 96%, rgba(80, 50, 70, 0) 100%), radial-gradient(ellipse 100px 21px at 100px 0, rgba(232, 62, 126, 0.95) 0, rgba(244, 88, 146, 0.8) 50%, rgba(255, 140, 184, 0.3) 82%, rgba(255, 170, 200, 0) 100%), linear-gradient(90deg, rgba(110, 150, 168, 0.62) 0, rgba(200, 228, 238, 0.42) 4%, rgba(240, 250, 252, 0.26) 24%, rgba(240, 250, 252, 0.3) 70%, rgba(200, 228, 238, 0.46) 95%, rgba(110, 150, 168, 0.66) 100%), linear-gradient(180deg, rgba(236, 248, 251, 0.45) 0, rgba(210, 236, 244, 0.7) 100%), linear-gradient(90deg, rgba(255, 255, 255, 0) 3.6px, rgba(90, 135, 155, 0.3) 4.2px, rgba(255, 255, 255, 0.55) 5.2px, rgba(255, 255, 255, 0) 6.4px, rgba(255, 255, 255, 0) 193.6px, rgba(255, 255, 255, 0.4) 194.8px, rgba(90, 135, 155, 0.3) 195.8px, rgba(255, 255, 255, 0) 196.4px), linear-gradient(180deg, rgba(255, 255, 255, 0.22) 0, rgba(255, 255, 255, 0.08) 100%), radial-gradient(ellipse 5px 70px at 50% 50%, rgba(255, 255, 255, 0.45) 0, rgba(255, 255, 255, 0.2) 55%, rgba(255, 255, 255, 0) 100%);
  background-size: 200px 11px, 200px 9px, 200px 20px, 10px 150px, 40px 152px, 44px 160px, 197px 148px, 197px 11px, 197px 148px, 197px 11px, 200px 12px, 200px 8px, 60px 6px, 200px 9px, 200px 26px, 200px 42px, 200px 42px, 200px 50px, 200px 56px, 12px 150px;
  background-position: 0 193px, 0 47px, 0 46px, 4px 60px, 132px 60px, 160px 56px, 1.5px 56px, 1.5px 204px, 1.5px 56px, 1.5px 204px, 0 204px, 0 224px, 44px 228px, 0 229px, 0 205px, 0 202px, 0 202px, 0 8px, 0 0, 156px 2px;
  background-repeat: no-repeat;
  box-shadow: inset 0 1.4px 0 rgba(255, 255, 255, 0.95), inset 0 2.8px 1px rgba(80, 130, 150, 0.2), inset 0 -1.6px 0 rgba(255, 255, 255, 0.95), inset 0 -4.5px 3px -1px rgba(50, 95, 115, 0.26);
}

#outer #header h1.heading:before,
#outer #header h1.heading:hover:before {
  content: "";
  position: absolute;
  z-index: -1;
  top: -60px;
  left: 173.2px;
  width: 9px;
  height: 116px;
  margin: 0;
  border-radius: 4.5px 4.5px 0 0;
  background-image: radial-gradient(ellipse 4.5px 1.7px at 4.5px 2px, #8f1440 0, #b52257 50%, #ffd9e5 72%, #ffeef3 88%, rgba(255, 238, 243, 0) 100%),
    linear-gradient(90deg, rgba(110, 0, 40, 0.38) 0, rgba(255, 255, 255, 0) 20%, rgba(255, 255, 255, 0.6) 33%, rgba(255, 255, 255, 0) 50%, rgba(110, 0, 40, 0.08) 72%, rgba(110, 0, 40, 0.42) 100%),
    repeating-linear-gradient(158deg, #ff3e72 0, #ff3e72 5.5px, #fff3f6 5.5px, #fff3f6 11px);
  background-size: 9px 4px, 100% 100%, 100% 100%;
  background-position: 0 0, 0 0, 0 0;
  background-repeat: no-repeat;
  box-shadow: none;
  transform: rotate(10.97deg);
  transform-origin: 50% 100%;
  transition: none;
}

#outer #header h1.heading:after,
#outer #header h1.heading:hover:after {
  content: "";
  position: absolute;
  z-index: -1;
  top: 57px;
  left: 181.6px;
  width: 11px;
  height: 144px;
  margin: 0;
  border-radius: 0 0 5px 5px;
  background-image: linear-gradient(90deg, rgba(120, 0, 50, 0.32) 0, rgba(255, 255, 255, 0) 22%, rgba(255, 255, 255, 0.4) 34%, rgba(255, 255, 255, 0) 52%, rgba(120, 0, 50, 0.1) 74%, rgba(120, 0, 50, 0.36) 100%),
    repeating-linear-gradient(150deg, #ff4f7e 0, #ff4f7e 6px, #ffe6ee 6px, #ffe6ee 12px);
  background-size: 100% 100%, 100% 100%;
  background-position: 0 0, 0 0;
  background-repeat: no-repeat;
  box-shadow: none;
  opacity: 0.62;
  transform: rotate(8.55deg);
  transform-origin: 50% 0;
  transition: none;
}

#outer #header h1.heading a,
#outer #header h1.heading:hover a {
  position: relative;
  z-index: 1;
  display: block;
  box-sizing: border-box;
  width: 200px;
  height: 244px;
  margin: 0 auto;
  border-radius: 0;
  background: none;
  box-shadow: none;
  color: #ffffff;
  font-size: 14px;
  line-height: 1;
  text-align: center;
}

#outer #header h1.heading a span {
  position: absolute;
  z-index: 2;
  top: 56px;
  left: 1.5px;
  box-sizing: border-box;
  width: 197px;
  height: 159px;
  margin: 0;
  padding: 58px 23px 0;
  border-bottom-right-radius: 98.5px 11px;
  border-bottom-left-radius: 98.5px 11px;
  background-image: radial-gradient(ellipse 98.5px 9px at 98.5px 0, rgba(255, 206, 222, 0.5) 0, rgba(255, 216, 230, 0.55) 75%, rgba(255, 236, 243, 0.8) 93%, rgba(255, 252, 253, 0.92) 97.5%, rgba(255, 255, 255, 0) 100%), linear-gradient(180deg, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0) 1.6px), linear-gradient(180deg, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0) 1.6px), radial-gradient(circle 1.4px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 0.99px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.46px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 0.97px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.39px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 0.93px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.63px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 0.99px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.05px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 0.88px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.3px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.54px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.5px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.04px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 0.9px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.2px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.49px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.14px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.44px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.75px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.46px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 0.82px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 0.78px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 0.84px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.11px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.13px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.47px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.35px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.59px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.27px at 50% 50%, rgba(255, 236, 244, 0.18) 0, rgba(255, 236, 244, 0.18) 50%, rgba(255, 255, 255, 0.95) 74%, rgba(255, 255, 255, 0) 100%), linear-gradient(90deg, rgba(130, 0, 60, 0.372) 0%, rgba(150, 10, 70, 0.24) 2.2%, rgba(170, 20, 80, 0.12) 6%, rgba(180, 25, 85, 0.042) 13%, rgba(180, 25, 85, 0) 24%, rgba(180, 25, 85, 0) 76%, rgba(180, 25, 85, 0.042) 87%, rgba(170, 20, 80, 0.12) 94%, rgba(150, 10, 70, 0.24) 97.8%, rgba(130, 0, 60, 0.372) 100%), radial-gradient(ellipse 98.5px 11px at 98.5px 0px, rgba(180, 25, 85, 0) 52%, rgba(180, 25, 85, 0.042) 74%, rgba(170, 20, 80, 0.12) 88%, rgba(150, 10, 70, 0.24) 95.6%, rgba(130, 0, 60, 0.372) 99.4%, rgba(130, 0, 60, 0) 100%), linear-gradient(180deg, rgba(255, 200, 219, 0.62) 0%, rgba(255, 164, 196, 0.62) 16%, rgba(255, 130, 176, 0.62) 40%, rgba(248, 98, 154, 0.62) 72%, rgba(232, 68, 130, 0.62) 100%), radial-gradient(ellipse 98.5px 11px at 98.5px 0px, rgba(232, 68, 130, 0.62) 0, rgba(232, 68, 130, 0.62) 99.3%, rgba(232, 68, 130, 0) 100%);
  background-size: 197px 9px, 44px 2px, 40px 2px, 2.8px 164px, 1.98px 164px, 2.92px 164px, 1.94px 164px, 2.78px 164px, 1.86px 164px, 3.26px 164px, 1.98px 164px, 2.1px 164px, 1.76px 164px, 2.6px 164px, 3.08px 164px, 3px 164px, 2.08px 164px, 1.8px 164px, 2.4px 164px, 2.98px 164px, 2.28px 164px, 2.88px 164px, 3.5px 164px, 2.92px 164px, 1.64px 164px, 1.56px 164px, 1.68px 164px, 2.22px 164px, 2.26px 164px, 2.94px 164px, 2.7px 164px, 3.18px 164px, 2.54px 164px, 197px 148px, 197px 11px, 197px 148px, 197px 11px;
  background-position: 0 0, 35px 0, 106px 0, 4.5px 41px, 44.51px -10px, 15.44px 61px, 16.43px -59.4px, 29.11px 6.5px, 130.57px 10.5px, 14.87px 5.3px, 19.51px 60.4px, 101.55px 61.3px, 26.82px 35.5px, 186.4px -19.1px, 17.16px -29.8px, 179.4px -14.3px, 10.76px -36.8px, 78.3px 53.9px, 176.4px 46.9px, 18.31px -45.7px, 177.36px -9.9px, 179.96px 3.1px, 14.15px 63px, 76.74px -52.1px, 3.48px 14.5px, 103.92px 57.6px, 186.26px -2.5px, 182.99px -52.3px, 17.57px 61.6px, 172.73px 47.5px, 17.75px -36.1px, 13.51px 64.2px, 11.53px 63.3px, 0 0, 0 148px, 0 0, 0 148px;
  background-repeat: no-repeat, no-repeat, no-repeat, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, repeat-y, no-repeat, no-repeat, no-repeat, no-repeat;
  color: rgba(255, 255, 255, 0.94);
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 30px;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 0.98;
  text-align: center;
  text-shadow: 0 1px 1px rgba(140, 15, 65, 0.42), 0 0 6px rgba(255, 255, 255, 0.45);
}

#outer #header h1.heading a span:after {
  content: "served ice cold";
  display: block;
  margin: 9px 0 0;
  color: rgba(255, 255, 255, 0.95);
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 7.5px;
  font-style: normal;
  font-weight: 700;
  letter-spacing: 0.32em;
  text-transform: uppercase;
}

#outer #header h1.heading a span:before {
  content: "";
  position: absolute;
  z-index: 1;
  top: -88px;
  left: 157.5px;
  width: 74px;
  height: 74px;
  border-radius: 50%;
  background-image: radial-gradient(ellipse 4.4px 1.5px at 50% 50%, rgba(255, 255, 255, 0.92) 0, rgba(255, 255, 255, 0.46) 45%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.3px 1px at 50% 50%, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.425) 45%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.6px 0.9px at 50% 50%, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0.35) 45%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.4px 0.7px at 50% 50%, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0.3) 45%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2px 0.9px at 50% 50%, rgba(255, 255, 255, 0.45) 0, rgba(255, 255, 255, 0.225) 45%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.4px 0.8px at 50% 50%, rgba(255, 255, 255, 0.45) 0, rgba(255, 255, 255, 0.225) 45%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 13px 8px at 50% 50%, rgba(255, 255, 255, 0.24) 0, rgba(255, 255, 255, 0.1) 55%, rgba(255, 255, 255, 0) 100%), linear-gradient(90deg, rgba(150, 105, 0, 0) 0, rgba(150, 105, 0, 0.5) 35%, rgba(255, 255, 255, 0.75) 65%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.2px 0.55px at 42% 40%, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.9px 1px at 50% 50%, #f7f0d6 0, #efe3b4 60%, #d6c385 88%, rgba(214, 195, 133, 0) 100%), radial-gradient(circle 1.7px at 50% 50%, #fffaea 0, #fff6dc 55%, rgba(255, 246, 220, 0) 100%), radial-gradient(circle 1.7px at 50% 50%, #fffaea 0, #fff6dc 55%, rgba(255, 246, 220, 0) 100%), radial-gradient(circle 1.7px at 50% 50%, #fffaea 0, #fff6dc 55%, rgba(255, 246, 220, 0) 100%), radial-gradient(circle 1.7px at 50% 50%, #fffaea 0, #fff6dc 55%, rgba(255, 246, 220, 0) 100%), radial-gradient(circle 1.7px at 50% 50%, #fffaea 0, #fff6dc 55%, rgba(255, 246, 220, 0) 100%), radial-gradient(circle 1.7px at 50% 50%, #fffaea 0, #fff6dc 55%, rgba(255, 246, 220, 0) 100%), radial-gradient(circle 1.7px at 50% 50%, #fffaea 0, #fff6dc 55%, rgba(255, 246, 220, 0) 100%), radial-gradient(circle 1.7px at 50% 50%, #fffaea 0, #fff6dc 55%, rgba(255, 246, 220, 0) 100%), radial-gradient(circle 1.7px at 50% 50%, #fffaea 0, #fff6dc 55%, rgba(255, 246, 220, 0) 100%), radial-gradient(circle 4.4px at 50% 50%, #fffdf3 0, #fff9e3 55%, rgba(255, 249, 227, 0) 100%), radial-gradient(circle 36.6px at 50% 50%, rgba(255, 250, 230, 0) 0, rgba(255, 250, 230, 0) 28.4px, rgba(255, 250, 232, 0.95) 28.9px, #fffbea 29.6px, #fdf4d2 31.6px, #fbeab0 32.9px, #f9dc4c 33.5px, #f6d122 34.3px, #eec30f 35.4px, #c99a02 36.2px, rgba(201, 154, 2, 0) 36.6px), radial-gradient(circle 2.5px at 50% 50%, #fffbea 0, #fffbea 45%, rgba(255, 251, 234, 0) 100%), radial-gradient(circle 2.5px at 50% 50%, #fffbea 0, #fffbea 45%, rgba(255, 251, 234, 0) 100%), radial-gradient(circle 2.5px at 50% 50%, #fffbea 0, #fffbea 45%, rgba(255, 251, 234, 0) 100%), radial-gradient(circle 2.5px at 50% 50%, #fffbea 0, #fffbea 45%, rgba(255, 251, 234, 0) 100%), radial-gradient(circle 2.5px at 50% 50%, #fffbea 0, #fffbea 45%, rgba(255, 251, 234, 0) 100%), radial-gradient(circle 2.5px at 50% 50%, #fffbea 0, #fffbea 45%, rgba(255, 251, 234, 0) 100%), radial-gradient(circle 2.5px at 50% 50%, #fffbea 0, #fffbea 45%, rgba(255, 251, 234, 0) 100%), radial-gradient(circle 2.5px at 50% 50%, #fffbea 0, #fffbea 45%, rgba(255, 251, 234, 0) 100%), radial-gradient(circle 2.5px at 50% 50%, #fffbea 0, #fffbea 45%, rgba(255, 251, 234, 0) 100%), conic-gradient(from 0deg at 50% 50%, rgba(255, 251, 236, 0) 0, rgba(255, 251, 236, 0) 4.4deg, rgba(255, 251, 236, 0.45) 5.1deg, rgba(255, 251, 236, 0.97) 5.5deg, rgba(255, 251, 236, 0.97) 6.6deg, rgba(255, 251, 236, 0.45) 7deg, rgba(255, 251, 236, 0) 7.7deg, rgba(255, 251, 236, 0) 42.4deg, rgba(255, 251, 236, 0.45) 43.1deg, rgba(255, 251, 236, 0.97) 43.5deg, rgba(255, 251, 236, 0.97) 44.6deg, rgba(255, 251, 236, 0.45) 45deg, rgba(255, 251, 236, 0) 45.7deg, rgba(255, 251, 236, 0) 80.4deg, rgba(255, 251, 236, 0.45) 81.1deg, rgba(255, 251, 236, 0.97) 81.5deg, rgba(255, 251, 236, 0.97) 82.6deg, rgba(255, 251, 236, 0.45) 83deg, rgba(255, 251, 236, 0) 83.7deg, rgba(255, 251, 236, 0) 119.4deg, rgba(255, 251, 236, 0.45) 120.1deg, rgba(255, 251, 236, 0.97) 120.5deg, rgba(255, 251, 236, 0.97) 121.6deg, rgba(255, 251, 236, 0.45) 122deg, rgba(255, 251, 236, 0) 122.7deg, rgba(255, 251, 236, 0) 158.4deg, rgba(255, 251, 236, 0.45) 159.1deg, rgba(255, 251, 236, 0.97) 159.5deg, rgba(255, 251, 236, 0.97) 160.6deg, rgba(255, 251, 236, 0.45) 161deg, rgba(255, 251, 236, 0) 161.7deg, rgba(255, 251, 236, 0) 196.4deg, rgba(255, 251, 236, 0.45) 197.1deg, rgba(255, 251, 236, 0.97) 197.5deg, rgba(255, 251, 236, 0.97) 198.6deg, rgba(255, 251, 236, 0.45) 199deg, rgba(255, 251, 236, 0) 199.7deg, rgba(255, 251, 236, 0) 236.4deg, rgba(255, 251, 236, 0.45) 237.1deg, rgba(255, 251, 236, 0.97) 237.5deg, rgba(255, 251, 236, 0.97) 238.6deg, rgba(255, 251, 236, 0.45) 239deg, rgba(255, 251, 236, 0) 239.7deg, rgba(255, 251, 236, 0) 277.4deg, rgba(255, 251, 236, 0.45) 278.1deg, rgba(255, 251, 236, 0.97) 278.5deg, rgba(255, 251, 236, 0.97) 279.6deg, rgba(255, 251, 236, 0.45) 280deg, rgba(255, 251, 236, 0) 280.7deg, rgba(255, 251, 236, 0) 318.4deg, rgba(255, 251, 236, 0.45) 319.1deg, rgba(255, 251, 236, 0.97) 319.5deg, rgba(255, 251, 236, 0.97) 320.6deg, rgba(255, 251, 236, 0.45) 321deg, rgba(255, 251, 236, 0) 321.7deg, rgba(255, 251, 236, 0) 360deg), repeating-radial-gradient(circle at 50% 50%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 2.3px, rgba(255, 255, 255, 0.11) 2.9px, rgba(255, 255, 255, 0) 3.5px), repeating-conic-gradient(from 0deg at 50% 50%, rgba(255, 255, 255, 0.17) 0, rgba(255, 255, 255, 0.17) 0.8deg, rgba(212, 158, 0, 0.09) 1.1deg, rgba(212, 158, 0, 0.09) 1.9deg, rgba(255, 255, 255, 0.17) 2.2deg), conic-gradient(from 0deg at 50% 50%, rgba(222, 160, 0, 0.3) 0, rgba(255, 255, 255, 0) 0.01deg, rgba(222, 160, 0, 0.3) 6deg, rgba(255, 255, 255, 0) 16.64deg, rgba(255, 255, 255, 0.2) 25deg, rgba(255, 255, 255, 0) 33.36deg, rgba(222, 160, 0, 0.3) 44deg, rgba(255, 255, 255, 0) 54.64deg, rgba(255, 255, 255, 0.2) 63deg, rgba(255, 255, 255, 0) 71.36deg, rgba(222, 160, 0, 0.3) 82deg, rgba(255, 255, 255, 0) 92.92deg, rgba(255, 255, 255, 0.2) 101.5deg, rgba(255, 255, 255, 0) 110.08deg, rgba(222, 160, 0, 0.3) 121deg, rgba(255, 255, 255, 0) 131.92deg, rgba(255, 255, 255, 0.2) 140.5deg, rgba(255, 255, 255, 0) 149.08deg, rgba(222, 160, 0, 0.3) 160deg, rgba(255, 255, 255, 0) 170.64deg, rgba(255, 255, 255, 0.2) 179deg, rgba(255, 255, 255, 0) 187.36deg, rgba(222, 160, 0, 0.3) 198deg, rgba(255, 255, 255, 0) 209.2deg, rgba(255, 255, 255, 0.2) 218deg, rgba(255, 255, 255, 0) 226.8deg, rgba(222, 160, 0, 0.3) 238deg, rgba(255, 255, 255, 0) 249.48deg, rgba(255, 255, 255, 0.2) 258.5deg, rgba(255, 255, 255, 0) 267.52deg, rgba(222, 160, 0, 0.3) 279deg, rgba(255, 255, 255, 0) 290.48deg, rgba(255, 255, 255, 0.2) 299.5deg, rgba(255, 255, 255, 0) 308.52deg, rgba(222, 160, 0, 0.3) 320deg, rgba(255, 255, 255, 0) 332.88deg, rgba(255, 255, 255, 0.2) 343deg, rgba(255, 255, 255, 0) 353.12deg, rgba(222, 160, 0, 0.3) 366deg), radial-gradient(circle 29px at 50% 50%, #fff8cf 0, #fff1a6 24%, #ffe67e 60%, #fbdb55 86%, #f7d346 100%);
  background-size: 8.8px 3px, 4.6px 2px, 3.2px 1.8px, 2.8px 1.4px, 4px 1.8px, 2.8px 1.6px, 26px 16px, 2px 33px, 4px 2.2px, 4px 2.2px, 3.4px 3.4px, 3.4px 3.4px, 3.4px 3.4px, 3.4px 3.4px, 3.4px 3.4px, 3.4px 3.4px, 3.4px 3.4px, 3.4px 3.4px, 3.4px 3.4px, 8.8px 8.8px, 73.2px 73.2px, 5px 5px, 5px 5px, 5px 5px, 5px 5px, 5px 5px, 5px 5px, 5px 5px, 5px 5px, 5px 5px, 58px 58px, 58px 58px, 58px 58px, 58px 58px, 58px 58px;
  background-position: 19.1px 20.5px, 26.1px 17.2px, 17.8px 26.7px, 31.6px 13.9px, 44.5px 52.1px, 52.1px 24.2px, 14px 15px, 36px 40px, 45.387px 38.013px, 45.387px 38.013px, 35.76px 30.924px, 38.356px 32.135px, 39.657px 34.688px, 39.072px 37.566px, 36.805px 39.435px, 33.94px 39.485px, 31.569px 37.632px, 30.954px 34.612px, 32.472px 31.929px, 32.6px 32.6px, 0.4px 0.4px, 37.469px 6.256px, 54.228px 14.071px, 62.624px 30.547px, 58.844px 49.127px, 44.213px 61.187px, 25.724px 61.51px, 10.415px 49.55px, 6.45px 30.057px, 16.245px 12.744px, 8px 8px, 8px 8px, 8px 8px, 8px 8px, 8px 8px;
  background-repeat: no-repeat;
  box-shadow: 0.34px 0.50px 0 -0.07px #f3cd22, 0.69px 1.00px 0 -0.14px #efc71a, 1.03px 1.50px 0 -0.21px #ebc014, 1.37px 2.00px 0 -0.29px #e4b80f, 1.71px 2.50px 0 -0.36px #dcae0b, 2.06px 3.00px 0 -0.43px #d2a308, 2.40px 3.50px 0 -0.50px #c89a06, 3px 8px 9px rgba(130, 80, 0, 0.26);
  transform: rotate(-14deg) scale(0.93, 1);
}

#outer #header h1.heading img.logo,
#outer #header h1.heading:hover img.logo {
  display: block;
  position: absolute;
  z-index: 3;
  top: 0;
  left: 0;
  float: none;
  box-sizing: content-box;
  width: 0;
  height: 0;
  max-width: none;
  margin: 0;
  padding: 122px 100px;
  border: 0;
  border-top-left-radius: 100px 9px;
  border-top-right-radius: 100px 9px;
  border-bottom-right-radius: 100px 11px;
  border-bottom-left-radius: 100px 11px;
  background-image: radial-gradient(ellipse 9px 1.5px at 50% 50%, #ffffff 0, rgba(255, 255, 255, 0.85) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 100px 9px at 98px 0, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 86%, rgba(90, 140, 160, 0.34) 90%, rgba(255, 255, 255, 0.2) 92%, rgba(255, 255, 255, 0.97) 95.5%, rgba(255, 255, 255, 0.6) 98.4%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.4px 106px at 50% 50%, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0.72) 60%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 9px 104px at 50% 50%, rgba(255, 255, 255, 0.5) 0, rgba(255, 255, 255, 0.22) 55%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 22px 100px at 50% 50%, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.05) 60%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.6px 92px at 50% 50%, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0.3) 50%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 5px 86px at 50% 50%, rgba(255, 255, 255, 0.22) 0, rgba(255, 255, 255, 0.1) 55%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 100px 11px at 100px 0, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 80%, rgba(255, 255, 255, 0.3) 92%, rgba(255, 255, 255, 0.6) 97%, rgba(255, 255, 255, 0) 100%), var(--dew-glass), linear-gradient(180deg, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0.11) 8px, rgba(255, 255, 255, 0.13) 150px, rgba(255, 255, 255, 0.24) 184px);
  background-size: 22px 4px, 196px 10px, 5px 212px, 18px 208px, 44px 200px, 4px 184px, 10px 172px, 200px 11px, var(--dew-glass-size), 200px 184px;
  background-position: 27px 12.5px, 2px 9px, 4.5px 16px, 11px 18px, 26px 22px, 187px 26px, 176px 34px, 0 233px, var(--dew-glass-pos), 0 58px;
  background-repeat: no-repeat;
  box-shadow: inset 1.2px 0 0 rgba(50, 90, 110, 0.42), inset -1.2px 0 0 rgba(50, 90, 110, 0.45), inset 2.7px 0 0 rgba(255, 255, 255, 0.62), inset -2.5px 0 0 rgba(255, 255, 255, 0.48);
}

#outer #header h1.heading a {
  --ice-art: linear-gradient(104deg, rgba(255, 255, 255, 0) 39%, rgba(255, 255, 255, 0.2) 45%, rgba(255, 255, 255, 0.78) 50%, rgba(255, 255, 255, 0.2) 55%, rgba(255, 255, 255, 0) 61%), radial-gradient(circle 2.4px at 17% 12%, #ffffff 0, rgba(255, 255, 255, 0.92) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 8px 0.8px at 17% 12%, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 0.8px 5px at 17% 12%, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.4px at 59% 9%, #ffffff 0, rgba(255, 255, 255, 0) 100%), linear-gradient(180deg, rgba(255, 255, 255, 0) 8.5%, rgba(255, 255, 255, 0.95) 10.5%, rgba(255, 255, 255, 0.32) 12.5%, rgba(255, 255, 255, 0) 15%), linear-gradient(180deg, rgba(255, 255, 255, 0.55) 0, rgba(250, 254, 255, 0.36) 8%, rgba(250, 254, 255, 0) 10%), linear-gradient(90deg, rgba(255, 255, 255, 0) 56.5%, rgba(255, 255, 255, 0.88) 58.8%, rgba(255, 255, 255, 0.18) 60.8%, rgba(255, 255, 255, 0) 62.5%), linear-gradient(90deg, rgba(30, 85, 115, 0) 61%, rgba(30, 85, 115, 0.2) 62.3%, rgba(30, 85, 115, 0) 64.2%), radial-gradient(ellipse 50% 50% at 50% 50%, rgba(255, 255, 255, 0.5) 0, rgba(255, 255, 255, 0.16) 55%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 50% 50% at 50% 50%, rgba(255, 255, 255, 0.34) 0, rgba(255, 255, 255, 0.1) 55%, rgba(255, 255, 255, 0) 100%), linear-gradient(180deg, rgba(255, 255, 255, 0) 37.5%, rgba(255, 255, 255, 0.5) 39.2%, rgba(255, 170, 204, 0.3) 40.8%, rgba(255, 150, 192, 0.34) 52%, rgba(255, 140, 186, 0.36) 64%, rgba(255, 140, 186, 0) 67%), linear-gradient(112deg, rgba(255, 255, 255, 0) 33%, rgba(255, 255, 255, 0.5) 35%, rgba(255, 255, 255, 0.1) 37.5%, rgba(255, 255, 255, 0) 40%), linear-gradient(68deg, rgba(255, 255, 255, 0) 70%, rgba(255, 255, 255, 0.32) 71.5%, rgba(255, 255, 255, 0) 73%), linear-gradient(90deg, rgba(255, 255, 255, 0) 8%, rgba(255, 255, 255, 0.28) 18%, rgba(255, 255, 255, 0.07) 30%, rgba(255, 255, 255, 0) 38%), radial-gradient(circle 1.2px at 40% 57%, rgba(255, 255, 255, 0.2) 0, rgba(255, 255, 255, 0.2) 45%, rgba(255, 255, 255, 0.85) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 0.9px at 44% 64%, rgba(255, 255, 255, 0.2) 0, rgba(255, 255, 255, 0.2) 45%, rgba(255, 255, 255, 0.8) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1px at 38% 71%, rgba(255, 255, 255, 0.2) 0, rgba(255, 255, 255, 0.2) 45%, rgba(255, 255, 255, 0.8) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 18% 15% at 42% 67%, rgba(255, 255, 255, 0.5) 0, rgba(255, 255, 255, 0.22) 50%, rgba(255, 255, 255, 0) 100%), linear-gradient(90deg, rgba(110, 165, 195, 0) 60%, rgba(110, 165, 195, 0.12) 63%, rgba(120, 175, 205, 0.08) 85%, rgba(95, 155, 190, 0.2) 100%), linear-gradient(90deg, rgba(248, 253, 255, 0.24) 0, rgba(240, 250, 255, 0.16) 58%, rgba(225, 242, 250, 0.2) 60%, rgba(215, 236, 248, 0.26) 100%);
  --ice-size: 300% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 66% 3.4px, 3px 34%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%;
  --ice-pos: 0% 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 44% 19%, 80% 32%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0;
  --ice-swept: 100% 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 44% 19%, 80% 32%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0;
  transform-origin: 96px 56px;
  transform: translate(0, 0) rotate(0.001deg);
  transition: transform 0.6s ease-in-out;
}

#outer #header h1.heading:hover a,
#outer #header h1.heading a:focus-visible {
  transform: translate(0, 10px) rotate(-12deg);
  transition: transform 1.8s ease-out;
}

#outer #header h1.heading a span {
  transform-origin: 94.5px 0;
  transform: rotate(-0.001deg) translate(0, 0);
  transition: transform 0.6s ease-in-out, background-position 7s ease-in-out 99999s;
}

#outer #header h1.heading img.logo,
#outer #header h1.heading:hover img.logo {
  transform-origin: 96px 56px;
  transform: rotate(-0.001deg) translate(0, 0);
  transition: transform 0.6s ease-in-out;
}

#outer #header h1.heading:hover a span,
#outer #header h1.heading a:focus-visible span,
#outer #header h1.heading:hover img.logo,
#outer #header h1.heading a:focus-visible img.logo {
  transform: rotate(12deg) translate(0, -10px);
  transition: transform 1.8s ease-out;
}

#outer #header h1.heading:hover a span,
#outer #header h1.heading a:focus-visible span {
  background-position: 0 0, 35px 0, 106px 0, 4.5px -122.49px, 44.51px -255.74px, 15.44px -95.33px, 16.43px -302.86px, 29.11px -158.85px, 130.57px -233.4px, 14.87px -115.42px, 19.51px -179.34px, 101.55px -167.29px, 26.82px -224.7px, 186.4px -201.19px, 17.16px -167.26px, 179.4px -159.19px, 10.76px -267.25px, 78.3px -202.58px, 176.4px -153.79px, 18.31px -192.45px, 177.36px -221.75px, 179.96px -152.95px, 14.15px -35.4px, 76.74px -204.43px, 3.48px -261.86px, 103.92px -221.2px, 186.26px -270.14px, 182.99px -269.73px, 17.57px -152.11px, 172.73px -102.97px, 17.75px -208.89px, 13.51px -63.96px, 11.53px -124.37px, 0 0, 0 148px, 0 0, 0 148px;
  transition: transform 1.8s ease-out, background-position 7s ease-in-out 0.2s;
}

#outer #header h1.heading a:before,
#outer #header h1.heading a:after {
  content: "";
  position: absolute;
  z-index: 1;
  margin: 0;
  background-image: var(--ice-art);
  background-size: var(--ice-size);
  background-position: var(--ice-pos);
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 0.7px rgba(255, 255, 255, 0.85), inset 1.3px 1.3px 0 rgba(255, 255, 255, 0.78), inset -1.2px -1.4px 0 rgba(35, 85, 115, 0.3), inset 3px 3px 4px rgba(255, 255, 255, 0.38), inset -3px -4px 5px rgba(30, 85, 115, 0.18), 0 2px 4px rgba(150, 20, 70, 0.1);
  transition: transform 0.6s ease-in-out, background-position 0s;
}

#outer #header h1.heading a:before {
  top: 19px;
  left: 28px;
  width: 64px;
  height: 60px;
  border-radius: 15px 12px 14px 11px;
  transform-origin: 68px 37px;
  transform: rotate(-0.001deg) translate(0, 0) translate(-36px, -7px) rotate(-7deg) translate(36px, 7px);
}

#outer #header h1.heading:hover a:before,
#outer #header h1.heading a:focus-visible:before {
  transform: rotate(12deg) translate(0, -10px) translate(-36px, -7px) rotate(-7deg) translate(36px, 7px);
  background-position: var(--ice-swept);
  transition: transform 0.9s ease-in-out 0.3s, background-position 1.2s ease-in-out 0.2s;
}

#outer #header h1.heading a:after {
  top: 27px;
  left: 104px;
  width: 58px;
  height: 55px;
  border-radius: 12px 14px 11px 13px;
  transform-origin: -8px 29px;
  transform: rotate(-0.001deg) translate(0, 0) translate(37px, -1.5px) rotate(10deg) translate(-37px, 1.5px);
}

#outer #header h1.heading:hover a:after,
#outer #header h1.heading a:focus-visible:after {
  transform: rotate(12deg) translate(0, -10px) translate(37px, -1.5px) rotate(10deg) translate(-37px, 1.5px);
  background-position: var(--ice-swept);
  transition: transform 1.0s ease-in-out 0.42s, background-position 1.2s ease-in-out 0.32s;
}

#outer #header h1.heading a:focus-visible {
  outline: none !important;
}

#outer #header h1.heading:has(a:focus-visible) {
  outline: 3px solid #0d6f8f;
  outline-offset: 6px;
}

#header .primary > li,
#header .primary > li:first-of-type {
  margin: 0.3em 0.25em;
}

#header .primary > li > a,
#header .primary > li.dropdown > a {
  display: block;
  box-sizing: border-box;
  height: 2.75em;
  padding: 0 1.35em;
  border: none;
  border-radius: 999px;
  background-color: rgba(246, 253, 255, 0.7);
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.95), inset 0 -3px 6px rgba(13, 111, 143, 0.14), 0 8px 16px -6px rgba(170, 60, 40, 0.45);
  color: #0b3b4f !important;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.12em;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0.01em;
  line-height: 2.75em;
  transition: background-color 0.3s ease-out, transform 0.3s ease-out;
}

#header .primary > li.dropdown:hover > a,
#header .primary > li.open > a,
#header .primary > li > a:hover,
#header .primary > li > a:focus {
  background-color: #ffe14d !important;
  transform: translate(0, -2px);
}

#header #search .text,
#header #site_search {
  box-sizing: border-box;
  width: 11.4em;
  height: 3.08em;
  margin: 0;
  padding: 0 1.1em;
  border: none;
  border-radius: 999px;
  background: rgba(246, 253, 255, 0.82);
  box-shadow: inset 0 2px 4px rgba(13, 111, 143, 0.18), inset 0 0 0 1px rgba(255, 255, 255, 0.95), 0 6px 14px -6px rgba(170, 60, 40, 0.4);
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 1em;
  line-height: 3.08em;
  vertical-align: top;
}

#header #search .text:focus,
#header #site_search:focus {
  outline: 3px solid rgba(13, 111, 143, 0.5);
  outline-offset: 1px;
}

#header #search .button {
  box-sizing: border-box;
  height: 2.75em;
  margin: 0 0 0 0.35em;
  padding: 0 1.2em;
  border: none;
  border-radius: 999px;
  background-color: #ffe14d;
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), inset 0 -3px 6px rgba(200, 140, 0, 0.3), 0 8px 16px -6px rgba(170, 60, 40, 0.45);
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.12em;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0.01em;
  line-height: 2.75em;
  vertical-align: top;
  cursor: pointer;
}

#header #search .button:hover,
#header #search .button:focus {
  background-color: #fff07a;
}

#header .menu,
#header .dropdown .menu,
#header #greeting .menu {
  margin-top: 8px;
  padding: 0.5em 0;
  border: none;
  border-radius: 18px;
  background-color: rgba(246, 253, 255, 0.94);
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 40%);
  box-shadow: inset 0 0 0 1px #ffffff, 0 18px 34px -10px rgba(140, 50, 50, 0.5);
}

#header .dropdown .menu:before,
#header #greeting .dropdown .menu:before {
  top: -16px;
  height: 16px;
}

#header .menu li {
  margin: 0 0.4em;
}

#header .dropdown .menu a,
#header .primary .menu a,
#header .primary .dropdown .menu a,
#header .primary .dropdown:hover .menu a,
#header .primary .open .menu a,
#header #greeting .dropdown .menu a,
#header #greeting .dropdown:hover .menu a {
  display: block;
  margin: 0;
  padding: 0.6em 0.9em;
  border: none;
  border-radius: 10px;
  background: transparent !important;
  box-shadow: none;
  color: #0b3b4f !important;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.93em;
  font-style: normal;
  font-weight: 600;
  transform: none;
}

#header .primary .dropdown:hover .menu a:hover,
#header .primary .dropdown .menu a:focus,
#header #greeting .dropdown:hover .menu a:hover,
#header #greeting .dropdown .menu a:focus,
#header .dropdown .menu a:hover {
  background: rgba(255, 225, 77, 0.6) !important;
}

#header #login .open > a,
#header #login p.user a:focus {
  background-color: #ffe14d !important;
  color: #0b3b4f !important;
}

#header #small_login {
  width: 19em;
  margin-top: 14px;
  padding: 3.3em 1.4em 1.1em;
  border: none;
  border-radius: 22px;
  background-color: rgba(244, 252, 255, 0.96);
  background-image: radial-gradient(ellipse 80% 60% at 0 0, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-fine);
  background-size: 100% 100%, var(--dew-fine-size);
  background-position: 0 0, var(--dew-fine-zero);
  background-repeat: no-repeat, var(--dew-fine-rep);
  box-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1.5px rgba(255, 255, 255, 0.9), 0 24px 44px -14px rgba(140, 50, 50, 0.55), 0 3px 8px rgba(140, 50, 50, 0.12);
  color: #0b3b4f;
}

#header #small_login:before {
  content: "come on in";
  position: absolute;
  top: 0.55em;
  left: 0.85em;
  color: #d01f5c;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.6em;
  font-style: italic;
  line-height: 1.2;
}

#header #small_login:after {
  content: "";
  position: absolute;
  top: -14px;
  right: 92px;
  width: 36px;
  height: 33px;
  border-radius: 7px 8px 6px 9px;
  background-image: var(--ice);
  box-shadow: var(--ice-shadow), 1px 1.5px 1.5px rgba(20, 70, 100, 0.22), 3px 6px 8px -3px rgba(40, 100, 130, 0.35);
  transform: rotate(12deg);
}

#header #small_login dt,
#header #small_login label {
  color: #b3134f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.74em;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

#header #small_login dt label {
  font-size: 1em;
}

#header #small_login dd {
  padding: 0.35em 0 0.4em;
}

#header #small_login label.action {
  color: #0b3b4f;
  font-size: 0.86em;
  font-weight: 600;
  letter-spacing: 0;
  text-transform: none;
  cursor: pointer;
}

#header #small_login input[type="submit"] {
  border: none;
  border-radius: 999px;
  background-color: #ffe14d;
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), inset 0 -3px 6px rgba(200, 140, 0, 0.3), 0 8px 16px -6px rgba(170, 60, 40, 0.45);
  color: #0b3b4f;
  cursor: pointer;
}

#header #small_login input[type="submit"]:hover,
#header #small_login input[type="submit"]:focus {
  background-color: #fff07a;
}

#header #small_login .footnote {
  margin-top: 0.4em;
  border-top: 1.5px solid rgba(255, 255, 255, 0.9);
  box-shadow: 0 -1px 0 rgba(13, 111, 143, 0.12);
}

#header #small_login .footnote a {
  color: #0d6f8f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 1em;
  font-weight: 600;
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-underline-offset: 0.2em;
}

#header #small_login .footnote a:hover {
  color: #c41e5a;
}

#outer #header h2.collections {
  order: 1;
  position: relative;
  z-index: 2;
  box-sizing: border-box;
  max-width: 44em;
  margin: 22px auto 18px;
  padding: 0.6em 1.6em 0.62em;
  border: none;
  border-radius: 18px;
  background-color: rgba(246, 253, 255, 0.74);
  box-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1.5px rgba(255, 255, 255, 0.95), inset 0 0 0 6px rgba(255, 255, 255, 0.35), inset 0 0 0 7px rgba(232, 51, 109, 0.3), inset 0 -10px 22px -10px rgba(13, 111, 143, 0.18), 0 16px 30px -14px rgba(160, 60, 40, 0.5);
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.7em;
  font-style: italic;
  font-weight: 400;
  line-height: 1.2;
  text-align: center;
  text-shadow: 0 1px 0 rgba(255, 255, 255, 0.9);
}

#outer #header h2.collections a {
  color: #0b3b4f;
}

#outer #header h2.collections a:hover {
  color: #c41e5a;
}

#outer #header h2.collections:before,
#outer #header h2.collections:after {
  content: "";
  position: absolute;
  top: -9px;
  width: 22px;
  height: 22px;
  border-radius: 50%;
  background-image: radial-gradient(circle at 36% 32%, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0.95) 2.5px, rgba(255, 255, 255, 0) 4px),
    radial-gradient(circle at 50% 50%, rgba(220, 244, 252, 0.7) 0, rgba(220, 244, 252, 0.7) 35%, rgba(255, 255, 255, 0.9) 62%, rgba(150, 205, 225, 0.6) 74%, rgba(150, 205, 225, 0) 100%);
  box-shadow: 0 2px 4px rgba(40, 100, 130, 0.25);
}

#outer #header h2.collections:before {
  left: 18px;
}

#outer #header h2.collections:after {
  right: 18px;
}

#outer #header > .clear {
  order: 1;
  flex: 1 1 100%;
}

#outer #header.collection h1.heading {
  flex: 0 0 auto;
}

#main {
  padding: 2.4em 4vw 5em;
}

#main h2.heading,
#main .heading h2 {
  display: block;
  margin: 0.8em 0 0.6em;
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 2.35em;
  font-style: italic;
  font-weight: 400;
  line-height: 1.15;
  text-align: center;
  text-shadow: 0 0 18px rgba(255, 255, 255, 0.75), 0 0 2px rgba(255, 255, 255, 0.9);
}

#main h2.heading a.tag,
#main h2.heading a {
  color: #d01f5c;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions button,
#outer #main .actions input[type="submit"],
#outer #main .action,
#outer #main button,
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .actions label,
#outer #main .button,
#outer #main .actions span.current,
#outer #main .actions .current {
  display: inline-block;
  margin: 0.3em 0.15em;
  border: none;
  border-radius: 999px;
  background-color: rgba(246, 253, 255, 0.75);
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.95), inset 0 -3px 6px rgba(13, 111, 143, 0.14), 0 6px 14px -6px rgba(170, 60, 40, 0.42);
  color: #0b3b4f;
  transition: background-color 0.25s ease-out;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions button:hover,
#outer #main .actions input[type="submit"]:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main .actions label:hover,
#outer #main .button:hover {
  background-color: #ffe14d;
  color: #0b3b4f;
}

#outer #main .actions span.current,
#outer #main .actions .current,
#outer #main .actions a.current {
  background-color: #ffe14d;
}

#outer #main ol.pagination {
  margin: 1.6em auto;
}

#outer #main ol.pagination li {
  margin: 0.15em 0.12em;
}

#outer #main ol.pagination a,
#outer #main ol.pagination a:link,
#outer #main ol.pagination a:visited,
#outer #main ol.pagination .current,
#outer #main ol.pagination span.disabled,
#outer #main ol.pagination .gap {
  display: inline-block;
  margin: 0;
  box-sizing: border-box;
  border: none;
  border-radius: 999px;
  background-color: rgba(246, 253, 255, 0.6);
  background-image: radial-gradient(ellipse 34% 22% at 34% 24%, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle at 50% 50%, rgba(255, 255, 255, 0) 60%, rgba(255, 255, 255, 0.8) 100%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.9), 0 6px 12px -6px rgba(170, 60, 40, 0.45);
  color: #0b3b4f;
  text-align: center;
}

#outer #main ol.pagination a:hover,
#outer #main ol.pagination a:focus {
  background-color: rgba(255, 225, 77, 0.8);
}

#outer #main ol.pagination .current {
  background-color: #ffe46b;
  background-image: radial-gradient(circle at 50% 50%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 57%, #fff7cc 59%, #fff7cc 66%, #ffd23f 68%, #f2b300 96%, rgba(242, 179, 0, 0) 100%),
    repeating-conic-gradient(from 10deg at 50% 50%, #ffe46b 0, #ffe46b 40deg, #fff9dc 40deg, #fff9dc 45deg);
  box-shadow: 0 6px 12px -6px rgba(170, 90, 0, 0.5);
  color: #0b3b4f;
  text-shadow: 0 0 4px #ffffff, 0 0 2px #ffffff;
}

#outer #main ol.pagination span.disabled {
  opacity: 0.5;
}

#outer #main ol.pagination .gap {
  background: transparent;
  box-shadow: none;
}

#main h3.heading {
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.45em;
  font-style: italic;
  font-weight: 400;
  text-shadow: 0 0 12px rgba(255, 255, 255, 0.7);
}

#outer #main > h3.heading {
  text-align: center;
}

#main h4.heading {
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-weight: 700;
}

#main .landmark {
  color: #0b3b4f;
}

#outer #main .navigation.actions,
#outer #main ul.user.navigation.actions {
  margin: 0.2em 0 0.8em;
}

#outer #main .actions a.rss {
  background-color: #ff9c63;
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0) 60%);
  box-shadow: inset 0 0 0 1px rgba(255, 220, 190, 0.9), inset 0 -2px 4px rgba(180, 60, 20, 0.25), 0 5px 10px -5px rgba(170, 60, 40, 0.5);
  color: #0b3b4f;
}

#outer #main .actions a.rss span {
  display: inline-block;
  background-image: radial-gradient(circle at 0 100%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 4px, #ffffff 4.5px, #ffffff 6.5px, rgba(255, 255, 255, 0) 7px, rgba(255, 255, 255, 0) 8.5px, #ffffff 9px, #ffffff 11px, rgba(255, 255, 255, 0) 11.5px),
    radial-gradient(circle at 2px 9px, #ffffff 0, #ffffff 1.8px, rgba(255, 255, 255, 0) 2.3px);
  background-size: 11px 11px, 11px 11px;
  background-position: 0 50%, 0 50%;
  background-repeat: no-repeat;
}

#outer #main .actions a.rss:hover,
#outer #main .actions a.rss:focus {
  background-color: #ffb27e;
}

#outer #main .flash,
#outer #main .notice,
#outer #main p.notice,
#outer #main .comment_notice,
#outer #main .kudos_notice {
  position: relative;
  min-height: 1.5em;
  margin: 1.2em auto;
  padding: 0.95em 1.3em 0.95em 3.3em;
  border: none;
  border-radius: 16px;
  background-color: rgba(228, 251, 240, 0.92);
  background-image: radial-gradient(ellipse 70% 90% at 0 0, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-fine);
  background-size: 100% 100%, var(--dew-fine-size);
  background-position: 0 0, var(--dew-fine-zero);
  background-repeat: no-repeat, var(--dew-fine-rep);
  box-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1.5px rgba(255, 255, 255, 0.85), 0 12px 24px -12px rgba(30, 110, 80, 0.45);
  color: #0b3b4f;
  font-size: 0.95em;
  line-height: 1.5;
}

#outer #main form p.notice,
#outer #main form .notice,
#outer #main .post .notice {
  background-color: rgba(228, 251, 240, 0.92) !important;
  background-image: radial-gradient(ellipse 70% 90% at 0 0, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), var(--dew-fine) !important;
  box-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1.5px rgba(255, 255, 255, 0.85), 0 12px 24px -12px rgba(30, 110, 80, 0.45) !important;
}

#outer #main .flash:before,
#outer #main .notice:before,
#outer #main .comment_notice:before,
#outer #main .kudos_notice:before,
#outer #main .flash:after,
#outer #main .notice:after,
#outer #main .comment_notice:after,
#outer #main .kudos_notice:after {
  content: "";
  position: absolute;
  top: 1.05em;
  left: 1.05em;
  width: 17px;
  height: 10px;
  border-radius: 0 100% 0 100%;
  background-image: linear-gradient(150deg, rgba(255, 255, 255, 0) 46%, rgba(255, 255, 255, 0.7) 48%, rgba(255, 255, 255, 0.7) 51%, rgba(255, 255, 255, 0) 53%),
    linear-gradient(160deg, #7ee08a 0, #2fae5a 100%);
  transform: rotate(-24deg);
}

#outer #main .flash:after,
#outer #main .notice:after,
#outer #main .comment_notice:after,
#outer #main .kudos_notice:after {
  top: 1.55em;
  left: 1.25em;
  width: 13px;
  height: 9px;
  border-radius: 100% 0 100% 0;
  background-image: linear-gradient(20deg, #5fcf74 0, #26994d 100%);
  transform: rotate(-34deg);
}

#outer #main .flash a,
#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer #main #error a {
  color: #0b5f7a;
  font-weight: 600;
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-underline-offset: 0.18em;
}

#outer #main .flash:empty {
  display: none;
}

#outer #main p.required.notice,
#outer #main .required.notice {
  display: inline-block;
  min-height: 0;
  margin: 0.4em 0 1em;
  padding: 0.35em 0.95em 0.32em;
  border-radius: 999px;
  background-color: #ffe14d !important;
  background-image: var(--frosted) !important;
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), 0 4px 10px -4px rgba(170, 90, 0, 0.45) !important;
  color: #0b3b4f;
  font-size: 0.8em;
  font-weight: 700;
}

#outer #main .required.notice:before,
#outer #main .required.notice:after {
  content: none;
}

#outer #main .caution,
#outer #main .flash.caution {
  background-color: rgba(255, 246, 196, 0.95);
  background-image: radial-gradient(ellipse 70% 90% at 0 0, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1.5px rgba(255, 255, 255, 0.85), 0 12px 24px -12px rgba(170, 110, 0, 0.5);
  color: #3d2c00;
}

#outer #main .caution:before,
#outer #main .flash.caution:before {
  top: 0.78em;
  left: 0.9em;
  width: 1.65em;
  height: 1.65em;
  border-radius: 50%;
  background-image: var(--lemon);
  box-shadow: 1px 2px 3px rgba(160, 90, 0, 0.35);
  transform: rotate(-12deg);
}

#outer #main .caution:after,
#outer #main .flash.caution:after,
#outer #main .flash.error:after,
#outer #main .flash.alert:after,
#outer #main .comment_error:after,
#outer #main .kudos_error:after {
  content: none;
}

#outer #main .flash.error,
#outer #main .flash.alert,
#outer #main div.error,
#outer #main #error,
#outer #main .comment_error,
#outer #main .kudos_error {
  position: relative;
  min-height: 1.75em;
  margin: 1.2em auto;
  padding: 1em 1.3em 1em 3.5em;
  border: none;
  border-radius: 16px;
  background-color: #ffe0ea;
  background-image: radial-gradient(ellipse 60% 120% at 0 0, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-fine);
  background-size: 100% 100%, var(--dew-fine-size);
  background-position: 0 0, var(--dew-fine-zero);
  background-repeat: no-repeat, var(--dew-fine-rep);
  box-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1.5px rgba(255, 255, 255, 0.7), inset 0 0 0 4px rgba(255, 92, 140, 0.18), 0 14px 26px -12px rgba(200, 30, 80, 0.55);
  color: #5c0f2b;
  font-size: 0.95em;
  line-height: 1.5;
}

#outer #main .flash.error:before,
#outer #main .flash.alert:before,
#outer #main div.error:before,
#outer #main #error:before,
#outer #main .comment_error:before,
#outer #main .kudos_error:before {
  content: "";
  position: absolute;
  top: 0.72em;
  left: 1.05em;
  width: 20px;
  height: 36px;
  border-radius: 0;
  background-image: linear-gradient(90deg, rgba(255, 255, 255, 0) 3px, rgba(255, 255, 255, 0.6) 4px, rgba(255, 255, 255, 0.6) 6px, rgba(255, 255, 255, 0) 7px),
    radial-gradient(ellipse 10px 9px at 10px 9px, #ff6f9c 0, #ff6f9c 96%, rgba(255, 111, 156, 0) 100%),
    linear-gradient(180deg, #ff6f9c 0, #e8336d 100%),
    radial-gradient(ellipse 2.8px 3.6px at 50% 50%, #e8336d 0, #e8336d 90%, rgba(232, 51, 109, 0) 100%),
    linear-gradient(#e8336d, #e8336d),
    radial-gradient(ellipse 2.3px 3px at 50% 50%, #ff5a8d 0, #ff5a8d 90%, rgba(255, 90, 141, 0) 100%),
    linear-gradient(90deg, #e2b47a 0, #f3d6a4 45%, #d49b5a 100%);
  background-size: 20px 20px, 20px 18px, 20px 14px, 6px 8px, 2px 5px, 5px 6px, 6px 12px;
  background-position: 0 3px, 0 0, 0 9px, 2px 21px, 4px 20px, 13px 21px, 7px 24px;
  background-repeat: no-repeat;
  box-shadow: none;
  filter: drop-shadow(1px 2px 1.5px rgba(150, 20, 60, 0.35));
  transform: none;
}

#outer #main .error h4,
#outer #main #error h4 {
  margin: 0 0 0.35em;
  color: #9e0f45;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 1em;
  font-weight: 700;
}

#outer #main .error ul,
#outer #main #error ul {
  margin: 0.3em 0 0;
  padding-left: 1.2em;
  list-style: disc;
}

#outer #main .error ul li,
#outer #main #error ul li {
  padding-left: 0.2em;
  list-style: disc;
  color: #5c0f2b;
}

#outer #main span.error {
  display: block;
  margin: 0;
  padding: 4px;
  border: none;
  border-radius: 16px;
  background: rgba(255, 92, 140, 0.16);
  box-shadow: inset 0 0 0 1.5px rgba(232, 51, 109, 0.55);
}

#outer #admin-banner,
#outer .announcement {
  margin: 1.4em auto 0.6em;
  padding: 1.5em 3.6em 1.15em 1.6em;
  border: none;
  border-radius: 20px;
  background-color: rgba(250, 254, 255, 0.72);
  background-image: linear-gradient(104deg, rgba(255, 255, 255, 0) 18%, rgba(255, 255, 255, 0.85) 23%, rgba(255, 255, 255, 0) 30%, rgba(255, 255, 255, 0) 33%, rgba(255, 255, 255, 0.55) 35%, rgba(255, 255, 255, 0) 38%),
    repeating-linear-gradient(180deg, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 5px, rgba(255, 255, 255, 0.35) 5px, rgba(255, 255, 255, 0.35) 6px),
    radial-gradient(ellipse 50% 140% at 0 0, rgba(255, 244, 196, 0.8) 0, rgba(255, 244, 196, 0) 100%);
  box-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1.5px rgba(255, 255, 255, 0.9), inset 0 -8px 18px -8px rgba(13, 111, 143, 0.16), 0 18px 34px -16px rgba(160, 60, 40, 0.5);
  color: #0b3b4f;
}

#outer #admin-banner:before {
  content: "from the Archive";
  position: absolute;
  top: -0.85em;
  left: 1.4em;
  padding: 0.35em 0.9em 0.3em;
  border-radius: 999px;
  background-color: #ffe14d;
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 60%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), 0 5px 10px -4px rgba(170, 90, 0, 0.5);
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.68em;
  font-weight: 700;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}

#outer #admin-banner .userstuff,
#outer #admin-banner .userstuff p {
  color: #0b3b4f;
  font-family: "Iowan Old Style", "Charter", "Bitstream Charter", Georgia, serif;
  font-size: 1.02em;
  line-height: 1.6;
}

#outer #admin-banner .userstuff p + p {
  margin-top: 0.4em;
}

#outer #admin-banner a {
  color: #0d6f8f;
  text-decoration: underline;
}

#outer #admin-banner .showme.action,
#outer #admin-banner input.showme {
  width: 2.2em;
  height: 2.1em;
  border-radius: 7px 8px 6px 8px;
  background-image: var(--ice);
  box-shadow: var(--ice-shadow), 0.5px 1px 1px rgba(20, 70, 100, 0.24), 2px 4px 6px -2px rgba(40, 100, 130, 0.4);
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 1em;
  font-weight: 700;
  line-height: 2.1em;
  text-shadow: 0 1px 0 rgba(255, 255, 255, 0.85), 0 0 3px rgba(255, 255, 255, 0.9);
  transform: rotate(6deg);
}

#outer #admin-banner .showme.action:hover,
#outer #admin-banner .showme.action:focus {
  background-color: #ffe14d;
}

#outer span.symbol.question > span {
  display: inline-block;
  width: 1.45em;
  height: 1.4em;
  margin-left: 0.15em;
  border-radius: 0.3em;
  background-image: var(--ice) !important;
  box-shadow: var(--ice-shadow), 0.5px 1px 1px rgba(20, 70, 100, 0.26), 1px 2px 3px -1px rgba(40, 100, 130, 0.4) !important;
  color: rgba(11, 59, 79, 0.86);
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.72em;
  font-weight: 800;
  line-height: 1.42em;
  text-align: center;
  text-shadow: 0 0.5px 0 rgba(255, 255, 255, 0.9), 0 0 2px rgba(255, 255, 255, 0.8);
  vertical-align: 0.2em;
  transform: rotate(-6deg);
  transition: transform 0.3s ease-out;
}

#outer a:hover span.symbol.question > span,
#outer a:focus span.symbol.question > span {
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 60%), linear-gradient(#ffe14d, #ffe14d) !important;
  transform: rotate(4deg);
}

#outer #main ol.index,
#outer #main ul.index {
  position: relative;
  z-index: 0;
}

#outer #main li.blurb {
  position: relative;
  z-index: 0;
  margin: 2.6em 4px 2.4em;
  padding: 22px 26px 16px;
  border: none;
  border-radius: 24px;
  color: #0b3b4f;
}

#outer #main li.blurb,
#outer #main li.blurb.own,
#outer #main li.blurb.draft {
  opacity: 1;
}

#outer #main li.blurb:after {
  z-index: 2;
  visibility: visible;
}

#outer #main li.blurb .header:before {
  content: "";
  position: absolute;
  z-index: -1;
}

#outer #main li.blurb .header {
  flex-direction: row;
  flex-wrap: wrap;
  align-items: flex-start;
}

#outer #main li.blurb .header h4.heading,
#outer #main li.blurb .header h5.fandoms {
  flex: 1 1 100%;
}

#outer #main li.blurb .header ul.required-tags {
  order: -1;
}

#outer #main .blurb ul.required-tags li > a > span > span.text {
  position: absolute;
  top: 100%;
  left: -12px;
  right: -12px;
}

#outer #main .blurb ul.required-tags li > a > span > span.text:before {
  color: #2d6478;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.02em;
  line-height: 10px;
  white-space: nowrap;
}

#outer #main .blurb ul.required-tags li > a > span.rating:before {
  right: 0;
  bottom: 0;
}

#outer #main .blurb ul.required-tags li > a > span.rating-mature:before {
  color: #b86e00;
}

#outer #main .blurb ul.required-tags li > a > span.rating-explicit:before {
  color: #d6284f;
}

#outer #main .blurb ul.required-tags li > a > span.warning-yes:before {
  right: 0;
}

#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto:before {
  right: 0;
}

#outer #main .blurb ul.required-tags li > a > span.category:before {
  right: 0;
}

#outer #main .blurb ul.required-tags li > a > span.category-het:before {
  content: "F/M";
}

#outer #main .blurb ul.required-tags li > a > span.category-slash:before {
  content: "M/M";
}

#outer #main .blurb ul.required-tags li > a > span.category-femslash:before {
  content: "F/F";
}

#outer #main .blurb ul.required-tags li > a > span.category-multi:before {
  content: "MULTI";
  font-size: 8px;
}

#outer #main .blurb ul.required-tags li > a > span.category-other:before {
  font-size: 8px;
}

#outer #main .blurb ul.required-tags .category > span.text:before {
  content: "category";
}

#outer #main .blurb ul.required-tags li > a > span.external-work:before {
  right: 0;
}

#outer #main .blurb h4.heading {
  font-size: 0;
  line-height: 1.1;
}

#outer #main .blurb h4.heading a:first-of-type {
  display: block;
  margin: 0 0 0.24em;
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 30px;
  font-style: italic;
  font-weight: 400;
  line-height: 1.08;
}

#outer #main .blurb h4.heading a:first-of-type:hover {
  color: #d01f5c;
}

#outer #main .blurb h4.heading a[rel="author"] {
  display: inline-block;
  color: #0d6f8f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 14px;
  font-weight: 700;
}

#outer #main .blurb h4.heading a:first-of-type + a[rel="author"]:before {
  content: "by ";
  color: #4d7486;
  font-weight: 400;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: "\00a0&\00a0";
  color: #4d7486;
}

#outer #main .blurb h4.heading img {
  display: none;
}

#outer #main li.blurb .header h5.fandoms {
  margin-top: 0.45em;
  font-size: 0;
}

#outer #main .blurb h5.fandoms a.tag {
  color: #a83c0a;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main .blurb h5.fandoms a.tag + a.tag:before {
  content: " \00b7 ";
  color: #4d7486;
}

#outer #main .blurb p.datetime {
  order: -1;
  margin: 6px 92px 0 auto;
  padding: 2px 10px 3px;
  border-radius: 999px;
  background-image: linear-gradient(90deg, rgba(255, 170, 110, 0) 0, rgba(255, 170, 110, 0.22) 15%, rgba(255, 150, 120, 0.26) 85%, rgba(255, 150, 120, 0) 100%);
  color: rgba(11, 59, 79, 0.82);
  font-family: "Bradley Hand", "Segoe Print", "Noteworthy", "Comic Neue", cursive;
  font-size: 15px;
  font-weight: 600;
  line-height: 1.4;
}

#outer #main .blurb ul.tags {
  margin: 0.9em 0 0.3em;
  line-height: 1.55;
}

#outer #main .blurb ul.tags li {
  margin: 0 0.25em 0.5em 0;
}

#outer #main .blurb .tags a.tag {
  display: inline-block;
  padding: 0.26em 0.85em;
  border: none;
  border-radius: 999px;
  background-color: rgba(255, 255, 255, 0.55);
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0) 60%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.95), inset 0 -2px 4px rgba(13, 111, 143, 0.12), 0 2px 4px -1px rgba(40, 100, 130, 0.22);
  color: #0b3b4f;
  font-size: 0.84em;
  font-weight: 500;
}

#outer #main .blurb .tags li.warnings a.tag {
  background-color: rgba(178, 240, 200, 0.85);
  color: #0f5a33;
  font-weight: 700;
}

#outer #main li.blurb:has(.warning-yes) .tags li.warnings a.tag {
  background-color: rgba(255, 120, 90, 0.9);
  color: #ffffff;
  text-shadow: 0 1px 1px rgba(160, 30, 10, 0.4);
}

#outer #main li.blurb:has(.warning-choosenotto) .tags li.warnings a.tag {
  background-color: rgba(220, 232, 238, 0.95);
  color: #4d6874;
}

#outer #main .blurb .tags li.relationships a.tag {
  background-color: #d42a63;
  background-image: radial-gradient(ellipse 34% 26% at 20% 22%, rgba(255, 255, 255, 0.45) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 140, 180, 0.45) 0, rgba(255, 140, 180, 0) 50%, rgba(140, 0, 50, 0.15) 100%);
  box-shadow: inset 0 0 0 1px rgba(255, 210, 225, 0.8), inset 0 -2px 4px rgba(150, 0, 60, 0.25), 0 2px 5px -1px rgba(200, 30, 80, 0.4);
  color: #ffffff;
  font-weight: 700;
  text-shadow: 0 1px 1px rgba(150, 0, 60, 0.35);
}

#outer #main .blurb .tags li.characters a.tag {
  background-color: rgba(255, 225, 77, 0.9);
  background-image: radial-gradient(ellipse 40% 30% at 26% 22%, rgba(255, 255, 255, 0.8) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.35) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 250, 220, 0.9), inset 0 -2px 4px rgba(180, 120, 0, 0.25), 0 2px 5px -1px rgba(200, 140, 0, 0.35);
  color: #4a3500;
  font-weight: 700;
}

#outer #main .blurb .tags a.tag:hover {
  color: #d01f5c;
}

#outer #main .blurb .tags li.relationships a.tag:hover {
  color: #fff3a0;
}

#outer #main .blurb blockquote.summary,
#outer #main .blurb blockquote.userstuff {
  margin: 0.8em 0 0;
  padding: 0;
  border: none;
  background: transparent;
  color: #0b3b4f;
  font-family: "Iowan Old Style", "Charter", "Bitstream Charter", Georgia, serif;
  font-size: 1.05em;
  font-style: normal;
  line-height: 1.64;
}

#outer #main .blurb blockquote.summary a {
  color: #0d6f8f;
  text-decoration: underline;
}

#outer #main .blurb ul.series {
  margin: 0.8em 0 0;
  color: #4d7486;
  font-size: 0.92em;
}

#outer #main .blurb dl.stats {
  margin: 1em 0 0;
  padding: 0.8em 0 0;
  border-top: 1.5px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 -1px 0 rgba(13, 111, 143, 0.12);
  line-height: 2;
  text-align: right;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 12px;
}

#outer #main .blurb dl.stats dt {
  margin-right: 0.35em;
  color: #4d7486;
  font-weight: 600;
  font-size: 10px;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

#outer #main .blurb dl.stats dd {
  margin-right: 1.2em;
  color: #0b3b4f;
  font-weight: 700;
}

#outer #main .blurb dl.stats dd a {
  color: #0b3b4f;
}

#outer #main .blurb dl.stats dd a:hover {
  color: #d01f5c;
}

#outer #main .blurb ul.series li {
  color: #3f6475;
}

#outer #main .blurb ul.series li strong {
  display: inline-block;
  min-width: 1.75em;
  height: 1.75em;
  margin: 0 0.15em;
  border-radius: 50%;
  background-image: radial-gradient(ellipse 34% 26% at 32% 26%, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle at 50% 50%, #fff07a 0, #ffd23f 100%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), 0 2px 4px -1px rgba(170, 110, 0, 0.5);
  color: #0b3b4f;
  font-weight: 800;
  line-height: 1.75em;
  text-align: center;
}

#outer #main .blurb ul.series li a {
  color: #0d6f8f;
  font-weight: 700;
}

#outer #main li.bookmark p.status {
  position: absolute;
  z-index: 3;
  top: -15px;
  left: 28px;
  width: auto;
  margin: 0;
  line-height: 1;
}

#outer #main li.bookmark p.status a,
#outer #main li.bookmark p.status span.count {
  display: inline-block;
  vertical-align: middle;
}

#outer #main li.bookmark p.status a > span {
  display: inline-block;
  padding: 0.5em 0.95em 0.46em;
  border-radius: 999px;
  background-color: rgba(250, 254, 255, 0.95);
  background-image: var(--frosted);
  box-shadow: var(--frosted-shadow);
  color: #0b3b4f;
}

#outer #main li.bookmark p.status a span.text {
  padding: 0;
  background: transparent;
  box-shadow: none;
  color: inherit;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

#outer #main li.bookmark p.status a > span.rec {
  background-color: #d42a63;
  background-image: radial-gradient(ellipse 36% 32% at 22% 24%, rgba(255, 255, 255, 0.5) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 140, 180, 0.5) 0, rgba(255, 140, 180, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 200, 220, 0.6), 0 4px 8px -3px rgba(200, 30, 80, 0.55);
  color: #ffffff;
}

#outer #main li.bookmark .rec span.text:before {
  content: "\2665\00a0";
  color: #ffe14d;
}

#outer #main li.bookmark p.status a > span.private,
#outer #main li.bookmark p.status a > span.hidden {
  background-color: #cfe9f3;
  color: #0b3b4f;
}

#outer #main li.bookmark p.status span.count a {
  display: inline-block;
  min-width: 2.3em;
  height: 2.3em;
  margin-left: 0.3em;
  padding: 0 0.4em;
  box-sizing: border-box;
  border-radius: 999px;
  background-color: #ffe46b;
  background-image: radial-gradient(ellipse 34% 24% at 32% 24%, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle at 50% 50%, rgba(255, 255, 255, 0) 60%, rgba(255, 255, 255, 0.7) 100%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.85), 0 4px 8px -3px rgba(170, 110, 0, 0.5);
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 11px;
  font-weight: 800;
  line-height: 2.3em;
  text-align: center;
}

#outer #main li.bookmark.blurb .user.module,
#outer #main li.user.short.blurb.group {
  position: relative;
  padding: 1em 1.5em 1.1em;
  border-top-left-radius: 22px 16px;
  border-top-right-radius: 14px 22px;
  border-bottom-right-radius: 20px 14px;
  border-bottom-left-radius: 16px 20px;
  background-color: transparent;
  background-image: radial-gradient(circle 2px at 30px 9px, #fff 0, rgba(255,255,255,0.85) 45%, #fff0 100%), radial-gradient(ellipse 15px 0.75px at 30px 9px, rgba(255,255,255,0.9) 0, #fff0 100%), radial-gradient(ellipse 0.75px 9px at 30px 9px, rgba(255,255,255,0.8) 0, #fff0 100%), radial-gradient(circle 1.2px at 64% 5px, #fff 0, rgba(255,255,255,0.85) 45%, #fff0 100%), radial-gradient(ellipse 9px 0.45px at 64% 5px, rgba(255,255,255,0.9) 0, #fff0 100%), radial-gradient(ellipse 0.45px 5.4px at 64% 5px, rgba(255,255,255,0.8) 0, #fff0 100%), radial-gradient(circle 2.2px at 6% 40%, rgba(255,255,255,0.12) 0, rgba(255,255,255,0.12) 50%, rgba(255,255,255,0.92) 74%, rgba(26,92,124,0.42) 90%, #fff0 100%), radial-gradient(circle 1.8px at 93% 62%, rgba(255,255,255,0.12) 0, rgba(255,255,255,0.12) 50%, rgba(255,255,255,0.92) 74%, rgba(26,92,124,0.42) 90%, #fff0 100%), radial-gradient(circle 1.3px at 88% 30%, rgba(255,255,255,0.12) 0, rgba(255,255,255,0.12) 50%, rgba(255,255,255,0.92) 74%, rgba(26,92,124,0.42) 90%, #fff0 100%), radial-gradient(circle 1.5px at 58% 86%, rgba(255,255,255,0.12) 0, rgba(255,255,255,0.12) 50%, rgba(255,255,255,0.92) 74%, rgba(26,92,124,0.42) 90%, #fff0 100%), radial-gradient(ellipse 0.8px 1.44px at 50% 50%, rgba(255,255,255,0.12) 0, rgba(255,255,255,0.12) 40%, rgba(255,255,255,0.76) 66%, rgba(26,92,124,0.36) 86%, #fff0 100%), radial-gradient(ellipse 0.7px 1.26px at 50% 50%, rgba(255,255,255,0.1) 0, rgba(255,255,255,0.1) 40%, rgba(255,255,255,0.66) 66%, rgba(26,92,124,0.32) 86%, #fff0 100%), radial-gradient(ellipse 0.9px 1.62px at 50% 50%, rgba(255,255,255,0.1) 0, rgba(255,255,255,0.1) 40%, rgba(255,255,255,0.66) 66%, rgba(26,92,124,0.32) 86%, #fff0 100%), radial-gradient(ellipse 0.8px 1.44px at 50% 50%, rgba(255,255,255,0.09) 0, rgba(255,255,255,0.09) 40%, rgba(255,255,255,0.57) 66%, rgba(26,92,124,0.27) 86%, #fff0 100%), linear-gradient(to top left, #fff0 46%, rgba(30,100,132,0.2) 48.5%, rgba(255,255,255,0.7) 49.6%, rgba(255,255,255,0.7) 50.4%, #fff0 52.5%), linear-gradient(to top right, #fff0 46%, rgba(30,100,132,0.2) 48.5%, rgba(255,255,255,0.55) 49.6%, rgba(255,255,255,0.55) 50.4%, #fff0 52.5%), linear-gradient(to top left, #fff0 46%, rgba(30,100,132,0.2) 48.5%, rgba(255,255,255,0.4) 49.6%, rgba(255,255,255,0.4) 50.4%, #fff0 52.5%), radial-gradient(ellipse 32% 42% at 66% 60%, rgba(255,255,255,0.36) 0, rgba(255,255,255,0.15) 52%, #fff0 100%), radial-gradient(ellipse 20% 1.6% at 40% 52%, rgba(255,255,255,0.45) 0, #fff0 100%), radial-gradient(ellipse 14% 1.4% at 74% 74%, rgba(255,255,255,0.4) 0, #fff0 100%), linear-gradient(180deg, rgba(255,255,255,0.95) 0, rgba(255,255,255,0.4) 2px, rgba(255,255,255,0.1) 8px, #fff0 14px), linear-gradient(90deg, rgba(255,255,255,0.7) 0, rgba(255,255,255,0.2) 5px, #fff0 12px), linear-gradient(113deg, #fff0 9%, rgba(255,255,255,0.18) 9.3%, rgba(255,255,255,0.08) 17%, #fff0 17.3%, #fff0 19.5%, rgba(255,255,255,0.12) 19.8%, #fff0 21.4%), linear-gradient(0deg, rgba(22,96,132,0.28) 0, rgba(255,255,255,0.36) 5px, rgba(255,255,255,0.1) 10px, #fff0 18px), linear-gradient(270deg, rgba(22,96,132,0.22) 0, rgba(255,255,255,0.3) 5px, #fff0 16px), radial-gradient(ellipse 76% 76% at 45% 40%, rgba(234,246,253,0.86) 0, rgba(214,236,250,0.88) 56%, rgba(178,216,242,0.92) 100%);
  background-size: 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 4.6px 23px, 4.4px 31px, 4.8px 47px, 4.6px 53px, 26px 9px, 20px 12px, 16px 6px, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, left 16px top 7px, right 21px top 8px, left 16px top 23px, right 21px top 38px, right 0 top 34%, right 24px top 30%, right 42px top 36%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, repeat-y, repeat-y, repeat-y, repeat-y, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,0.85), inset 0 1.5px 0 #fff, inset 0 0 14px 3px rgba(255,255,255,0.5), inset -8px -10px 24px rgba(30,110,150,0.18), 0 1px 0 rgba(255,255,255,0.5), 0 16px 22px -14px rgba(30,80,110,0.42);
  color: #0b3d52;
}

#outer #main li.bookmark.blurb .user.module {
  margin: 1.3em -0.4em 0.2em;
  transform: rotate(-0.4deg);
}

#outer #main li.user.short.blurb.group {
  margin: 1.5em 0.3em 0;
}

#outer #main li.user.short.blurb.group:nth-of-type(2n) {
  transform: rotate(0.4deg);
}

#outer #main li.user.short.blurb.group:nth-of-type(2n+1) {
  transform: rotate(-0.3deg);
}

#outer #main li.user.short.blurb.group:after,
#outer #main li.user.short.blurb.group .header:before,
#outer #main li.user.short.blurb.group .header:after {
  display: none;
}

#outer #main li.user.short.blurb.group .header.module {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  min-height: 0;
  margin: 0;
  padding: 0;
}

#outer #main li.user.short.blurb.group .header.module h5.byline.heading {
  margin: 0;
}

#outer #main li.user.short.blurb.group .header.module p.status {
  position: static;
  order: 1;
  margin: 0 0 0 0.7em;
}

#outer #main li.user.short.blurb.group .header.module p.datetime {
  position: static;
  order: 2;
  margin: 0 0 0 auto;
}

#outer #main li.bookmark.blurb .user.module p.datetime {
  position: absolute;
  top: 1em;
  right: 1.6em;
  float: none;
  margin: 0;
}

#outer #main li.bookmark.blurb .user.module h5.byline.heading,
#outer #main li.bookmark.blurb .user.module p.datetime,
#outer #main li.bookmark.blurb .user.module h6.meta.heading,
#outer #main li.bookmark.blurb .user.module ul.meta,
#outer #main li.bookmark.blurb .user.module blockquote.userstuff,
#outer #main li.user.short.blurb.group h5.byline.heading,
#outer #main li.user.short.blurb.group p.datetime,
#outer #main li.user.short.blurb.group h6.meta.heading,
#outer #main li.user.short.blurb.group ul.meta,
#outer #main li.user.short.blurb.group blockquote.userstuff,
#outer #main li.bookmark.blurb .user.module blockquote.notes {
  text-shadow: 0 0 3px rgba(255,255,255,0.95), 0 0 1px rgba(255,255,255,0.9);
}

#outer #main li.bookmark.blurb .user.module h5.byline.heading,
#outer #main li.user.short.blurb.group h5.byline.heading {
  color: #276f8e;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.8em;
  font-weight: 600;
}

#outer #main li.bookmark.blurb .user.module a,
#outer #main li.user.short.blurb.group a {
  color: #0a5677;
  font-weight: 700;
}

#outer #main li.bookmark.blurb .user.module p.datetime,
#outer #main li.user.short.blurb.group .header.module p.datetime {
  width: auto;
  padding: 0;
  background: none;
  box-shadow: none;
  color: #276f8e;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.78em;
  font-weight: 700;
  letter-spacing: 0.1em;
  line-height: inherit;
  text-align: left;
  text-transform: uppercase;
  transform: none;
}

#outer #main li.bookmark.blurb .user.module h6.meta.heading,
#outer #main li.user.short.blurb.group h6.meta.heading {
  color: #276f8e;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.68em;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

#outer #main li.bookmark.blurb .user.module ul.meta.tags a.tag,
#outer #main li.user.short.blurb.group ul.meta.tags a.tag {
  display: inline-block;
  padding: 0.12em 0.7em;
  border: none;
  border-radius: 999px;
  background: rgba(255,255,255,0.55);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,0.9), inset 0 -1px 2px rgba(30,110,150,0.2);
  color: #0a5677;
  font-size: 0.85em;
  font-weight: 600;
  text-shadow: none;
}

#outer #main li.bookmark.blurb .user.module blockquote.userstuff,
#outer #main li.bookmark.blurb .user.module blockquote.notes,
#outer #main li.user.short.blurb.group blockquote.userstuff {
  margin: 0.6em 0 0;
  color: #0b3d52;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.12em;
  font-style: italic;
  line-height: 1.5;
}

#outer #main li.bookmark.blurb p.status a > span,
#outer #main li.bookmark.blurb p.status a > span.rec,
#outer #main li.bookmark.blurb p.status a > span.private,
#outer #main li.bookmark.blurb p.status span.count a,
#outer #main li.user.short.blurb.group p.status a > span {
  border-top-left-radius: 7px 6px;
  border-top-right-radius: 6px 8px;
  border-bottom-right-radius: 8px 6px;
  border-bottom-left-radius: 6px 7px;
  background-color: transparent;
  background-image: radial-gradient(ellipse 30% 26% at 26% 22%, #fff 0, rgba(255,255,255,0) 100%),
    linear-gradient(180deg, rgba(255,255,255,0.9) 0, rgba(255,255,255,0.2) 3px, #fff0 7px),
    linear-gradient(0deg, rgba(22,96,132,0.25) 0, #fff0 6px),
    linear-gradient(160deg, rgba(240,250,255,0.9) 0, rgba(206,234,248,0.9) 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,0.9), inset -2px -3px 4px rgba(30,110,150,0.22), 2px 4px 6px -2px rgba(30,80,110,0.4);
  color: #23698a;
}

#outer #main li.bookmark.blurb p.status span.count a {
  color: #0b3d52;
}

#outer #main li.user.short.blurb.group p.status a > span {
  padding: 0.2em 0.6em;
}

#outer #main li.bookmark.blurb p.status a > span.rec,
#outer #main li.user.short.blurb.group p.status a > span.rec {
  color: #c41e5a;
}

#outer #main li.bookmark.blurb .rec span.text:before,
#outer #main li.user.short.blurb.group .rec span.text:before {
  content: "\2665\00a0";
  color: #c41e5a;
}

#outer #main li.user.short.blurb.group p.status span.text {
  color: inherit;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

#outer #main li.reading .user.module {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  margin: 1.1em -0.3em 0.2em;
  padding: 0.5em 0.6em 0.5em 1em;
  border-radius: 14px;
  background-color: rgba(255, 255, 255, 0.5);
  background-image: var(--frosted);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.9), inset 0 -2px 4px rgba(13, 111, 143, 0.1);
}

#outer #main li.reading h4.viewed {
  flex: 1 1 18em;
  margin: 0.2em 0;
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.82em;
  font-weight: 500;
  line-height: 1.6;
}

#outer #main li.reading h4.viewed span {
  margin-right: 0.3em;
  color: #b3134f;
  font-size: 0.86em;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

#outer #main li.reading .user.module ul.actions {
  flex: 0 0 auto;
  margin: 0;
}

#outer #main li.deleted.blurb:after {
  display: none;
}

#outer #main li.collection.blurb h4.heading,
#outer #main li.pseud.blurb h4.heading,
#outer #main li.skins.blurb h4.heading {
  color: #3f6475;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 14px;
  line-height: 1.4;
}

#outer #main li.collection.blurb h4.heading a,
#outer #main li.pseud.blurb h4.heading a,
#outer #main li.skins.blurb h4.heading a {
  color: #0d6f8f;
  font-weight: 700;
}

#outer #main li.collection.blurb h4.heading a:first-of-type,
#outer #main li.pseud.blurb h4.heading a:first-of-type,
#outer #main li.skins.blurb h4.heading a:first-of-type {
  display: block;
  margin: 0 0 0.12em;
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 28px;
  font-style: italic;
  font-weight: 400;
  line-height: 1.1;
  word-wrap: break-word;
}

#outer #main li.pseud.blurb h4.heading a:first-of-type {
  display: inline-block;
  margin-right: 0.15em;
}

#outer #main li.collection.blurb h4.heading span.name {
  color: #3f6475;
  font-size: 0.9em;
}

#outer #main li.user.blurb h5.heading,
#outer #main li.pseud.blurb h5.heading,
#outer #main li.collection.blurb h5.heading {
  margin-top: 0.3em;
  color: #3f6475;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.86em;
}

#outer #main li.collection.blurb:after,
#outer #main li.pseud.blurb:after,
#outer #main li.skins.blurb:after,
#outer #main li.collection.blurb .header:after,
#outer #main li.pseud.blurb .header:after,
#outer #main li.skins.blurb .header:after,
#outer #main li.collection.blurb .header:before,
#outer #main li.pseud.blurb .header:before,
#outer #main li.skins.blurb .header:before {
  display: none;
}

#outer #main li.collection.blurb {
  --stripe: #ff6f9c;
  --stripe-2: #ffe14d;
  margin: 2.2em 6px 2.4em;
  padding: 40px 1.8em 40px;
  border-radius: 8px;
  background-color: #fffdf8;
  background-image: linear-gradient(180deg, var(--stripe) 0, var(--stripe) 13px, #fffdf8 13px, #fffdf8 17px, var(--stripe-2) 17px, var(--stripe-2) 23px, #fffdf8 23px, #fffdf8 27px, var(--stripe) 27px, var(--stripe) 30px, rgba(255, 255, 255, 0) 30px),
    linear-gradient(0deg, var(--stripe) 0, var(--stripe) 13px, #fffdf8 13px, #fffdf8 17px, var(--stripe-2) 17px, var(--stripe-2) 23px, #fffdf8 23px, #fffdf8 27px, var(--stripe) 27px, var(--stripe) 30px, rgba(255, 255, 255, 0) 30px),
    radial-gradient(circle 0.9px at 50% 50%, rgba(160, 130, 100, 0.12) 0, rgba(160, 130, 100, 0) 100%),
    linear-gradient(90deg, rgba(160, 130, 100, 0.07) 0, rgba(255, 255, 255, 0) 10%, rgba(255, 255, 255, 0) 90%, rgba(160, 130, 100, 0.07) 100%),
    linear-gradient(180deg, #fffdf8, #fbf6ec);
  background-size: 100% 30px, 100% 30px, 4px 4px, 100% 100%, 100% 100%;
  background-position: 0 0, 0 100%, 0 0, 0 0, 0 0;
  background-repeat: no-repeat, no-repeat, repeat, no-repeat, no-repeat;
  box-shadow: 0 1px 1px rgba(80, 60, 40, 0.2), 3px 14px 22px -10px rgba(120, 40, 40, 0.45);
}

#outer #main li.collection.blurb:nth-of-type(3n+2) {
  --stripe: #2fb8cf;
  --stripe-2: #ffffff;
}

#outer #main li.collection.blurb:nth-of-type(3n) {
  --stripe: #ff9c63;
  --stripe-2: #ffe14d;
}

#outer #main li.collection.blurb:before {
  content: "";
  position: absolute;
  top: -7px;
  bottom: -7px;
  left: 10px;
  right: 10px;
  z-index: -1;
  background-image: repeating-linear-gradient(90deg, var(--stripe) 0, var(--stripe) 1.5px, rgba(255, 255, 255, 0) 1.5px, rgba(255, 255, 255, 0) 4px),
    repeating-linear-gradient(90deg, var(--stripe) 0, var(--stripe) 1.5px, rgba(255, 255, 255, 0) 1.5px, rgba(255, 255, 255, 0) 4px);
  background-size: 100% 9px, 100% 9px;
  background-position: 0 0, 0 100%;
  background-repeat: no-repeat;
}

#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module {
  min-height: 64px;
  padding-left: 84px;
}

#outer #main li.collection.blurb .header .icon:not(img),
#outer #main li.collection.blurb .header p.icon {
  width: 64px;
  height: 64px;
  box-shadow: 0 0 0 4px #ffffff, 0 0 0 5px rgba(160, 130, 100, 0.3), 0 4px 8px 3px rgba(80, 60, 40, 0.25);
  outline: 1.5px dashed var(--stripe);
  outline-offset: 2px;
}

#outer #main li.collection.blurb .header .icon img {
  width: 64px;
  height: 64px;
  max-width: 64px;
  max-height: 64px;
}

#outer #main li.collection.blurb p.datetime {
  position: absolute;
  top: 40px;
  right: 1.8em;
  margin: 0;
}

#outer #main li.collection.blurb h5.tags.heading a.tag {
  color: #0d6f8f;
  font-weight: 600;
}

#outer #main li.collection.blurb p.type {
  margin: 0.5em 0 0;
  color: #3f6475;
  font-size: 0.86em;
  font-style: italic;
}

#outer #main li.pseud.blurb {
  margin: 2em 6px 2.2em;
  padding: 24px 26px 34px;
  border-radius: 20px;
  background-color: rgba(246, 253, 255, 0.86);
  background-image: radial-gradient(ellipse 60% 70% at 0 0, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(90deg, #1d7fb3 0, #1d7fb3 9px, #f4fbff 9px, #f4fbff 10px),
    linear-gradient(180deg, #fbf8f0 0, #fbf8f0 6px, #e4ddcc 6px, #d8d0bd 9px);
  background-size: 100% 100%, 10px 10px, 100% 9px;
  background-position: 0 0, 0 100%, left 0 bottom 10px;
  background-repeat: no-repeat, repeat-x, no-repeat;
  box-shadow: var(--pane-shadow);
}

#outer #main li.pseud.blurb .header,
#outer #main li.pseud.blurb .header.module {
  min-height: 100px;
  padding-left: 118px;
}

#outer #main li.pseud.blurb .header .icon:not(img) {
  top: -4px;
  left: -2px;
  overflow: visible;
  width: 82px;
  height: 82px;
  padding: 6px 6px 20px;
  border-radius: 2px;
  background: #ffffff;
  box-shadow: 0 0 0 0.5px rgba(40, 60, 70, 0.15), 3px 10px 14px -6px rgba(30, 60, 80, 0.45);
  transform: rotate(-5deg);
}

#outer #main li.pseud.blurb:nth-of-type(2n) .header .icon:not(img) {
  transform: rotate(4deg);
}

#outer #main li.pseud.blurb .header .icon img {
  width: 82px;
  height: 82px;
  max-width: 82px;
  max-height: 82px;
  border-radius: 1px;
}

#outer #main li.pseud.blurb blockquote.userstuff {
  margin: 0.8em 0 0;
  padding: 0;
  border: none;
  background: transparent;
  color: #0b3b4f;
  font-family: "Iowan Old Style", "Charter", "Bitstream Charter", Georgia, serif;
  font-size: 1em;
  line-height: 1.6;
}

#outer #main li.skins.blurb {
  --pop: #ff6f9c;
  --pop-dark: #e8336d;
  --swatch: #ffe0ea;
  margin: 2em 6px 2.2em;
  padding: 22px 26px 18px 112px;
  border-radius: 14px;
  background-color: #ffffff;
  background-image: linear-gradient(90deg, var(--swatch) 0, var(--swatch) 86px, rgba(255, 255, 255, 0) 86px),
    linear-gradient(180deg, rgba(255, 255, 255, 0.3) 0, rgba(255, 255, 255, 0) 30%);
  background-size: 100% 100%, 100% 100%;
  background-repeat: no-repeat;
  box-shadow: 0 1px 1px rgba(40, 60, 70, 0.15), 3px 14px 24px -12px rgba(120, 40, 40, 0.45);
}

#outer #main li.skins.blurb:nth-of-type(5n+2) {
  --pop: #ffe14d;
  --pop-dark: #f2b300;
  --swatch: #fff6c4;
}

#outer #main li.skins.blurb:nth-of-type(5n+3) {
  --pop: #5fd6e2;
  --pop-dark: #1797b7;
  --swatch: #d9f4f8;
}

#outer #main li.skins.blurb:nth-of-type(5n+4) {
  --pop: #ff9c63;
  --pop-dark: #f0762e;
  --swatch: #ffe6d6;
}

#outer #main li.skins.blurb:nth-of-type(5n) {
  --pop: #a8e6a0;
  --pop-dark: #4fb25e;
  --swatch: #e4f7e0;
}

#outer #main li.skins.blurb:before {
  content: "";
  position: absolute;
  top: 18px;
  left: 20px;
  width: 46px;
  height: 64px;
  border-radius: 23px 23px 7px 7px;
  background-image: linear-gradient(90deg, rgba(255, 255, 255, 0) 7px, rgba(255, 255, 255, 0.55) 9px, rgba(255, 255, 255, 0.55) 13px, rgba(255, 255, 255, 0) 15px),
    linear-gradient(180deg, rgba(255, 255, 255, 0.35) 0, rgba(255, 255, 255, 0) 40%),
    linear-gradient(180deg, var(--pop) 0, var(--pop-dark) 100%);
  box-shadow: inset 0 0 0 1.5px rgba(255, 255, 255, 0.5), 2px 6px 8px -3px rgba(60, 30, 30, 0.45);
}

#outer #main li.skins.blurb:after {
  content: "";
  display: block;
  position: absolute;
  top: 80px;
  right: auto;
  left: 37px;
  width: 12px;
  height: 30px;
  border-radius: 0 0 6px 6px;
  background-image: linear-gradient(90deg, #d9a960 0, #f3d6a4 45%, #cf9a52 100%);
  box-shadow: 1px 3px 4px -1px rgba(80, 50, 20, 0.4);
  opacity: 1;
  transform: none;
  transition: none;
}

#outer #main li.skins.blurb .header {
  position: relative;
  margin-top: 0;
}

#outer #main li.skins.blurb p.datetime {
  position: absolute;
  top: 0;
  right: 0;
  margin: 0;
}

#outer #main li.skins.blurb .header {
  padding-right: 7.5em;
}

#outer #main li.skins.blurb blockquote.userstuff {
  margin: 0.6em 0 0;
  padding: 0;
  border: none;
  background: transparent;
  color: #0b3b4f;
  font-family: "Iowan Old Style", "Charter", "Bitstream Charter", Georgia, serif;
  line-height: 1.6;
}

#outer #main li.blurb li.blurb {
  border-top: 1.5px solid rgba(255, 255, 255, 0.95);
  box-shadow: 0 -1px 0 rgba(13, 111, 143, 0.1);
}

#outer #main li.blurb li.blurb:first-child {
  border-top: none;
  box-shadow: none;
}

#outer #main li.blurb li.blurb .header {
  margin-top: 0;
}

#outer #main li.blurb li.blurb .header:before,
#outer #main li.blurb li.blurb .header:after {
  content: none;
  display: none;
}

#outer #main ul.work.navigation.actions {
  margin: 0.4em 0 1.8em;
}

#outer #main ul.work.navigation.actions li {
  margin: 0;
}

#outer #main ul.expandable.secondary,
#outer #main #chapter_index,
#outer #main ul.work.navigation.actions ul.secondary {
  padding: 0.5em;
  border: none;
  border-radius: 16px;
  background: rgba(246, 253, 255, 0.95);
  box-shadow: inset 0 0 0 1px #ffffff, 0 18px 34px -10px rgba(140, 50, 50, 0.5);
}

#outer #main dl.work.meta {
  position: relative;
  z-index: 0;
  max-width: 48rem;
  margin: 2.6em auto 3.8em;
  padding: 4.3em 2.4em 1.9em;
  border: none;
  border-top-left-radius: 30px 22px;
  border-top-right-radius: 18px 30px;
  border-bottom-right-radius: 5px;
  border-bottom-left-radius: 5px;
  background-color: transparent;
  background-image: radial-gradient(circle 2.2px at 36px 13px,#fff 0,rgba(255,255,255,0.85) 45%,#fff0 100%), radial-gradient(ellipse 17px 0.8px at 36px 13px,rgba(255,255,255,0.9) 0,#fff0 100%), radial-gradient(ellipse 0.8px 10px at 36px 13px,rgba(255,255,255,0.8) 0,#fff0 100%), radial-gradient(circle 1.36px at 63% 6px,#fff 0,rgba(255,255,255,0.85) 45%,#fff0 100%), radial-gradient(ellipse 10.54px 0.5px at 63% 6px,rgba(255,255,255,0.9) 0,#fff0 100%), radial-gradient(ellipse 0.5px 6.2px at 63% 6px,rgba(255,255,255,0.8) 0,#fff0 100%), radial-gradient(circle 1.1px at 97.4% 58%,#fff 0,rgba(255,255,255,0.85) 45%,#fff0 100%), radial-gradient(ellipse 8.5px 0.4px at 97.4% 58%,rgba(255,255,255,0.9) 0,#fff0 100%), radial-gradient(ellipse 0.4px 5px at 97.4% 58%,rgba(255,255,255,0.8) 0,#fff0 100%), radial-gradient(ellipse 1.56px 1.29px at 7.43% 8.68%,#fff 0,#fff0 100%), radial-gradient(ellipse 4.14px 2.85px at 7.5% 9.27%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 4.6px 3.96px at 7.5% 9%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(ellipse 1.77px 1.46px at 94.52% 10.64%,#fff 0,#fff0 100%), radial-gradient(ellipse 4.68px 3.22px at 94.6% 11.3%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 5.2px 4.47px at 94.6% 11%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(ellipse 1.02px 0.84px at 96.75% 18.79%,#fff 0,#fff0 100%), radial-gradient(ellipse 2.7px 1.86px at 96.8% 19.17%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 3px 2.58px at 96.8% 19%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(ellipse 1.43px 1.18px at 91.43% 88.71%,#fff 0,#fff0 100%), radial-gradient(ellipse 3.78px 2.6px at 91.5% 89.24%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 4.2px 3.61px at 91.5% 89%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(ellipse 0.82px 0.67px at 88.36% 92.83%,#fff 0,#fff0 100%), radial-gradient(ellipse 2.16px 1.49px at 88.4% 93.14%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 2.4px 2.06px at 88.4% 93%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(ellipse 1.16px 0.95px at 3.05% 70.76%,#fff 0,#fff0 100%), radial-gradient(ellipse 3.06px 2.11px at 3.1% 71.2%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 3.4px 2.92px at 3.1% 71%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(ellipse 0.95px 0.78px at 54.96% 4%,#fff 0,#fff0 100%), radial-gradient(ellipse 2.52px 1.74px at 55% 4.36%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 2.8px 2.41px at 55% 4.2%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(ellipse 1.09px 0.9px at 39.95% 95.28%,#fff 0,#fff0 100%), radial-gradient(ellipse 2.88px 1.98px at 40% 95.69%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 3.2px 2.75px at 40% 95.5%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(ellipse 0.82px 0.67px at 97.96% 43.83%,#fff 0,#fff0 100%), radial-gradient(ellipse 2.16px 1.49px at 98% 44.14%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 2.4px 2.06px at 98% 44%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(ellipse 1.22px 1.01px at 72.94% 5.25%,#fff 0,#fff0 100%), radial-gradient(ellipse 3.24px 2.23px at 73% 5.71%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 3.6px 3.1px at 73% 5.5%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(ellipse 0.75px 0.62px at 2.57% 30.85%,#fff 0,#fff0 100%), radial-gradient(ellipse 1.98px 1.36px at 2.6% 31.13%,rgba(255,255,255,0.65) 0,rgba(255,255,255,0.2) 60%,#fff0 100%), radial-gradient(ellipse 2.2px 1.89px at 2.6% 31%,rgba(255,255,255,0.08) 0,rgba(255,255,255,0.06) 58%,rgba(24,92,124,0.36) 80%,rgba(24,92,124,0.16) 92%,#fff0 100%), radial-gradient(circle 0.78px at 5.5% 38%,#fff 0,#fff0 100%), radial-gradient(circle 2.6px at 5.5% 38%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 50%,rgba(255,255,255,0.92) 74%,rgba(26,92,124,0.42) 90%,#fff0 100%), radial-gradient(circle 1.02px at 8% 86%,#fff 0,#fff0 100%), radial-gradient(circle 3.4px at 8% 86%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 50%,rgba(255,255,255,0.92) 74%,rgba(26,92,124,0.42) 90%,#fff0 100%), radial-gradient(circle 0.72px at 94% 64%,#fff 0,#fff0 100%), radial-gradient(circle 2.4px at 94% 64%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 50%,rgba(255,255,255,0.92) 74%,rgba(26,92,124,0.42) 90%,#fff0 100%), radial-gradient(circle 0.54px at 90.5% 79%,#fff 0,#fff0 100%), radial-gradient(circle 1.8px at 90.5% 79%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 50%,rgba(255,255,255,0.92) 74%,rgba(26,92,124,0.42) 90%,#fff0 100%), radial-gradient(circle 0.6px at 62% 12%,#fff 0,#fff0 100%), radial-gradient(circle 2px at 62% 12%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 50%,rgba(255,255,255,0.92) 74%,rgba(26,92,124,0.42) 90%,#fff0 100%), radial-gradient(circle 0.48px at 29% 93%,#fff 0,#fff0 100%), radial-gradient(circle 1.6px at 29% 93%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 50%,rgba(255,255,255,0.92) 74%,rgba(26,92,124,0.42) 90%,#fff0 100%), radial-gradient(circle 0.45px at 97% 30%,#fff 0,#fff0 100%), radial-gradient(circle 1.5px at 97% 30%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 50%,rgba(255,255,255,0.92) 74%,rgba(26,92,124,0.42) 90%,#fff0 100%), radial-gradient(circle 0.66px at 75% 91%,#fff 0,#fff0 100%), radial-gradient(circle 2.2px at 75% 91%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 50%,rgba(255,255,255,0.92) 74%,rgba(26,92,124,0.42) 90%,#fff0 100%), radial-gradient(ellipse 34% 30% at 60% 66%,rgba(255,255,255,0.4) 0,rgba(255,255,255,0.18) 52%,#fff0 100%), radial-gradient(ellipse 12% 18% at 86% 72%,rgba(255,255,255,0.42) 0,rgba(255,255,255,0.2) 52%,#fff0 100%), radial-gradient(ellipse 7% 10% at 91% 60%,rgba(255,255,255,0.36) 0,#fff0 100%), radial-gradient(ellipse 9% 7% at 79% 84%,rgba(255,255,255,0.34) 0,#fff0 100%), radial-gradient(ellipse 18% 15% at 73% 55%,rgba(255,255,255,0.28) 0,#fff0 100%), radial-gradient(ellipse 25% 11% at 45% 78%,rgba(255,255,255,0.26) 0,#fff0 100%), radial-gradient(ellipse 21% 1.1% at 35% 47%,rgba(255,255,255,0.5) 0,#fff0 100%), radial-gradient(ellipse 14% 0.9% at 70% 71%,rgba(255,255,255,0.45) 0,#fff0 100%), radial-gradient(ellipse 17% 1% at 56% 87%,rgba(255,255,255,0.4) 0,#fff0 100%), radial-gradient(ellipse 11% 0.8% at 82% 38%,rgba(255,255,255,0.4) 0,#fff0 100%), linear-gradient(180deg,rgba(255,255,255,0.95) 0,rgba(255,255,255,0.4) 2px,rgba(255,255,255,0.1) 8px,#fff0 15px), linear-gradient(90deg,rgba(255,255,255,0.75) 0,rgba(255,255,255,0.2) 5px,#fff0 13px), radial-gradient(ellipse 26% 34% at 9% 0,rgba(255,255,255,0.34) 0,rgba(255,255,255,0.22) 70%,#fff0 72%), radial-gradient(ellipse 15% 22% at 22% 0,rgba(255,255,255,0.22) 0,rgba(255,255,255,0.14) 70%,#fff0 72.5%), linear-gradient(113deg,#fff0 9%,rgba(255,255,255,0.2) 9.3%,rgba(255,255,255,0.1) 17%,#fff0 17.3%,#fff0 19.5%,rgba(255,255,255,0.14) 19.8%,rgba(255,255,255,0.06) 21.4%,#fff0 21.7%), linear-gradient(0deg,rgba(22,96,132,0.3) 0,rgba(255,255,255,0.4) 5px,rgba(255,255,255,0.12) 11px,#fff0 22px), linear-gradient(270deg,rgba(22,96,132,0.24) 0,rgba(255,255,255,0.32) 5px,#fff0 18px), radial-gradient(ellipse 76% 76% at 45% 40%,rgba(234,246,253,0.84) 0,rgba(214,236,250,0.86) 56%,rgba(178,216,242,0.9) 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,0.85), inset 0 1.5px 0 #fff, inset 0 0 14px 3px rgba(255,255,255,0.55), inset -8px -10px 24px rgba(30,110,150,0.18), 0 1px 0 rgba(255,255,255,0.5), 0 34px 30px -20px rgba(30,80,110,0.36);
}

#outer #main dl.work.meta:before {
  content: "";
  position: absolute;
  z-index: -1;
  top: 100%;
  left: 0;
  right: 0;
  height: 15px;
  border-bottom-right-radius: 24px 15px;
  border-bottom-left-radius: 18px 15px;
  background-image: linear-gradient(180deg,rgba(255,255,255,0.95) 0,rgba(255,255,255,0.3) 1.5px,#fff0 4px),
    linear-gradient(90deg,rgba(255,255,255,0.45) 0,#fff0 4%,#fff0 95%,rgba(30,90,120,0.16) 100%),
    linear-gradient(180deg,rgba(204,236,248,0.84) 0,rgba(166,214,234,0.7) 45%,rgba(150,200,222,0.66) 85%,rgba(120,170,196,0.7) 100%);
  box-shadow: 0 4px 6px -2px rgba(30,80,110,0.28);
}

#outer #main dl.work.meta:after {
  content: "On the Rocks";
  display: block;
  position: absolute;
  top: 0.48em;
  left: 0;
  right: 0;
  color: #fbfeff;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.9em;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0.02em;
  line-height: 1.2;
  text-align: center;
  text-shadow: 0 -1px 0 rgba(18,86,116,0.65), 0 1px 0 #fff, 0 2px 5px rgba(18,86,116,0.38), 0 0 2px rgba(255,255,255,0.9);
}

#outer #main dl.work.meta > dt.stats:after {
  content: "";
  position: absolute;
  z-index: -1;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  border-top-left-radius: 30px 22px;
  border-top-right-radius: 18px 30px;
  border-bottom-right-radius: 5px;
  border-bottom-left-radius: 5px;
  background-image: linear-gradient(to top right,#fff0 29.41%,rgba(30,100,132,0.23) 38.77%,rgba(255,255,255,0.78) 46.26%,rgba(255,255,255,0.78) 53.74%,#fff0 64.97%), linear-gradient(to top right,#fff0 32.51%,rgba(30,100,132,0.22) 40.46%,rgba(255,255,255,0.72) 46.82%,rgba(255,255,255,0.72) 53.18%,#fff0 62.72%), linear-gradient(to top right,#fff0 42.64%,rgba(30,100,132,0.2) 45.98%,rgba(255,255,255,0.66) 48.66%,rgba(255,255,255,0.66) 51.34%,#fff0 55.35%), linear-gradient(to top right,#fff0 29.7%,rgba(30,100,132,0.18) 38.93%,rgba(255,255,255,0.6) 46.31%,rgba(255,255,255,0.6) 53.69%,#fff0 64.76%), linear-gradient(to top left,#fff0 29.51%,rgba(30,100,132,0.16) 38.82%,rgba(255,255,255,0.55) 46.27%,rgba(255,255,255,0.55) 53.73%,#fff0 64.9%), linear-gradient(to top left,#fff0 29.54%,rgba(30,100,132,0.15) 38.84%,rgba(255,255,255,0.49) 46.28%,rgba(255,255,255,0.49) 53.72%,#fff0 64.88%), linear-gradient(to top right,#fff0 29.42%,rgba(30,100,132,0.13) 38.77%,rgba(255,255,255,0.43) 46.26%,rgba(255,255,255,0.43) 53.74%,#fff0 64.97%), linear-gradient(to top right,#fff0 44.04%,rgba(30,100,132,0.11) 46.75%,rgba(255,255,255,0.37) 48.92%,rgba(255,255,255,0.37) 51.08%,#fff0 54.33%), linear-gradient(to top right,#fff0 29.71%,rgba(30,100,132,0.09) 38.93%,rgba(255,255,255,0.31) 46.31%,rgba(255,255,255,0.31) 53.69%,#fff0 64.76%), linear-gradient(to top right,#fff0 44.38%,rgba(30,100,132,0.16) 46.93%,rgba(255,255,255,0.55) 48.98%,rgba(255,255,255,0.55) 51.02%,#fff0 54.09%), linear-gradient(to top right,#fff0 38%,rgba(30,100,132,0.11) 43.46%,rgba(255,255,255,0.38) 47.82%,rgba(255,255,255,0.38) 52.18%,#fff0 58.72%), linear-gradient(to top right,#fff0 38.79%,rgba(30,100,132,0.07) 43.89%,rgba(255,255,255,0.22) 47.96%,rgba(255,255,255,0.22) 52.04%,#fff0 58.15%), linear-gradient(to top left,#fff0 44.98%,rgba(30,100,132,0.16) 47.26%,rgba(255,255,255,0.55) 49.09%,rgba(255,255,255,0.55) 50.91%,#fff0 53.65%), linear-gradient(to top left,#fff0 41.96%,rgba(30,100,132,0.13) 45.61%,rgba(255,255,255,0.44) 48.54%,rgba(255,255,255,0.44) 51.46%,#fff0 55.85%), linear-gradient(to top left,#fff0 42.05%,rgba(30,100,132,0.1) 45.66%,rgba(255,255,255,0.33) 48.55%,rgba(255,255,255,0.33) 51.45%,#fff0 55.78%), linear-gradient(to top left,#fff0 40.47%,rgba(30,100,132,0.07) 44.8%,rgba(255,255,255,0.22) 48.27%,rgba(255,255,255,0.22) 51.73%,#fff0 56.93%), radial-gradient(ellipse 110px 16px at right 70px top 132px,rgba(255,255,255,0.16) 0,#fff0 100%), radial-gradient(ellipse 8px 11px at right 0 top 128px,rgba(255,255,255,0.8) 0,rgba(255,255,255,0.3) 50%,#fff0 100%), linear-gradient(to top left,#fff0 42.77%,rgba(30,100,132,0.21) 46.05%,rgba(255,255,255,0.7) 48.68%,rgba(255,255,255,0.7) 51.32%,#fff0 55.26%), linear-gradient(to top left,#fff0 45.6%,rgba(30,100,132,0.18) 47.6%,rgba(255,255,255,0.62) 49.2%,rgba(255,255,255,0.62) 50.8%,#fff0 53.2%), linear-gradient(to top left,#fff0 43.23%,rgba(30,100,132,0.16) 46.31%,rgba(255,255,255,0.53) 48.77%,rgba(255,255,255,0.53) 51.23%,#fff0 54.93%), linear-gradient(to top left,#fff0 41.51%,rgba(30,100,132,0.13) 45.37%,rgba(255,255,255,0.45) 48.46%,rgba(255,255,255,0.45) 51.54%,#fff0 56.17%), linear-gradient(to top left,#fff0 44.71%,rgba(30,100,132,0.11) 47.11%,rgba(255,255,255,0.36) 49.04%,rgba(255,255,255,0.36) 50.96%,#fff0 53.85%), linear-gradient(to top left,#fff0 42.49%,rgba(30,100,132,0.08) 45.91%,rgba(255,255,255,0.28) 48.64%,rgba(255,255,255,0.28) 51.36%,#fff0 55.46%), linear-gradient(to top left,#fff0 40.7%,rgba(30,100,132,0.15) 44.93%,rgba(255,255,255,0.49) 48.31%,rgba(255,255,255,0.49) 51.69%,#fff0 56.76%), linear-gradient(to top left,#fff0 42.17%,rgba(30,100,132,0.1) 45.73%,rgba(255,255,255,0.34) 48.58%,rgba(255,255,255,0.34) 51.42%,#fff0 55.7%), linear-gradient(to top left,#fff0 40.75%,rgba(30,100,132,0.06) 44.96%,rgba(255,255,255,0.2) 48.32%,rgba(255,255,255,0.2) 51.68%,#fff0 56.73%), radial-gradient(ellipse 40px 60px at left 168px bottom 30px,rgba(255,255,255,0.12) 0,#fff0 100%);
  background-size: 14.6px 3px, 15.2px 3.6px, 17.5px 9.3px, 26.4px 3px, 16.6px 3px, 17.5px 3px, 14.7px 3px, 26.6px 11px, 26.6px 3px, 18.1px 13.4px, 20.3px 5.2px, 22.3px 5.6px, 17.8px 16.4px, 9.6px 12px, 17.4px 8.5px, 26px 6.5px, 100% 100%, 100% 100%, 9.7px 16.8px, 20.8px 18.3px, 19px 10.1px, 9.5px 10.8px, 14.6px 18.4px, 17.2px 9.1px, 10.1px 8.5px, 10.1px 12px, 8.5px 10.2px, 100% 100%;
  background-position: right 0px top 125px, right 14.6px top 121.4px, right 29.8px top 112.1px, right 47.4px top 109.1px, right 73.8px top 109.1px, right 90.4px top 112.1px, right 107.9px top 112.1px, right 122.6px top 101.2px, right 149.2px top 98.2px, right 47.4px top 98.8px, right 65.5px top 93.5px, right 85.7px top 88px, right 90.4px top 112.1px, right 108.2px top 128.5px, right 117.8px top 140.6px, right 135.3px top 149px, 0 0, 0 0, left 150px bottom 0px, left 159.7px bottom 16.8px, left 180.5px bottom 35.1px, left 199.5px bottom 45.2px, left 209px bottom 56px, left 223.6px bottom 74.4px, left 180.5px bottom 35.1px, left 190.6px bottom 43.6px, left 200.7px bottom 55.6px, 0 0;
  background-repeat: no-repeat;
}

#outer #main dl.work.meta > dt.stats:before {
  content: "";
  position: absolute;
  z-index: -1;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  border-top-left-radius: 30px 22px;
  border-top-right-radius: 18px 30px;
  border-bottom-right-radius: 5px;
  border-bottom-left-radius: 5px;
  background-image: radial-gradient(ellipse 0.87px 1.57px at 50% 50%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 40%,rgba(255,255,255,0.76) 66%,rgba(26,92,124,0.36) 86%,#fff0 100%), radial-gradient(ellipse 0.95px 1.72px at 50% 50%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 40%,rgba(255,255,255,0.76) 66%,rgba(26,92,124,0.36) 86%,#fff0 100%), radial-gradient(ellipse 0.74px 1.32px at 50% 50%,rgba(255,255,255,0.12) 0,rgba(255,255,255,0.12) 40%,rgba(255,255,255,0.76) 66%,rgba(26,92,124,0.36) 86%,#fff0 100%), radial-gradient(ellipse 0.62px 1.12px at 50% 50%,rgba(255,255,255,0.1) 0,rgba(255,255,255,0.1) 40%,rgba(255,255,255,0.66) 66%,rgba(26,92,124,0.32) 86%,#fff0 100%), radial-gradient(ellipse 0.55px 0.99px at 50% 50%,rgba(255,255,255,0.1) 0,rgba(255,255,255,0.1) 40%,rgba(255,255,255,0.66) 66%,rgba(26,92,124,0.32) 86%,#fff0 100%), radial-gradient(ellipse 0.62px 1.12px at 50% 50%,rgba(255,255,255,0.1) 0,rgba(255,255,255,0.1) 40%,rgba(255,255,255,0.66) 66%,rgba(26,92,124,0.32) 86%,#fff0 100%), radial-gradient(ellipse 0.74px 1.32px at 50% 50%,rgba(255,255,255,0.07) 0,rgba(255,255,255,0.07) 40%,rgba(255,255,255,0.47) 66%,rgba(26,92,124,0.23) 86%,#fff0 100%), radial-gradient(ellipse 0.9px 1.62px at 50% 50%,rgba(255,255,255,0.07) 0,rgba(255,255,255,0.07) 40%,rgba(255,255,255,0.47) 66%,rgba(26,92,124,0.23) 86%,#fff0 100%), radial-gradient(ellipse 0.72px 1.3px at 50% 50%,rgba(255,255,255,0.07) 0,rgba(255,255,255,0.07) 40%,rgba(255,255,255,0.47) 66%,rgba(26,92,124,0.23) 86%,#fff0 100%), radial-gradient(ellipse 0.82px 1.48px at 50% 50%,rgba(255,255,255,0.13) 0,rgba(255,255,255,0.13) 40%,rgba(255,255,255,0.81) 66%,rgba(26,92,124,0.38) 86%,#fff0 100%), radial-gradient(ellipse 0.71px 1.27px at 50% 50%,rgba(255,255,255,0.13) 0,rgba(255,255,255,0.13) 40%,rgba(255,255,255,0.81) 66%,rgba(26,92,124,0.38) 86%,#fff0 100%), radial-gradient(ellipse 0.65px 1.16px at 50% 50%,rgba(255,255,255,0.13) 0,rgba(255,255,255,0.13) 40%,rgba(255,255,255,0.81) 66%,rgba(26,92,124,0.38) 86%,#fff0 100%), radial-gradient(ellipse 0.73px 1.32px at 50% 50%,rgba(255,255,255,0.1) 0,rgba(255,255,255,0.1) 40%,rgba(255,255,255,0.66) 66%,rgba(26,92,124,0.32) 86%,#fff0 100%), radial-gradient(ellipse 0.48px 0.86px at 50% 50%,rgba(255,255,255,0.1) 0,rgba(255,255,255,0.1) 40%,rgba(255,255,255,0.66) 66%,rgba(26,92,124,0.32) 86%,#fff0 100%), radial-gradient(ellipse 0.65px 1.17px at 50% 50%,rgba(255,255,255,0.1) 0,rgba(255,255,255,0.1) 40%,rgba(255,255,255,0.66) 66%,rgba(26,92,124,0.32) 86%,#fff0 100%), radial-gradient(ellipse 0.63px 1.14px at 50% 50%,rgba(255,255,255,0.04) 0,rgba(255,255,255,0.04) 40%,rgba(255,255,255,0.28) 66%,rgba(26,92,124,0.14) 86%,#fff0 100%), radial-gradient(ellipse 0.55px 0.99px at 50% 50%,rgba(255,255,255,0.04) 0,rgba(255,255,255,0.04) 40%,rgba(255,255,255,0.28) 66%,rgba(26,92,124,0.14) 86%,#fff0 100%), radial-gradient(ellipse 0.71px 1.27px at 50% 50%,rgba(255,255,255,0.04) 0,rgba(255,255,255,0.04) 40%,rgba(255,255,255,0.28) 66%,rgba(26,92,124,0.14) 86%,#fff0 100%), radial-gradient(ellipse 0.6px 1.08px at 50% 50%,rgba(255,255,255,0.04) 0,rgba(255,255,255,0.04) 40%,rgba(255,255,255,0.28) 66%,rgba(26,92,124,0.14) 86%,#fff0 100%), radial-gradient(ellipse 0.68px 1.23px at 50% 50%,rgba(255,255,255,0.04) 0,rgba(255,255,255,0.04) 40%,rgba(255,255,255,0.28) 66%,rgba(26,92,124,0.14) 86%,#fff0 100%), radial-gradient(ellipse 0.64px 1.15px at 50% 50%,rgba(255,255,255,0.04) 0,rgba(255,255,255,0.04) 40%,rgba(255,255,255,0.28) 66%,rgba(26,92,124,0.14) 86%,#fff0 100%);
  background-size: 4.74px 29px, 4.91px 41px, 4.47px 73px, 4.25px 23px, 4.1px 41px, 4.24px 67px, 4.47px 23px, 4.8px 41px, 4.45px 83px, 4.64px 29px, 4.42px 47px, 4.29px 67px, 4.47px 29px, 3.96px 41px, 4.3px 83px, 4.26px 29px, 4.1px 47px, 4.41px 73px, 4.2px 23px, 4.37px 47px, 4.28px 83px;
  background-position: left 24px top 2px, left 24px top 6px, left 24px top 7px, left 37px top 2px, left 37px top 35px, left 37px top 15px, left 55px top 1px, left 55px top 2px, left 55px top 17px, right 19px top 18px, right 19px top 43px, right 19px top 24px, right 33px top 18px, right 33px top 13px, right 33px top 68px, 44% 14px, 44% 15px, 44% 31px, 71% 10px, 71% 18px, 71% 9px;
  background-repeat: repeat-y;
}

#outer #main dl.work.meta > dt {
  padding: 0.35em 1.2em 0.45em 0;
  border: none;
  color: #276f8e;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.68em;
  font-weight: 700;
  letter-spacing: 0.14em;
  line-height: 2.4;
  text-align: right;
  text-shadow: 0 0 3px rgba(255,255,255,0.95), 0 0 1px rgba(255,255,255,0.9);
  text-transform: uppercase;
  white-space: nowrap;
}

#outer #main dl.work.meta > dd {
  padding: 0.3em 0 0.45em;
  border: none;
  color: #0b3d52;
  font-size: 0.94em;
  text-shadow: 0 0 3px rgba(255,255,255,0.9), 0 0 1px rgba(255,255,255,0.9);
}

#outer #main dl.work.meta a.tag,
#outer #main dl.work.meta a {
  border-bottom: none;
  color: #0a5677;
  font-weight: 600;
  text-decoration: none;
}

#outer #main dl.work.meta dd.relationship a.tag,
#outer #main dl.work.meta a:hover,
#outer #main dl.work.meta a:focus {
  color: #b81d5a;
}

#outer #main dl.work.meta a:hover,
#outer #main dl.work.meta a:focus {
  text-decoration: underline;
}

#outer #main dl.work.meta dl.stats dt {
  margin-right: 0.3em;
  color: #2f6a82;
  font-size: 0.85em;
}

#outer #main dl.work.meta dl.stats dd {
  margin-right: 1.1em;
  color: #0b3d52;
  font-size: 0.9em;
  font-weight: 700;
}

#workskin {
  position: relative;
  max-width: 720px;
  margin: 0 auto 40px;
  padding: 2.4em 3.6vw 3em;
  border-radius: 30px;
  background-color: rgba(247, 253, 255, 0.92);
  background-image: radial-gradient(ellipse 60% 40% at 0 0, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(90deg, rgba(249, 254, 255, 0) 0, rgba(249, 254, 255, 0.97) 6.5%, rgba(249, 254, 255, 0.97) 93.5%, rgba(249, 254, 255, 0) 100%),
    var(--dew-big), var(--dew-fine);
  background-size: 100% 100%, 100% 100%, var(--dew-big-size), var(--dew-fine-size);
  background-position: 0 0, 0 0, var(--dew-big-zero), var(--dew-fine-zero);
  background-repeat: no-repeat, no-repeat, var(--dew-big-rep), var(--dew-fine-rep);
  box-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1.5px rgba(255, 255, 255, 0.8), inset 0 0 40px 8px rgba(255, 255, 255, 0.5), 0 30px 60px -24px rgba(150, 40, 50, 0.5);
  font-size: 1.1em;
}

#workskin .preface {
  margin: 0;
  padding: 0;
}

#workskin .preface h2.title {
  margin: 0.2em 0 0.25em;
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 2.7em;
  font-style: italic;
  font-weight: 400;
  line-height: 1.05;
  text-align: center;
}

#workskin .preface h3.byline {
  margin: 0 0 1.5em;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.8em;
  font-weight: 700;
  letter-spacing: 0.2em;
  text-align: center;
  text-transform: uppercase;
}

#workskin .preface h3.byline a {
  color: #0d6f8f;
}

#outer #main div.notes,
#outer #main .notes.module,
#outer #main .summary.module,
#outer #main #workskin div.summary,
#outer #main .end.notes,
#outer #main .series.module {
  position: relative;
  margin: 1.3em 0;
  padding: 1.1em 1.3em 0.9em;
  border: none;
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.6);
  box-shadow: inset 0 0 0 1px #ffffff, 0 8px 20px -12px rgba(150, 40, 50, 0.4);
  color: #0b3b4f;
  font-size: 0.92em;
}

#outer #main div.notes h3.heading,
#outer #main div.summary h3.heading,
#outer #main .series.module h3.heading {
  display: inline-block;
  margin: 0 0 0.4em;
  color: #d01f5c;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.25em;
  font-style: italic;
  font-weight: 400;
}

#workskin .chapter h3.title {
  margin: 2em 0 1.1em;
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.5em;
  font-style: italic;
  font-weight: 400;
  text-align: center;
}

#workskin .chapter h3.title a {
  display: inline-block;
  padding: 0.25em 0.8em;
  border-radius: 999px;
  background-color: #ffe14d;
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), 0 6px 12px -6px rgba(170, 90, 0, 0.5);
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.55em;
  font-style: normal;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  vertical-align: 0.25em;
}

.userstuff {
  color: #0b3b4f;
  font-family: "Iowan Old Style", "Charter", "Bitstream Charter", Georgia, serif;
  line-height: 1.8;
}

#workskin .userstuff p {
  margin: 1.05em 0;
}

.userstuff a {
  color: #0d6f8f;
  text-decoration: underline;
  text-decoration-thickness: 2px;
  text-underline-offset: 0.15em;
}

#outer .userstuff hr {
  width: 92px;
  height: 30px;
  margin: 2.2em auto;
  border: none;
  background-image: radial-gradient(circle 1.5px at 30% 26%, #ffffff 0, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 20px at 78% 84%, rgba(255, 255, 255, 0) 75%, rgba(255, 255, 255, 0.85) 83%, rgba(255, 255, 255, 0) 90%), radial-gradient(circle 20px at 22% 16%, rgba(30, 85, 115, 0) 76%, rgba(30, 85, 115, 0.42) 85%, rgba(30, 85, 115, 0) 92%), radial-gradient(ellipse 0.9px 44% at 64% 52%, rgba(255, 255, 255, 0.62) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 28% 22% at 46% 60%, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 13px at 50% 50%, rgba(236, 249, 253, 0.5) 0, rgba(214, 238, 248, 0.58) 68%, rgba(190, 226, 242, 0.78) 92%, rgba(190, 226, 242, 0) 96%), radial-gradient(circle 1.6px at 30% 26%, #ffffff 0, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 22px at 78% 84%, rgba(255, 255, 255, 0) 75%, rgba(255, 255, 255, 0.85) 83%, rgba(255, 255, 255, 0) 90%), radial-gradient(circle 22px at 22% 16%, rgba(30, 85, 115, 0) 76%, rgba(30, 85, 115, 0.42) 85%, rgba(30, 85, 115, 0) 92%), radial-gradient(ellipse 0.9px 44% at 62% 52%, rgba(255, 255, 255, 0.62) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 26% 20% at 52% 64%, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 14.3px at 50% 50%, rgba(236, 249, 253, 0.5) 0, rgba(214, 238, 248, 0.58) 68%, rgba(190, 226, 242, 0.78) 92%, rgba(190, 226, 242, 0) 96%), radial-gradient(circle 1.4px at 30% 26%, #ffffff 0, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 20px at 78% 84%, rgba(255, 255, 255, 0) 75%, rgba(255, 255, 255, 0.85) 83%, rgba(255, 255, 255, 0) 90%), radial-gradient(circle 20px at 22% 16%, rgba(30, 85, 115, 0) 76%, rgba(30, 85, 115, 0.42) 85%, rgba(30, 85, 115, 0) 92%), radial-gradient(ellipse 0.9px 44% at 65% 52%, rgba(255, 255, 255, 0.62) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 30% 22% at 44% 58%, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 13px at 50% 50%, rgba(236, 249, 253, 0.5) 0, rgba(214, 238, 248, 0.58) 68%, rgba(190, 226, 242, 0.78) 92%, rgba(190, 226, 242, 0) 96%);
  background-size: 20px 20px, 20px 20px, 20px 20px, 20px 20px, 20px 20px, 20px 20px, 22px 22px, 22px 22px, 22px 22px, 22px 22px, 22px 22px, 22px 22px, 20px 20px, 20px 20px, 20px 20px, 20px 20px, 20px 20px, 20px 20px;
  background-position: 6px 6px, 6px 6px, 6px 6px, 6px 6px, 6px 6px, 6px 6px, 35px 3px, 35px 3px, 35px 3px, 35px 3px, 35px 3px, 35px 3px, 66px 7px, 66px 7px, 66px 7px, 66px 7px, 66px 7px, 66px 7px;
  background-repeat: no-repeat;
  filter: drop-shadow(0.5px 1px 0.6px rgba(20, 70, 100, 0.3)) drop-shadow(2px 3px 2.5px rgba(40, 100, 130, 0.28));
}

#outer #main #feedback .actions,
#outer #main .feedback .actions {
  margin: 1.6em 0;
}

#outer #main #kudo_submit {
  background-color: #ffe14d;
  background-image: radial-gradient(ellipse 40% 30% at 30% 25%, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.5) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), inset 0 -4px 8px rgba(200, 140, 0, 0.3), 0 10px 20px -8px rgba(170, 90, 0, 0.55);
  color: #0b3b4f;
}

#outer #main #kudo_submit:hover {
  background-color: #fff07a;
}

#outer #main #kudos p.kudos {
  max-width: 40rem;
  margin: 1.5em auto 2em;
  padding: 1.3em 1.9em 1.2em;
  border: none;
  border-radius: 22px;
  background: rgba(246, 253, 255, 0.84);
  box-shadow: inset 0 0 0 1px #ffffff, 0 18px 34px -16px rgba(150, 40, 50, 0.45);
  color: #4d7486;
  font-size: 0.95em;
  line-height: 1.9;
  text-align: center;
}

#outer #main #kudos p.kudos:before {
  content: "clinked glasses with\2026";
  display: block;
  color: #d01f5c;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.6em;
  font-style: italic;
  line-height: 1.4;
}

#outer #main #kudos a {
  color: #0d6f8f;
  font-weight: 700;
}

#outer #main ul.expandable.secondary a,
#outer #main #chapter_index a {
  display: block;
  margin: 0;
  padding: 0.5em 0.9em;
  border-radius: 10px;
  background: transparent;
  box-shadow: none;
  color: #0b3b4f;
  font-size: 0.86em;
  font-weight: 600;
  text-align: left;
}

#outer #main ul.expandable.secondary a:hover,
#outer #main ul.expandable.secondary a:focus,
#outer #main #chapter_index a:hover,
#outer #main #chapter_index a:focus {
  background: rgba(255, 225, 77, 0.65);
}

#outer #main #chapter_index select {
  width: auto;
  max-width: 16em;
  font-size: 0.86em;
}

#outer #main #chapter_index p {
  margin: 0;
  padding: 0.2em;
}

.userstuff blockquote {
  margin: 1.4em 0;
  padding: 0.7em 1.4em;
  border: none;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.6);
  box-shadow: inset 0 0 0 1.5px #ffffff, inset 0 0 20px 2px rgba(214, 238, 246, 0.6), 0 6px 14px -8px rgba(150, 40, 50, 0.35);
}

#workskin .userstuff code,
#outer .userstuff code {
  padding: 0.1em 0.4em;
  border-radius: 6px;
  background: #fffefa;
  box-shadow: inset 0 0 0 1px rgba(232, 51, 109, 0.3);
  font-family: Menlo, Consolas, "Liberation Mono", monospace;
  font-size: 0.86em;
}

#workskin .userstuff pre,
#outer .userstuff pre {
  padding: 1em 1.3em;
  border-radius: 16px;
  background: #fffefa;
  box-shadow: inset 0 0 0 5px #fffefa, inset 0 0 0 6.5px rgba(232, 51, 109, 0.45), 0 1px 1px rgba(80, 60, 40, 0.15), 0 8px 16px -8px rgba(120, 40, 40, 0.35);
  font-family: Menlo, Consolas, "Liberation Mono", monospace;
  font-size: 0.86em;
  line-height: 1.55;
}

#workskin .userstuff pre code,
#outer .userstuff pre code {
  padding: 0;
  background: transparent;
  box-shadow: none;
  font-size: 1em;
}

#outer #main .userstuff table,
#workskin .userstuff table {
  border-collapse: separate;
  border-spacing: 0;
  overflow: hidden;
  border-radius: 16px;
  background: rgba(255, 255, 255, 0.6);
  box-shadow: inset 0 0 0 1.5px #ffffff, 0 8px 18px -10px rgba(150, 40, 50, 0.4);
}

#workskin .userstuff table th,
#workskin .userstuff table td,
#outer #main table th,
#outer #main table td {
  padding: 0.5em 0.8em;
  border-bottom: 1.5px solid rgba(255, 255, 255, 0.95);
  box-shadow: 0 1px 0 rgba(13, 111, 143, 0.08);
}

#outer #main table th {
  background: rgba(255, 225, 77, 0.45);
  color: #6a1238;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.78em;
  letter-spacing: 0.08em;
  text-align: left;
  text-transform: uppercase;
}

#outer #main table caption {
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.15em;
  font-style: italic;
}

#outer #main #add_comment h4.heading,
#outer #main .post.comment h4.heading {
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.35em;
  font-style: italic;
  font-weight: 400;
}

#outer #main #add_comment legend {
  display: none;
}

#outer #main .footnote,
#outer #main .character_counter {
  color: #3f6475;
  text-shadow: 0 0 6px rgba(255, 255, 255, 0.8);
}

#outer #main div.post.comment {
  position: relative;
  margin: 1.6em 0 2em;
  padding: 1.3em 1.6em 1em;
  border-radius: 24px;
  background-color: rgba(240, 250, 254, 0.9);
  background-image: radial-gradient(ellipse 70% 74% at 50% 50%, rgba(244, 252, 255, 0.95) 0, rgba(244, 252, 255, 0.85) 55%, rgba(244, 252, 255, 0) 100%),
    var(--frost);
  background-size: 100% 100%, var(--frost-size);
  background-position: 0 0, var(--frost-zero);
  background-repeat: no-repeat, var(--frost-rep);
  box-shadow: inset 0 0 0 2px rgba(255, 255, 255, 0.95), inset 0 0 18px 4px rgba(255, 255, 255, 0.7), 0 22px 40px -16px rgba(150, 40, 50, 0.45);
}

#outer #main div.post.comment p.footnote {
  margin: 0.2em 0 0.6em;
}

#outer #main div.post.comment p.character_counter {
  float: none;
  text-align: right;
}

#outer #main li.comment,
#outer #main .thread li.comment.odd,
#outer #main .thread li.comment.even {
  position: relative;
  overflow: visible;
  margin: 1.4em 0;
  padding: 1.15em 1.4em 0.85em;
  border: none !important;
  border-radius: 20px;
  background-color: rgba(242, 251, 255, 0.86) !important;
  background-image: radial-gradient(ellipse 60% 70% at 0 0, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-fine) !important;
  background-size: 100% 100%, var(--dew-fine-size) !important;
  background-position: 0 0, var(--dew-fine-zero) !important;
  background-repeat: no-repeat, var(--dew-fine-rep) !important;
  box-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1.5px rgba(255, 255, 255, 0.75), 0 16px 30px -16px rgba(150, 40, 50, 0.45), 0 3px 8px rgba(150, 40, 50, 0.08) !important;
}

#outer #main .thread .thread li.comment.odd,
#outer #main .thread .thread li.comment.even {
  margin-top: 1em;
}

#outer #main li.comment h4.heading.byline {
  margin: 0.15em 0 0.55em 70px;
  padding: 0;
  background: transparent;
  color: #3f6475;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.95em;
  font-weight: 500;
  line-height: 1.35;
}

#outer #main li.comment h4.heading.byline > a,
#outer #main li.comment h4.heading.byline > span:first-child {
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.32em;
  font-style: italic;
  font-weight: 400;
}

#outer #main li.comment h4.heading a {
  color: #0b3b4f;
}

#outer #main li.comment h4.heading span.parent,
#outer #main li.comment h4.heading span.parent a {
  color: #3f6475;
  font-size: 0.92em;
  font-weight: 600;
}

#outer #main li.comment h4.heading span.parent a {
  color: #0d6f8f;
}

#outer #main li.comment .posted.datetime {
  display: block;
  margin: 0.2em 0 0;
  color: #3f6475;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.7em;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

#outer #main li.comment h4.byline .posted,
#outer #main li.comment h4.heading .posted.datetime {
  margin-left: 0;
}

#outer #main li.comment .posted.datetime abbr,
#outer #main li.comment .posted.datetime span,
#outer #main li.comment p.edited.datetime,
#outer #main li.comment p.edited.datetime abbr,
#outer #main li.comment p.edited.datetime span {
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
}

#outer #main li.comment div.icon {
  top: 1.1em;
  left: 1.2em;
  width: 54px;
  height: 54px;
  border-radius: 50%;
  background: #e7f6fb;
  box-shadow: 0 0 0 3px rgba(255, 255, 255, 0.9), 0 0 0 4.5px rgba(143, 216, 239, 0.7), 0 6px 10px -2px rgba(40, 100, 130, 0.4);
}

#outer #main li.comment div.icon:after {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background-image: radial-gradient(ellipse 26% 16% at 32% 22%, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle at 50% 50%, rgba(255, 255, 255, 0) 64%, rgba(255, 255, 255, 0.55) 92%, rgba(255, 255, 255, 0.85) 100%);
}

#outer #main li.comment .icon img,
#outer #main li.comment .icon a {
  width: 54px;
  height: 54px;
  border-radius: 50%;
}

#outer #main li.comment blockquote.userstuff {
  margin: 0 0 0 70px;
  padding: 0;
  color: #0b3b4f;
  line-height: 1.65;
}

#outer #main li.comment p.edited.datetime {
  margin: 0.4em 0 0 70px;
  color: #3f6475;
  font-size: 0.78em;
  font-style: italic;
}

#outer #main li.comment ul.actions,
#outer #main #feedback li.comment ul.actions {
  margin: 0.6em 0 0;
  text-align: right;
}

#outer #main li.comment > p:only-child {
  margin: 0;
  color: #3f6475;
  font-style: italic;
}

#outer #main ol.thread ol.thread {
  position: relative;
  margin-left: 2.6em;
}

#outer #main ol.thread ol.thread:before {
  content: "";
  position: absolute;
  z-index: 1;
  top: -1.9em;
  bottom: 1.6em;
  left: -1.55em;
  width: 9px;
  border-radius: 5px;
  background-image: linear-gradient(90deg, rgba(120, 0, 40, 0.25) 0, rgba(255, 255, 255, 0.55) 30%, rgba(255, 255, 255, 0) 55%, rgba(120, 0, 40, 0.2) 100%),
    repeating-linear-gradient(180deg, rgba(120, 0, 40, 0.28) 0, rgba(120, 0, 40, 0.28) 1px, rgba(255, 255, 255, 0.5) 1px, rgba(255, 255, 255, 0.5) 2px, rgba(255, 255, 255, 0) 2px, rgba(255, 255, 255, 0) 4px),
    repeating-linear-gradient(150deg, #ff4f79 0, #ff4f79 7px, #fff7f9 7px, #fff7f9 14px);
  background-size: 100% 100%, 100% 22px, 100% 97px;
  background-position: 0 0, 0 18px, 0 0;
  background-repeat: no-repeat, no-repeat, repeat-y;
  box-shadow: 1px 2px 3px rgba(150, 20, 60, 0.25);
}

#outer #main li.comment.unreviewed,
#outer #main li.comment .unreviewed {
  opacity: 0.85;
}

#outer {
  --enamel: linear-gradient(101deg, rgba(255, 255, 255, 0) 7%, rgba(255, 255, 255, 0.5) 8.5%, rgba(255, 255, 255, 0.16) 10.5%, rgba(255, 255, 255, 0) 13%),
    radial-gradient(ellipse 75% 34% at 30% 0, rgba(255, 255, 255, 0.62) 0, rgba(255, 255, 255, 0.22) 50%, rgba(255, 255, 255, 0) 100%),
    linear-gradient(90deg, rgba(255, 255, 255, 0.1) 0, rgba(255, 255, 255, 0.4) 15%, rgba(255, 255, 255, 0.12) 34%, rgba(255, 255, 255, 0) 50%, rgba(22, 84, 74, 0) 72%, rgba(22, 84, 74, 0.13) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0) 55%, rgba(22, 84, 74, 0.15) 100%),
    radial-gradient(circle at 30% 40%, rgba(255, 255, 255, 0.05) 0, rgba(255, 255, 255, 0) 3px),
    radial-gradient(circle at 70% 60%, rgba(16, 74, 64, 0.025) 0, rgba(16, 74, 64, 0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255, 255, 255, 0.045) 0, rgba(255, 255, 255, 0) 4.5px),
    linear-gradient(180deg, #d5f2ea 0, #c6ebe2 45%, #b8e1d6 100%);
  --enamel-size: 100% 100%, 100% 100%, 100% 100%, 100% 100%, 6px 7px, 9px 8px, 13px 11px, 100% 100%;
  --enamel-pos: 0 0, 0 0, 0 0, 0 0, 0 0, 2px 3px, 4px 1px, 0 0;
  --enamel-rep: no-repeat, no-repeat, no-repeat, no-repeat, repeat, repeat, repeat, no-repeat;
  --enamel-edge: inset 0 0 0 2px #c3e6dd, inset 0 0 0 3.5px #4d5c58, inset 0 0 0 4.5px rgba(255, 255, 255, 0.5), inset 12px 12px 9px -7px rgba(255, 255, 255, 0.75), inset -12px -14px 14px -8px rgba(20, 80, 70, 0.3), 1px 3px 3px rgba(80, 40, 40, 0.2), 6px 24px 40px -16px rgba(120, 40, 40, 0.5);
  --handle: radial-gradient(ellipse 26% 16% at 38% 26%, #ffffff 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 30% 14% at 56% 80%, rgba(214, 176, 136, 0.85) 0, rgba(214, 176, 136, 0) 100%), radial-gradient(ellipse closest-side, #f9fbfc 0, #dde4e8 30%, #a6b1b7 58%, #5b666c 84%, #2e363a 97%, rgba(46, 54, 58, 0) 100%), radial-gradient(ellipse 26% 16% at 38% 26%, #ffffff 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 30% 14% at 56% 80%, rgba(214, 176, 136, 0.85) 0, rgba(214, 176, 136, 0) 100%), radial-gradient(ellipse closest-side, #f9fbfc 0, #dde4e8 30%, #a6b1b7 58%, #5b666c 84%, #2e363a 97%, rgba(46, 54, 58, 0) 100%), linear-gradient(180deg, rgba(255, 255, 255, 0.4) 0, rgba(255, 255, 255, 0) 12%, rgba(0, 0, 0, 0) 84%, rgba(0, 0, 0, 0.3) 100%), linear-gradient(90deg, #2c3236 0, #8d969b 9%, #f2f6f8 19%, #ffffff 25%, #c8d1d6 35%, #6a747a 45%, #23282c 53%, #47413c 61%, #a57e5b 71%, #d8b38e 79%, #8b7664 87%, #ece6de 92%, #383d41 100%), radial-gradient(ellipse closest-side, rgba(20, 60, 55, 0.5) 0, rgba(20, 60, 55, 0) 100%), radial-gradient(ellipse closest-side, rgba(20, 60, 55, 0.5) 0, rgba(20, 60, 55, 0) 100%), linear-gradient(90deg, rgba(20, 60, 55, 0) 0, rgba(20, 60, 55, 0.34) 35%, rgba(20, 60, 55, 0.26) 65%, rgba(20, 60, 55, 0) 100%);
  --handle-size: 20px 32px, 20px 32px, 20px 32px, 20px 32px, 20px 32px, 20px 32px, 11px 58%, 11px 58%, 26px 36px, 26px 36px, 15px 56%;
  --handle-pos: right 9px top 20%, right 9px top 20%, right 9px top 20%, right 9px bottom 20%, right 9px bottom 20%, right 9px bottom 20%, right 13.5px top 50%, right 13.5px top 50%, right 3px top 21.5%, right 3px bottom 18.5%, right 2px top 54%;
  --handle-rep: no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat;
  --f-orange: radial-gradient(ellipse 30% 16% at 34% 26%, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle closest-side at 50% 50%, #fff4ea 0, #fff4ea 9%, rgba(255, 244, 234, 0) 13%),
    radial-gradient(circle closest-side at 50% 50%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 76%, #fff0e2 78%, #fff0e2 84%, #ff9c63 86%, #f0762e 97%, rgba(240, 118, 46, 0) 100%),
    repeating-conic-gradient(from 8deg at 50% 50%, #ffa95c 0, #ffb36b 40deg, #ffe7cc 40deg, #ffe7cc 45deg);
  --f-lime: radial-gradient(ellipse 30% 16% at 34% 26%, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle closest-side at 50% 50%, #f4ffe8 0, #f4ffe8 9%, rgba(244, 255, 232, 0) 13%),
    radial-gradient(circle closest-side at 50% 50%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 76%, #f2ffe4 78%, #f2ffe4 84%, #7cc95a 86%, #3f9a3a 97%, rgba(63, 154, 58, 0) 100%),
    repeating-conic-gradient(from 8deg at 50% 50%, #9bd970 0, #a6e07c 40deg, #eaffd9 40deg, #eaffd9 45deg);
  --f-melon: radial-gradient(ellipse 24% 16% at 34% 26%, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 5% 10% at 33% 30%, #1d1d1d 0, #1d1d1d 60%, rgba(29, 29, 29, 0) 100%),
    radial-gradient(ellipse 5% 10% at 50% 46%, #1d1d1d 0, #1d1d1d 60%, rgba(29, 29, 29, 0) 100%),
    radial-gradient(ellipse 5% 10% at 67% 30%, #1d1d1d 0, #1d1d1d 60%, rgba(29, 29, 29, 0) 100%),
    radial-gradient(ellipse 50% 100% at 50% 0, #ff5a74 0, #f23a5c 76%, #fff1e6 79%, #fff1e6 84%, #9ad46e 86%, #3b8f36 95%, rgba(59, 143, 54, 0) 98%);
  --f-berry: radial-gradient(ellipse 15% 10% at 34% 30%, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 30% 13% at 33% 10%, #63bd4c 0, #3c8f35 80%, rgba(60, 143, 53, 0) 100%), radial-gradient(ellipse 30% 13% at 67% 10%, #63bd4c 0, #3c8f35 80%, rgba(60, 143, 53, 0) 100%), radial-gradient(circle 1px at 35% 42%, #ffe9a0 0, #ffe9a0 60%, rgba(255, 233, 160, 0) 100%), radial-gradient(circle 1px at 62% 40%, #ffe9a0 0, #ffe9a0 60%, rgba(255, 233, 160, 0) 100%), radial-gradient(circle 1px at 48% 58%, #ffe9a0 0, #ffe9a0 60%, rgba(255, 233, 160, 0) 100%), radial-gradient(circle 1px at 30% 62%, #ffe9a0 0, #ffe9a0 60%, rgba(255, 233, 160, 0) 100%), radial-gradient(circle 1px at 66% 62%, #ffe9a0 0, #ffe9a0 60%, rgba(255, 233, 160, 0) 100%), radial-gradient(circle 1px at 50% 78%, #ffe9a0 0, #ffe9a0 60%, rgba(255, 233, 160, 0) 100%), linear-gradient(180deg, #ff4a5f 0, #e01e3c 65%, #b5102b 100%);
  --f-cherry: radial-gradient(ellipse 9% 7% at 28% 62%, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 9% 7% at 64% 56%, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 25% 25% at 34% 70%, #ee2f52 0, #c8173a 62%, #8e0a26 92%, rgba(142, 10, 38, 0) 100%),
    radial-gradient(ellipse 25% 25% at 70% 64%, #ee2f52 0, #c8173a 62%, #8e0a26 92%, rgba(142, 10, 38, 0) 100%),
    radial-gradient(ellipse 17% 8% at 72% 10%, #6cc455 0, #3c8f35 80%, rgba(60, 143, 53, 0) 100%),
    conic-gradient(from 26deg at 34% 50%, #6a8f2c 0, #6a8f2c 5deg, rgba(106, 143, 44, 0) 5deg),
    conic-gradient(from 340deg at 70% 44%, #6a8f2c 0, #6a8f2c 5deg, rgba(106, 143, 44, 0) 5deg);
}

#outer #dashboard,
#outer #dashboard.own {
  position: relative;
  min-width: 15em;
  margin-top: 2.2em;
  margin-left: 3.5%;
  padding: 1.4em 2.4em 1.5em 1em;
  border: none !important;
  border-radius: 26px 14px 14px 26px;
  background-color: #c6ebe2 !important;
  background-image: var(--handle), var(--enamel) !important;
  background-size: var(--handle-size), var(--enamel-size) !important;
  background-position: var(--handle-pos), var(--enamel-pos) !important;
  background-repeat: var(--handle-rep), var(--enamel-rep) !important;
  box-shadow: var(--enamel-edge) !important;
}

#outer #dashboard ul {
  margin-top: 0.3em !important;
  padding-top: 0.2em !important;
}

#outer #dashboard ul:before {
  content: "";
  display: inline-block;
  width: 9px;
  height: 9px;
  margin: 0.3em 0.6em 0.3em 0.5em;
  border-radius: 50%;
  background-image: linear-gradient(60deg, rgba(60, 70, 75, 0) 44%, #59646a 44%, #59646a 58%, rgba(60, 70, 75, 0) 58%),
    radial-gradient(circle at 35% 30%, #ffffff 0, #d3dbdf 35%, #7f8b91 80%, #4b555a 100%);
  box-shadow: inset 0 0 0 0.5px rgba(40, 50, 55, 0.5), 0.5px 1.5px 1px rgba(20, 60, 55, 0.45), 0 0 0 1.5px rgba(255, 255, 255, 0.35);
  vertical-align: middle;
}

#outer #dashboard ul:first-of-type:before {
  content: none;
}

#outer #dashboard a,
#outer #dashboard span {
  --mag: #ffe27a;
  --mag-edge: #c99f22;
  --fruit: var(--lemon);
  --fruit-r: 50%;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
  --fruit-rim: none;
  position: relative;
  width: fit-content;
  max-width: 100%;
  box-sizing: border-box;
  margin: 0.32em 0.35em 0.5em 0.3em;
  padding: 0.16em 0.75em 0.2em 2.05em;
  border-radius: 0.85em 0.55em 0.55em 0.85em;
  background-color: var(--mag);
  background-image: radial-gradient(ellipse 34% 26% at 34% 16%, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0.4) 20%, rgba(255, 255, 255, 0) 48%, rgba(90, 40, 0, 0) 62%, rgba(90, 40, 0, 0.12) 100%),
    linear-gradient(90deg, rgba(255, 255, 255, 0) 70%, rgba(255, 255, 255, 0.22) 88%, rgba(255, 255, 255, 0) 100%);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.9), inset 0 -2px 3px rgba(90, 40, 0, 0.14), inset -1px 0 1px rgba(90, 40, 0, 0.12), 0 2.5px 0 var(--mag-edge), 0.5px 3px 0 rgba(60, 30, 10, 0.25);
  color: #172a30;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.03em;
  font-style: italic;
  font-weight: 400;
  line-height: 1.45;
  white-space: nowrap;
  text-shadow: 0 1px 0 rgba(255, 255, 255, 0.45);
  filter: drop-shadow(0.5px 2px 1px rgba(16, 56, 50, 0.42)) drop-shadow(3px 6px 5px rgba(16, 56, 50, 0.24));
  transform: rotate(-1deg);
  transition: transform 0.25s ease-out, filter 0.25s ease-out;
}

#outer #dashboard a:before,
#outer #dashboard span:before {
  content: "";
  position: absolute;
  top: 50%;
  left: 0.22em;
  width: 1.6em;
  height: 1.6em;
  margin-top: -0.82em;
  border-radius: var(--fruit-r);
  background-image: var(--fruit);
  background-size: var(--fruit-size);
  background-position: var(--fruit-pos);
  background-repeat: no-repeat;
  box-shadow: var(--fruit-rim);
  filter: drop-shadow(0 1.5px 0 rgba(90, 40, 20, 0.35)) drop-shadow(0.5px 1px 1px rgba(60, 20, 10, 0.3));
}

#outer #dashboard li:nth-child(2n) a,
#outer #dashboard ul:nth-of-type(4) li:nth-child(3) a {
  --mag: #ffb3c2;
  --mag-edge: #cf6f82;
  --fruit: var(--f-melon);
  --fruit-r: 0;
  --fruit-size: 100% 54%;
  --fruit-pos: 0 72%;
  --fruit-rim: none;
}

#outer #dashboard li:nth-child(3n) a,
#outer #dashboard ul:nth-of-type(4) li:nth-child(1) a {
  --mag: #d3f0fa;
  --mag-edge: #86b9cf;
  --fruit: var(--ice);
  --fruit-r: 22%;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
  --fruit-rim: var(--ice-shadow);
}

#outer #dashboard li:nth-child(4n) a,
#outer #dashboard ul:nth-of-type(3) li:nth-child(1) a {
  --mag: #ff9e9e;
  --mag-edge: #c4545b;
  --fruit: var(--f-berry);
  --fruit-r: 42% 42% 64% 64%;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
  --fruit-rim: none;
}

#outer #dashboard li:nth-child(5n) a,
#outer #dashboard ul:nth-of-type(3) li:nth-child(2) a {
  --mag: #ffc68f;
  --mag-edge: #cf8236;
  --fruit: var(--f-orange);
  --fruit-r: 50%;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
  --fruit-rim: none;
}

#outer #dashboard li:nth-child(7n) a,
#outer #dashboard ul:nth-of-type(2) li:nth-child(1) a,
#outer #dashboard ul:nth-of-type(3) li:nth-child(4) a,
#outer #dashboard ul:nth-of-type(4) li:nth-child(2) a {
  --mag: #fff2d6;
  --mag-edge: #c9ad7c;
  --fruit: var(--f-cherry);
  --fruit-r: 0;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
  --fruit-rim: none;
}

#outer #dashboard ul:nth-of-type(2) li:nth-child(2) a,
#outer #dashboard ul:nth-of-type(4) li:nth-child(4) a {
  --mag: #d2f2c0;
  --mag-edge: #78ad5c;
  --fruit: var(--f-lime);
  --fruit-r: 50%;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
  --fruit-rim: none;
}

#outer #dashboard ul:nth-of-type(3) li:nth-child(3) a {
  --mag: #ffe27a;
  --mag-edge: #c99f22;
  --fruit: var(--lemon);
  --fruit-r: 50%;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
  --fruit-rim: none;
}

#outer #dashboard li:nth-child(2n) a {
  transform: rotate(0.9deg);
}

#outer #dashboard li:nth-child(3n) a {
  transform: rotate(-0.3deg);
}

#outer #dashboard li:nth-child(5n) a {
  transform: rotate(1.5deg);
}

#outer #dashboard li a:hover,
#outer #dashboard li a:focus {
  background-color: var(--mag) !important;
  color: #9e0f45;
  filter: drop-shadow(1px 4px 2px rgba(16, 56, 50, 0.3)) drop-shadow(5px 13px 9px rgba(16, 56, 50, 0.26));
  transform: rotate(0deg) translate(0, -3px);
}

#outer #dashboard .current,
#outer #dashboard span.current {
  margin: 0.45em 0.3em 0.55em 0.75em;
  padding: 0.32em 1em 0.36em 1.75em;
  border-radius: 1px;
  background-color: #fffdf4 !important;
  background-image: linear-gradient(172deg, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 38%),
    linear-gradient(338deg, rgba(120, 90, 40, 0.2) 0, rgba(255, 255, 255, 0.5) 7%, rgba(255, 255, 255, 0) 16%),
    linear-gradient(180deg, rgba(255, 225, 77, 0) 52%, rgba(255, 214, 51, 0.6) 54%, rgba(255, 207, 51, 0.55) 80%, rgba(255, 225, 77, 0) 83%),
    repeating-linear-gradient(97deg, rgba(150, 120, 80, 0) 0, rgba(150, 120, 80, 0.035) 1px, rgba(150, 120, 80, 0) 2px, rgba(150, 120, 80, 0) 7px),
    repeating-linear-gradient(11deg, rgba(150, 120, 80, 0) 0, rgba(150, 120, 80, 0.025) 1px, rgba(150, 120, 80, 0) 3px, rgba(150, 120, 80, 0) 11px);
  background-size: 100% 100%, 100% 100%, 76% 100%, 100% 100%, 100% 100%;
  background-position: 0 0, 0 0, 75% 0, 0 0, 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 0.5px rgba(120, 100, 60, 0.18), 0 1px 1px rgba(60, 40, 20, 0.2);
  color: #9e0f45;
  font-weight: 400;
  filter: drop-shadow(4px 7px 5px rgba(16, 56, 50, 0.3));
  transform: rotate(-2.4deg);
}

#outer #dashboard .current:before {
  left: -0.6em;
  width: 1.75em;
  height: 1.75em;
  margin-top: -0.95em;
  border-radius: 50%;
  background-image: radial-gradient(ellipse 30% 20% at 35% 26%, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle closest-side, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 88%, rgba(140, 90, 0, 0.35) 100%),
    var(--lemon);
  background-size: 100% 100%;
  background-position: 0 0;
  box-shadow: 0 2px 0 #c9a21c, 1px 3px 2px rgba(60, 40, 0, 0.4), 3px 7px 7px -1px rgba(16, 56, 50, 0.35);
  filter: none;
  transform: rotate(18deg);
}

#outer #dashboard .secondary {
  position: static;
  min-width: 0;
  margin: 0.1em 0 0.2em 1.2em !important;
  padding: 0 !important;
  border-radius: 0;
  background: transparent !important;
  box-shadow: none !important;
}

#outer #dashboard .secondary:before {
  content: none;
}

#outer #dashboard .secondary a {
  margin: 0.2em 0.2em 0.35em;
  font-size: 0.9em;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  min-height: 96px;
  margin-bottom: 1.8em;
}

#outer #main .primary.header h2.heading {
  margin: 0.25em 0 0.45em 112px;
  text-align: left;
}

#outer #main .primary.header ul.navigation.actions {
  margin-left: 108px;
  text-align: left;
}

#outer #main .primary.header p.icon {
  top: 8px;
  left: 6px;
  overflow: visible;
  width: 74px;
  height: 74px;
  padding: 5px;
  border-radius: 3px;
  background-color: #fffefa;
  background-image: linear-gradient(160deg, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 40%, rgba(120, 100, 60, 0) 80%, rgba(120, 100, 60, 0.12) 100%);
  box-shadow: 0 0 0 0.5px rgba(30, 60, 60, 0.15), 0 1px 1px rgba(60, 40, 20, 0.25), 3px 11px 16px -6px rgba(120, 40, 40, 0.5);
  transform: rotate(-4deg);
}

#outer #main .primary.header p.icon img {
  width: 74px;
  height: 74px;
  border-radius: 2px;
}

#outer #main .primary.header p.icon:after {
  content: "";
  position: absolute;
  top: -12px;
  left: 50%;
  width: 36px;
  height: 36px;
  margin-left: -18px;
  background-image: radial-gradient(ellipse 22% 12% at 36% 58%, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%),
    var(--f-melon);
  background-size: 100% 54%;
  background-position: 0 72%;
  background-repeat: no-repeat;
  filter: drop-shadow(0 2px 0 #2e6b2a) drop-shadow(1px 2px 1px rgba(40, 20, 20, 0.45)) drop-shadow(2px 6px 5px rgba(60, 20, 20, 0.3));
  transform: rotate(8deg);
}

#outer #main .primary.header:not(:has(p.icon)) h2.heading,
#outer #main .primary.header:not(:has(p.icon)) ul.navigation.actions {
  margin-left: 0;
}

#outer #main .primary.header:not(:has(p.icon)) {
  min-height: 0;
}

#outer #main .listbox > .heading,
#outer #main .listbox > h3.heading,
#outer #main .listbox > h4.heading,
#outer #main .listbox > h5.heading,
#outer #main ul.media .listbox > .heading {
  display: inline-block;
  margin: 0 0 0.8em !important;
  padding: 0.28em 1em 0.34em !important;
  border-radius: 14px !important;
  background-color: rgba(250, 254, 255, 0.7) !important;
  background-image: var(--frosted) !important;
  box-shadow: var(--frosted-shadow) !important;
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.32em;
  font-style: italic;
  font-weight: 400;
  text-shadow: 0 1px 0 rgba(255, 255, 255, 0.8);
}

#outer #main .listbox > .heading a,
#outer #main ul.media .listbox > .heading a {
  color: #c41e5a;
}

#outer #main .listbox > ol.index:not(:has(> li.blurb)),
#outer #main .listbox > ul.index:not(:has(> li.blurb)),
#outer #main .media .listbox > ul,
#outer #main .media .listbox > ol {
  box-sizing: border-box;
  padding: 0.6em 1.4em !important;
  border-radius: 18px;
  background-color: rgba(246, 253, 255, 0.84) !important;
  background-image: radial-gradient(ellipse 60% 80% at 0 0, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-fine) !important;
  background-size: 100% 100%, var(--dew-fine-size) !important;
  background-position: 0 0, var(--dew-fine-zero) !important;
  background-repeat: no-repeat, var(--dew-fine-rep) !important;
  box-shadow: var(--pane-shadow) !important;
}

#outer #main .listbox ol.index > li:not(.blurb),
#outer #main .listbox ul.index > li:not(.blurb),
#outer #main .media .listbox li {
  padding: 0.4em 0.2em;
  border-bottom: 1.5px solid rgba(255, 255, 255, 0.9);
  box-shadow: 0 1px 0 rgba(13, 111, 143, 0.1);
  color: #3f6475;
  line-height: 1.5;
}

#outer #main .listbox ol.index > li:not(.blurb):last-child,
#outer #main .listbox ul.index > li:not(.blurb):last-child,
#outer #main .media .listbox li:last-child {
  border-bottom: none;
  box-shadow: none;
}

#outer #main .listbox .index > li:not(.blurb) a,
#outer #main .media .listbox li a {
  color: #0d6f8f;
  font-weight: 600;
}

#outer #main .listbox > p.actions,
#outer #main .listbox > ul.actions,
#outer #main .listbox .actions {
  margin: 0.6em 0 0;
}

#outer #main form > fieldset,
#outer #main form.post > fieldset,
#outer #main .post form > fieldset,
#outer #main form.verbose fieldset,
#outer #main form#work-form > fieldset {
  position: relative;
  margin: 1.8em 0 2em;
  padding: 1.6em 1.8em 1.3em;
  border: none;
  border-radius: 24px;
  background-color: rgba(240, 251, 255, 0.84);
  background-image: radial-gradient(ellipse 60% 70% at 0 0, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-sparse),
    var(--dew-fine);
  background-size: 100% 100%, var(--dew-sparse-size), var(--dew-fine-size);
  background-position: 0 0, var(--dew-sparse-zero), var(--dew-fine-zero);
  background-repeat: no-repeat, var(--dew-sparse-rep), var(--dew-fine-rep);
  box-shadow: var(--pane-shadow);
}

#outer #main #add_comment form > fieldset,
#outer #main .post.comment form > fieldset,
#outer #main form.comment > fieldset,
#outer #main .comment_form fieldset,
#outer #main form#inbox-form > fieldset,
#outer #main form.filters > fieldset,
#outer #main form.single > fieldset,
#outer #main form.button_to fieldset {
  margin: 0;
  padding: 0;
  border-radius: 0;
  background: transparent;
  background-image: none;
  box-shadow: none;
}

#outer #main form fieldset fieldset,
#outer #main form.verbose fieldset fieldset {
  margin: 0;
  padding: 0;
  border-radius: 0;
}

#outer #main form.verbose legend,
#outer #main .verbose form legend {
  display: inline-block;
  width: auto;
  height: auto;
  margin: 0 0 0.5em;
  padding: 0.42em 1.15em 0.4em;
  border: none;
  border-radius: 999px;
  background-color: #ffe14d;
  background-image: radial-gradient(ellipse 40% 30% at 22% 20%, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), inset 0 -2px 4px rgba(200, 140, 0, 0.3), 0 6px 12px -5px rgba(170, 90, 0, 0.5);
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.74em;
  font-weight: 700;
  letter-spacing: 0.14em;
  opacity: 1;
  text-transform: uppercase;
  transform: rotate(-1.5deg);
}

#outer #main form.verbose legend.required,
#outer #main .verbose form legend.required {
  background-color: #ffe14d !important;
  background-image: radial-gradient(ellipse 40% 30% at 22% 20%, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0) 55%) !important;
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), inset 0 -2px 4px rgba(200, 140, 0, 0.3), 0 6px 12px -5px rgba(170, 90, 0, 0.5) !important;
  color: #0b3b4f;
}

#outer #main form.verbose fieldset fieldset legend,
#outer #main .verbose form fieldset fieldset legend {
  padding: 0.3em 0.9em 0.28em;
  font-size: 0.68em;
  transform: none;
}

#outer #main form legend label {
  color: inherit;
  font-size: 1em;
}

#outer #main form fieldset > h4.heading {
  margin: 0 0 0.6em;
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.4em;
  font-style: italic;
  font-weight: 400;
}

#outer #main form dt,
#outer #main form dt label {
  color: #b3134f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.76em;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

#outer #main form dt {
  padding-top: 0.9em;
  border-bottom: none;
}

#outer #main form dt label {
  font-size: 1em;
}

#outer #main form dt span.symbol.question > span {
  font-size: 1.15em;
}

#outer #main form dd {
  padding: 0.45em 0 0.55em;
  color: #0b3b4f;
}

#outer #main form .required,
#outer #main form dt.required,
#outer #main form dd.required {
  color: #b3134f;
}

#outer #main form label {
  color: #0b3b4f;
}

#outer #main form p.note,
#outer #main form .footnote,
#outer #main .character_counter,
#outer #main form p.character_counter {
  color: #3f6475;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.82em;
  font-style: normal;
}

#outer #main .character_counter .value {
  color: #0b3b4f;
  font-weight: 700;
}

#outer #main form .warning {
  color: #9e0f45;
  font-weight: 600;
}

#outer #main input[type="text"],
#outer #main input[type="password"],
#outer #main input[type="email"],
#outer #main input[type="url"],
#outer #main input[type="search"],
#outer #main input[type="number"],
#outer #main input[type="date"],
#outer #main textarea,
#outer #main select,
#header #small_login input[type="text"],
#header #small_login input[type="password"] {
  box-sizing: border-box;
  padding: 0.6em 0.85em;
  border: 1px solid rgba(13, 111, 143, 0.34);
  border-radius: 12px;
  background-color: rgba(250, 254, 255, 0.7);
  background-image: linear-gradient(90deg, #ffffff 0, #ffffff 95%, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.6) 0, rgba(214, 238, 246, 0.35) 100%),
    var(--dew-fine);
  background-size: 0 100%, 100% 100%, var(--dew-fine-size);
  background-position: 0 0, 0 0, var(--dew-fine-zero);
  background-repeat: no-repeat, no-repeat, var(--dew-fine-rep);
  box-shadow: inset 0 1px 3px rgba(13, 90, 120, 0.2), 0 1px 0 rgba(255, 255, 255, 0.8);
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.95em;
  transition: background-size 0.9s ease-out, border-color 0.3s ease-out;
}

#outer #main textarea {
  line-height: 1.6;
}

#outer #main input[type="text"]:focus,
#outer #main input[type="password"]:focus,
#outer #main input[type="email"]:focus,
#outer #main input[type="url"]:focus,
#outer #main input[type="search"]:focus,
#outer #main input[type="number"]:focus,
#outer #main input[type="date"]:focus,
#outer #main textarea:focus,
#outer #main select:focus,
#header #small_login input[type="text"]:focus,
#header #small_login input[type="password"]:focus {
  border-color: #0d6f8f;
  background-color: #ffffff;
  background-size: 100% 100%, 100% 100%, var(--dew-fine-size);
  outline: 3px solid rgba(13, 111, 143, 0.55);
  outline-offset: 1px;
}

#outer #main select {
  padding-right: 2.2em;
  background-image: linear-gradient(45deg, rgba(13, 111, 143, 0) 50%, #0d6f8f 50%),
    linear-gradient(135deg, #0d6f8f 50%, rgba(13, 111, 143, 0) 50%),
    linear-gradient(90deg, #ffffff 0, #ffffff 95%, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.6) 0, rgba(214, 238, 246, 0.35) 100%),
    var(--dew-fine);
  background-size: 6px 6px, 6px 6px, 0 100%, 100% 100%, var(--dew-fine-size);
  background-position: right 1.1em top 52%, right 0.72em top 52%, 0 0, 0 0, var(--dew-fine-zero);
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, var(--dew-fine-rep);
  appearance: none;
  cursor: pointer;
}

#outer #main select:focus {
  background-size: 6px 6px, 6px 6px, 100% 100%, 100% 100%, var(--dew-fine-size);
}

#outer #main select[multiple] {
  padding-right: 0.85em;
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.8) 0, rgba(240, 250, 253, 0.8) 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
}

#outer #main .heading select,
#outer #main h4.heading select {
  width: auto;
  min-width: 9em;
  margin: 0 0.3em;
  padding-top: 0.4em;
  padding-bottom: 0.4em;
  font-size: 0.8em;
}

#outer #main input[type="checkbox"],
#header #small_login input[type="checkbox"] {
  border: 1px solid rgba(255, 255, 255, 0.85) !important;
  border-radius: 4px !important;
  background-color: rgba(206, 233, 245, 0.62) !important;
  background-image: var(--ice) !important;
  box-shadow: var(--ice-shadow), 0 0 0 0.7px rgba(20, 90, 120, 0.42), 1px 2px 2px -1px rgba(20, 80, 110, 0.5) !important;
  transition: background-color 0.2s ease-out;
}

#outer #main input[type="checkbox"]:checked,
#header #small_login input[type="checkbox"]:checked {
  border-color: #b3134f !important;
  background-color: #e8336d !important;
  background-image: linear-gradient(135deg, rgba(255, 255, 255, 0.8) 0, rgba(255, 255, 255, 0) 38%),
    linear-gradient(180deg, #ff7aa6 0, #e8336d 100%) !important;
  box-shadow: inset 0 0 0 1.5px rgba(255, 255, 255, 0.55), 1px 2px 3px -1px rgba(150, 20, 60, 0.5) !important;
}

#outer #main input[type="checkbox"]:checked:after,
#header #small_login input[type="checkbox"]:checked:after {
  border-color: #ffffff;
}

#outer #main input[type="radio"] {
  border: 1.5px solid rgba(13, 111, 143, 0.55) !important;
  border-radius: 50% !important;
  background-color: rgba(255, 255, 255, 0.85) !important;
  background-image: radial-gradient(ellipse 40% 30% at 35% 30%, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle closest-side at 50% 50%, rgba(196, 238, 249, 0) 0, rgba(196, 238, 249, 0) 60%, rgba(196, 238, 249, 0.9) 100%) !important;
  box-shadow: inset 0 1px 2px rgba(13, 80, 110, 0.18), 1px 2px 3px -1px rgba(13, 80, 110, 0.3) !important;
}

#outer #main input[type="radio"]:checked {
  border-color: #a77400 !important;
  background-image: var(--lemon) !important;
  box-shadow: 0 0 0 2px rgba(255, 225, 77, 0.7), 1px 2px 3px -1px rgba(160, 110, 0, 0.5) !important;
}

#outer #main input[type="checkbox"]:focus-visible,
#outer #main input[type="radio"]:focus-visible,
#header #small_login input[type="checkbox"]:focus-visible {
  outline: 3px solid #0d6f8f !important;
  outline-offset: 2px;
}

#outer #main form ul.options li label,
#outer #main .filters label,
#outer #main form label {
  cursor: pointer;
}

#outer #main ul.autocomplete,
#outer #main form ul.autocomplete {
  border: 1px solid rgba(13, 111, 143, 0.34);
  border-radius: 14px;
  background-color: rgba(250, 254, 255, 0.7);
  background-image: linear-gradient(90deg, #ffffff 0, #ffffff 95%, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.6) 0, rgba(214, 238, 246, 0.35) 100%),
    var(--dew-fine);
  background-size: 0 100%, 100% 100%, var(--dew-fine-size);
  background-position: 0 0, 0 0, var(--dew-fine-zero);
  background-repeat: no-repeat, no-repeat, var(--dew-fine-rep);
  box-shadow: inset 0 1px 3px rgba(13, 90, 120, 0.2), 0 1px 0 rgba(255, 255, 255, 0.8);
  transition: background-size 0.9s ease-out, border-color 0.3s ease-out;
}

#outer #main ul.autocomplete:focus-within {
  border-color: #0d6f8f;
  background-color: #ffffff;
  background-size: 100% 100%, 100% 100%, var(--dew-fine-size);
  outline: 3px solid rgba(13, 111, 143, 0.55);
  outline-offset: 1px;
}

#outer #main ul.autocomplete li.input input:focus-visible {
  outline: none;
}

#outer #main li.added.tag,
#outer #main form li.added.tag,
#outer .autocomplete li.added {
  padding: 0.28em 0.45em 0.28em 0.9em;
  border-radius: 999px;
  background-color: #d42a63 !important;
  background-image: radial-gradient(ellipse 36% 32% at 22% 24%, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 140, 180, 0.55) 0, rgba(255, 140, 180, 0) 50%, rgba(140, 0, 50, 0.2) 100%) !important;
  box-shadow: inset 0 0 0 1px rgba(255, 200, 220, 0.6), inset 0 -2px 4px rgba(120, 0, 40, 0.3), 0 2px 5px -1px rgba(200, 30, 80, 0.45) !important;
  color: #ffffff;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.86em;
  font-weight: 700;
  line-height: 1.5;
  text-shadow: 0 1px 1px rgba(120, 0, 40, 0.4);
}

#outer #main li.added.tag .delete a,
#outer #main li.added.tag span.delete a,
#outer .autocomplete .delete a {
  display: inline-block;
  width: 1.3em;
  height: 1.3em;
  margin-left: 0.35em;
  border: none;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.92);
  box-shadow: 0 1px 2px rgba(120, 0, 40, 0.35);
  color: #b3134f;
  font-weight: 800;
  line-height: 1.25em;
  text-align: center;
  text-shadow: none;
}

#outer #main li.added.tag .delete a:hover,
#outer #main li.added.tag .delete a:focus {
  background: #ffe14d;
  color: #0b3b4f;
}

#outer .autocomplete .dropdown,
#outer .autocomplete .dropdown ul {
  border: none;
  border-radius: 14px;
  background: rgba(250, 254, 255, 0.98);
  box-shadow: inset 0 0 0 1px #ffffff, 0 18px 34px -10px rgba(140, 50, 50, 0.5);
}

#outer .autocomplete .dropdown ul {
  padding: 0.35em;
}

#outer .autocomplete .dropdown ul li {
  padding: 0.45em 0.8em;
  border-radius: 9px;
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
}

#outer .autocomplete .dropdown ul li b {
  color: #b3134f;
}

#outer .autocomplete .dropdown ul li:hover,
#outer .autocomplete .dropdown li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown li.selected,
#outer #main form .autocomplete .dropdown ul li:hover,
#outer #main form .autocomplete .dropdown ul li.selected {
  background: rgba(255, 225, 77, 0.75) !important;
  color: #0b3b4f;
}

#outer .LV_validation_message.LV_invalid,
#outer #main .LV_validation_message.LV_invalid {
  margin: 0.5em 0 0 !important;
  padding: 0.5em 0.95em 0.42em !important;
  border: none !important;
  border-bottom: 11px solid transparent !important;
  border-radius: 12px 12px 6px 6px !important;
  background-color: transparent !important;
  background-image: radial-gradient(ellipse 4px 10px at 50% 0, #c8205a 0, #c8205a 94%, rgba(200, 32, 90, 0) 100%),
    radial-gradient(ellipse 3px 6px at 50% 0, #c8205a 0, #c8205a 94%, rgba(200, 32, 90, 0) 100%),
    radial-gradient(ellipse 3.5px 8.5px at 50% 0, #c8205a 0, #c8205a 94%, rgba(200, 32, 90, 0) 100%),
    radial-gradient(ellipse 42% 60% at 18% 0, rgba(255, 255, 255, 0.4) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, #e2336c 0, #c8205a 100%) !important;
  background-size: 10px 11px, 8px 11px, 9px 11px, 100% 100%, 100% 100% !important;
  background-position: 14% 100%, 46% 100%, 81% 100%, 0 0, 0 0 !important;
  background-repeat: no-repeat !important;
  background-origin: border-box, border-box, border-box, padding-box, padding-box !important;
  background-clip: border-box, border-box, border-box, padding-box, padding-box !important;
  box-shadow: none !important;
  filter: drop-shadow(0 3px 3px rgba(200, 30, 80, 0.35));
  color: #ffffff !important;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif !important;
  font-size: 0.9em !important;
  font-weight: 700 !important;
  text-shadow: 0 1px 1px rgba(100, 0, 30, 0.35);
}

#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field,
#outer #main .LV_invalid_field {
  border-color: #c8205a !important;
  background-color: rgba(255, 228, 237, 0.85) !important;
  box-shadow: inset 0 1px 3px rgba(150, 20, 60, 0.2), 0 0 0 3px rgba(232, 51, 109, 0.22) !important;
}

#outer #main form fieldset.create ul.actions,
#outer #main form p.submit,
#outer #main form .submit.actions {
  text-align: right;
}

#outer #main form p.submit input[type="submit"],
#outer #main form .submit.actions input[type="submit"],
#outer #main form p.submit button,
#outer #main form .submit.actions button,
#outer #main form.verbose fieldset ul.actions input[type="submit"],
#outer #main .verbose form fieldset ul.actions input[type="submit"] {
  background-color: #ffe14d;
  background-image: radial-gradient(ellipse 40% 30% at 30% 25%, rgba(255, 255, 255, 0.8) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.5) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), inset 0 -3px 6px rgba(200, 140, 0, 0.3), 0 8px 16px -6px rgba(170, 90, 0, 0.5);
  color: #0b3b4f;
}

#outer #main form p.submit input[type="submit"]:hover,
#outer #main form .submit.actions input[type="submit"]:hover,
#outer #main form p.submit button:hover,
#outer #main form .submit.actions button:hover,
#outer #main form.verbose fieldset ul.actions input[type="submit"]:hover,
#outer #main .verbose form fieldset ul.actions input[type="submit"]:hover {
  background-color: #fff07a;
}

#outer #main input[type="file"] {
  color: #0b3b4f;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-menubar,
#outer .mce-statusbar {
  border-color: rgba(13, 111, 143, 0.22) !important;
  background-color: rgba(246, 253, 255, 0.95) !important;
  color: #0b3b4f !important;
}

#outer .mce-tinymce {
  overflow: hidden;
  border-radius: 14px;
}

#outer .mce-btn {
  border-radius: 8px !important;
}

#outer .mce-btn:hover,
#outer .mce-btn.mce-active {
  background: rgba(255, 225, 77, 0.6) !important;
}

#outer .mce-btn button,
#outer .mce-ico {
  color: #0b3b4f !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index,
#outer #main.filtered > form.inbox {
  flex: 1 1 1px;
}

#outer #main.filtered > .filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters,
#outer #main.filtered > #inbox-filters,
#outer #main.filtered > form.filters {
  position: relative;
  flex: 0 0 17em;
  width: 17em;
  margin-left: 1.6em;
}

#outer.filtering #main.filtered > .filters,
#outer.filtering #main.filtered > #work-filters,
#outer.filtering #main.filtered > #bookmark-filters,
#outer.filtering #main.filtered > #inbox-filters,
#outer.filtering #main.filtered > form.filters {
  position: absolute;
  margin-left: 0;
}

#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters {
  position: relative;
  box-sizing: border-box;
  margin-top: 2.2em;
  padding: 3.4em 1.15em 1.3em;
  border: none;
  border-radius: 24px;
  background-color: #d8f0f8;
  background-image: radial-gradient(ellipse 54% 50% at 50% 50%, rgba(232, 246, 252, 0.9) 0, rgba(232, 246, 252, 0.78) 55%, rgba(232, 246, 252, 0) 100%), radial-gradient(circle at 30% 30%, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 1.2px), radial-gradient(circle at 30% 30%, rgba(80, 140, 172, 0.26) 0, rgba(80, 140, 172, 0) 1.2px), radial-gradient(circle at 60% 40%, rgba(255, 255, 255, 0.65) 0, rgba(255, 255, 255, 0) 2px), radial-gradient(circle at 60% 40%, rgba(80, 140, 172, 0.18) 0, rgba(80, 140, 172, 0) 2px), repeating-conic-gradient(from 95deg at 0 0, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0.65) 1.2deg, rgba(255, 255, 255, 0) 3deg, rgba(255, 255, 255, 0) 7deg), repeating-conic-gradient(from 275deg at 100% 100%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0.6) 1.4deg, rgba(255, 255, 255, 0) 3.2deg, rgba(255, 255, 255, 0) 8.5deg), repeating-conic-gradient(from 182deg at 100% 0, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0.6) 1deg, rgba(255, 255, 255, 0) 2.6deg, rgba(255, 255, 255, 0) 6deg), repeating-conic-gradient(from 5deg at 0 100%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0.6) 1.3deg, rgba(255, 255, 255, 0) 3deg, rgba(255, 255, 255, 0) 7.5deg), var(--frost), linear-gradient(90deg, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0.6) 4%, rgba(255, 255, 255, 0) 14%, rgba(255, 255, 255, 0) 86%, rgba(255, 255, 255, 0.6) 96%, rgba(255, 255, 255, 0.95) 100%), linear-gradient(180deg, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0.55) 25%, rgba(255, 255, 255, 0) 100%), linear-gradient(0deg, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0.55) 25%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle at 0 0, #ffffff 0, rgba(255, 255, 255, 0.85) 40px, rgba(255, 255, 255, 0) 140px), radial-gradient(circle at 100% 0, #ffffff 0, rgba(255, 255, 255, 0.85) 34px, rgba(255, 255, 255, 0) 125px), radial-gradient(circle at 0 100%, #ffffff 0, rgba(255, 255, 255, 0.85) 36px, rgba(255, 255, 255, 0) 130px), radial-gradient(circle at 100% 100%, #ffffff 0, rgba(255, 255, 255, 0.85) 44px, rgba(255, 255, 255, 0) 150px), linear-gradient(180deg, #e4f4fa 0, #cbe7f2 100%);
  background-size: 100% 100%, 7px 9px, 7px 9px, 13px 11px, 13px 11px, 150px 150px, 170px 170px, 130px 130px, 150px 150px, var(--frost-size), 100% 100%, 100% 70px, 100% 70px, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%;
  background-position: 0 0, 0 0, 1px 1px, 4px 2px, 5px 3.5px, 0 0, 100% 100%, 100% 0, 0 100%, var(--frost-zero), 0 0, 0 0, 0 100%, 0 0, 0 0, 0 0, 0 0, 0 0;
  background-repeat: no-repeat, repeat, repeat, repeat, repeat, no-repeat, no-repeat, no-repeat, no-repeat, var(--frost-rep), no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat;
  box-shadow: inset 0 0 0 1.5px #ffffff, inset 0 0 0 4px rgba(214, 240, 250, 0.9), inset 0 0 0 5px rgba(120, 175, 200, 0.35), inset 0 0 10px 7px rgba(255, 255, 255, 0.95), inset 0 0 30px 12px rgba(255, 255, 255, 0.6), 1px 3px 3px rgba(40, 90, 130, 0.18), 6px 26px 44px -16px rgba(40, 90, 130, 0.5);
  color: #0b3b4f;
}

#outer #main form.filters:before {
  content: "sort & chill";
  position: absolute;
  top: 1.05em;
  left: 0.85em;
  color: #0d6f8f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.55em;
  font-style: italic;
  text-shadow: 0 1px 0 #ffffff;
}

#outer #main #inbox-filters:before {
  content: "sort the notes";
}

#outer #main form.filters:after {
  content: "";
  position: absolute;
  top: 3px;
  left: 16px;
  right: 16px;
  height: 30px;
  background-image: radial-gradient(ellipse 50% 100% at 50% 0, #ffffff 0, rgba(244, 251, 254, 0.95) 55%, rgba(244, 251, 254, 0) 100%),
    radial-gradient(ellipse 50% 100% at 50% 0, rgba(255, 255, 255, 0.95) 0, rgba(232, 247, 253, 0.9) 60%, rgba(232, 247, 253, 0) 100%),
    radial-gradient(circle 1.6px at 50% 1.6px, rgba(255, 255, 255, 0.95) 0, rgba(200, 235, 248, 0.9) 60%, rgba(200, 235, 248, 0) 100%),
    conic-gradient(from -8deg at 50% 100%, rgba(255, 255, 255, 0.95) 0, rgba(236, 248, 253, 0.85) 6deg, rgba(186, 222, 238, 0.8) 11deg, rgba(150, 200, 222, 0.85) 16deg, rgba(150, 200, 222, 0) 16deg),
    conic-gradient(from -9deg at 50% 100%, rgba(255, 255, 255, 0.95) 0, rgba(236, 248, 253, 0.85) 7deg, rgba(186, 222, 238, 0.8) 12deg, rgba(150, 200, 222, 0.85) 18deg, rgba(150, 200, 222, 0) 18deg),
    conic-gradient(from -11deg at 50% 100%, rgba(255, 255, 255, 0.95) 0, rgba(236, 248, 253, 0.85) 8deg, rgba(186, 222, 238, 0.8) 14deg, rgba(150, 200, 222, 0.85) 22deg, rgba(150, 200, 222, 0) 22deg),
    conic-gradient(from -14deg at 50% 100%, rgba(255, 255, 255, 0.95) 0, rgba(236, 248, 253, 0.85) 10deg, rgba(186, 222, 238, 0.8) 18deg, rgba(150, 200, 222, 0.85) 28deg, rgba(150, 200, 222, 0) 28deg);
  background-size: 19px 8px, 13px 6px, 53px 4px, 53px 27px, 37px 19px, 23px 12px, 11px 7px;
  background-position: 0 0, 6px 1px, 18px 26px, 18px 0, 4px 0, 12px 0, 2px 0;
  background-repeat: repeat-x;
  filter: drop-shadow(1px 2px 1px rgba(40, 110, 140, 0.3));
}

#outer #main .filters dt,
#outer #main .filters dt label,
#outer #main .filters dt.sort label,
#outer #main #inbox-filters dt {
  color: #0b5f7a;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.76em;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

#outer #main .filters dt label,
#outer #main .filters dt.sort label {
  font-size: 1em;
}

#outer #main .filters dt.heading,
#outer #main .filters dt.include,
#outer #main .filters dt.exclude,
#outer #main .filters dt.more {
  margin-top: 1.4em;
  padding-bottom: 0.25em;
  border-bottom: 1.5px solid rgba(255, 255, 255, 0.95) !important;
  box-shadow: 0 1.5px 0 rgba(13, 111, 143, 0.14) !important;
}

#outer #main .filters dt h4,
#outer #main .filters h4.heading {
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.75em;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0;
  text-transform: none;
}

#outer #main .filters button.expander,
#outer #main #work-filters button.expander,
#outer #main #bookmark-filters button.expander {
  border-radius: 11px !important;
  background-color: rgba(246, 252, 254, 0.88) !important;
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0.5) 18%, rgba(255, 255, 255, 0) 52%, rgba(13, 111, 143, 0) 70%, rgba(13, 111, 143, 0.1) 100%),
    repeating-linear-gradient(90deg, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0.4) 1px, rgba(255, 255, 255, 0) 3px, rgba(150, 200, 220, 0.06) 4px, rgba(255, 255, 255, 0) 6px) !important;
  box-shadow: inset 0 1px 0 #ffffff, inset 0 -1px 0 rgba(120, 170, 190, 0.3), inset 0 0 0 1px rgba(255, 255, 255, 0.8), 0 2.5px 0 rgba(140, 186, 205, 0.7), 0.5px 4px 2px rgba(40, 90, 130, 0.25), 2px 8px 10px -4px rgba(40, 90, 130, 0.4) !important;
  color: #0b3b4f !important;
  transition: box-shadow 0.2s ease-out, background-color 0.2s ease-out;
}

#outer #main .filters .expander:before {
  content: "";
  position: absolute;
  top: 50%;
  width: 0;
  height: 0;
  margin-top: -5px;
  border-style: solid;
  border-width: 5px 0 5px 7px;
  border-color: rgba(0, 0, 0, 0) rgba(0, 0, 0, 0) rgba(0, 0, 0, 0) #0d6f8f;
  transition: transform 0.25s ease-in-out;
}

#outer #main .filters .expanded .expander:before,
#outer #main .filters .expander[aria-expanded="true"]:before {
  transform: rotate(90deg);
}

#outer #main .filters .expanded button.expander,
#outer #main .filters button.expander[aria-expanded="true"] {
  background-color: rgba(228, 246, 252, 0.9) !important;
  box-shadow: inset 0 2px 5px rgba(40, 90, 130, 0.22), inset 0 0 0 1px rgba(255, 255, 255, 0.7), 0 1px 0 #ffffff !important;
}

#outer #main .filters button.expander:hover,
#outer #main .filters button.expander:focus {
  background-color: #fff6c2 !important;
  color: #0b3b4f !important;
}

#outer #main .filters dd.expandable,
#outer #main .filters dd.tags dd {
  margin: 0.3em 0 0.4em !important;
}

#outer #main .filters dd > ul:not(.autocomplete) {
  padding: 5px 6px !important;
  border-radius: 15px;
  background-color: rgba(186, 226, 243, 0.55);
  background-image: linear-gradient(100deg, rgba(255, 255, 255, 0) 8%, rgba(255, 255, 255, 0.6) 16%, rgba(255, 255, 255, 0) 28%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0.2) 100%);
  box-shadow: inset 0 1px 0 #ffffff, inset 0 0 0 1px rgba(255, 255, 255, 0.8), inset 0 0 0 2px rgba(120, 180, 206, 0.35), inset 0 -3px 4px rgba(80, 150, 185, 0.25), 0 2.5px 0 rgba(130, 185, 210, 0.7), 1px 5px 8px -2px rgba(40, 90, 130, 0.4);
}

#outer #main .filters ul li,
#outer #main #inbox-filters ul li {
  padding: 2px 0 !important;
}

#outer #main .filters ul li label,
#outer #main #inbox-filters ul li label {
  display: flex;
  align-items: flex-start;
  padding: 0.44em 0.55em 0.42em 0.5em;
  border-radius: 9px;
  background-color: rgba(214, 238, 248, 0.5);
  background-image: radial-gradient(ellipse 70% 60% at 62% 70%, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(70, 140, 175, 0.12) 0, rgba(255, 255, 255, 0) 40%);
  box-shadow: inset 2px 3px 4px rgba(13, 90, 120, 0.24), inset -1px -2px 2px rgba(255, 255, 255, 0.95), inset 0 0 0 1px rgba(150, 200, 222, 0.35), 0 1px 0 rgba(255, 255, 255, 0.95);
  color: #0b3b4f;
  font-size: 0.92em;
  line-height: 1.35;
  transition: background-color 0.2s ease-out;
}

#outer #main .filters ul li label:hover,
#outer #main #inbox-filters ul li label:hover {
  background-color: rgba(255, 255, 255, 0.75);
}

#outer #main .filters ul li label input,
#outer #main #inbox-filters ul li label input {
  flex: 0 0 auto;
  margin-top: 0.05em !important;
}

#outer #main .filters ul li label:has(input:checked),
#outer #main #inbox-filters ul li label:has(input:checked) {
  position: relative;
  padding-right: 2.75em;
  background-color: rgba(226, 246, 253, 0.92);
  background-image: radial-gradient(ellipse 60% 70% at 80% 60%, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(70, 140, 175, 0.14) 0, rgba(255, 255, 255, 0) 45%);
  box-shadow: inset 0 0 0 2px rgba(226, 244, 251, 0.95), inset 0 0 0 3px rgba(120, 180, 205, 0.45), inset 1px 2px 3px 3px rgba(13, 90, 120, 0.2), inset -3px -4px 8px rgba(70, 150, 180, 0.3), 0 1px 0 #ffffff;
}

#outer #main .filters ul li label:has(input:checked):after,
#outer #main #inbox-filters ul li label:has(input:checked):after {
  content: "";
  position: absolute;
  top: 50%;
  right: 0.55em;
  width: 1.7em;
  height: 1.55em;
  margin-top: -0.8em;
  border-radius: 0.3em 0.38em 0.28em 0.36em;
  background-color: rgba(220, 244, 252, 0.3);
  background-image: var(--ice);
  box-shadow: var(--ice-shadow), 1px 2px 1.5px rgba(20, 80, 110, 0.32), 2px 4px 6px -2px rgba(20, 80, 110, 0.32);
  transform: rotate(-7deg);
}

#outer #main .filters .exclude ul li label:has(input:checked) {
  padding-right: 0.55em;
}

#outer #main .filters .exclude ul li label:has(input:checked):after {
  content: none;
}

#outer #main .filters input:checked ~ span,
#outer #main #inbox-filters input:checked ~ span {
  color: #0b3b4f;
  font-weight: 700;
}

#outer #main .filters .exclude ul li label:has(input:checked) {
  background-color: rgba(255, 220, 232, 0.95);
  background-image: linear-gradient(135deg, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0) 30%),
    linear-gradient(160deg, rgba(255, 236, 242, 0.95) 0, rgba(255, 196, 214, 0.85) 100%);
}

#outer #main .filters .exclude input[type="checkbox"]:checked:after {
  top: 3px;
  left: 3px;
  width: 10px;
  height: 10px;
  border: none;
  background-image: linear-gradient(45deg, rgba(255, 255, 255, 0) 41%, #ffffff 41%, #ffffff 59%, rgba(255, 255, 255, 0) 59%),
    linear-gradient(-45deg, rgba(255, 255, 255, 0) 41%, #ffffff 41%, #ffffff 59%, rgba(255, 255, 255, 0) 59%);
  transform: none;
}

#outer #main .filters p.footnote {
  margin-top: 0.5em;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.9em;
  font-style: normal;
}

#outer #main .filters p.footnote a {
  color: #b3134f;
  font-weight: 700;
  text-decoration: underline;
  text-underline-offset: 0.18em;
}

#outer #main .filters .range dt {
  font-size: 0.72em;
}

#outer #main .filters .symbol.question span {
  font-size: 0.86em;
}

#outer #main .filters ul.autocomplete {
  padding: 0.25em 0.35em !important;
  border: 1px solid rgba(13, 111, 143, 0.34) !important;
  border-radius: 14px !important;
  background-color: rgba(250, 254, 255, 0.85) !important;
  box-shadow: inset 0 1px 3px rgba(13, 90, 120, 0.2), 0 1px 0 rgba(255, 255, 255, 0.8) !important;
}

#outer #main .filters ul.autocomplete li.input {
  padding: 0 !important;
}

#outer #main .filters li.added.tag {
  display: inline-block;
  margin: 0.15em 0.2em !important;
  padding: 0.24em 0.4em 0.24em 0.8em !important;
  border-radius: 999px !important;
}

#outer #main a#go_to_filters,
#outer #main a#leave_filters {
  background-color: #d8f0f8;
  background-image: var(--frosted);
  box-shadow: inset 0 0 0 1px #ffffff, inset 0 -3px 6px rgba(13, 111, 143, 0.2), 0 6px 14px -6px rgba(40, 90, 130, 0.5);
  color: #0b3b4f;
}

#outer.filtering #main .filters a#leave_filters {
  padding: 0;
  border-radius: 0;
  background: transparent;
  box-shadow: none;
  color: transparent;
}

#outer #main form#inbox-form ol.comment.index {
  box-sizing: border-box;
  width: auto;
  margin: 0.6em 0 0.8em !important;
  padding: 2.3em 2.9em 1em 1.6em !important;
  border-radius: 26px !important;
  background-color: #c6ebe2 !important;
  background-image: var(--handle), var(--enamel) !important;
  background-size: var(--handle-size), var(--enamel-size) !important;
  background-position: var(--handle-pos), var(--enamel-pos) !important;
  background-repeat: var(--handle-rep), var(--enamel-rep) !important;
  box-shadow: var(--enamel-edge) !important;
}

#outer #main form.inbox fieldset.actions,
#outer #main #inbox-form fieldset.actions {
  margin: 0.4em 0 1em !important;
}

#outer #main form.inbox fieldset.actions ul {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  padding: 0.45em 0.6em !important;
  border-radius: 14px;
  background-color: #b9c6cd !important;
  background-image: repeating-linear-gradient(180deg, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0.2) 1px, rgba(255, 255, 255, 0) 2px, rgba(40, 60, 70, 0.04) 3px, rgba(255, 255, 255, 0) 5px),
    linear-gradient(90deg, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0.35) 22%, rgba(255, 255, 255, 0) 40%, rgba(255, 255, 255, 0) 70%, rgba(255, 255, 255, 0.2) 84%, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, #f2f5f7 0, #d6dee3 30%, #a9b6be 62%, #c8d2d8 84%, #97a5ad 100%) !important;
  box-shadow: inset 0 1px 0 #ffffff, inset 0 -1px 0 rgba(70, 90, 100, 0.4), 0 2px 0 #7d8b93, 1px 3px 3px rgba(40, 40, 40, 0.28), 0 10px 18px -8px rgba(60, 40, 40, 0.45) !important;
}

#outer #main form.inbox fieldset.actions li {
  margin: 0.2em 0.3em 0.2em 0;
}

#outer #main form.inbox fieldset.actions a.check_all,
#outer #main form.inbox fieldset.actions a.check_none,
#outer #main form.inbox fieldset.actions input[type="submit"] {
  margin: 0;
  border-radius: 9px;
  background-color: #ffffff;
  background-image: radial-gradient(ellipse 38% 30% at 28% 18%, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0.3) 24%, rgba(255, 255, 255, 0) 50%, rgba(80, 40, 0, 0) 64%, rgba(80, 40, 0, 0.12) 100%);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.95), inset 0 -2px 3px rgba(80, 40, 0, 0.12), 0 2.5px 0 rgba(70, 60, 50, 0.38), 0.5px 4px 1.5px rgba(20, 30, 35, 0.35), 2px 7px 6px -1px rgba(20, 30, 35, 0.22);
  color: #0b3b4f;
  cursor: pointer;
}

#outer #main form.inbox fieldset.actions input[name="read"] {
  background-color: #c9f2d8;
}

#outer #main form.inbox fieldset.actions input[name="unread"] {
  background-color: #ffd3e1;
}

#outer #main form.inbox fieldset.actions input[name="delete"] {
  background-color: #ffe98a;
}

#outer #main form.inbox fieldset.actions a.check_all:hover,
#outer #main form.inbox fieldset.actions a.check_none:hover,
#outer #main form.inbox fieldset.actions input[type="submit"]:hover {
  background-color: #ffe14d;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.95), inset 0 -2px 3px rgba(80, 40, 0, 0.12), 0 2.5px 0 rgba(70, 60, 50, 0.38), 1px 6px 3px rgba(20, 30, 35, 0.25), 4px 12px 10px -2px rgba(20, 30, 35, 0.22);
  transform: translate(0, -2px);
}

#outer #main form.inbox li.comment.unread,
#outer #main .inbox li.unread,
#outer #main ul.abbreviated li.unread {
  opacity: 1;
}

#outer #main li.comment.unread,
#outer #main li.unread {
  opacity: 1;
}

#outer #main .comment .actions span.unread,
#outer #main li.comment span.unread,
#outer #main form.inbox li.comment .actions span.unread,
#outer #main ul.abbreviated li.comment .actions span.unread {
  display: inline-block;
  padding: 0.18em 0.75em 0.12em;
  border: 2px solid #e8336d;
  border-radius: 50% 46% 52% 44%;
  background: transparent;
  box-shadow: none;
  color: #b3134f;
  font-family: "Bradley Hand", "Segoe Print", "Noteworthy", "Comic Neue", cursive;
  font-size: 1em;
  font-weight: 700;
  letter-spacing: 0;
  text-shadow: none;
  text-transform: none;
  transform: rotate(-5deg);
}

#outer #main .comment .actions span.replied,
#outer #main li.comment span.replied,
#outer #main form.inbox li.comment .actions span.replied,
#outer #main ul.abbreviated li.comment .actions span.replied {
  display: inline-block;
  width: auto;
  height: auto;
  padding: 0 0.25em;
  border: none;
  background: transparent;
  box-shadow: none;
  color: #1797b7;
  font-size: 1.5em;
  font-weight: 700;
  line-height: 1;
  text-shadow: 0 0 1px rgba(23, 151, 183, 0.6);
  transform: rotate(-8deg);
}

#outer #main li.comment .actions label {
  display: inline-flex;
  align-items: center;
}

#outer #main li.comment .actions label input[type="checkbox"] {
  margin-right: 0.5em !important;
}

#outer #main li.comment .frozen,
#outer #main li.comment .unreviewed {
  color: #3f6475;
  font-style: italic;
}

#outer #main form.inbox li.comment,
#outer #main ul.abbreviated li.comment,
#outer #main form.inbox li.comment.unread,
#outer #main ul.abbreviated li.comment.unread {
  --fruit: var(--lemon);
  --fruit-r: 50%;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
  --fruit-filter: drop-shadow(0 2.5px 0 #c9a21c) drop-shadow(0.5px 2px 1px rgba(40, 20, 10, 0.45)) drop-shadow(3px 7px 6px rgba(20, 50, 50, 0.3));
  position: relative;
  overflow: visible;
  min-height: 84px;
  margin: 0 0 2.1em !important;
  padding: 1.5em 1.5em 1em 88px !important;
  border: none !important;
  border-radius: 2px;
  background-color: #fffdf6 !important;
  background-image: linear-gradient(318deg, rgba(110, 80, 40, 0.18) 0, rgba(255, 255, 255, 0.6) 12px, rgba(255, 255, 255, 0) 34px),
    linear-gradient(42deg, rgba(110, 80, 40, 0.12) 0, rgba(255, 255, 255, 0.45) 9px, rgba(255, 255, 255, 0) 26px),
    linear-gradient(135deg, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 35%, rgba(120, 90, 40, 0) 75%, rgba(120, 90, 40, 0.07) 100%),
    linear-gradient(71deg, rgba(130, 100, 60, 0) 47%, rgba(130, 100, 60, 0.05) 50%, rgba(130, 100, 60, 0) 53%),
    linear-gradient(-19deg, rgba(130, 100, 60, 0) 47%, rgba(130, 100, 60, 0.04) 50%, rgba(130, 100, 60, 0) 53%),
    linear-gradient(33deg, rgba(255, 255, 255, 0) 46%, rgba(255, 255, 255, 0.4) 50%, rgba(255, 255, 255, 0) 54%),
    radial-gradient(circle at 50% 50%, rgba(120, 90, 50, 0.06) 0, rgba(120, 90, 50, 0) 1.2px) !important;
  background-size: 100% 100%, 100% 100%, 100% 100%, 7px 17px, 23px 9px, 19px 29px, 5px 7px !important;
  background-repeat: no-repeat, no-repeat, no-repeat, repeat, repeat, repeat, repeat !important;
  box-shadow: 0 0 0 0.5px rgba(110, 80, 40, 0.12), 0 1px 1px rgba(60, 40, 20, 0.22), -5px 10px 9px -8px rgba(30, 60, 60, 0.5), 7px 11px 10px -8px rgba(30, 60, 60, 0.55), 2px 10px 16px -9px rgba(30, 60, 60, 0.35) !important;
  transform: rotate(-0.4deg);
}

#outer #main form.inbox li.comment:nth-child(3n+2),
#outer #main ul.abbreviated li.comment:nth-child(3n+2) {
  background-color: #fff6c4 !important;
  transform: rotate(0.5deg);
}

#outer #main form.inbox li.comment:nth-child(3n),
#outer #main ul.abbreviated li.comment:nth-child(3n) {
  background-color: #ffeef3 !important;
  transform: rotate(-0.2deg);
}

#outer #main form.inbox li.comment:has(input:checked) {
  box-shadow: 0 0 0 3px rgba(232, 51, 109, 0.55), 0 1px 1px rgba(60, 40, 20, 0.22), -5px 10px 9px -8px rgba(30, 60, 60, 0.5), 7px 11px 10px -8px rgba(30, 60, 60, 0.55) !important;
}

#outer #main form.inbox li.comment:before,
#outer #main ul.abbreviated li.comment:before {
  content: "";
  position: absolute;
  z-index: 2;
  top: -17px;
  left: 50%;
  width: 36px;
  height: 36px;
  margin-left: -18px;
  border-radius: var(--fruit-r);
  background-image: var(--fruit);
  background-size: var(--fruit-size);
  background-position: var(--fruit-pos);
  background-repeat: no-repeat;
  filter: var(--fruit-filter);
  transform: rotate(-10deg);
}

#outer #main form.inbox li.comment:nth-child(5n+2),
#outer #main ul.abbreviated li.comment:nth-child(5n+2) {
  --fruit: var(--f-melon);
  --fruit-r: 0;
  --fruit-size: 100% 54%;
  --fruit-pos: 0 50%;
  --fruit-filter: drop-shadow(0 2.5px 0 #2f6e2b) drop-shadow(0.5px 2px 1px rgba(40, 20, 10, 0.45)) drop-shadow(3px 7px 6px rgba(20, 50, 50, 0.3));
}

#outer #main form.inbox li.comment:nth-child(5n+3),
#outer #main ul.abbreviated li.comment:nth-child(5n+3) {
  --fruit: var(--f-cherry);
  --fruit-r: 0;
  --fruit-filter: drop-shadow(0 2.5px 0 #6d0619) drop-shadow(0.5px 2px 1px rgba(40, 20, 10, 0.45)) drop-shadow(3px 7px 6px rgba(20, 50, 50, 0.3));
}

#outer #main form.inbox li.comment:nth-child(5n+4),
#outer #main ul.abbreviated li.comment:nth-child(5n+4) {
  --fruit: var(--f-orange);
  --fruit-filter: drop-shadow(0 2.5px 0 #c4621f) drop-shadow(0.5px 2px 1px rgba(40, 20, 10, 0.45)) drop-shadow(3px 7px 6px rgba(20, 50, 50, 0.3));
}

#outer #main form.inbox li.comment:nth-child(5n),
#outer #main ul.abbreviated li.comment:nth-child(5n) {
  --fruit: var(--f-berry);
  --fruit-r: 42% 42% 64% 64%;
  --fruit-filter: drop-shadow(0 2.5px 0 #8e0c24) drop-shadow(0.5px 2px 1px rgba(40, 20, 10, 0.45)) drop-shadow(3px 7px 6px rgba(20, 50, 50, 0.3));
}

#outer #main form.inbox li.comment:nth-child(2n):before,
#outer #main ul.abbreviated li.comment:nth-child(2n):before {
  transform: rotate(7deg);
}

#outer #main form.inbox li.comment.unread:nth-child(n),
#outer #main ul.abbreviated li.comment.unread:nth-child(n) {
  --fruit: radial-gradient(circle closest-side, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 80%, rgba(255, 255, 255, 0.35) 88%, rgba(255, 255, 255, 0) 96%),
    radial-gradient(circle at 42% 38%, #ff6ea3 0, #ff2a74 48%, #d0105a 82%, #a30a47 100%);
  --fruit-r: 50%;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
  --fruit-filter: drop-shadow(0 2.5px 0 #8f0a3f) drop-shadow(0.5px 2px 1px rgba(40, 20, 10, 0.45)) drop-shadow(3px 7px 6px rgba(20, 50, 50, 0.3));
}

#outer #main form.inbox li.comment.unread:before,
#outer #main ul.abbreviated li.comment.unread:before {
  top: -15px;
  width: 30px;
  height: 30px;
  margin-left: -15px;
  transform: none;
}

#outer #main form.inbox li.comment.unread:after,
#outer #main ul.abbreviated li.comment.unread:after {
  content: "new!";
  display: block;
  position: absolute;
  top: -0.6em;
  right: 1em;
  height: auto;
  clear: none;
  visibility: visible;
  padding: 0 0.3em;
  color: #d01f5c;
  font-family: "Bradley Hand", "Segoe Print", "Noteworthy", "Comic Neue", cursive;
  font-size: 1.35em;
  font-weight: 700;
  line-height: 1.2;
  text-shadow: 0 1px 0 #ffffff;
  transform: rotate(8deg);
}

#outer #main form.inbox li.comment h4.heading.byline,
#outer #main ul.abbreviated li.comment h4.heading.byline {
  margin: 0 0 0.45em;
  padding: 0;
  background: transparent;
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 1em;
  font-weight: 700;
  line-height: 1.35;
}

#outer #main form.inbox li.comment h4.heading.byline a,
#outer #main ul.abbreviated li.comment h4.heading.byline a,
#outer #main form.inbox li.comment h4.heading a,
#outer #main ul.abbreviated li.comment h4.heading a {
  color: #0d6f8f;
}

#outer #main form.inbox li.comment .posted.datetime,
#outer #main ul.abbreviated li.comment .posted.datetime {
  display: block;
  margin: 0.25em 0 0;
  color: #3f6475;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.72em;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

#outer #main form.inbox li.comment blockquote.userstuff,
#outer #main ul.abbreviated li.comment blockquote.userstuff {
  margin: 0;
  padding: 0;
  color: #0b3b4f;
  font-size: 1em;
  line-height: 1.6;
}

#outer #main form.inbox li.comment ul.actions,
#outer #main ul.abbreviated li.comment ul.actions {
  position: relative;
  margin: 0.7em 0 0;
  padding: 0;
  text-align: right;
}

#outer #main form.inbox li.comment div.icon,
#outer #main ul.abbreviated li.comment div.icon {
  top: 1.3em;
  left: 18px;
  overflow: visible;
  width: 52px;
  height: 52px;
  border: 3px solid #ffffff;
  border-radius: 6px;
  background: #e7f6fb;
  box-shadow: 0 0 0 0.5px rgba(40, 60, 70, 0.25), 1px 4px 6px -2px rgba(40, 60, 70, 0.45);
  transform: rotate(-3deg);
}

#outer #main form.inbox li.comment .icon img,
#outer #main ul.abbreviated li.comment .icon img,
#outer #main form.inbox li.comment .icon a,
#outer #main ul.abbreviated li.comment .icon a {
  width: 52px;
  height: 52px;
  border-radius: 3px;
}

#outer #main li.comment .icon .visitor,
#outer #main li.comment .icon .anonymous {
  border-radius: 3px;
  background-image: var(--ice);
}

#outer #main .splash > .module:not(.readings) {
  position: relative;
  padding: 1.3em 1.5em 1.2em;
  border-radius: 22px;
  background-color: rgba(244, 252, 255, 0.84);
  background-image: radial-gradient(ellipse 60% 70% at 0 0, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-fine);
  background-size: 100% 100%, var(--dew-fine-size);
  background-position: 0 0, var(--dew-fine-zero);
  background-repeat: no-repeat, var(--dew-fine-rep);
  box-shadow: var(--pane-shadow);
}

#outer #main .splash > .module > .heading,
#outer #main .splash > .module > h3.heading {
  padding-bottom: 0.4em;
  border-bottom: 1.5px solid rgba(255, 255, 255, 0.95);
  box-shadow: 0 1.5px 0 rgba(13, 111, 143, 0.12);
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.5em;
  font-style: italic;
  font-weight: 400;
}

#outer #main .splash .heading span.link a {
  color: #0d6f8f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.5em;
  font-style: normal;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

#outer #main .splash p.note {
  color: #3f6475;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.95em;
}

#outer #main .splash > div.latest.news.module {
  display: block !important;
  max-width: 100%;
}

#outer #main .splash > div.latest.news.module ul.news {
  display: block !important;
  margin: 0;
  padding: 0;
}

#outer #main .splash .news li.post {
  margin: 0;
  padding: 0.8em 0 0.9em;
  border-bottom: 1.5px solid rgba(255, 255, 255, 0.95);
  box-shadow: 0 1.5px 0 rgba(13, 111, 143, 0.1);
}

#outer #main .splash .news li.post:last-child {
  border-bottom: none;
  box-shadow: none;
}

#outer #main .splash .news li.post .header h4.heading {
  margin: 0;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.2em;
  font-style: italic;
  font-weight: 400;
  line-height: 1.25;
}

#outer #main .splash .news li.post .header h4.heading a {
  color: #0b3b4f;
}

#outer #main .splash .news li.post .header h4.heading a:hover {
  color: #c41e5a;
}

#outer #main .splash .news p.meta,
#outer #main .splash .news p.meta span,
#outer #main .splash .news p.meta abbr {
  color: #3f6475;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
}

#outer #main .splash .news p.meta {
  margin: 0.3em 0 0.4em;
  padding: 0;
  font-size: 0.78em;
  font-weight: 600;
  letter-spacing: 0.03em;
}

#outer #main .splash .news p.meta span + span {
  margin-left: 0.8em;
}

#outer #main .splash .news blockquote.userstuff {
  margin: 0;
  padding: 0;
  border: none;
  background: transparent;
  font-size: 0.95em;
  line-height: 1.6;
}

#outer #main .splash .news blockquote.userstuff p {
  margin: 0;
}

#outer #main .splash .news p.jump {
  margin: 0.4em 0 0;
  text-align: right;
}

#outer #main .splash .news p.jump a {
  color: #c41e5a;
  font-weight: 700;
}

#outer #main .splash > .favorite.module {
  padding: 1.3em 2.9em 1em 1.6em;
  border-radius: 16px;
  background-color: #c6ebe2;
  background-image: var(--handle), var(--enamel);
  background-size: var(--handle-size), var(--enamel-size);
  background-position: var(--handle-pos), var(--enamel-pos);
  background-repeat: var(--handle-rep), var(--enamel-rep);
  box-shadow: var(--enamel-edge);
}

#outer #main .splash > .favorite.module > h3.heading {
  border-bottom: none;
  box-shadow: none;
}

#outer #main .splash .favorite li {
  margin: 0 0.8em 0.9em 0;
}

#outer #main .splash .favorite li a.tag,
#outer #main .splash .favorite li a.tag:link,
#outer #main .splash .favorite li a.tag:visited {
  --mag: #ffe27a;
  --mag-edge: #c99f22;
  --fruit: var(--lemon);
  --fruit-r: 50%;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
  display: inline-block;
  position: relative;
  padding: 0.5em 1em 0.5em 2.5em;
  border-radius: 999px;
  background-color: var(--mag);
  background-image: radial-gradient(ellipse 34% 26% at 34% 16%, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0.4) 20%, rgba(255, 255, 255, 0) 48%, rgba(90, 40, 0, 0) 62%, rgba(90, 40, 0, 0.12) 100%);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.9), inset 0 -2px 3px rgba(90, 40, 0, 0.14), 0 3px 0 var(--mag-edge), 0.5px 3.5px 0 rgba(60, 30, 10, 0.25);
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.92em;
  font-weight: 700;
  text-shadow: 0 1px 0 rgba(255, 255, 255, 0.45);
  filter: drop-shadow(0.5px 2px 1px rgba(16, 56, 50, 0.42)) drop-shadow(3px 7px 6px rgba(16, 56, 50, 0.24));
  transform: rotate(-1.5deg);
  transition: transform 0.25s ease-out, filter 0.25s ease-out;
}

#outer #main .splash .favorite li a.tag:before {
  content: "";
  position: absolute;
  top: 50%;
  left: 0.4em;
  width: 1.7em;
  height: 1.7em;
  margin-top: -0.88em;
  border-radius: var(--fruit-r);
  background-image: var(--fruit);
  background-size: var(--fruit-size);
  background-position: var(--fruit-pos);
  background-repeat: no-repeat;
  filter: drop-shadow(0 1.5px 0 rgba(90, 40, 20, 0.35)) drop-shadow(0.5px 1px 1px rgba(60, 20, 10, 0.3));
}

#outer #main .splash .favorite li:nth-child(5n+2) a.tag {
  --mag: #ffb3c2;
  --mag-edge: #cf6f82;
  --fruit: var(--f-melon);
  --fruit-r: 0;
  --fruit-size: 100% 54%;
  --fruit-pos: 0 72%;
  transform: rotate(1.2deg);
}

#outer #main .splash .favorite li:nth-child(5n+3) a.tag {
  --mag: #d2f2c0;
  --mag-edge: #78ad5c;
  --fruit: var(--f-lime);
  transform: rotate(-0.6deg);
}

#outer #main .splash .favorite li:nth-child(5n+4) a.tag {
  --mag: #ffc68f;
  --mag-edge: #cf8236;
  --fruit: var(--f-orange);
  transform: rotate(2deg);
}

#outer #main .splash .favorite li:nth-child(5n) a.tag {
  --mag: #ff9e9e;
  --mag-edge: #c4545b;
  --fruit: var(--f-berry);
  --fruit-r: 42% 42% 64% 64%;
  transform: rotate(-2deg);
}

#outer #main .splash .favorite li:nth-child(7n) a.tag {
  --mag: #fff2d6;
  --mag-edge: #c9ad7c;
  --fruit: var(--f-cherry);
  --fruit-r: 0;
  --fruit-size: 100% 100%;
  --fruit-pos: 0 0;
}

#outer #main .splash .favorite li a.tag:hover,
#outer #main .splash .favorite li a.tag:focus {
  color: #0b3b4f;
  filter: drop-shadow(1px 4px 2px rgba(16, 56, 50, 0.3)) drop-shadow(5px 13px 9px rgba(16, 56, 50, 0.26));
  transform: rotate(0deg) translate(0, -3px);
}

#outer #main .splash > .latest.messages.module {
  padding-left: 2.9em;
  padding-right: 1.5em;
  border-radius: 16px;
  background-color: #c6ebe2;
  background-image: var(--handle), var(--enamel);
  background-size: var(--handle-size), var(--enamel-size);
  background-position: left 9px top 20%, left 9px top 20%, left 9px top 20%, left 9px bottom 20%, left 9px bottom 20%, left 9px bottom 20%, left 13.5px top 50%, left 13.5px top 50%, left 3px top 21.5%, left 3px bottom 18.5%, left 2px top 54%, var(--enamel-pos);
  background-repeat: var(--handle-rep), var(--enamel-rep);
  box-shadow: var(--enamel-edge);
}

#outer #main ul.abbreviated.comment {
  margin-top: 1.6em;
}

#outer #main ul.abbreviated.comment li.comment {
  margin: 0 0 1.8em !important;
}

#outer #main .splash > div.readings.module {
  position: relative;
  z-index: 0;
  margin: 2.8em 0 2.4em;
  padding: 3.2em 3% 0.8em;
  border: 16px solid #f6fafa;
  border-radius: 10px;
  background-color: rgba(255, 244, 214, 0.35);
  background-image: radial-gradient(circle at 92% 0, rgba(255, 255, 255, 0.85) 0, rgba(255, 252, 226, 0.5) 60px, rgba(255, 240, 170, 0) 220px),
    linear-gradient(180deg, rgba(255, 255, 255, 0.4) 0, rgba(255, 255, 255, 0) 30%);
  box-shadow: inset 0 0 0 1px rgba(200, 214, 218, 0.9), inset 0 6px 12px -4px rgba(80, 60, 50, 0.3), 0 0 0 1px rgba(200, 214, 218, 0.8), 0 3px 0 #dfe8ea, 0 18px 34px -14px rgba(150, 50, 40, 0.45);
}

#outer #main .splash > div.readings.module > h3.heading {
  position: absolute;
  z-index: 3;
  top: -1.9em;
  left: 1em;
  display: block;
  margin: 0;
  padding: 0.55em 4.4em 0.6em 1em;
  border: none;
  border-radius: 2px;
  background-color: #fffaf0;
  background-image: radial-gradient(circle 1.6em at right 1.6em top 50%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 70%, rgba(232, 51, 109, 0.35) 72%, rgba(232, 51, 109, 0) 76%),
    repeating-linear-gradient(90deg, #ff9c63 0, #ff9c63 5px, #fff 5px, #fff 7px, #2fb8cf 7px, #2fb8cf 12px, #fff 12px, #fff 14px),
    linear-gradient(#ffd36b, #ffd36b);
  background-size: 100% 100%, 100% 5px, 2.6em 2em;
  background-position: 0 0, 0 0, right 0.6em top 50%;
  background-repeat: no-repeat;
  box-shadow: 0 1px 1px rgba(80, 60, 40, 0.25), 2px 8px 12px -4px rgba(80, 40, 30, 0.4);
  color: #0b3b4f;
  font-size: 1.35em;
  transform: rotate(-2.5deg);
}

#outer #main .splash > div.readings.module > h3.heading span.link {
  display: block;
  float: none;
  margin-top: 0.1em;
  line-height: 1.2;
}

#outer #main .splash > .readings p.note {
  margin: 0.4em 0 0;
  color: #0b3b4f;
  text-shadow: 0 0 6px rgba(255, 255, 255, 0.9);
}

#outer #main .splash .browse li a {
  padding: 0.4em 0.2em;
  border-bottom: 1.5px solid rgba(255, 255, 255, 0.95);
  color: #0d6f8f;
  font-weight: 600;
}

#outer #main .splash .browse li a:before {
  content: "\2022";
  margin-right: 0.5em;
  color: #d01f5c;
}

#outer #main .splash .browse li a:hover {
  color: #c41e5a;
}

#outer #main.stats-index > ul.navigation.actions,
#outer #main.stats-index > div.module.actions,
#outer #main.stats-index > ol.year.actions {
  display: block !important;
  float: none;
  margin: 0.8em 0 0;
  text-align: center;
}

#outer #main.stats-index > h3.heading {
  display: block !important;
  margin: 1.4em 0 0;
  text-align: center;
}

#outer #main.stats-index > h3.landmark.heading {
  display: none !important;
}

#outer #main.stats-index > div.module.actions ul {
  display: block;
  float: none;
  margin: 0.4em 0 0;
  text-align: center;
}

#outer #main.stats-index ol.year.actions li,
#outer #main.stats-index > div.module.actions li {
  display: inline-block;
  float: none;
}

#outer #main.stats-index > div.module.actions h4.heading {
  display: inline;
  margin: 0 0.5em 0 0;
  color: #3f6475;
  font-size: 0.78em;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

#outer #main.stats-index ol.year.actions li {
  margin: 0.3em 0.25em;
  vertical-align: middle;
}

#outer #main.stats-index ol.year.actions a,
#outer #main.stats-index ol.year.actions span.current {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
  margin: 0;
  border-radius: 50%;
  background-color: #fffaf0;
  background-image: radial-gradient(circle closest-side at 50% 50%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 80%, rgba(232, 51, 109, 0.7) 81%, rgba(232, 51, 109, 0.7) 84%, rgba(255, 255, 255, 0) 85%),
    repeating-radial-gradient(circle at 50% 50%, rgba(160, 120, 80, 0.05) 0, rgba(160, 120, 80, 0.05) 1px, rgba(255, 255, 255, 0) 1px, rgba(255, 255, 255, 0) 3px);
  box-shadow: 0 2px 0 #e9dcc4, 0 6px 10px -4px rgba(120, 60, 30, 0.45);
  color: #b3134f;
  text-align: center;
  white-space: normal;
}

#outer #main.stats-index ol.year.actions a:hover,
#outer #main.stats-index ol.year.actions a:focus {
  background-color: #fff3b0;
}

#outer #main.stats-index ol.year.actions span.current {
  background-color: #ffe4ec;
  background-image: radial-gradient(circle closest-side at 52% 48%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 52%, rgba(13, 111, 143, 0.28) 56%, rgba(255, 255, 255, 0.6) 60%, rgba(255, 255, 255, 0) 64%),
    radial-gradient(circle closest-side at 50% 50%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 80%, rgba(232, 51, 109, 0.85) 81%, rgba(232, 51, 109, 0.85) 86%, rgba(255, 255, 255, 0) 87%);
  color: #0b3b4f;
}

#outer #main.stats-index dl.statistics,
#outer #main.stats-index dl.statistics.meta {
  display: flex !important;
  flex-wrap: wrap;
  justify-content: center;
  align-items: flex-start;
  position: relative;
  z-index: 0;
  background-position: 0 0, var(--dew-fine-zero);
}

#outer #main.stats-index dl.statistics dt {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px);
}

#outer #main.stats-index dl.statistics dd {
  padding: 0 !important;
  border: none !important;
}

#outer #main.stats-index dl.statistics dd:after {
  display: block;
  top: 100%;
  left: -14px;
  right: -14px;
  height: auto;
  clear: none;
  visibility: visible;
  font-style: normal;
  text-align: center;
  text-transform: uppercase;
}

#outer #main.stats-index dl.statistics dd.user.subscriptions:after {
  content: "User subscriptions";
}

#outer #main.stats-index dl.statistics dd.kudos:after {
  content: "Kudos";
}

#outer #main.stats-index dl.statistics dd.comment:after {
  content: "Comment threads";
}

#outer #main.stats-index dl.statistics dd.bookmarks:after {
  content: "Bookmarks";
}

#outer #main.stats-index dl.statistics dd.subscriptions:not(.user):after {
  content: "Subscriptions";
}

#outer #main.stats-index dl.statistics dd.words:after {
  content: "Words";
}

#outer #main.stats-index dl.statistics dd.hits:after {
  content: "Hits";
}

#outer #main.stats-index .statistics.index li.listbox,
#outer #main.stats-index ul.statistics > li {
  margin: 2em 0 1em;
  padding: 1.1em 1.2em 0.6em !important;
  border-radius: 24px;
  background-color: rgba(244, 252, 255, 0.78);
  background-image: radial-gradient(ellipse 60% 80% at 0 0, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0) 100%) !important;
  box-shadow: var(--pane-shadow) !important;
}

#outer #main.stats-index .listbox > ul.index,
#outer #main.stats-index ul.statistics .listbox > ul.index:not(:has(> li.blurb)) {
  display: flex !important;
  flex-wrap: wrap;
  margin: 0 -8px !important;
  padding: 0 !important;
  border-radius: 0;
  background: none !important;
  box-shadow: none !important;
}

#outer #main.stats-index .index ul.index > li {
  position: relative;
  flex: 1 1 200px;
  box-sizing: border-box;
  max-width: 280px;
  margin: 8px 8px 16px !important;
  padding: 1em 1.1em 1em !important;
  border: none !important;
  border-radius: 8px 8px 26px 26px;
  background-color: rgba(255, 255, 255, 0.45);
  background-image: var(--fizz),
    linear-gradient(90deg, rgba(255, 255, 255, 0.85) 0, rgba(255, 255, 255, 0) 8%, rgba(255, 255, 255, 0) 88%, rgba(255, 255, 255, 0.6) 100%),
    linear-gradient(180deg, rgba(255, 210, 225, 0) 0, rgba(255, 210, 225, 0) 44%, rgba(255, 255, 255, 0.95) 44.5%, rgba(255, 196, 216, 0.85) 46%, rgba(255, 150, 186, 0.75) 100%) !important;
  background-size: var(--fizz-size), 100% 100%, 100% 100% !important;
  background-position: var(--fizz-up), 0 0, 0 0 !important;
  background-repeat: var(--fizz-rep), no-repeat, no-repeat !important;
  box-shadow: inset 0 0 0 1.5px rgba(255, 255, 255, 0.9), inset 4px 0 8px -3px rgba(255, 255, 255, 0.7), inset -5px 0 9px -4px rgba(13, 90, 120, 0.2), 0 0 0 0.5px rgba(13, 90, 120, 0.2), 0 14px 22px -12px rgba(150, 40, 60, 0.45) !important;
}

#outer #main.stats-index .index ul.index > li > dl > dt {
  margin: 0;
  min-height: 3.2em;
  line-height: 1.2;
}

#outer #main.stats-index .index ul.index > li > dl > dt a {
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.2em;
  font-style: italic;
}

#outer #main.stats-index .index ul.index > li > dl > dt a:hover {
  color: #c41e5a;
}

#outer #main.stats-index .index ul.index > li > dl > dt .words,
#outer #main.stats-index .index ul.index > li > dl > dt .fandom {
  display: block;
  margin-top: 0.2em;
  color: #3f6475;
  font-size: 0.8em;
}

#outer #main.stats-index .index ul.index dl.stats {
  display: grid !important;
  grid-template-columns: 1fr auto;
  align-items: baseline;
  margin-top: 0.6em !important;
  padding-top: 0.3em !important;
}

#outer #main.stats-index .index ul.index dl.stats dt {
  color: #6a1238;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 0.08em;
  line-height: 2.1;
  text-transform: uppercase;
}

#outer #main.stats-index .index ul.index dl.stats dd {
  margin: 0;
  color: #0b3b4f;
  font-weight: 800;
  line-height: 1.75;
  text-align: right;
}

#outer #main.subscriptions-index dl.subscription.index {
  box-sizing: border-box;
  padding: 0.5em 1.5em;
  border-radius: 22px;
  background-color: rgba(244, 252, 255, 0.84);
  background-image: radial-gradient(ellipse 60% 80% at 0 0, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-fine);
  background-size: 100% 100%, var(--dew-fine-size);
  background-position: 0 0, var(--dew-fine-zero);
  background-repeat: no-repeat, var(--dew-fine-rep);
  box-shadow: var(--pane-shadow);
}

#outer #main.subscriptions-index dl.subscription.index dt,
#outer #main.subscriptions-index dl.subscription.index dd {
  border-bottom: 1.5px solid rgba(255, 255, 255, 0.95);
  box-shadow: 0 1.5px 0 rgba(13, 111, 143, 0.1);
}

#outer #main.subscriptions-index dl.subscription.index dt {
  color: #3f6475;
}

#outer #main.subscriptions-index dl.subscription.index dt:last-of-type,
#outer #main.subscriptions-index dl.subscription.index dd:last-of-type {
  border-bottom: none;
  box-shadow: none;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.25em;
  font-style: italic;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #0d6f8f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 1em;
  font-style: normal;
  font-weight: 700;
}

#outer #main.works-navigate ol.chapter.index {
  box-sizing: border-box;
  padding: 0.6em 1.6em;
  border-radius: 22px;
  background-color: rgba(244, 252, 255, 0.84);
  background-image: radial-gradient(ellipse 60% 80% at 0 0, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-fine);
  background-size: 100% 100%, var(--dew-fine-size);
  background-position: 0 0, var(--dew-fine-zero);
  background-repeat: no-repeat, var(--dew-fine-rep);
  box-shadow: var(--pane-shadow);
}

#outer #main.works-navigate ol.chapter.index li {
  border-bottom: 1.5px solid rgba(255, 255, 255, 0.95);
  box-shadow: 0 1.5px 0 rgba(13, 111, 143, 0.1);
}

#outer #main.works-navigate ol.chapter.index li:last-child {
  border-bottom: none;
  box-shadow: none;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #0b3b4f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.3em;
  font-style: italic;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #c41e5a;
}

#outer #main.works-navigate ol.chapter.index li .datetime {
  margin-left: 0.4em;
  color: #3f6475;
  font-family: "Bradley Hand", "Segoe Print", "Noteworthy", "Comic Neue", cursive;
  font-size: 0.95em;
  font-weight: 600;
}

#outer #main .index .heading .datetime {
  color: #3f6475;
}

#outer #main ul.tags.cloud {
  margin: 1.6em auto 2.4em;
  padding: 1.6em 1.4em 2em !important;
  border-radius: 14px 14px 40px 40px;
  background-color: rgba(255, 196, 216, 0.55);
  background-image: var(--fizz),
    linear-gradient(90deg, rgba(180, 20, 80, 0.12) 0, rgba(255, 255, 255, 0.45) 4%, rgba(255, 255, 255, 0) 12%, rgba(255, 255, 255, 0) 88%, rgba(180, 20, 80, 0.14) 100%),
    linear-gradient(180deg, rgba(255, 236, 242, 0.92) 0, rgba(255, 186, 210, 0.8) 100%);
  background-size: var(--fizz-size), 100% 100%, 100% 100%;
  background-position: var(--fizz-up), 0 0, 0 0;
  background-repeat: var(--fizz-rep), no-repeat, no-repeat;
  box-shadow: inset 0 0 0 1.5px rgba(255, 255, 255, 0.85), inset 0 10px 18px -10px rgba(255, 255, 255, 0.9), 0 22px 40px -16px rgba(150, 40, 60, 0.5);
  line-height: 2.6;
}

#outer #main ul.tags.cloud li {
  display: inline-block;
  margin: 0.15em 0.2em;
  vertical-align: middle;
}

#outer #main ul.tags.cloud a,
#outer #main .tag.cloud a,
#outer #main ul.tags.cloud a.tag {
  display: inline-block;
  position: relative;
  padding: 0.25em 0.7em 0.3em;
  border-radius: 999px;
  background-color: rgba(255, 255, 255, 0.35);
  background-image: radial-gradient(ellipse 30% 26% at 26% 24%, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 50% 50% at 50% 50%, rgba(255, 255, 255, 0) 70%, rgba(255, 255, 255, 0.85) 100%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.95), inset -2px -3px 5px rgba(180, 30, 90, 0.12), 0 3px 6px -3px rgba(150, 30, 70, 0.35);
  color: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-weight: 600;
  line-height: 1.2;
  transition: transform 0.4s ease-out, background-color 0.3s ease-out;
}

#outer #main ul.tags.cloud a.cloud1 {
  font-size: 0.72em;
}

#outer #main ul.tags.cloud a.cloud2 {
  font-size: 0.8em;
}

#outer #main ul.tags.cloud a.cloud3 {
  font-size: 0.9em;
}

#outer #main ul.tags.cloud a.cloud4 {
  font-size: 1em;
}

#outer #main ul.tags.cloud a.cloud5 {
  font-size: 1.12em;
}

#outer #main ul.tags.cloud a.cloud6 {
  padding: 0.3em 0.85em 0.35em;
  font-size: 1.3em;
}

#outer #main ul.tags.cloud a.cloud7 {
  padding: 0.35em 0.95em 0.4em;
  font-size: 1.5em;
  font-weight: 700;
}

#outer #main ul.tags.cloud a.cloud8 {
  padding: 0.35em 1em 0.42em;
  font-size: 1.72em;
  font-weight: 700;
}

#outer #main ul.tags.cloud li:nth-child(3n+1) a {
  top: -0.25em;
}

#outer #main ul.tags.cloud li:nth-child(4n+2) a {
  top: 0.2em;
}

#outer #main ul.tags.cloud a:hover,
#outer #main ul.tags.cloud a:focus {
  background-color: rgba(255, 225, 77, 0.85);
  color: #0b3b4f;
  transform: translate(0, -5px);
}

#outer #main dl.meta:not(.work) {
  box-sizing: border-box;
  padding: 1.1em 1.6em 1em;
  border-radius: 22px;
  background-color: rgba(244, 252, 255, 0.84);
  background-image: radial-gradient(ellipse 60% 70% at 0 0, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-big),
    var(--dew-fine);
  background-size: 100% 100%, var(--dew-big-size), var(--dew-fine-size);
  background-position: 0 0, var(--dew-big-zero), var(--dew-fine-zero);
  background-repeat: no-repeat, var(--dew-big-rep), var(--dew-fine-rep);
  box-shadow: var(--pane-shadow);
}

#outer #main dl.meta:not(.work) > dt {
  color: #b3134f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.74em;
  font-weight: 700;
  letter-spacing: 0.12em;
  line-height: 2.2;
  text-transform: uppercase;
}

#outer #main dl.meta:not(.work) > dd {
  color: #0b3b4f;
}

#outer #main dl.meta:not(.work) a {
  color: #0d6f8f;
  font-weight: 600;
}

#outer #main .news.admin .news.module {
  display: flow-root;
  position: relative;
  max-width: 46em;
  margin: 0 auto 2.4em;
  padding: 1.5em 1.8em 1.2em;
  border-radius: 24px;
  background-color: rgba(244, 252, 255, 0.86);
  background-image: radial-gradient(ellipse 60% 70% at 0 0, rgba(255, 255, 255, 0.6) 0, rgba(255, 255, 255, 0) 100%),
    var(--dew-fine);
  background-size: 100% 100%, var(--dew-fine-size);
  background-position: 0 0, var(--dew-fine-zero);
  background-repeat: no-repeat, var(--dew-fine-rep);
  box-shadow: var(--pane-shadow);
}

#outer #main .news.admin .news.module .header h3.heading {
  margin: 0 0 0.4em;
  padding: 0 0 0.4em;
  border-bottom: 1.5px solid rgba(255, 255, 255, 0.95);
  box-shadow: 0 1.5px 0 rgba(13, 111, 143, 0.12);
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.55em;
  font-style: italic;
  font-weight: 400;
  line-height: 1.25;
  text-align: left;
}

#outer #main .news.admin .news.module .header h3.heading a {
  color: #0b3b4f;
}

#outer #main .news.admin .news.module .header h3.heading a:hover,
#outer #main .news.admin .news.module .header h3.heading a:focus {
  color: #c41e5a;
}

#outer #main .news.admin .news.module dl.meta {
  display: grid;
  grid-template-columns: auto 1fr;
  align-items: baseline;
  margin: 0;
  padding: 0;
  border-radius: 0;
  background: none;
  box-shadow: none;
}

#outer #main .news.admin .news.module dl.meta > dt,
#outer #main .news.admin .news.module dl.meta > dd {
  display: block;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  border: none;
  line-height: 1.9;
}

#outer #main .news.admin .news.module dl.meta > dt {
  grid-column: 1;
  margin-right: 0.7em;
  font-size: 0.68em;
  text-align: right;
}

#outer #main .news.admin .news.module dl.meta > dd {
  grid-column: 2;
  font-size: 0.9em;
}

#outer #main .news.admin .news.module dl.meta ul,
#outer #main .news.admin .news.module dl.meta li {
  display: inline;
}

#outer #main .news.admin .news.module .userstuff,
#outer #main .news.admin .news.module .userstuff p,
#outer #main .news.admin .news.module .userstuff li {
  color: #0b3b4f;
  line-height: 1.65;
}

#outer #main .news.admin .news.module .userstuff > :first-child {
  margin-top: 0.7em;
}

#outer #main .news.admin .news.module .userstuff h3,
#outer #main .news.admin .news.module .userstuff h4 {
  border-bottom: none;
  color: #c41e5a;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-style: italic;
  font-weight: 400;
}

#outer #main .news.admin .news.module .userstuff a {
  color: #0d6f8f;
  font-weight: 600;
  text-decoration: underline;
}

#outer #main .news.admin .news.module ul.actions {
  margin: 0.6em 0 0;
  text-align: right;
}

#outer #main .news.admin .primary.header {
  margin-bottom: 1.6em;
  text-align: center;
}

#outer #main .news.admin .primary.header ul.navigation.actions {
  float: none;
  display: block;
  text-align: center;
}

#outer #main .news.admin .primary.header ul.navigation.actions li {
  display: inline-block;
  vertical-align: middle;
}

#outer #main .news.admin .primary.header form p {
  display: inline-block;
  margin: 0;
}

#outer #main .news.admin .primary.header form label {
  display: inline;
  margin: 0 0.4em 0 0.8em;
  padding: 0;
  border: none;
  border-radius: 0;
  background: none;
  box-shadow: none;
  transform: none;
  color: #8a1342;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.78em;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

#outer #main .news.admin .primary.header form select {
  width: auto;
  min-width: 8em;
}

#outer #main .news.admin hr.clear {
  visibility: hidden;
}

#modal-bg {
  background: rgba(11, 59, 79, 0.5);
}

#modal {
  border: none;
  border-radius: 24px;
  background-color: rgba(248, 253, 255, 0.98);
  background-image: radial-gradient(ellipse 70% 50% at 0 0, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%),
    linear-gradient(180deg, rgba(255, 255, 255, 0) 70%, rgba(214, 238, 246, 0.5) 100%);
  box-shadow: inset 0 0 0 1.5px #ffffff, 0 30px 60px -20px rgba(10, 40, 60, 0.6), 0 4px 12px rgba(10, 40, 60, 0.2);
  color: #0b3b4f;
}

#modal .content {
  border-bottom: 1.5px solid rgba(13, 111, 143, 0.14);
  background: transparent;
  color: #0b3b4f;
}

#modal .content h4,
#modal .content > .heading:first-child {
  color: #c41e5a;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.5em;
  font-style: italic;
  font-weight: 400;
}

#modal:before {
  content: "";
  position: absolute;
  z-index: 2;
  top: -18px;
  right: 34px;
  width: 64px;
  height: 32px;
  border-radius: 32px 32px 0 0;
  background-image: radial-gradient(circle at 50% 100%, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 24px, #fff7cc 25px, #fff7cc 27px, #ffd23f 27.5px, #f2b300 31px, rgba(242, 179, 0, 0) 32px),
    radial-gradient(circle at 50% 100%, #fffbe8 0, #fffbe8 3px, rgba(255, 251, 232, 0) 4px),
    repeating-conic-gradient(from -90deg at 50% 100%, #ffe46b 0, #ffe46b 27deg, #fff9dc 27deg, #fff9dc 30deg);
  box-shadow: 1px -2px 4px rgba(160, 90, 0, 0.25);
  transform: rotate(-8deg);
}

#modal .footer {
  color: #3f6475;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 0.85em;
}

#modal a.modal-closer,
#modal .action.modal-closer {
  border: none;
  border-radius: 999px;
  background-color: #ffe14d;
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.7) 0, rgba(255, 255, 255, 0) 55%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.8), 0 6px 12px -5px rgba(170, 90, 0, 0.5);
  color: #0b3b4f;
}

#modal a.modal-closer:hover,
#modal .action.modal-closer:hover {
  background-color: #fff07a;
}

#header #greeting .user > li > a,
#header #login p.user a {
  box-sizing: border-box;
  height: 1.77em;
  line-height: 1.77em;
}

#header #login p.user a {
  display: inline-block;
}

#header #small_login input[type="submit"] {
  padding: 0.45em 1.2em 0.42em;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.1em;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0.01em;
  line-height: 1.2;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions button,
#outer #main .actions input[type="submit"],
#outer #main .action,
#outer #main button,
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .actions label,
#outer #main .button,
#outer #main .actions span.current,
#outer #main .actions .current {
  padding: 0.44em 0.95em 0.42em;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1em;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0.01em;
  line-height: 1.2;
  text-transform: none;
}

#outer #main ul.expandable.secondary a,
#outer #main #chapter_index a {
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-style: normal;
  letter-spacing: 0.02em;
  line-height: 1.3;
}

#outer #main .actions a.rss {
  padding: 0.27em 0.75em 0.24em 0.62em;
  font-size: 0.9em;
  letter-spacing: 0.01em;
  text-transform: none;
}

#outer #main .actions a.rss span {
  padding-left: 1.2em;
}

#outer #main ol.pagination a,
#outer #main ol.pagination a:link,
#outer #main ol.pagination a:visited,
#outer #main ol.pagination .current,
#outer #main ol.pagination span.disabled,
#outer #main ol.pagination .gap {
  min-width: 2.02em;
  height: 2.02em;
  padding: 0 0.47em;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.08em;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0.01em;
  line-height: 2.02em;
  white-space: nowrap;
}

#outer #main ol.pagination li.previous a,
#outer #main ol.pagination li.next a,
#outer #main ol.pagination li.previous span,
#outer #main ol.pagination li.next span {
  padding: 0 0.95em;
}

#outer #main ol.pagination .current {
  width: 2.02em;
  padding: 0;
}

#outer #main ol.pagination .gap {
  min-width: 0.93em;
}

#outer #main li.blurb ul.actions a,
#outer #main li.blurb ul.actions input[type="submit"],
#outer #main li.blurb ul.actions button,
#outer #main li.comment ul.actions a,
#outer #main li.comment ul.actions input[type="submit"] {
  font-size: 0.93em;
}

#outer #main #kudo_submit {
  padding: 0.63em 1.5em 0.6em;
  font-size: 1.18em;
}

#outer #main form p.submit input[type="submit"],
#outer #main form .submit.actions input[type="submit"],
#outer #main form p.submit button,
#outer #main form .submit.actions button,
#outer #main form.verbose fieldset ul.actions input[type="submit"],
#outer #main .verbose form fieldset ul.actions input[type="submit"] {
  padding: 0.53em 1.3em 0.5em;
  font-size: 1.08em;
}

#outer #main .filters button.expander,
#outer #main #work-filters button.expander,
#outer #main #bookmark-filters button.expander {
  margin: 0.33em 0 0.11em;
  padding: 0.28em 0.88em 0.28em 1.54em !important;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.26em;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0.01em;
  line-height: 1.2;
}

#outer #main .filters .expander:before {
  left: 0.7em;
}

#outer #main .filters dd.submit input[type="submit"] {
  padding: 0.56em 1em 0.54em;
  font-size: 1.1em;
}

#outer #main form.inbox fieldset.actions a.check_all,
#outer #main form.inbox fieldset.actions a.check_none,
#outer #main form.inbox fieldset.actions input[type="submit"] {
  padding: 0.39em 0.8em 0.37em;
  font-size: 0.97em;
}

#outer #main.stats-index ol.year.actions a,
#outer #main.stats-index ol.year.actions span.current {
  width: 4.12em;
  height: 4.12em;
  padding: 0 0.8em;
  font-size: 1.1em;
  font-weight: 400;
  line-height: 1.1;
}

#modal a.modal-closer,
#modal .action.modal-closer {
  padding: 0.36em 0.92em 0.33em;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.2em;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0.01em;
  line-height: 1.2;
}

#footer {
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 0;
  overflow: hidden;
  margin-top: 3em;
  padding: 236px 2em 4em;
  border: none;
  color: #0b3b4f;
  background-color: #0c5694;
  --wave: transparent 90%, rgba(240, 255, 255, 0.05) 95%, rgba(250, 255, 255, 0.42) 99.2%, transparent;
  --wave-faint: transparent 91%, rgba(250, 255, 255, 0.24) 99.2%, transparent;
  --tile: transparent 72%, rgba(200, 245, 255, 0.03) 88%, rgba(200, 245, 255, 0.07) 100%;
  --grout: #cfdcdc 0 1.5px, transparent 1.5px 12px;
  --bevel: rgba(255, 255, 255, 0.28) 1.5px, transparent 4px 8px, rgba(0, 25, 60, 0.28) 12px;
  background-image: linear-gradient(180deg, transparent 80.5px, rgba(255, 255, 255, 0.85) 81.5px, rgba(225, 250, 255, 0.4) 82.5px, rgba(10, 70, 110, 0.32) 84px, transparent 88px), linear-gradient(180deg, transparent 82px, rgba(150, 228, 238, 0.22) 83px, rgba(110, 212, 230, 0.45) 96px, rgba(105, 208, 228, 0.85) 110px, transparent 170px), linear-gradient(180deg, rgba(3, 28, 50, 0.62) 60px, rgba(3, 28, 50, 0.28) 63px, transparent 70px), radial-gradient(ellipse 34% 26px at 12% 68px, rgba(255, 255, 255, 0.4), transparent), radial-gradient(ellipse 3px 2px at 4px 4px, #fff, rgba(255, 255, 255, 0.6) 45%, transparent), radial-gradient(ellipse 3px 2px at 4px 4px, #fff, rgba(255, 255, 255, 0.6) 45%, transparent), repeating-linear-gradient(180deg, rgba(255, 255, 255, 0.5) 1.5px, transparent 4px 8px, rgba(0, 25, 60, 0.25) 12px), repeating-linear-gradient(90deg, var(--bevel)), repeating-linear-gradient(90deg, var(--bevel)), repeating-linear-gradient(90deg, var(--grout)), repeating-linear-gradient(90deg, var(--grout)), repeating-linear-gradient(180deg, var(--grout)), repeating-linear-gradient(90deg, #2596c8 0 12px, #1569a6 12px 24px, #3aa9d4 24px 36px, #1b7fb6 36px 48px, #48b8dc 48px 60px, #2c8fc4 60px 72px, #0f5d98 72px 84px), repeating-linear-gradient(90deg, #1b7fb6 0 12px, #3aa9d4 12px 24px, #2a9ecf 24px 36px, #1569a6 36px 48px, #5cc4e0 48px 60px), repeating-linear-gradient(90deg, #2c8fc4 0 12px, #48b8dc 12px 24px, #1569a6 24px 36px, #5cc4e0 36px 48px, #0f5d98 48px 60px, #3aa9d4 60px 72px), repeating-linear-gradient(90deg, #3aa9d4 0 12px, #1b7fb6 12px 24px, #2c8fc4 24px 36px, #48b8dc 36px 48px, #1569a6 48px 60px, #2596c8 60px 72px), linear-gradient(180deg, transparent 110px, rgba(220, 240, 255, 0.06) 260px, rgba(220, 240, 255, 0.15) 100%), linear-gradient(180deg, transparent 82px, rgba(255, 190, 150, 0.2) 86px, rgba(255, 196, 160, 0.07) 118px, transparent 165px), repeating-linear-gradient(167deg, transparent 0, rgba(14, 96, 156, 0.1) 13px, transparent 27px 41px), repeating-linear-gradient(8deg, transparent 0, rgba(14, 96, 156, 0.08) 17px, transparent 34px 73px), repeating-linear-gradient(172deg, transparent 0, rgba(255, 255, 255, 0.08) 24px, transparent 48px, rgba(0, 40, 90, 0.08) 72px, transparent 97px), linear-gradient(180deg, transparent 110px, rgba(9, 70, 130, 0.3) 280px, rgba(6, 46, 100, 0.62) 100%), radial-gradient(ellipse 22% 40% at 8% 78%, rgba(8, 60, 115, 0.3), transparent), radial-gradient(ellipse 18% 30% at 88% 42%, rgba(8, 60, 115, 0.26), transparent), radial-gradient(ellipse 32px 9px at 32px 72px, var(--wave)), radial-gradient(ellipse 32px 9px at 96px 0, var(--wave)), radial-gradient(ellipse 10px 26px at 93px 26px, var(--wave)), radial-gradient(ellipse 10px 26px at 0 78px, var(--wave)), radial-gradient(ellipse 23px 7px at 23px 53px, var(--wave-faint)), radial-gradient(ellipse 23px 7px at 69px 0, var(--wave-faint)), radial-gradient(ellipse 8px 17px at 61px 17px, var(--wave-faint)), radial-gradient(ellipse 8px 17px at 0 51px, var(--wave-faint)), radial-gradient(ellipse 23px 4px at 23px 34px, var(--tile)), radial-gradient(ellipse 23px 4px at 69px 0, var(--tile)), radial-gradient(ellipse 4px 20px at 34px 20px, var(--tile)), radial-gradient(ellipse 4px 20px at 0 60px, var(--tile)), linear-gradient(90deg, transparent 36px, rgba(4, 30, 75, 0.34) 50px 60px, transparent 74px), linear-gradient(180deg, transparent 0, rgba(4, 30, 75, 0.34) 9px 17px, transparent 26px), radial-gradient(ellipse 60% 300px at 12% 90px, rgba(200, 252, 255, 0.35), transparent), radial-gradient(ellipse 55% 70% at 100% 100%, rgba(4, 36, 86, 0.32), transparent), linear-gradient(180deg, #8fe0ea 82px, #5fcbe0 130px, #2eaed6 210px, #1688c0 320px, #0e64a5 440px, #0a4c8a 100%);
  background-size: auto, auto, auto, auto, 60px 12px, 84px 12px, 100% 48px, 100% 24px, 100% 24px, 100% 24px, 100% 24px, 100% 48px, 100% 12px, 100% 12px, 100% 12px, 100% 12px, auto, auto, auto, auto, auto, auto, auto, auto, 128px 72px, 128px 72px, 93px 104px, 93px 104px, 92px 53px, 92px 53px, 61px 68px, 61px 68px, 92px 34px, 92px 34px, 34px 80px, 34px 80px, 110px 100%, 110px 26px, auto, auto, auto;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 60px, 36px 72px, 0 60px, 0 60px, 5px 84px, 0 60px, 5px 84px, 0 60px, 0 60px, 0 72px, 5px 84px, 5px 96px, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 17px 23px, 17px 23px, 29px 11px, 29px 11px, 0 6px, 0 6px, 11px 0, 11px 0, 90% 174px, 90% 152px, 0 0, 0 0, 0 0;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, repeat-x, repeat-x, no-repeat, repeat-x, repeat-x, repeat-x, repeat-x, no-repeat, repeat-x, repeat-x, repeat-x, repeat-x, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat;
  transition: background-position 9s ease-in-out;
}

#footer:hover {
  background-position: 0 0, 0 0, 0 0, 0 0, 0 60px, 36px 72px, 0 60px, 0 60px, 5px 84px, 0 60px, 5px 84px, 0 60px, 0 60px, 0 72px, 5px 84px, 5px 96px, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, -30px 22px, -30px 22px, 26px -14px, 26px -14px, 3px 35px, 3px 35px, 47px 2px, 47px 2px, 0 6px, 0 6px, 11px 0, 11px 0, 90% 174px, 90% 152px, 0 0, 0 0, 0 0;
  transition: background-position 6s ease-in-out;
}

#footer:before {
  content: "";
  position: absolute;
  z-index: 1;
  top: 0;
  left: 0;
  right: 0;
  height: 60px;
  background-color: #e6d9c1;
  background-image: radial-gradient(ellipse 2.2px 0.8px at 30% 60%, rgba(110, 85, 55, 0.45), transparent), radial-gradient(ellipse 3.4px 1.2px at 70% 30%, rgba(120, 95, 60, 0.4), rgba(120, 95, 60, 0.28) 50%, rgba(255, 255, 255, 0.3) 75%, transparent), radial-gradient(circle 0.7px at 50% 50%, rgba(255, 255, 255, 0.35), transparent), radial-gradient(circle 2.5px at 13.4% 33px, rgba(140, 100, 52, 0.55), rgba(140, 100, 52, 0.4) 55%, transparent), radial-gradient(circle 1.6px at 15.1% 21px, rgba(140, 100, 52, 0.5), transparent), radial-gradient(circle 2px at 66.3% 38px, rgba(140, 100, 52, 0.5), transparent), radial-gradient(ellipse 3.2% 1.6px at 19.6% 47px, rgba(255, 255, 255, 0.85), transparent), radial-gradient(ellipse 6% 12px at 21% 50px, rgba(150, 108, 56, 0.44), rgba(150, 108, 56, 0.4) 86%, transparent), radial-gradient(ellipse 2.4% 8px at 25.8% 43px, rgba(150, 108, 56, 0.4), rgba(150, 108, 56, 0.36) 84%, transparent), radial-gradient(ellipse 2.4% 1.4px at 73% 50px, rgba(255, 255, 255, 0.7), transparent), radial-gradient(ellipse 4.2% 10px at 73.5% 52px, rgba(150, 108, 56, 0.42), rgba(150, 108, 56, 0.38) 85%, transparent), linear-gradient(180deg, transparent 43px, rgba(255, 253, 246, 0.95) 46.5px, rgba(255, 253, 246, 0.4) 49px, transparent 51px, rgba(80, 60, 36, 0.32) 55px, rgba(58, 42, 24, 0.7) 58.5px, rgba(36, 25, 12, 0.92) 60px), repeating-linear-gradient(90deg, transparent 0 124.5px, rgba(98, 77, 50, 0.6) 125px 126.5px, rgba(255, 251, 240, 0.8) 127px, transparent 128px), linear-gradient(180deg, rgba(110, 88, 60, 0.6) 0, transparent 1.5px, rgba(255, 255, 255, 0.5) 2px, transparent 4px), repeating-linear-gradient(90deg, rgba(150, 115, 70, 0.08) 0 128px, rgba(255, 255, 255, 0.1) 128px 256px, rgba(175, 135, 85, 0.13) 256px 384px, transparent 384px 512px, rgba(130, 100, 60, 0.09) 512px 640px), repeating-linear-gradient(178.6deg, transparent 0, rgba(255, 255, 255, 0.24) 2px, transparent 5px 9px, rgba(160, 125, 80, 0.14) 11px, transparent 14px 21px), radial-gradient(ellipse 30% 26% at 60% 40%, rgba(255, 255, 255, 0.22), transparent), radial-gradient(ellipse 36% 30% at 40% 55%, rgba(175, 135, 85, 0.13), transparent), radial-gradient(ellipse 45% 160% at 6% 0, rgba(255, 253, 244, 0.55), transparent), linear-gradient(180deg, #efe5d2 0, #e8dbc3 40px, #e3d4ba 47px);
  background-size: 37px 19px, 61px 27px, 11px 7px, auto, auto, auto, auto, auto, auto, auto, auto, auto, auto, auto, auto, auto, 211px 43px, 157px 31px, auto, auto;
}

#footer:after {
  content: "";
  position: absolute;
  z-index: 1;
  top: 120px;
  left: 0;
  width: 40%;
  height: 190px;
  --glint: #fff, #fff 20%, rgba(255, 255, 255, 0.45) 38%, transparent;
  background-image: radial-gradient(ellipse 13px 1px at 14% 20%, #fff, transparent), radial-gradient(ellipse 1px 9px at 14% 20%, #fff, transparent), radial-gradient(ellipse 8px 3.4px at 14% 20%, var(--glint)), radial-gradient(ellipse 6px 2.5px at 22% 34%, var(--glint)), radial-gradient(ellipse 9px 3.8px at 9% 44%, var(--glint)), radial-gradient(ellipse 9px 3.8px at 30% 27%, var(--glint)), radial-gradient(ellipse 9px 3.8px at 18% 55%, var(--glint)), radial-gradient(ellipse 6px 2.5px at 6% 30%, var(--glint)), radial-gradient(ellipse 8px 3.4px at 27% 47%, var(--glint)), radial-gradient(ellipse 6px 2.5px at 35% 17%, var(--glint)), radial-gradient(ellipse 34% 40% at 18% 34%, rgba(255, 255, 255, 0.3), transparent);
}

#footer h3.landmark.heading {
  order: 1;
  position: absolute;
  z-index: 1;
  top: 66px;
  left: 31%;
  width: 200px;
  height: 200px;
  margin: 0 0 0 -100px;
  padding: 0;
  border: none;
  opacity: 1;
  color: transparent;
  font-size: 0;
  background-image: radial-gradient(ellipse 57px 55px at 100px 101px, transparent 93%, rgba(255, 255, 255, 0.36) 96.5%, rgba(10, 70, 110, 0.2) 98.5%, transparent),
    radial-gradient(ellipse 66px 63px at 101px 99px, transparent 94%, rgba(255, 255, 255, 0.24) 97%, rgba(10, 70, 110, 0.14) 99%, transparent),
    radial-gradient(ellipse 72px 69px at 99px 100px, transparent 95%, rgba(255, 255, 255, 0.14) 97.5%, rgba(10, 70, 110, 0.09) 99%, transparent),
    radial-gradient(circle at 100px 100px, transparent 49px, rgba(255, 255, 255, 0.5) 50px, rgba(8, 60, 95, 0.3) 51.5px, transparent 56px),
    radial-gradient(circle at 121px 135px, transparent 6px, rgba(4, 36, 68, 0.34) 27px, rgba(4, 36, 68, 0.36) 38px, transparent 64px);
  transform: translate(0, 0) scale(1.16);
  transition: transform 7s ease-out 99999s;
}

#footer:hover h3.landmark.heading {
  transform: translate(150px, 6px) scale(1.16);
  transition: transform 7s ease-out;
}

#footer h3.landmark.heading:before,
#footer h3.landmark.heading:after {
  content: "";
  position: absolute;
  top: 50px;
  left: 50px;
  width: 100px;
  height: 100px;
  border-radius: 50%;
}

#footer h3.landmark.heading:before {
  background-image: radial-gradient(circle 4px at 73px 23px, #fff, #f4f1ec 45%, #cbc6be 80%, rgba(140, 130, 120, 0.7) 92%, transparent),
    radial-gradient(circle 6.5px at 73px 23px, transparent 62%, rgba(255, 236, 242, 0.95) 72%, rgba(190, 70, 110, 0.55) 92%, transparent),
    radial-gradient(circle 8px at 75.5px 26px, rgba(90, 10, 40, 0.5), transparent),
    repeating-conic-gradient(from 8deg at 50% 50%, #f0457d 0 44.4deg, #b02a58 44.6deg 44.8deg, #fdf5f7 45deg 89.4deg, #c9b3bb 89.6deg 89.8deg, #f0457d 90deg);
  transform: rotate(0deg);
  transition: transform 7s ease-out 99999s;
}

#footer:hover h3.landmark.heading:before {
  transform: rotate(75deg);
  transition: transform 7s ease-out;
}

#footer h3.landmark.heading:after {
  background-image: radial-gradient(circle 2px at 57px 58px, rgba(255, 255, 255, 0.85), transparent), radial-gradient(circle 4px at 23px 23px, rgba(255, 255, 255, 0.95), transparent), radial-gradient(ellipse 2.5px 6px at 12.5px 36px, rgba(255, 255, 255, 0.85), transparent), radial-gradient(ellipse 6px 2.5px at 36px 12.5px, rgba(255, 255, 255, 0.85), transparent), radial-gradient(circle at 47px 47px, transparent 35px, rgba(255, 255, 255, 0.5) 36.5px, transparent 38.5px), radial-gradient(circle at 50px 50px, #2b8db6, #38a6ca 13px, #3eaecd 18px, #1b6c95 20.5px, rgba(40, 140, 185, 0.6) 21.5px, rgba(60, 165, 205, 0.38) 23.5px, rgba(255, 255, 255, 0.55) 24.3px, transparent 25.5px), radial-gradient(circle at 47px 47px, rgba(90, 10, 45, 0.6) 20px, transparent 29px), radial-gradient(circle at 46px 46px, transparent 29px, rgba(255, 255, 255, 0.42) 37px, transparent 45px), radial-gradient(circle at 47px 47px, transparent 39px, rgba(100, 15, 50, 0.5) 50px), radial-gradient(circle at 22px 22px, transparent 30px, rgba(80, 10, 40, 0.32) 95px), radial-gradient(circle at 50px 50px, transparent 44.5px, rgba(255, 255, 255, 0.6) 45.5px, rgba(80, 190, 215, 0.42) 46.5px, rgba(30, 140, 190, 0.66) 50px);
}

#footer ul.navigation {
  order: 2;
  position: relative;
  z-index: 2;
  flex: none;
  box-sizing: border-box;
  width: 100%;
  max-width: 64em;
  margin: 0;
  padding: 2em 1.6em 0.9em;
  border-radius: 14px;
  background-color: rgba(239, 249, 251, 0.9);
  background-image: linear-gradient(115deg, transparent 16%, rgba(255, 255, 255, 0.55) 24%, rgba(255, 255, 255, 0.15) 31%, transparent 38%),
    radial-gradient(ellipse 55% 95% at 0 0, rgba(255, 255, 255, 0.8), transparent),
    radial-gradient(circle 0.7px at 50% 50%, rgba(8, 60, 80, 0.05), transparent),
    linear-gradient(180deg, rgba(255, 255, 255, 0.35) 0, rgba(190, 232, 240, 0.3) 100%);
  background-size: auto, auto, 3px 5px, auto;
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.95),
    inset 0 0 0 4px rgba(165, 228, 238, 0.45),
    inset 0 -8px 14px -8px rgba(15, 100, 135, 0.25),
    0 0 0 1px rgba(10, 80, 115, 0.28),
    0 0 0 4px rgba(200, 248, 255, 0.14),
    24px 38px 30px -12px rgba(2, 36, 72, 0.42);
}

#footer .module,
#footer li.module {
  margin: 0 1em 1.2em;
}

#footer h4.heading {
  margin: 0 0 0.55em;
  padding: 0 0 0.35em;
  border-bottom: 1px solid rgba(208, 31, 92, 0.3);
  color: #d01f5c;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.3em;
  font-style: italic;
  font-weight: 400;
}

#footer ul.menu li {
  color: #35606f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 1.02em;
  line-height: 1.65;
}

#footer a {
  color: #0b3b4f !important;
  font-weight: 600;
  text-decoration: none;
}

#footer a:hover,
#footer a:focus {
  color: #d01f5c !important;
  text-decoration: underline;
}

#footer .menu li button {
  display: inline-block !important;
  margin: 0.1em 0 0.45em !important;
  padding: 0.3em 1.1em 0.32em !important;
  line-height: 1.3 !important;
  border-radius: 999px;
  background-color: rgba(255, 255, 255, 0.78);
  background-image: linear-gradient(180deg, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0) 60%);
  box-shadow: inset 0 0 0 1px rgba(255, 255, 255, 0.95), inset 0 -2px 4px rgba(13, 111, 143, 0.18), 0 3px 7px -3px rgba(5, 60, 90, 0.5);
  color: #0b3b4f !important;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 1.15em;
  font-style: italic;
  font-weight: 400;
  text-decoration: none;
}

#footer .menu li button:hover,
#footer .menu li button:focus {
  background-color: #ffe14d;
}

#outer #main li.blurb .header ul.required-tags {
  margin: 0 0.6em 2.45em 0;
}

#outer #main .blurb ul.required-tags li,
#outer #main .blurb ul.required-tags li + li + li,
#outer #main .blurb ul.required-tags li + li + li + li {
  width: 52px;
  margin: 0 2px 0 0;
  padding: 0 0 13px;
}

#outer #main .blurb ul.required-tags li > a > span,
#outer #main .blurb ul.required-tags li:nth-child(2) > a > span,
#outer #main .blurb ul.required-tags li:nth-child(3) > a > span,
#outer #main .blurb ul.required-tags li:nth-child(4) > a > span,
#outer #main .blurb ul.required-tags li > a > span.warning-yes,
#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto,
#outer #main .blurb ul.required-tags li > a > span.iswip {
  width: 36px;
  height: 36px;
  margin: 0 auto;
  border-radius: 0;
  background: none;
  box-shadow: none;
  transform: none;
}

#outer #main .blurb ul.required-tags li > a > span > span.text {
  margin: 5px 0 0;
  transform: none;
}

#outer #main .blurb ul.required-tags li > a > span:before,
#outer #main .blurb ul.required-tags li > a > span:after,
#outer #main .blurb ul.required-tags li > a > span.rating:before,
#outer #main .blurb ul.required-tags li > a > span.warning-no:before,
#outer #main .blurb ul.required-tags li > a > span.warning-no:after,
#outer #main .blurb ul.required-tags li > a > span.warning-yes:before,
#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto:before,
#outer #main .blurb ul.required-tags li > a > span.category:before,
#outer #main .blurb ul.required-tags li > a > span.external-work:before,
#outer #main .blurb ul.required-tags li > a > span.iswip:before,
#outer #main .blurb ul.required-tags li > a > span.complete-no:before {
  content: "";
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  margin: 0;
  border-radius: 0;
  background: none;
  box-shadow: none;
  color: #fff;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 18px;
  font-style: italic;
  font-weight: 700;
  line-height: 36px;
  text-align: center;
  transform: none;
}

#outer #main .blurb ul.required-tags li > a > span.rating,
#outer #main .blurb ul.required-tags li > a > span.rating-mature,
#outer #main .blurb ul.required-tags li > a > span.rating-explicit,
#outer #main .blurb ul.required-tags li > a > span.iswip {
  --drink: #8fd14f;
  --deep: #3f9a2c;
  --fill: 27%;
  --men: 33%;
  --base: 82%;
  width: 30px;
  height: 31px;
  margin: 4px auto 1px;
  border-radius: 2px 2px 7px 7px;
  background: rgba(225,246,252,.3);
  background-image: linear-gradient(90deg, transparent 7%, rgba(255,255,255,.85) 13%, rgba(255,255,255,.2) 21%, transparent 27%, transparent 80%, rgba(255,255,255,.55) 87%, rgba(0,50,70,.15) 93%, transparent 97%),
    radial-gradient(ellipse 22% 13% at 64% 40%, rgba(255,255,255,.75) 0, transparent 100%),
    linear-gradient(180deg, transparent var(--base), rgba(255,255,255,.7) var(--base), rgba(205,238,248,.75) 100%),
    linear-gradient(180deg, transparent var(--fill), rgba(255,255,255,.8) var(--fill), var(--drink) var(--men), var(--deep) var(--base), transparent var(--base));
  box-shadow: inset 1px 0 0 rgba(255,255,255,.95), inset -1px 0 0 rgba(255,255,255,.75), inset 0 -2px 1px rgba(255,255,255,.8), 1px 2px 1px rgba(10,50,70,.28), 5px 7px 7px -3px var(--deep);
}

#outer #main .blurb ul.required-tags li > a > span.rating:after {
  top: -2px;
  height: 5px;
  border-radius: 50%;
  background: rgba(240,252,255,.35);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.95), inset 0 -1px 1px rgba(0,60,80,.25);
}

#outer #main .blurb ul.required-tags li > a > span.rating:before {
  top: 3px;
  color: rgba(255,255,255,.9);
  text-shadow: 0 1px 1px rgba(0,0,0,.2);
}

#outer #main .blurb ul.required-tags li > a > span.rating-teen {
  --drink: #ffe45c;
  --deep: #e9b100;
}

#outer #main .blurb ul.required-tags li > a > span.rating-mature {
  --drink: #ffa340;
  --deep: #dd5a0b;
}

#outer #main .blurb ul.required-tags li > a > span.rating-explicit {
  --drink: #f2384f;
  --deep: #9b0a22;
}

#outer #main .blurb ul.required-tags li > a > span.rating-notrated {
  --drink: rgba(225,244,250,.6);
  --deep: rgba(160,200,215,.6);
}

#outer #main .blurb ul.required-tags li > a > span.rating-general-audience:before {
  content: "G";
}

#outer #main .blurb ul.required-tags li > a > span.rating-teen:before {
  content: "T";
}

#outer #main .blurb ul.required-tags li > a > span.rating-mature:before {
  content: "M";
}

#outer #main .blurb ul.required-tags li > a > span.rating-explicit:before {
  content: "E";
}

#outer #main .blurb ul.required-tags li > a > span.rating-notrated:before {
  content: "NR";
  color: #7d939c;
  font-size: 12px;
  font-style: normal;
  text-shadow: none;
}

#outer #main .blurb ul.required-tags li > a > span.warning-no,
#outer #main .blurb ul.required-tags li > a > span.warning-yes,
#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto {
  width: 36px;
  height: 36px;
  margin: 0 auto;
  background: none;
  transform: none;
}

#outer #main .blurb ul.required-tags li > a > span.warning-no > span.text {
  transform: none;
}

#outer #main .blurb ul.required-tags li > a > span.warning-no {
  background-image: radial-gradient(ellipse 1.2px 0.65px at 50% 50%, #e2f4c8 0, #b7d98f 60%, #fff0 100%),
    radial-gradient(ellipse 1.6px 1.2px at 50% 50%, #7aae4c 0, #4f8231 70%, #fff0 100%),
    linear-gradient(90deg, #4f8632 0, #8cc35d 30%, #a6d778 48%, #5b8f39 52%, #3c6a25 100%);
  background-size: 2.4px 1.3px, 3.2px 2.6px, 2px 19px;
  background-position: 16.8px 30.4px, 16.6px 20.2px, 17px 12.4px;
  background-repeat: no-repeat;
}

#outer #main .blurb ul.required-tags li > a:has(> span.warning-no) {
  position: relative;
}

#outer #main .blurb ul.required-tags li > a > span.warning-no:before {
  top: 8.6px;
  left: 4.1px;
  width: 13.4px;
  height: 13.4px;
  border-top-left-radius: 0;
  border-top-right-radius: 100%;
  border-bottom-right-radius: 30%;
  border-bottom-left-radius: 100%;
  background-color: #4e9c35;
  background-image: linear-gradient(to top right, #fff0 50%, rgba(240,255,220,0.34) 54%, rgba(240,255,220,0.1) 66%, #fff0 80%), linear-gradient(to top right, #fff0 47.6%, rgba(20,62,16,0.42) 48.8%, rgba(206,240,160,0.95) 49.6%, rgba(222,248,180,0.9) 50.4%, #fff0 51.4%), conic-gradient(from -4deg at 9.65px 9.65px, #fff0 0, rgba(18,56,14,0.5) 4deg, rgba(200,240,150,0.32) 7deg, #fff0 10deg, #fff0 270deg, rgba(18,56,14,0.5) 274deg, rgba(200,240,150,0.32) 277deg, #fff0 280deg), conic-gradient(from -4deg at 6.7px 6.7px, #fff0 0, rgba(18,56,14,0.5) 4deg, rgba(200,240,150,0.32) 7deg, #fff0 10deg, #fff0 270deg, rgba(18,56,14,0.5) 274deg, rgba(200,240,150,0.32) 277deg, #fff0 280deg), conic-gradient(from -4deg at 3.75px 3.75px, #fff0 0, rgba(18,56,14,0.5) 4deg, rgba(200,240,150,0.32) 7deg, #fff0 10deg, #fff0 270deg, rgba(18,56,14,0.5) 274deg, rgba(200,240,150,0.32) 277deg, #fff0 280deg), radial-gradient(circle closest-side at 38% 38%, rgba(235,255,210,0.26) 0, #fff0 100%), radial-gradient(circle closest-side at 66% 66%, rgba(12,44,10,0.2) 0, #fff0 100%), linear-gradient(to top right, rgba(10,40,10,0.23) 0, rgba(10,40,10,0.42) 47%, #fff0 50%, rgba(255,255,230,0.1) 53%, #fff0 100%), linear-gradient(to top left, #2c7026 0, #4e9c35 45%, #88ca5b 100%);
  background-size: 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 2.5px 2.5px, 2.5px 2.5px, 100% 100%, 100% 100%;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0.6px 0.6px, 0.6px 0.6px, 0 0, 0 0;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, repeat, repeat, no-repeat, no-repeat;
  box-shadow: inset 0 0 0 0.35px rgba(30,76,22,0.4), inset 0 0 1.4px 0.5px rgba(206,244,160,0.4), -0.13px 2px 1.4px rgba(30,60,16,0.34);
  transform-origin: 100% 100%;
  transform: rotate(20deg) scaleX(1.3) rotate(-45deg);
}

#outer #main .blurb ul.required-tags li > a > span.warning-no:after {
  top: 9.2px;
  left: 19.1px;
  width: 12.8px;
  height: 12.8px;
  border-top-left-radius: 100%;
  border-top-right-radius: 0;
  border-bottom-right-radius: 100%;
  border-bottom-left-radius: 30%;
  background-color: #4e9c35;
  background-image: linear-gradient(to top left, #fff0 50%, rgba(240,255,220,0.34) 54%, rgba(240,255,220,0.1) 66%, #fff0 80%), linear-gradient(to top left, #fff0 47.6%, rgba(20,62,16,0.42) 48.8%, rgba(206,240,160,0.95) 49.6%, rgba(222,248,180,0.9) 50.4%, #fff0 51.4%), conic-gradient(from -4deg at 3.58px 9.22px, #fff0 0, rgba(18,56,14,0.5) 4deg, rgba(200,240,150,0.32) 7deg, #fff0 10deg, #fff0 90deg, rgba(18,56,14,0.5) 94deg, rgba(200,240,150,0.32) 97deg, #fff0 100deg), conic-gradient(from -4deg at 6.4px 6.4px, #fff0 0, rgba(18,56,14,0.5) 4deg, rgba(200,240,150,0.32) 7deg, #fff0 10deg, #fff0 90deg, rgba(18,56,14,0.5) 94deg, rgba(200,240,150,0.32) 97deg, #fff0 100deg), conic-gradient(from -4deg at 9.22px 3.58px, #fff0 0, rgba(18,56,14,0.5) 4deg, rgba(200,240,150,0.32) 7deg, #fff0 10deg, #fff0 90deg, rgba(18,56,14,0.5) 94deg, rgba(200,240,150,0.32) 97deg, #fff0 100deg), radial-gradient(circle closest-side at 38% 38%, rgba(235,255,210,0.26) 0, #fff0 100%), radial-gradient(circle closest-side at 66% 66%, rgba(12,44,10,0.2) 0, #fff0 100%), linear-gradient(to top left, rgba(10,40,10,0.23) 0, rgba(10,40,10,0.42) 47%, #fff0 50%, rgba(255,255,230,0.1) 53%, #fff0 100%), linear-gradient(to top right, #2c7026 0, #4e9c35 45%, #88ca5b 100%);
  background-size: 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 2.5px 2.5px, 2.5px 2.5px, 100% 100%, 100% 100%;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0.6px 0.6px, 0.6px 0.6px, 0 0, 0 0;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, repeat, repeat, no-repeat, no-repeat;
  box-shadow: inset 0 0 0 0.35px rgba(30,76,22,0.4), inset 0 0 1.4px 0.5px rgba(206,244,160,0.4), 1.67px 1.55px 1.4px rgba(30,60,16,0.34);
  transform-origin: 0 100%;
  transform: rotate(-26deg) scaleX(1.3) rotate(45deg);
}

#outer #main .blurb ul.required-tags li > a:has(> span.warning-no):before {
  content: "";
  position: absolute;
  top: 8.2px;
  left: 19.9px;
  width: 6px;
  height: 6px;
  border-top-left-radius: 0;
  border-top-right-radius: 100%;
  border-bottom-right-radius: 30%;
  border-bottom-left-radius: 100%;
  background-color: #5fab3f;
  background-image: linear-gradient(to top right, #fff0 50%, rgba(240,255,220,0.34) 54%, rgba(240,255,220,0.1) 66%, #fff0 80%),
    linear-gradient(to top right, #fff0 47.6%, rgba(20,62,16,0.42) 48.8%, rgba(206,240,160,0.95) 49.6%, rgba(222,248,180,0.9) 50.4%, #fff0 51.4%),
    conic-gradient(from -4deg at 3.84px 3.84px, #fff0 0, rgba(18,56,14,0.5) 4deg, rgba(200,240,150,0.32) 7deg, #fff0 10deg, #fff0 270deg, rgba(18,56,14,0.5) 274deg, rgba(200,240,150,0.32) 277deg, #fff0 280deg),
    conic-gradient(from -4deg at 2.04px 2.04px, #fff0 0, rgba(18,56,14,0.5) 4deg, rgba(200,240,150,0.32) 7deg, #fff0 10deg, #fff0 270deg, rgba(18,56,14,0.5) 274deg, rgba(200,240,150,0.32) 277deg, #fff0 280deg),
    radial-gradient(circle closest-side at 38% 38%, rgba(235,255,210,0.26) 0, #fff0 100%),
    radial-gradient(circle closest-side at 66% 66%, rgba(12,44,10,0.2) 0, #fff0 100%),
    linear-gradient(to top right, rgba(10,40,10,0.18) 0, rgba(10,40,10,0.32) 47%, #fff0 50%, rgba(255,255,230,0.1) 53%, #fff0 100%),
    linear-gradient(to top left, #3a842b 0, #5fab3f 45%, #9ad56c 100%);
  background-size: 100% 100%, 100% 100%, 100% 100%, 100% 100%, 2.5px 2.5px, 2.5px 2.5px, 100% 100%, 100% 100%;
  background-position: 0 0, 0 0, 0 0, 0 0, 0.6px 0.6px, 0.6px 0.6px, 0 0, 0 0;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, repeat, repeat, no-repeat, no-repeat;
  box-shadow: inset 0 0 0 0.35px rgba(30,76,22,0.4), inset 0 0 1.4px 0.5px rgba(206,244,160,0.4), 1.15px 1.33px 1.4px rgba(30,60,16,0.34);
  transform-origin: 100% 100%;
  transform: rotate(58deg) scaleX(1.3) rotate(-45deg);
}

#outer #main .blurb ul.required-tags li > a:has(> span.warning-no):after {
  content: "";
  position: absolute;
  top: 8.6px;
  left: 26.7px;
  width: 5.6px;
  height: 5.6px;
  border-top-left-radius: 100%;
  border-top-right-radius: 0;
  border-bottom-right-radius: 100%;
  border-bottom-left-radius: 30%;
  background-color: #5fab3f;
  background-image: linear-gradient(to top left, #fff0 50%, rgba(240,255,220,0.34) 54%, rgba(240,255,220,0.1) 66%, #fff0 80%),
    linear-gradient(to top left, #fff0 47.6%, rgba(20,62,16,0.42) 48.8%, rgba(206,240,160,0.95) 49.6%, rgba(222,248,180,0.9) 50.4%, #fff0 51.4%),
    conic-gradient(from -4deg at 2.02px 3.58px, #fff0 0, rgba(18,56,14,0.5) 4deg, rgba(200,240,150,0.32) 7deg, #fff0 10deg, #fff0 90deg, rgba(18,56,14,0.5) 94deg, rgba(200,240,150,0.32) 97deg, #fff0 100deg),
    conic-gradient(from -4deg at 3.7px 1.9px, #fff0 0, rgba(18,56,14,0.5) 4deg, rgba(200,240,150,0.32) 7deg, #fff0 10deg, #fff0 90deg, rgba(18,56,14,0.5) 94deg, rgba(200,240,150,0.32) 97deg, #fff0 100deg),
    radial-gradient(circle closest-side at 38% 38%, rgba(235,255,210,0.26) 0, #fff0 100%),
    radial-gradient(circle closest-side at 66% 66%, rgba(12,44,10,0.2) 0, #fff0 100%),
    linear-gradient(to top left, rgba(10,40,10,0.18) 0, rgba(10,40,10,0.32) 47%, #fff0 50%, rgba(255,255,230,0.1) 53%, #fff0 100%),
    linear-gradient(to top right, #3a842b 0, #5fab3f 45%, #9ad56c 100%);
  background-size: 100% 100%, 100% 100%, 100% 100%, 100% 100%, 2.5px 2.5px, 2.5px 2.5px, 100% 100%, 100% 100%;
  background-position: 0 0, 0 0, 0 0, 0 0, 0.6px 0.6px, 0.6px 0.6px, 0 0, 0 0;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, repeat, repeat, no-repeat, no-repeat;
  box-shadow: inset 0 0 0 0.35px rgba(30,76,22,0.4), inset 0 0 1.4px 0.5px rgba(206,244,160,0.4), 0.74px 2.02px 1.4px rgba(30,60,16,0.34);
  transform-origin: 0 100%;
  transform: rotate(-60deg) scaleX(1.3) rotate(45deg);
}

#outer #main .blurb ul.required-tags li > a > span.warning-yes:before {
  top: 15.6px;
  left: 3.1px;
  width: 30.6px;
  height: 8.4px;
  border-top-left-radius: 26.4px 3px;
  border-top-right-radius: 4.2px 4.2px;
  border-bottom-right-radius: 4.2px 4.2px;
  border-bottom-left-radius: 26.4px 5.4px;
  background: none;
  background-image: radial-gradient(ellipse 2.6px 0.45px at 20% 34%, rgba(255,236,230,0.85) 0, #fff0 100%),
    radial-gradient(ellipse 9px 0.75px at 58% 25%, #fff 0, rgba(255,255,255,0.55) 45%, #fff0 100%),
    radial-gradient(ellipse 14px 1.8px at 55% 27%, rgba(255,200,190,0.32) 0, #fff0 100%),
    linear-gradient(180deg, #fff0 64%, rgba(255,120,110,0.38) 84%, #fff0 97%),
    linear-gradient(180deg, #ff6b57 0, #f0262f 24%, #cc0f1d 52%, #980612 80%, #6c0009 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 -1.2px 1.4px rgba(60,0,0,0.45), inset 0 0.8px 0.6px rgba(255,190,180,0.45);
  filter: drop-shadow(-1.26px 2.42px 1.4px rgba(110,10,10,0.38));
  transform-origin: 50% 50%;
  transform: rotate(-56deg);
}

#outer #main .blurb ul.required-tags li > a > span.warning-yes:after {
  top: 12.2px;
  left: 24.3px;
  width: 16.8px;
  height: 12.8px;
  border-radius: 0;
  background-image: radial-gradient(ellipse 1.1px 0.6px at 14.7px 2.9px, #eef8dc 0, #c9e3a4 60%, #fff0 100%),
    linear-gradient(180deg, #2f5e1c 0, #7fb653 30%, #a8d47c 50%, #3f7a26 100%),
    radial-gradient(circle at 0 0, #fff0 2.2px, #2f5e1c 2.4px, #7fb653 3.1px, #a8d47c 3.5px, #3f7a26 4.2px, #fff0 4.5px),
    linear-gradient(90deg, #2f5e1c 0, #7fb653 30%, #a8d47c 52%, #3f7a26 100%),
    radial-gradient(ellipse 2.5px 1.15px at 2.1px 4.9px, #6aa845 0, #5a9a39 50%, rgba(46,96,30,0.9) 80%, #fff0 100%),
    radial-gradient(ellipse 2.7px 1.2px at 1.7px 7.7px, #4f8f33 0, #43832c 50%, rgba(36,80,24,0.9) 80%, #fff0 100%),
    radial-gradient(ellipse 2.5px 1.15px at 2.1px 10.5px, #3e7c2a 0, #346f25 50%, rgba(28,64,20,0.9) 80%, #fff0 100%);
  background-size: 100% 100%, 1.9px 2.2px, 4.6px 4.6px, 2.2px 1.5px, 100% 100%, 100% 100%, 100% 100%;
  background-position: 0 0, 9.6px 6.5px, 11.4px 4.3px, 13.6px 2.9px, 0 0, 0 0, 0 0;
  background-repeat: no-repeat;
  box-shadow: none;
  filter: drop-shadow(-0.6px 1.25px 0.7px rgba(40,50,10,0.4));
  transform-origin: -5.9px 7.6px;
  transform: rotate(-56deg);
}

#outer #main .blurb ul.required-tags li > a > span.warning-yes > span.text:after {
  content: "";
  position: absolute;
  top: -25.7px;
  left: 38.5px;
  width: 7.6px;
  height: 9px;
  border-top-left-radius: 1.6px 2px;
  border-top-right-radius: 4.5px 4.5px;
  border-bottom-right-radius: 4.5px 4.5px;
  border-bottom-left-radius: 1.6px 2px;
  background-image: radial-gradient(ellipse 2.4px 0.6px at 58% 22%, rgba(240,255,220,0.85) 0, #fff0 100%),
    linear-gradient(90deg, rgba(18,46,10,0.5) 0, #fff0 1.4px),
    linear-gradient(180deg, #93cb64 0, #63a33e 28%, #43832c 60%, #2a5c1d 88%, #1f4816 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 -0.8px 1px rgba(10,30,6,0.4);
  transform-origin: -8.1px 4.5px;
  transform: rotate(-56deg);
}

#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto:before {
  content: "";
  top: 10.2px;
  left: 7px;
  width: 22px;
  height: 23px;
  border-top-left-radius: 44% 30%;
  border-top-right-radius: 56% 32%;
  border-bottom-right-radius: 42% 70%;
  border-bottom-left-radius: 37% 70%;
  background-color: #f88a0c;
  background-image: radial-gradient(ellipse 1.3px 3.3px at 25% 34%, #fff 0, rgba(255,255,255,0.65) 45%, #fff0 100%), radial-gradient(ellipse 0.8px 2px at 50% 27%, rgba(255,255,255,0.92) 0, #fff0 100%), radial-gradient(ellipse 0.75px 1.7px at 76% 34%, rgba(255,250,235,0.72) 0, #fff0 100%), radial-gradient(ellipse 20% 11% at 37% 3%, #fff0 40%, rgba(120,36,0,0.28) 76%, #fff0 100%), radial-gradient(ellipse 17% 10% at 64% 4%, #fff0 40%, rgba(120,36,0,0.26) 76%, #fff0 100%), radial-gradient(ellipse 32% 15% at 50% 1%, rgba(105,28,0,0.5) 0, rgba(105,28,0,0.14) 62%, #fff0 100%), radial-gradient(ellipse 1.3px 3.2px at 33% 13%, rgba(130,36,0,0.3) 0, #fff0 100%), radial-gradient(ellipse 1.1px 2.8px at 29% 14%, rgba(255,214,150,0.26) 0, #fff0 100%), radial-gradient(ellipse 1.3px 3px at 66% 13%, rgba(130,36,0,0.3) 0, #fff0 100%), radial-gradient(ellipse 1.1px 2.6px at 70% 14%, rgba(255,214,150,0.2) 0, #fff0 100%), radial-gradient(ellipse 52% 72% at -8% 46%, #fff0 66%, rgba(140,40,0,0.1) 78%, rgba(130,36,0,0.34) 89%, rgba(255,198,116,0.2) 96%, #fff0 100%), radial-gradient(ellipse 50% 74% at 110% 48%, #fff0 64%, rgba(255,190,100,0.14) 78%, rgba(120,32,0,0.38) 91%, rgba(120,32,0,0.1) 97%, #fff0 100%), radial-gradient(ellipse 36% 30% at 52% 104%, rgba(105,28,0,0.55) 0, rgba(105,28,0,0.14) 62%, #fff0 100%), radial-gradient(ellipse 21% 36% at 24% 47%, rgba(255,216,124,0.8) 0, #fff0 100%), radial-gradient(ellipse 16% 34% at 52% 43%, rgba(255,206,106,0.6) 0, #fff0 100%), radial-gradient(ellipse 14% 30% at 80% 48%, rgba(255,186,82,0.38) 0, #fff0 100%), radial-gradient(ellipse 82% 72% at 30% 26%, #fff0 40%, rgba(125,34,0,0.4) 100%), linear-gradient(90deg, #ffaf3c 0, #ff9214 36%, #ee7400 64%, #bc4e00 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset -2px -2.5px 3px rgba(120,36,0,0.32), inset 1.5px 1.5px 2px rgba(255,236,170,0.42), 1.4px 2.6px 2.4px -0.4px rgba(140,60,10,0.4);
  color: transparent;
  filter: none;
  transform-origin: 50% 50%;
  transform: rotate(-8deg);
}

#outer #main .blurb ul.required-tags li > a:has(> span.warning-choosenotto) {
  position: relative;
}

#outer #main .blurb ul.required-tags li > a:has(> span.warning-choosenotto):before {
  content: "";
  position: absolute;
  top: 29.6px;
  left: 21.8px;
  width: 4px;
  height: 5px;
  border-top-left-radius: 50% 30%;
  border-top-right-radius: 50% 30%;
  border-bottom-right-radius: 50% 70%;
  border-bottom-left-radius: 50% 70%;
  background-image: radial-gradient(ellipse 40% 30% at 40% 62%, rgba(255,196,110,0.45) 0, #fff0 100%), linear-gradient(90deg, #e87400 0, #d25e00 55%, #a03e00 100%);
  box-shadow: 0.5px 1px 0.9px rgba(140,60,10,0.3);
  transform-origin: 50% 0;
  transform: rotate(-8deg);
}

#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto > span.text:after {
  content: "";
  position: absolute;
  top: -31.8px;
  left: 26px;
  width: 9.6px;
  height: 4.6px;
  border-radius: 50%;
  background-image: radial-gradient(ellipse 1.8px 0.6px at 34% 34%, rgba(236,255,210,0.75) 0, #fff0 100%),
    radial-gradient(ellipse 50% 50% at 50% 50%, #fff0 60%, rgba(16,50,10,0.4) 88%, #fff0 100%),
    conic-gradient(from 0deg at 50% 55%, #3a7826 0, #6cae44 30deg, #2c661e 62deg, #5ea13a 92deg, #2b621d 124deg, #63a63e 154deg, #2a5e1c 186deg, #5a9c38 216deg, #2d661f 248deg, #6aac42 278deg, #2c641e 310deg, #62a43c 338deg, #3a7826 360deg);
  box-shadow: 0.4px 1px 0.8px rgba(60,40,10,0.45);
  transform-origin: 50% 50%;
  transform: rotate(-8deg);
}

#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto:after {
  top: 6.35px;
  left: 15.4px;
  width: 5.25px;
  height: 7.05px;
  border-radius: 0;
  background-image: radial-gradient(ellipse 0.7px 1px at 0.5px 1.45px, #f0f9de 0, #cae4a4 60%, #fff0 100%),
    radial-gradient(ellipse 1px 1.4px at 0.6px 1.45px, #b9da90 0, #7cab52 70%, #fff0 100%),
    radial-gradient(circle at 0 100%, #fff0 2.25px, #2d5a1b 2.45px, #78b04e 3.1px, #a6d27a 3.6px, #3d7725 4.35px, #fff0 4.65px),
    linear-gradient(90deg, #2d5a1b 0, #78b04e 30%, #a6d27a 55%, #3d7725 100%);
  background-size: 100% 100%, 100% 100%, 4.85px 4.85px, 2.3px 2.4px;
  background-position: 0 0, 0 0, 0 0, 2.25px 4.65px;
  background-repeat: no-repeat;
  box-shadow: none;
  filter: drop-shadow(0.5px 1.2px 0.7px rgba(80,50,10,0.42));
  transform-origin: 3.4px 4.85px;
  transform: rotate(-8deg);
}

#outer #main .blurb ul.required-tags li > a > span.category {
  --sa: #d0213e;
  --sb: #d0213e;
  width: 36px;
  height: 36px;
  margin: 0 auto;
  border-radius: 0;
  background: none;
  box-shadow: none;
  transform: none;
}

#outer #main .blurb ul.required-tags li > a > span.category:before,
#outer #main .blurb ul.required-tags li > a > span.category:after {
  content: "";
  top: 2px;
  left: 15.5px;
  width: 5px;
  height: 33px;
  border-radius: 1.6px;
  background-color: #fbf7f0;
  background-image: radial-gradient(ellipse 2.2px 1.2px at 50% 1.4px, rgba(40, 20, 20, 0.62) 0, rgba(40, 20, 20, 0.4) 60%, transparent 100%),
    linear-gradient(90deg, rgba(40, 20, 20, 0.3) 0, rgba(40, 20, 20, 0.06) 26%, rgba(255, 255, 255, 0.62) 40%, rgba(255, 255, 255, 0) 58%, rgba(40, 20, 20, 0.24) 100%),
    repeating-linear-gradient(162deg, var(--sa) 0, var(--sa) 2.4px, #fbf7f0 2.4px, #fbf7f0 4.6px);
  box-shadow: 1px 2px 2px rgba(40, 20, 10, 0.28);
  color: transparent;
  font-size: 0;
  transform-origin: 50% 100%;
  transform: rotate(-10deg);
}

#outer #main .blurb ul.required-tags li > a > span.category:after {
  background-image: radial-gradient(ellipse 2.2px 1.2px at 50% 1.4px, rgba(40, 20, 20, 0.62) 0, rgba(40, 20, 20, 0.4) 60%, transparent 100%),
    linear-gradient(90deg, rgba(40, 20, 20, 0.3) 0, rgba(40, 20, 20, 0.06) 26%, rgba(255, 255, 255, 0.62) 40%, rgba(255, 255, 255, 0) 58%, rgba(40, 20, 20, 0.24) 100%),
    repeating-linear-gradient(162deg, var(--sb) 0, var(--sb) 2.4px, #fbf7f0 2.4px, #fbf7f0 4.6px);
  transform: rotate(10deg);
}

#outer #main .blurb ul.required-tags li > a > span.category-femslash {
  --sa: #d0213e;
  --sb: #e2375a;
}

#outer #main .blurb ul.required-tags li > a > span.category-het {
  --sa: #d0213e;
  --sb: #1d63c6;
}

#outer #main .blurb ul.required-tags li > a > span.category-slash {
  --sa: #1d63c6;
  --sb: #2f7fdc;
}

#outer #main .blurb ul.required-tags li > a > span.category-gen {
  --sa: #279848;
}

#outer #main .blurb ul.required-tags li > a > span.category-other {
  --sa: #25292d;
}

#outer #main .blurb ul.required-tags li > a > span.category-none {
  --sa: #fbf7f0;
}

#outer #main .blurb ul.required-tags li > a > span.category-multi {
  --sa: #d0213e;
  --sb: #1d63c6;
}

#outer #main .blurb ul.required-tags li > a > span.category-gen:before,
#outer #main .blurb ul.required-tags li > a > span.category-other:before,
#outer #main .blurb ul.required-tags li > a > span.category-none:before {
  content: "";
  transform: rotate(7deg);
}

#outer #main .blurb ul.required-tags li > a > span.category-gen:after,
#outer #main .blurb ul.required-tags li > a > span.category-other:after,
#outer #main .blurb ul.required-tags li > a > span.category-none:after {
  display: none;
}

#outer #main .blurb ul.required-tags li > a > span.category-none:before {
  background-image: radial-gradient(ellipse 2.2px 1.2px at 50% 1.4px, rgba(40, 20, 20, 0.5) 0, rgba(40, 20, 20, 0.3) 60%, transparent 100%),
    linear-gradient(90deg, rgba(60, 40, 30, 0.26) 0, rgba(60, 40, 30, 0.05) 26%, rgba(255, 255, 255, 0.8) 40%, rgba(255, 255, 255, 0) 58%, rgba(60, 40, 30, 0.22) 100%);
}

#outer #main .blurb ul.required-tags li > a > span.category-multi:before {
  transform: rotate(-17deg);
}

#outer #main .blurb ul.required-tags li > a > span.category-multi:after {
  transform: rotate(17deg);
}

#outer #main .blurb ul.required-tags li > a > span.category-multi {
  background-image: radial-gradient(ellipse 2.2px 1.2px at 50% 1.4px, rgba(40, 20, 20, 0.62) 0, rgba(40, 20, 20, 0.4) 60%, transparent 100%),
    linear-gradient(90deg, rgba(40, 20, 20, 0.3) 0, rgba(40, 20, 20, 0.06) 26%, rgba(255, 255, 255, 0.62) 40%, rgba(255, 255, 255, 0) 58%, rgba(40, 20, 20, 0.24) 100%),
    repeating-linear-gradient(162deg, #279848 0, #279848 2.4px, #fbf7f0 2.4px, #fbf7f0 4.6px);
  background-size: 5px 34px;
  background-position: 15.5px 1px;
  background-repeat: no-repeat;
}

#outer #main .blurb ul.required-tags li > a > span.complete-yes {
  width: 32px;
  height: 34px;
  margin: 2px auto 0;
  border-radius: 0;
  box-shadow: none;
  background: none;
  background-image: radial-gradient(ellipse 2.6px 4.6px at 5.6px 9.6px, rgba(255, 255, 255, 0.85) 0, transparent 100%),
    radial-gradient(ellipse 15px 2.3px at 16px 5.5px, transparent 76%, rgba(255, 255, 255, 0.95) 87%, rgba(110, 165, 188, 0.75) 100%, transparent 103%),
    radial-gradient(ellipse 13.8px 1.8px at 16px 7.6px, #ffdbe5 0, #ffa6bf 64%, #f06892 100%, transparent 102%),
    radial-gradient(ellipse 14.2px 9px at 16px -2.1px, #ff7aa0 0, #ef4677 52%, #c81f55 82%, #96123e 98%, transparent 100%),
    radial-gradient(ellipse 15px 9.5px at 16px 0, rgba(225, 245, 252, 0.28) 0, rgba(225, 245, 252, 0.4) 80%, rgba(255, 255, 255, 0.95) 91%, rgba(110, 165, 188, 0.7) 99%, transparent 101%),
    radial-gradient(ellipse 2.4px 1.6px at 16px 15.2px, #ffffff 0, rgba(170, 210, 225, 0.8) 70%, transparent 100%),
    linear-gradient(90deg, rgba(120, 170, 190, 0.75), #ffffff 45%, rgba(140, 185, 205, 0.85)),
    radial-gradient(ellipse 9px 2.4px at 16px 30.6px, #ffffff 0, rgba(210, 236, 246, 0.85) 55%, rgba(110, 165, 188, 0.75) 92%, transparent 100%);
  background-size: 32px 34px, 32px 34px, 32px 34px, 32px 8px, 32px 10px, 32px 34px, 1.8px 15px, 32px 34px;
  background-position: 0 0, 0 0, 0 0, 0 7.6px, 0 5.5px, 0 0, 15.1px 15px, 0 0;
  background-repeat: no-repeat;
}

#outer #main .blurb ul.required-tags li > a > span.complete-yes:before {
  top: 0;
  left: 17px;
  width: 9px;
  height: 9px;
  padding: 0;
  border-radius: 50%;
  background: none;
  background-color: #c8102e;
  background-image: radial-gradient(ellipse 1.6px 1.2px at 32% 30%, #ffffff 0, rgba(255, 255, 255, 0.5) 60%, transparent 100%),
    radial-gradient(circle at 36% 34%, #ff5168 0, #d4122f 46%, #8c0619 90%);
  background-clip: border-box;
  box-shadow: inset -1px -1px 1px rgba(60, 0, 8, 0.35), 1px 2px 2px rgba(120, 10, 30, 0.35);
}

#outer #main .blurb ul.required-tags li > a > span.complete-yes:after {
  top: -8px;
  left: 21px;
  width: 9px;
  height: 10px;
  border-radius: 0;
  background: radial-gradient(circle at 100% 100%, transparent 6.6px, #6b8a2e 7px, #9cba5a 7.8px, #4f6b1f 8.6px, transparent 9px);
  box-shadow: none;
  filter: none;
  transform: none;
}

#outer #main .blurb ul.required-tags li > a > span.complete-no {
  width: 18px;
  height: 21px;
  margin: 13px auto 0;
  border-radius: 2px 2px 5px 5px;
  background: none;
  background-color: #a9b3b9;
  background-image: radial-gradient(circle, rgba(255, 255, 255, 0.5) 0, transparent 0.7px),
    linear-gradient(180deg, rgba(255, 255, 255, 0.55) 0, rgba(255, 255, 255, 0) 2px, transparent 86%, rgba(30, 40, 46, 0.3) 100%),
    linear-gradient(90deg, #56616a 0, #9fa9b0 10%, #eef3f5 24%, #ffffff 30%, #b9c3c9 42%, #7d888f 56%, #c9d2d7 70%, #edf1f3 80%, #8d989e 90%, #4c565d 100%);
  background-size: 3px 3.4px, 100% 100%, 100% 100%;
  background-repeat: repeat, no-repeat, no-repeat;
  box-shadow: inset 0 0 0 0.6px rgba(40, 50, 56, 0.4), 2px 4px 4px -1px rgba(30, 40, 50, 0.35);
  transform: rotate(-9deg);
}

#outer #main .blurb ul.required-tags li > a > span.complete-no > span.text {
  transform: rotate(9deg);
}

#outer #main .blurb ul.required-tags li > a > span.complete-no:before {
  top: -9px;
  left: 2.5px;
  width: 13px;
  height: 10px;
  border-radius: 3px 3px 1px 1px;
  background: none;
  background-image: linear-gradient(180deg, transparent 72%, rgba(255, 255, 255, 0.8) 76%, #6b767d 86%, #3f484e 100%),
    linear-gradient(90deg, #5a656d 0, #a6b0b6 12%, #f4f7f8 28%, #c0c9ce 46%, #7c878e 62%, #dfe5e8 80%, #4f5960 100%);
  box-shadow: inset 0 0 0 0.5px rgba(40, 50, 56, 0.35);
  filter: none;
  transform: none;
}

#outer #main .blurb ul.required-tags li > a > span.complete-no:after {
  top: -14px;
  left: 5px;
  width: 8px;
  height: 6px;
  border-radius: 4px 4px 1px 1px;
  background: none;
  background-image: radial-gradient(ellipse 2px 1.2px at 35% 34%, #ffffff 0, transparent 100%),
    linear-gradient(90deg, #5a656d 0, #b6c0c5 20%, #ffffff 40%, #9aa5ab 64%, #4f5960 100%);
  box-shadow: inset 0 0 0 0.5px rgba(40, 50, 56, 0.35);
  filter: none;
  transform: none;
}

#outer #main .blurb ul.required-tags li > a > span.external-work {
  width: 30px;
  height: 30px;
  margin: 3px auto;
  border-radius: 2px;
  background: linear-gradient(135deg, #fff 0, #f3f1ec 49%, #e4e1da 50%, #f6f4ef 100%);
  box-shadow: inset 0 0 0 2px #fff, inset 0 0 0 3px rgba(13,111,143,.35), 1px 2px 1px rgba(40,30,20,.25), 3px 5px 6px -2px rgba(60,30,30,.3);
  transform: rotate(-7deg);
}

#outer #main .blurb ul.required-tags li > a > span.external-work:before {
  content: "\2197";
  color: #0d6f8f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-style: normal;
  line-height: 30px;
}

#outer #main .blurb ul.required-tags .category-gen > span.text:before {
  content: "gen";
}

#outer #main .blurb ul.required-tags .category-het > span.text:before {
  content: "f/m";
}

#outer #main .blurb ul.required-tags .category-slash > span.text:before {
  content: "m/m";
}

#outer #main .blurb ul.required-tags .category-femslash > span.text:before {
  content: "f/f";
}

#outer #main .blurb ul.required-tags .category-multi > span.text:before {
  content: "multi";
}

#outer #main .blurb ul.required-tags .category-other > span.text:before {
  content: "other";
}

#outer #main .blurb ul.required-tags .category-none > span.text:before {
  content: "none";
}

#outer #main .blurb h4.heading img[src*="lockblue"],
#main h2.heading img[src*="lockblue"] {
  display: inline-block;
  box-sizing: content-box;
  width: 0;
  height: 0;
  padding: 0.7em 0.9em;
  border-style: solid;
  border-color: transparent;
  border-width: 0.8em 0 0.4em 0;
  border-top-left-radius: 0.2em 1em;
  border-top-right-radius: 0.2em 1em;
  border-bottom-right-radius: 0.36em 0.76em;
  border-bottom-left-radius: 0.36em 0.76em;
  background-image: linear-gradient(90deg, #fff0 30%, rgba(255,255,255,0.95) 45%, #fff0 70%), linear-gradient(to bottom left, rgba(226,246,255,0.95) 50%, #fff0 50%), linear-gradient(to bottom right, rgba(150,200,226,0.95) 50%, #fff0 50%), linear-gradient(90deg, #fff0 30%, rgba(255,255,255,0.95) 45%, #fff0 70%), linear-gradient(to bottom left, rgba(226,246,255,0.95) 50%, #fff0 50%), linear-gradient(to bottom right, rgba(150,200,226,0.95) 50%, #fff0 50%), linear-gradient(90deg, #fff0 30%, rgba(255,255,255,0.95) 45%, #fff0 70%), linear-gradient(to bottom left, rgba(226,246,255,0.95) 50%, #fff0 50%), linear-gradient(to bottom right, rgba(150,200,226,0.95) 50%, #fff0 50%), radial-gradient(ellipse 0.3em 0.22em at 0.22em 0.82em, rgba(255,255,255,0.97) 0, rgba(238,249,255,0.73) 60%, #fff0 100%), radial-gradient(ellipse 0.28em 0.18em at 0.6em 0.8em, rgba(255,255,255,0.95) 0, rgba(238,249,255,0.71) 60%, #fff0 100%), radial-gradient(ellipse 0.32em 0.21em at 0.98em 0.83em, rgba(255,255,255,0.97) 0, rgba(238,249,255,0.73) 60%, #fff0 100%), radial-gradient(ellipse 0.28em 0.17em at 1.38em 0.8em, rgba(255,255,255,0.95) 0, rgba(238,249,255,0.71) 60%, #fff0 100%), radial-gradient(ellipse 0.26em 0.24em at 1.68em 0.84em, rgba(255,255,255,0.95) 0, rgba(238,249,255,0.71) 60%, #fff0 100%), radial-gradient(ellipse 0.14em 0.32em at 0.06em 1.2em, rgba(255,255,255,0.8) 0, rgba(238,249,255,0.6) 60%, #fff0 100%), radial-gradient(ellipse 0.13em 0.36em at 1.74em 1.3em, rgba(255,255,255,0.75) 0, rgba(238,249,255,0.56) 60%, #fff0 100%), radial-gradient(ellipse 0.16em 0.09em at 0.42em 1.1em, rgba(255,255,255,0.7) 0, rgba(238,249,255,0.52) 60%, #fff0 100%), radial-gradient(ellipse 0.18em 0.08em at 1.34em 1.12em, rgba(255,255,255,0.65) 0, rgba(238,249,255,0.49) 60%, #fff0 100%), linear-gradient(180deg, rgba(248,253,255,0.85) 0, rgba(230,246,255,0.4) 32%, rgba(230,246,255,0.12) 60%, #fff0 75%), radial-gradient(circle 0.145em at 0.9em 1.44em, #1d1206 0, #2e1d0a 70%, #fff0 100%), linear-gradient(90deg, #2a1a08, #3a2610), radial-gradient(circle 0.28em at 0.9em 1.5em, #fff0 66%, rgba(255,255,255,0.55) 78%, rgba(90,60,20,0.3) 92%, #fff0 100%), radial-gradient(circle 0.035em at 30% 40%, rgba(255,255,255,0.32) 0, #fff0 100%), radial-gradient(circle 0.03em at 70% 60%, rgba(255,255,255,0.24) 0, #fff0 100%), linear-gradient(180deg, #fff0 50%, rgba(60,36,8,0.35) 100%), linear-gradient(90deg, #7a5418 0, #f4da90 16%, #dcb055 32%, #c0912f 58%, #93661f 82%, #5e3f12 100%), radial-gradient(circle at 0.9em 0.86em, #fff0 0.51em, rgba(255,255,255,0.95) 0.565em, #fff0 0.62em), radial-gradient(circle at 0.9em 0.86em, #fff0 0.39em, #6d7a80 0.4em, #c9d3d8 0.47em, #f4f8f9 0.51em, #9aa6ac 0.55em, #56636a 0.6em, #fff0 0.61em);
  background-size: 0.17em 0.34em, 0.17em 0.4em, 0.17em 0.4em, 0.14em 0.28em, 0.14em 0.33em, 0.14em 0.33em, 0.11em 0.204em, 0.11em 0.24em, 0.11em 0.24em, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 1.4em, 100% 100%, 0.11em 0.25em, 100% 100%, 0.23em 0.19em, 0.31em 0.27em, 100% 100%, 100% 100%, 100% 0.54em, 100% 100%;
  background-position: 0.27em 2.2em, 0.27em 2.2em, 0.44em 2.2em, 0.92em 2.2em, 0.92em 2.2em, 1.06em 2.2em, 1.33em 2.2em, 1.33em 2.2em, 1.44em 2.2em, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0.8em, 0 0, 0.845em 1.48em, 0 0, 0 0.8em, 0.07em 0.89em, 0 0, 0 0, 0 0, 0 0;
  background-clip: border-box, border-box, border-box, border-box, border-box, border-box, border-box, border-box, border-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, padding-box, border-box, border-box;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, repeat, repeat, no-repeat, no-repeat, no-repeat, no-repeat;
  background-origin: border-box;
  filter: drop-shadow(0.1em 0.18em 0.12em rgba(50,40,20,0.38));
}

#outer #main .blurb h4.heading img[src*="lockblue"] {
  font-size: 8.2px;
  margin: -5.2px 0 0 7px;
  vertical-align: -6px;
}

#main h2.heading img[src*="lockblue"] {
  font-size: 0.36em;
  margin: 0 0.6em;
  vertical-align: -0.11em;
}

#outer #main li.blurb,
#outer #main li.blurb:has(.rating-general-audience),
#outer #main li.blurb:has(.rating-notrated),
#outer #main li.blurb:has(.rating-mature),
#outer #main li.blurb:has(.rating-explicit),
#outer #main li.blurb:has(.rating-explicit):has(.warning-yes) {
  --tint: rgba(236, 250, 253, 0.5);
  --edge: rgba(80, 175, 205, 0.36);
  --surf: rgba(150, 214, 232, 0.62);
  --low: rgba(120, 200, 222, 0.14);
  --extra: none, none;
  --bub: rgba(40, 120, 150, 0.5);
  --bs: rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0.3) 45%, var(--bub) 80%, transparent 100%;
  background-color: rgba(247, 253, 255, 0.72);
  background-image: radial-gradient(ellipse 46% 64% at 0 0, rgba(255, 255, 255, 0.62) 0, transparent 100%),
    linear-gradient(90deg, transparent 3.2%, rgba(255, 255, 255, 0.7) 4.2%, rgba(255, 255, 255, 0.5) 5.2%, rgba(255, 255, 255, 0.12) 7%, transparent 8.6%, transparent 94.2%, rgba(255, 255, 255, 0.55) 95.2%, rgba(255, 255, 255, 0.2) 96%, transparent 96.8%),
    linear-gradient(180deg, rgba(255, 255, 255, 0.42) 0, rgba(250, 253, 255, 0.3) 70px, rgba(255, 255, 255, 0) 88px),
    var(--dew-sparse);
  background-size: 100% 100%, 100% 100%, 100% 100%, var(--dew-sparse-size);
  background-position: 0 0, 0 0, 0 0, var(--dew-sparse-zero);
  background-repeat: no-repeat, no-repeat, no-repeat, var(--dew-sparse-rep);
  box-shadow: inset 0 2px 0 rgba(255, 255, 255, 0.95), inset 0 0 0 1.5px rgba(255, 255, 255, 0.75), inset 9px 0 10px -7px rgba(255, 255, 255, 0.85), inset -9px 0 10px -7px rgba(255, 255, 255, 0.7), inset 13px 0 0 -11px rgba(40, 100, 120, 0.22), inset -13px 0 0 -11px rgba(40, 100, 120, 0.2), inset 0 5px 4px -3px rgba(60, 120, 140, 0.18), 0 22px 40px -16px rgba(150, 40, 50, 0.45), 0 3px 8px rgba(150, 40, 50, 0.1);
}

#outer #main li.blurb:has(.rating-teen) {
  --tint: rgba(255, 248, 210, 0.74);
  --edge: rgba(236, 188, 30, 0.42);
  --surf: rgba(246, 214, 92, 0.66);
  --low: rgba(240, 200, 70, 0.16);
  --bub: rgba(170, 120, 10, 0.32);
}

#outer #main li.blurb:has(.rating-mature) {
  --tint: rgba(255, 237, 243, 0.8);
  --edge: rgba(232, 84, 136, 0.4);
  --surf: rgba(238, 136, 172, 0.64);
  --low: rgba(236, 110, 150, 0.14);
  --bub: rgba(170, 40, 90, 0.26);
}

#outer #main li.blurb:has(.rating-explicit) {
  --tint: rgba(255, 234, 238, 0.85);
  --edge: rgba(196, 12, 48, 0.42);
  --surf: rgba(212, 40, 76, 0.6);
  --low: rgba(200, 30, 60, 0.12);
  --bub: rgba(150, 10, 40, 0.26);
}

#outer #main li.blurb:has(.rating-explicit):has(.warning-yes) {
  --tint: rgba(255, 238, 228, 0.85);
  --edge: rgba(222, 52, 16, 0.45);
  --surf: rgba(228, 76, 36, 0.62);
  --low: rgba(230, 60, 30, 0.14);
  --bub: rgba(170, 40, 10, 0.22);
  --extra: radial-gradient(ellipse 11% 70% at 72% 100%, rgba(214, 30, 8, 0.15) 0, rgba(214, 30, 8, 0.06) 50%, transparent 100%),
    radial-gradient(ellipse 7% 46% at 31% 100%, rgba(214, 30, 8, 0.1) 0, transparent 100%);
}

#outer #main li.blurb:has(.rating-notrated) {
  --tint: rgba(252, 242, 226, 0.8);
  --edge: rgba(184, 104, 32, 0.44);
  --low: rgba(190, 120, 50, 0.14);
  --bub: transparent;
  --surf: rgba(200, 132, 62, 0.5);
}

#outer #main li.work.blurb:before,
#outer #main li.bookmark.blurb:before {
  content: "";
  position: absolute;
  z-index: -1;
  top: 86px;
  left: 0;
  right: 0;
  bottom: 0;
  border-radius: 0 0 24px 24px;
  background-color: var(--tint);
  background-image: linear-gradient(180deg, transparent 0, var(--surf) 0.5px, rgba(255, 255, 255, 0.5) 1.5px, rgba(255, 255, 255, 0.3) 9px, rgba(255, 255, 255, 0.9) 10px, rgba(255, 255, 255, 0.55) 11px, var(--surf) 12.5px, transparent 22px), radial-gradient(ellipse 18px 12px at 0 10px, rgba(255, 255, 255, 0.55) 0, transparent 100%), radial-gradient(ellipse 18px 12px at 100% 10px, rgba(255, 255, 255, 0.55) 0, transparent 100%), linear-gradient(90deg, var(--edge) 0, transparent 3.2%, transparent 96.8%, var(--edge) 100%), linear-gradient(180deg, transparent 0, var(--low) 100%), var(--extra), radial-gradient(circle 1.5px at 4px 4px, var(--bs)), radial-gradient(circle 2.1px at 3px 8px, var(--bs)), radial-gradient(circle 1.7px at 3px 6px, var(--bs)), radial-gradient(circle 2.5px at 3px 9px, var(--bs)), radial-gradient(circle 1.6px at 20px 30px, var(--bs)), radial-gradient(circle 2.8px at 40px 12px, var(--bs)), radial-gradient(circle 1.3px at 9px 50px, var(--bs)), radial-gradient(circle 3.4px at 60px 70px, var(--bs));
  background-size: 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 9px 8px, 7px 17px, 7px 23px, 7px 29px, 71px 67px, 89px 53px, 47px 113px, 137px 131px;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 12px, 16% 0, 47% 5px, 83% 11px, 0 0, 13px 7px, 5px 19px, 31px 3px;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, repeat-y, repeat-y, repeat-y, repeat, repeat, repeat, repeat;
  transition: background-position 6s ease-out 99999s;
}

#outer #main li.work.blurb:hover:before,
#outer #main li.bookmark.blurb:hover:before {
  background-position: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 -60px, 0 12px, 16% -170px, 47% -230px, 83% -290px, 0 -134px, 13px -165px, 5px -207px, 31px -259px;
  transition: background-position 6s ease-out 0s;
}

#outer #main li.blurb {
  --u: #3fae4a;
  --u2: #1f6e2a;
  --up: #fbf6e6;
}

#outer #main li.blurb:has(.rating-teen) {
  --u: #f7c733;
  --u2: #b98a0c;
  --up: #fffaf0;
}

#outer #main li.blurb:has(.rating-mature) {
  --u: #f2862c;
  --u2: #b2560f;
  --up: #fff3e2;
}

#outer #main li.blurb:has(.rating-explicit) {
  --u: #df2a3a;
  --u2: #92101c;
  --up: #ffeae4;
}

#outer #main li.blurb:has(.rating-explicit):has(.warning-yes) {
  --u: #a3101f;
  --u2: #520410;
  --up: #f2c9a0;
}

#outer #main li.blurb:has(.rating-notrated) {
  --u: #ecebe6;
  --u2: #9c9d98;
  --up: #8a8c88;
}

#outer #main li.blurb:not(.skins):after,
#outer #main li.blurb:has(.rating-general-audience):after,
#outer #main li.blurb:has(.rating-notrated):after,
#outer #main li.blurb:has(.rating-mature):after,
#outer #main li.blurb:has(.rating-explicit):after,
#outer #main li.blurb:has(.rating-explicit):has(.warning-yes):after {
  content: "";
  display: block;
  position: absolute;
  z-index: 2;
  top: -36.63px;
  right: 26px;
  left: auto;
  width: 88px;
  height: 25.43px;
  visibility: visible;
  border-radius: 0;
  background-color: transparent;
  background-image: radial-gradient(ellipse 1.2px 0.9px at 43.1px 3.1px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 3px 2.6px at 44px 3.7px, var(--u) 0, var(--u2) 70%, transparent 100%), conic-gradient(from 0deg at 44px 4px, transparent 0, transparent 115.67deg, rgba(255,240,230,0.42) 115.97deg, rgba(60,20,10,0.32) 116.37deg, transparent 116.77deg, transparent 116.62deg, rgba(255,240,230,0.42) 116.92deg, rgba(60,20,10,0.32) 117.32deg, transparent 117.72deg, transparent 124.07deg, rgba(255,240,230,0.42) 124.37deg, rgba(60,20,10,0.32) 124.77deg, transparent 125.17deg, transparent 151.01deg, rgba(255,240,230,0.42) 151.31deg, rgba(60,20,10,0.32) 151.71deg, transparent 152.11deg, transparent 207.89deg, rgba(255,240,230,0.42) 208.19deg, rgba(60,20,10,0.32) 208.59deg, transparent 208.99deg, transparent 234.83deg, rgba(255,240,230,0.42) 235.13deg, rgba(60,20,10,0.32) 235.53deg, transparent 235.93deg, transparent 242.28deg, rgba(255,240,230,0.42) 242.58deg, rgba(60,20,10,0.32) 242.98deg, transparent 243.38deg, transparent 243.23deg, rgba(255,240,230,0.42) 243.53deg, rgba(60,20,10,0.32) 243.93deg, transparent 244.33deg, transparent 360deg), conic-gradient(from 0deg at 44px 4px, transparent 115.97deg, rgba(255,250,240,0.395) 115.97deg, rgba(255,250,240,0.395) 115.56deg, rgba(255,255,255,0.12) 116.06deg, rgba(255,250,240,0.395) 116.56deg, rgba(255,250,240,0.395) 115.65deg, rgba(255,255,255,0.12) 116.15deg, rgba(255,250,240,0.395) 116.65deg, rgba(255,250,240,0.395) 116.22deg, rgba(40,10,20,0.002) 116.22deg, rgba(40,10,20,0.002) 116.06deg, rgba(255,255,255,0.12) 116.56deg, rgba(40,10,20,0.002) 117.06deg, rgba(40,10,20,0.002) 116.38deg, rgba(255,255,255,0.12) 116.88deg, rgba(40,10,20,0.002) 117.38deg, rgba(40,10,20,0.002) 117.17deg, rgba(255,250,240,0.117) 117.17deg, rgba(255,250,240,0.117) 119.35deg, rgba(255,255,255,0.12) 119.85deg, rgba(255,250,240,0.117) 120.35deg, rgba(255,250,240,0.117) 121.88deg, rgba(255,255,255,0.12) 122.38deg, rgba(255,250,240,0.117) 122.88deg, rgba(255,250,240,0.117) 124.62deg, rgba(255,250,240,0.248) 124.62deg, rgba(255,250,240,0.248) 133.82deg, rgba(255,255,255,0.12) 134.32deg, rgba(255,250,240,0.248) 134.82deg, rgba(255,250,240,0.248) 142.98deg, rgba(255,255,255,0.12) 143.48deg, rgba(255,250,240,0.248) 143.98deg, rgba(255,250,240,0.248) 151.56deg, rgba(255,250,240,0.369) 151.56deg, rgba(255,250,240,0.369) 171.54deg, rgba(255,255,255,0.12) 172.04deg, rgba(255,250,240,0.369) 172.54deg, rgba(255,250,240,0.369) 190.88deg, rgba(255,255,255,0.12) 191.38deg, rgba(255,250,240,0.369) 191.88deg, rgba(255,250,240,0.369) 208.44deg, rgba(255,250,240,0.461) 208.44deg, rgba(255,250,240,0.461) 217.64deg, rgba(255,255,255,0.12) 218.14deg, rgba(255,250,240,0.461) 218.64deg, rgba(255,250,240,0.461) 226.8deg, rgba(255,255,255,0.12) 227.3deg, rgba(255,250,240,0.461) 227.8deg, rgba(255,250,240,0.461) 235.38deg, rgba(255,250,240,0.511) 235.38deg, rgba(255,250,240,0.511) 237.56deg, rgba(255,255,255,0.12) 238.06deg, rgba(255,250,240,0.511) 238.56deg, rgba(255,250,240,0.511) 240.1deg, rgba(255,255,255,0.12) 240.6deg, rgba(255,250,240,0.511) 241.1deg, rgba(255,250,240,0.511) 242.83deg, rgba(255,250,240,0.511) 242.83deg, rgba(255,250,240,0.511) 242.67deg, rgba(255,255,255,0.12) 243.17deg, rgba(255,250,240,0.511) 243.67deg, rgba(255,250,240,0.511) 242.99deg, rgba(255,255,255,0.12) 243.49deg, rgba(255,250,240,0.511) 243.99deg, rgba(255,250,240,0.511) 243.78deg, rgba(255,250,240,0.341) 243.78deg, rgba(255,250,240,0.341) 243.37deg, rgba(255,255,255,0.12) 243.87deg, rgba(255,250,240,0.341) 244.37deg, rgba(255,250,240,0.341) 243.45deg, rgba(255,255,255,0.12) 243.95deg, rgba(255,250,240,0.341) 244.45deg, rgba(255,250,240,0.341) 244.03deg, transparent 244.03deg), radial-gradient(ellipse 43.7px 6.84px at 44px 26.44px, var(--u) 99.4%, transparent 100%), radial-gradient(ellipse 42.32px 6.62px at 44px 25.74px, var(--up) 99.4%, transparent 100%), radial-gradient(ellipse 40.71px 6.37px at 44px 24.91px, var(--u) 99.4%, transparent 100%), radial-gradient(ellipse 38.64px 6.04px at 44px 23.85px, var(--up) 99.4%, transparent 100%), radial-gradient(ellipse 34.96px 5.47px at 44px 21.96px, var(--u) 99.4%, transparent 100%), conic-gradient(from 115.97deg at 44px 4px, var(--u) 0, var(--u) 128.06deg, transparent 128.06deg);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: none;
  filter: drop-shadow(3px 6px 4px rgba(60,30,30,0.3));
  opacity: 1;
  transform-origin: 44px 27.63px;
  transform: rotate(9deg);
  transition: transform 2.4s ease-in-out 99999s;
}

#outer #main li.blurb:not(.skins):hover:after,
#outer #main li.blurb:has(.rating-general-audience):hover:after,
#outer #main li.blurb:has(.rating-notrated):hover:after,
#outer #main li.blurb:has(.rating-mature):hover:after,
#outer #main li.blurb:has(.rating-explicit):hover:after,
#outer #main li.blurb:has(.rating-explicit):has(.warning-yes):hover:after {
  border-radius: 0;
  box-shadow: none;
  opacity: 1;
  transform: translate(-3px, 2px) rotate(16deg);
  transition: transform 2.4s ease-in-out 0.1s;
}

#outer #main li.blurb .header:after,
#outer #main li.blurb:has(.rating-explicit):has(.warning-yes) .header:after {
  content: "";
  display: block;
  position: absolute;
  z-index: -2;
  top: -16.2px;
  right: 24px;
  left: auto;
  bottom: auto;
  width: 92px;
  height: 14.39px;
  padding: 0;
  border-radius: 50%;
  background-color: var(--u);
  background-image: conic-gradient(from 0deg at 46px -16.43px, transparent 0, transparent 118.57deg, rgba(110,70,36,0.5) 118.92deg, rgba(250,225,180,0.28) 119.27deg, transparent 119.52deg, transparent 125.39deg, rgba(110,70,36,0.5) 125.74deg, rgba(250,225,180,0.28) 126.09deg, transparent 126.34deg, transparent 138.75deg, rgba(110,70,36,0.5) 139.1deg, rgba(250,225,180,0.28) 139.45deg, transparent 139.7deg, transparent 163.25deg, rgba(110,70,36,0.5) 163.6deg, rgba(250,225,180,0.28) 163.95deg, transparent 164.2deg, transparent 195.85deg, rgba(110,70,36,0.5) 196.2deg, rgba(250,225,180,0.28) 196.55deg, transparent 196.8deg, transparent 220.35deg, rgba(110,70,36,0.5) 220.7deg, rgba(250,225,180,0.28) 221.05deg, transparent 221.3deg, transparent 233.71deg, rgba(110,70,36,0.5) 234.06deg, rgba(250,225,180,0.28) 234.41deg, transparent 234.66deg, transparent 240.53deg, rgba(110,70,36,0.5) 240.88deg, rgba(250,225,180,0.28) 241.23deg, transparent 241.48deg, transparent 360deg),
    radial-gradient(ellipse 50% 50% at 50% 38%, transparent 76%, rgba(255,255,255,0.16) 80%, rgba(255,255,255,0.16) 86%, transparent 88%, transparent 91%, rgba(255,255,255,0.14) 92.5%, transparent 94%),
    radial-gradient(ellipse 60% 70% at 50% 100%, rgba(255,240,220,0.3) 0, transparent 100%),
    linear-gradient(180deg, rgba(20,4,10,0.5) 0, rgba(20,4,10,0.22) 45%, transparent 100%);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 1px 0 rgba(255,255,255,0.55), inset 0 2.5px 2px rgba(20,4,10,0.28);
  opacity: 1;
  transform-origin: 46px 7.2px;
  transform: rotate(9deg);
  transition: transform 2.4s ease-in-out 99999s;
}

#outer #main li.blurb:hover .header:after,
#outer #main li.blurb:has(.rating-explicit):has(.warning-yes):hover .header:after {
  height: 14.39px;
  padding: 0;
  background-size: auto;
  transform: translate(-3px, 2px) rotate(16deg);
  transition: transform 2.4s ease-in-out 0.1s;
}

#outer #main li.blurb .header:before,
#outer #main li.blurb:has(.rating-general-audience) .header:before,
#outer #main li.blurb:has(.rating-notrated) .header:before {
  top: -30.63px;
  left: auto;
  right: 55px;
  bottom: auto;
  width: 30px;
  height: 140.63px;
  border-radius: 0;
  background-image: linear-gradient(180deg, rgba(255,255,255,0.7) 0, rgba(255,255,255,0) 1.2px, transparent 100%),
    linear-gradient(90deg, var(--u2) 0, var(--u) 30%, rgba(255,255,255,0.55) 42%, var(--u) 56%, var(--u2) 100%),
    conic-gradient(from 0deg at 15px 18.41px, transparent 0, transparent 9.9deg, rgba(222,186,130,0.95) 10.6deg, rgba(140,98,52,0.9) 11.1deg, transparent 11.7deg, transparent 27.07deg, rgba(222,186,130,0.95) 27.77deg, rgba(140,98,52,0.9) 28.27deg, transparent 28.87deg, transparent 36.45deg, rgba(222,186,130,0.95) 37.15deg, rgba(140,98,52,0.9) 37.65deg, transparent 38.25deg, transparent 39.66deg, rgba(222,186,130,0.95) 40.36deg, rgba(140,98,52,0.9) 40.86deg, transparent 41.46deg, transparent 318.54deg, rgba(222,186,130,0.95) 319.24deg, rgba(140,98,52,0.9) 319.74deg, transparent 320.34deg, transparent 321.75deg, rgba(222,186,130,0.95) 322.45deg, rgba(140,98,52,0.9) 322.95deg, transparent 323.55deg, transparent 331.13deg, rgba(222,186,130,0.95) 331.83deg, rgba(140,98,52,0.9) 332.33deg, transparent 332.93deg, transparent 348.3deg, rgba(222,186,130,0.95) 349deg, rgba(140,98,52,0.9) 349.5deg, transparent 350.1deg, transparent 360deg),
    linear-gradient(180deg, transparent 0, transparent 116.63px, var(--surf) 117.63px, var(--surf) 100%),
    linear-gradient(90deg, #8f6835 0, #c69a5c 25%, #f3e2b8 48%, #d2a868 70%, #8f6835 100%);
  background-size: 5.6px 7.5px, 5.6px 7.5px, 100% 18.41px, 3.2px 100%, 3.2px 100%;
  background-position: 12.2px 32.98px, 12.2px 32.98px, 0 14.57px, 13.4px 0, 13.4px 0;
  background-repeat: no-repeat;
  opacity: 1;
  filter: drop-shadow(3px 5px 2px rgba(60,30,30,0.22));
  transform-origin: 15px 21.63px;
  transform: rotate(9deg);
  transition: transform 2.4s ease-in-out 99999s;
}

#outer #main li.blurb:hover .header:before {
  transform: translate(-3px, 2px) rotate(16deg);
  transition: transform 2.4s ease-in-out 0.1s;
}

#outer #main li.collection.blurb:after,
#outer #main li.pseud.blurb:after {
  display: none;
}

#outer #main.stats-index dl.statistics,
#outer #main.stats-index dl.statistics.meta {
  padding: 26px 10px 14px !important;
  border-radius: 6px;
  background-color: #f1ede4;
  background-image: radial-gradient(ellipse 60% 90% at 6% 0, rgba(255, 252, 240, 0.85) 0, rgba(255, 252, 240, 0) 100%),
    repeating-linear-gradient(180deg, rgba(255, 255, 255, 0) 0, rgba(255, 255, 255, 0) 61px, rgba(120, 100, 80, 0.28) 61px, rgba(120, 100, 80, 0.12) 63px, rgba(255, 255, 255, 0.8) 64px, rgba(255, 255, 255, 0) 65px),
    repeating-linear-gradient(178.6deg, rgba(150, 130, 100, 0) 0, rgba(150, 130, 100, 0.07) 2px, rgba(150, 130, 100, 0) 5px, rgba(150, 130, 100, 0) 11px),
    repeating-radial-gradient(circle at 40% 60%, rgba(120, 100, 80, 0.06) 0, rgba(120, 100, 80, 0) 0.8px, rgba(120, 100, 80, 0) 2.9px),
    linear-gradient(180deg, #f6f3ec 0, #e9e3d6 100%);
  background-size: 100% 100%, 100% 65px, 100% 23px, 9px 11px, 100% 100%;
  background-repeat: no-repeat, repeat, repeat, repeat, no-repeat;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.9), 0 0 0 1px rgba(150, 125, 95, 0.35), 0 3px 0 #d8cfbe, 4px 8px 0 -2px rgba(120, 90, 60, 0.2), 10px 18px 24px -8px rgba(130, 55, 25, 0.4);
}

#outer #main.stats-index dl.statistics dd {
  flex-direction: column;
  justify-content: center !important;
  position: relative;
  width: 112px !important;
  height: 112px;
  margin: 4px 4px 18px !important;
  border-radius: 50%;
  background-color: transparent;
  background-image: conic-gradient(from 0deg, transparent 0, transparent 10.97deg, rgba(226,232,236,0.74) 11.56deg, transparent 12.16deg, transparent 78.32deg, rgba(226,232,236,0.62) 79.06deg, transparent 79.81deg, transparent 146.07deg, rgba(226,232,236,0.84) 146.72deg, transparent 147.37deg, transparent 198.34deg, rgba(226,232,236,0.61) 198.88deg, transparent 199.41deg, transparent 215.96deg, rgba(226,232,236,0.7) 216.44deg, transparent 216.92deg, transparent 267.68deg, rgba(226,232,236,0.79) 268.35deg, transparent 269.03deg, transparent 283.26deg, rgba(226,232,236,0.8) 284.03deg, transparent 284.8deg, transparent 360deg),
    radial-gradient(circle closest-side, transparent 82%, rgba(20,16,18,0.34) 83.6%, rgba(255,255,255,0.12) 87%, transparent 91%, rgba(20,16,18,0.22) 95.5%, rgba(232,238,242,0.95) 97.4%, rgba(150,158,164,0.9) 99.2%, rgba(90,96,102,0.9) 100%),
    conic-gradient(from 0deg, rgba(255,255,255,0.14) 0, rgba(0,0,0,0.06) 50deg, rgba(10,6,8,0.34) 140deg, rgba(0,0,0,0.08) 225deg, rgba(255,255,255,0.36) 312deg, rgba(255,255,255,0.14) 360deg),
    repeating-conic-gradient(from 2deg, rgba(14,8,12,0.5) 0, rgba(14,8,12,0.16) 3.43deg, rgba(255,255,255,0.34) 7.2deg, rgba(255,255,255,0.78) 8.57deg, rgba(255,255,255,0.2) 9.94deg, rgba(14,8,12,0.28) 14.06deg, rgba(14,8,12,0.5) 17.14deg),
    radial-gradient(circle closest-side, var(--cap) 95.2%, transparent 96%),
    repeating-conic-gradient(from 2deg, transparent 0, transparent 2.74deg, var(--cap) 5.49deg, var(--cap) 11.66deg, transparent 14.4deg, transparent 17.14deg);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: none;
  color: var(--cap-ink);
  font-family: "Avenir Next Condensed", "Arial Narrow", "Liberation Sans Narrow", "Avenir Next", "Liberation Sans", sans-serif;
  font-size: 19px;
  font-style: normal;
  font-weight: 800;
  letter-spacing: -0.01em;
  line-height: 1;
  text-shadow: none;
  filter: drop-shadow(0 0 0.5px rgba(40,26,16,0.55)) drop-shadow(1.5px 2.5px 1.4px rgba(40,24,14,0.42)) drop-shadow(5px 8px 7px rgba(96,58,32,0.3));
  transform: rotate(-8deg);
  --cap: #e8336d;
  --cap-ink: #fff3c4;
}

#outer #main.stats-index dl.statistics dd:before {
  content: "";
  display: block;
  position: absolute;
  z-index: -1;
  top: 9.52px;
  left: 9.52px;
  width: 92.96px;
  height: 92.96px;
  border-radius: 50%;
  background-color: var(--cap);
  background-image: linear-gradient(119deg, transparent 49.2%, rgba(255,255,255,0.33) 50%, transparent 50.8%), linear-gradient(175deg, transparent 49.2%, rgba(255,255,255,0.36) 50%, transparent 50.8%), linear-gradient(1deg, transparent 49.2%, rgba(255,255,255,0.3) 50%, transparent 50.8%), linear-gradient(11deg, transparent 49.2%, rgba(255,255,255,0.35) 50%, transparent 50.8%), radial-gradient(circle closest-side, transparent 80.15%, var(--cap-ink) 80.75%, var(--cap-ink) 81.85%, transparent 82.45%, transparent 83.45%, var(--cap-ink) 83.85%, var(--cap-ink) 84.45%, transparent 84.85%), radial-gradient(ellipse 44% 32% at 34% 30%, rgba(255,255,255,0.42) 0, rgba(255,255,255,0.12) 55%, transparent 100%), linear-gradient(135deg, rgba(255,255,255,0.12) 0, transparent 45%, rgba(10,6,8,0.16) 100%), radial-gradient(circle closest-side, transparent 85.15%, rgba(20,16,18,0.26) 86.75%, rgba(255,255,255,0.24) 89.95%, rgba(255,255,255,0.06) 93.75%, rgba(10,6,8,0.3) 98.5%, rgba(10,6,8,0.42) 100%), radial-gradient(circle closest-side, var(--cap) 86.35%, transparent 87.15%), conic-gradient(from 0deg, rgba(255,255,255,0.3) 0, rgba(0,0,0,0.08) 60deg, rgba(10,6,8,0.42) 140deg, rgba(0,0,0,0.1) 220deg, rgba(255,255,255,0.6) 312deg, rgba(255,255,255,0.3) 360deg);
  background-size: 22px 16px, 27px 15px, 26px 9px, 27px 13px, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%;
  background-position: 38px 4px, 45px 65px, 47px 51px, 22px 29px, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0;
  background-repeat: no-repeat;
}

#outer #main.stats-index dl.statistics dd:nth-of-type(2n) {
  transform: rotate(11deg) translateY(6px);
}

#outer #main.stats-index dl.statistics dd:nth-of-type(3n) {
  transform: rotate(-3deg) translateY(-3px);
}

#outer #main.stats-index dl.statistics dd.kudos {
  --cap: #f6d23a;
  --cap-ink: #b3134f;
}

#outer #main.stats-index dl.statistics dd.comment {
  --cap: #0d6f8f;
  --cap-ink: #ffffff;
}

#outer #main.stats-index dl.statistics dd.bookmarks {
  --cap: #f4efe4;
  --cap-ink: #d01f5c;
}

#outer #main.stats-index dl.statistics dd.subscriptions:not(.user) {
  --cap: #6dbba7;
  --cap-ink: #0b3b4f;
}

#outer #main.stats-index dl.statistics dd.words {
  --cap: #0b3b4f;
  --cap-ink: #ffe14d;
}

#outer #main.stats-index dl.statistics dd.hits {
  --cap: #c8102e;
  --cap-ink: #ffffff;
}

#outer #main.stats-index dl.statistics dd:after {
  position: static;
  width: 70px;
  margin: 5px 0 0;
  word-break: normal;
  overflow-wrap: normal;
  color: var(--cap-ink);
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 7px;
  font-weight: 800;
  letter-spacing: 0.03em;
  line-height: 1.15;
  opacity: 0.94;
  text-shadow: none;
}

#stat_chart {
  z-index: 0;
  height: 370px;
  border-radius: 14px;
  background-color: #efe5cd;
  background-image: radial-gradient(ellipse 60% 80% at 14% 0, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0.28) 45%, rgba(255, 255, 255, 0) 100%),
    linear-gradient(112deg, rgba(255, 255, 255, 0) 52%, rgba(255, 255, 255, 0.2) 57%, rgba(255, 255, 255, 0) 64%),
    radial-gradient(ellipse 45% 55% at 82% 72%, rgba(205, 178, 125, 0.2) 0, rgba(205, 178, 125, 0) 100%),
    linear-gradient(180deg, #f7f0e0 0, #ebdfc4 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px #4a3f33, inset 2px 2px 1px 1px rgba(255, 255, 255, 0.5), inset -3px -4px 5px -1px rgba(0, 20, 30, 0.4), inset 0 0 0 10px #0f6c89, inset 0 0 0 11px #0a4a5e, inset 14px 16px 26px -10px rgba(255, 255, 255, 0.6), inset -14px -16px 28px -10px rgba(95, 55, 20, 0.25), 1px 2px 2px rgba(40, 20, 10, 0.45), 14px 22px 24px -8px rgba(110, 40, 15, 0.5);
}

#stat_chart:after {
  content: "";
  position: absolute;
  z-index: -1;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  border-radius: 14px;
  background-image: radial-gradient(ellipse 6px 1.3px at 22px 22px, #2c1e07 0, #3a2a0e 60%, rgba(58, 42, 14, 0) 100%), radial-gradient(ellipse 1.3px 6px at 22px 22px, #2c1e07 0, #3a2a0e 60%, rgba(58, 42, 14, 0) 100%), radial-gradient(ellipse 1.3px 6px at 22px 22px, #2c1e07 0, #3a2a0e 60%, rgba(58, 42, 14, 0) 100%), radial-gradient(ellipse 6px 1.3px at 22px 22px, #2c1e07 0, #3a2a0e 60%, rgba(58, 42, 14, 0) 100%), radial-gradient(ellipse 3.5px 2.5px at 19.5px 19px, rgba(255, 250, 222, 0.95) 0, rgba(255, 250, 222, 0) 100%), radial-gradient(ellipse 3.5px 2.5px at 19.5px 19px, rgba(255, 250, 222, 0.95) 0, rgba(255, 250, 222, 0) 100%), radial-gradient(ellipse 3.5px 2.5px at 19.5px 19px, rgba(255, 250, 222, 0.95) 0, rgba(255, 250, 222, 0) 100%), radial-gradient(ellipse 3.5px 2.5px at 19.5px 19px, rgba(255, 250, 222, 0.95) 0, rgba(255, 250, 222, 0) 100%), radial-gradient(circle 17px at 22px 22px, #d9b464 0, #c39b4a 3px, #9c7432 6px, #5c4216 7px, rgba(30, 20, 8, 0.8) 7.6px, rgba(125, 62, 22, 0.4) 8.6px, rgba(150, 80, 30, 0.17) 12px, rgba(150, 80, 30, 0) 17px), radial-gradient(circle 17px at 22px 22px, #d9b464 0, #c39b4a 3px, #9c7432 6px, #5c4216 7px, rgba(30, 20, 8, 0.8) 7.6px, rgba(125, 62, 22, 0.32) 8.6px, rgba(150, 80, 30, 0.12) 12px, rgba(150, 80, 30, 0) 17px), radial-gradient(circle 17px at 22px 22px, #d9b464 0, #c39b4a 3px, #9c7432 6px, #5c4216 7px, rgba(30, 20, 8, 0.8) 7.6px, rgba(125, 62, 22, 0.45) 8.6px, rgba(150, 80, 30, 0.2) 13px, rgba(150, 80, 30, 0) 17px), radial-gradient(circle 17px at 22px 22px, #d9b464 0, #c39b4a 3px, #9c7432 6px, #5c4216 7px, rgba(30, 20, 8, 0.8) 7.6px, rgba(125, 62, 22, 0.36) 8.6px, rgba(150, 80, 30, 0.14) 12px, rgba(150, 80, 30, 0) 17px), radial-gradient(ellipse 3px 11px at 50% 30%, rgba(140, 70, 25, 0.22) 0, rgba(140, 70, 25, 0) 100%), radial-gradient(ellipse 3px 11px at 50% 30%, rgba(140, 70, 25, 0.18) 0, rgba(140, 70, 25, 0) 100%), radial-gradient(ellipse 50% 50% at 50% 50%, #221d1b 0, #3b2c21 42%, rgba(118, 56, 22, 0.92) 58%, rgba(176, 186, 190, 0.85) 66%, rgba(236, 238, 236, 0.45) 74%, rgba(236, 238, 236, 0) 86%), radial-gradient(ellipse 50% 50% at 50% 50%, #221d1b 0, #3b2c21 42%, rgba(118, 56, 22, 0.92) 58%, rgba(176, 186, 190, 0.85) 66%, rgba(236, 238, 236, 0.45) 74%, rgba(236, 238, 236, 0) 86%), radial-gradient(ellipse 50% 50% at 50% 50%, #221d1b 0, #3b2c21 42%, rgba(118, 56, 22, 0.92) 58%, rgba(176, 186, 190, 0.85) 66%, rgba(236, 238, 236, 0.45) 74%, rgba(236, 238, 236, 0) 86%);
  background-size: 44px 44px, 44px 44px, 44px 44px, 44px 44px, 44px 44px, 44px 44px, 44px 44px, 44px 44px, 44px 44px, 44px 44px, 44px 44px, 44px 44px, 10px 40px, 10px 40px, 18px 12px, 12px 16px, 14px 9px;
  background-position: 0 0, 100% 0, 0 100%, 100% 100%, 0 0, 100% 0, 0 100%, 100% 100%, 0 0, 100% 0, 0 100%, 100% 100%, 17px 104.8%, 97.8% 104.8%, 83% 101.2%, -0.8% 63%, 33% -0.8%;
  background-repeat: no-repeat;
}

#stat_chart svg rect[fill="#993333"] {
  fill: #c8102e;
  stroke: none;
  stroke-width: 0;
}

#stat_chart svg g[clip-path] rect[fill="#993333"] {
  fill: #e3122f;
  stroke: rgba(96, 140, 152, 0.18);
  stroke-width: 56px;
  transform-box: fill-box;
  transform-origin: 50% 0;
  transform: scale(0.13, 40);
  filter: none;
}

#stat_chart svg {
  filter: drop-shadow(-1px 0 0 rgba(255, 255, 255, 0.95)) drop-shadow(1px 0 0 rgba(52, 70, 76, 0.26));
}

#stat_chart svg rect[fill="#cccccc"] {
  fill: #6f7f7c;
  opacity: 0.45;
}

#stat_chart svg rect[fill="#333333"] {
  height: 5px;
  fill: #8f9aa0;
  stroke: rgba(79, 91, 97, 0.6);
  stroke-width: 0.6px;
  transform: translateY(-4px);
}

#stat_chart svg text {
  fill: #0b3b4f;
  font-family: "Avenir Next", "Segoe UI", "Helvetica Neue", "Liberation Sans", sans-serif;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 0.02em;
  opacity: 0.92;
}

#stat_chart svg text[font-weight="bold"] {
  fill: #b3134f;
  font-family: "Didot", "Bodoni 72", "Bodoni MT", "Latin Modern Roman", "Times New Roman", serif;
  font-size: 19px;
  font-style: italic;
  font-weight: 400;
}

#outer #main.stats-index ul.statistics.index > li.listbox {
  --ice-c: radial-gradient(ellipse 22% 16% at 50% 64%, rgba(255,255,255,0.3) 0, rgba(255,255,255,0.12) 50%, transparent 100%), radial-gradient(ellipse 26% 9% at 40% 17%, rgba(255,255,255,0.5) 0, transparent 100%), radial-gradient(ellipse 10% 26% at 30% 66%, rgba(255,255,255,0.22) 0, transparent 100%), radial-gradient(ellipse 8% 22% at 70% 62%, rgba(10,50,74,0.16) 0, transparent 100%), linear-gradient(180deg, transparent 26%, rgba(255,255,255,0.3) 32%, transparent 46%, transparent 60%, rgba(14,56,80,0.18) 88%, rgba(220,244,252,0.35) 100%), radial-gradient(ellipse 66% 62% at 46% 50%, transparent 56%, rgba(246,252,255,0.2) 84%, rgba(255,255,255,0.4) 100%);
  --ice-m: radial-gradient(ellipse 30% 20% at 46% 62%, rgba(255,255,255,0.62) 0, rgba(255,255,255,0.28) 50%, transparent 100%), radial-gradient(ellipse 14% 24% at 58% 70%, rgba(255,255,255,0.4) 0, transparent 100%), radial-gradient(ellipse 26% 9% at 40% 17%, rgba(255,255,255,0.5) 0, transparent 100%), radial-gradient(ellipse 10% 26% at 30% 66%, rgba(255,255,255,0.22) 0, transparent 100%), radial-gradient(ellipse 8% 22% at 70% 62%, rgba(10,50,74,0.16) 0, transparent 100%), linear-gradient(180deg, transparent 26%, rgba(255,255,255,0.3) 32%, transparent 46%, transparent 60%, rgba(14,56,80,0.18) 88%, rgba(220,244,252,0.35) 100%), radial-gradient(ellipse 66% 62% at 46% 50%, transparent 56%, rgba(246,252,255,0.2) 84%, rgba(255,255,255,0.4) 100%);
  --ice-f: radial-gradient(ellipse 60% 56% at 46% 48%, rgba(240,250,254,0.34) 0, rgba(236,248,253,0.2) 70%, rgba(236,248,253,0.3) 100%);
  --ice-1: radial-gradient(circle 1.3px at 56% 12%, #fff 0, transparent 100%), radial-gradient(circle 1.6px at 38% 72%, rgba(255,255,255,0.12) 45%, rgba(255,255,255,0.8) 75%, transparent 100%), radial-gradient(circle 1.2px at 44% 80%, rgba(255,255,255,0.12) 45%, rgba(255,255,255,0.75) 75%, transparent 100%);
  --ice-2: radial-gradient(circle 1.2px at 28% 20%, #fff 0, transparent 100%), linear-gradient(118deg, transparent 55%, rgba(255,255,255,0.32) 56.6%, rgba(255,255,255,0.05) 58.4%, transparent 60%), radial-gradient(circle 1.4px at 62% 76%, rgba(255,255,255,0.12) 45%, rgba(255,255,255,0.8) 75%, transparent 100%);
  --ice-3: radial-gradient(circle 1.4px at 66% 16%, #fff 0, transparent 100%), linear-gradient(102deg, transparent 40%, rgba(255,255,255,0.28) 41.6%, rgba(255,255,255,0.04) 43.4%, transparent 45%), radial-gradient(circle 1.8px at 32% 64%, rgba(255,255,255,0.12) 45%, rgba(255,255,255,0.8) 75%, transparent 100%), radial-gradient(circle 1.1px at 70% 84%, rgba(255,255,255,0.12) 45%, rgba(255,255,255,0.7) 75%, transparent 100%);
  position: relative;
  z-index: 0;
  overflow: hidden;
  margin: 1.6em 4px 1.6em;
  padding: 30px 22px 14px !important;
  border-radius: 24px;
  background-color: #1b6582 !important;
  background-image: linear-gradient(180deg, rgba(4,26,40,0.55) 0, rgba(4,26,40,0.2) 46px, transparent 120px),
    linear-gradient(180deg, #175a74 0, #1d6c89 100%) !important;
  background-size: 100% 100% !important;
  background-position: 0 0 !important;
  background-repeat: no-repeat !important;
  box-shadow: 0 0 0 1px rgba(5,50,70,0.6), 0 3px 0 1px #13627c, 2px 6px 4px rgba(60,30,20,0.32), 12px 24px 30px -8px rgba(130,50,30,0.45) !important;
}

#outer #main.stats-index ul.statistics.index > li.listbox:after {
  content: "";
  position: absolute;
  z-index: 0;
  top: -20px;
  left: -20px;
  right: -20px;
  bottom: -20px;
  background-color: #4a87a2;
  background-image: linear-gradient(180deg, #123f53 0, #164e65 80px, #1d6580 150px, #2a7d98 230px, transparent 310px),
    radial-gradient(ellipse 22% 70px at 18% 300px, rgba(214,238,248,0.22) 0, rgba(214,238,248,0.110) 45%, transparent 100%),
    radial-gradient(ellipse 26% 90px at 52% 380px, rgba(214,238,248,0.18) 0, rgba(214,238,248,0.090) 45%, transparent 100%),
    radial-gradient(ellipse 20% 64px at 84% 290px, rgba(214,238,248,0.2) 0, rgba(214,238,248,0.100) 45%, transparent 100%),
    radial-gradient(ellipse 30% 50px at 36% 200px, rgba(214,238,248,0.12) 0, rgba(214,238,248,0.060) 45%, transparent 100%),
    radial-gradient(ellipse 24% 46px at 70% 210px, rgba(214,238,248,0.12) 0, rgba(214,238,248,0.060) 45%, transparent 100%),
    linear-gradient(180deg, transparent 150px, rgba(176,218,234,0.32) 250px, rgba(190,226,240,0.42) 330px, rgba(176,218,234,0.2) 420px, transparent 520px);
  background-size: 100% 310px, 100% 506px, 100% 506px, 100% 506px, 100% 506px, 100% 506px, 100% 506px;
  background-position: 0 0, 0 82px, 0 82px, 0 82px, 0 82px, 0 82px, 0 82px;
  background-repeat: no-repeat, repeat, repeat, repeat, repeat, repeat, repeat;
  filter: blur(12px);
}

#outer #main.stats-index ul.statistics.index > li.listbox:before {
  content: "";
  position: absolute;
  z-index: 1;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  border-radius: 24px;
  background-image: linear-gradient(180deg, rgba(255,255,255,0.5) 0, rgba(255,255,255,0.08) 45%, rgba(0,40,60,0.25) 100%),
    linear-gradient(180deg, #2a9cbd 0, #127392 70%, #0d5f7a 100%),
    linear-gradient(180deg, #2a9cbd 0, #127392 70%, #0d5f7a 100%);
  background-size: 100% 13px, 44px 9px, 44px 9px;
  background-position: 0 0, 28% 2px, 72% 2px;
  background-repeat: no-repeat;
  box-shadow: inset 0 2px 0 rgba(255,255,255,0.55), inset 0 0 0 4px #2392b3, inset 0 0 0 13px #1a7f9f, inset 0 0 0 14px rgba(0,40,60,0.5), inset 0 34px 24px -12px rgba(0,40,62,0.6), inset 22px 0 18px -10px rgba(0,40,62,0.4), inset -12px -12px 16px -8px rgba(0,40,62,0.4);
}

#outer #main.stats-index ul.statistics.index > li.listbox > h5.heading {
  display: inline-block;
  position: relative;
  z-index: 4;
  margin: -14px 0 0 -2px !important;
  padding: 0.28em 1em 0.32em !important;
  border-radius: 6px !important;
  background-color: #fffdf6 !important;
  background-image: linear-gradient(170deg, rgba(255,255,255,0.9) 0, transparent 40%, rgba(120,90,60,0.08) 100%) !important;
  box-shadow: inset 0 0 0 2px #fffdf6, inset 0 0 0 3.5px #e8336d, 0 1px 1.5px rgba(0,40,60,0.45), 1px 3px 5px -2px rgba(0,40,60,0.4) !important;
  color: #b3134f;
  font-size: 1.2em;
  text-shadow: none;
}

#outer #main.stats-index ul.statistics.index > li.listbox > ul.index {
  position: relative;
  z-index: 2;
  overflow: hidden;
  justify-content: center;
  margin: 0 -8px !important;
}

#outer #main.stats-index ul.statistics.index > li.listbox > ul.index:after {
  content: none;
}

#outer #main.stats-index ul.statistics.index > li.listbox > ul.index:before {
  content: none;
}

#outer #main.stats-index .listbox ul.index > li {
  display: flex;
  flex: 0 0 212px;
  flex-direction: column;
  justify-content: flex-start;
  align-self: flex-start;
  box-sizing: border-box;
  width: 212px;
  max-width: 212px;
  min-height: 410px;
  margin: 48px 10px 48px !important;
  padding: 159px 0 54px !important;
  border: none !important;
  border-top-left-radius: 21.2px 33px;
  border-top-right-radius: 21.2px 33px;
  border-bottom-right-radius: 14px 14px;
  border-bottom-left-radius: 14px 14px;
  background-color: #d4285f !important;
  background-image: var(--dew-fine), linear-gradient(rgba(255,246,250,0.07), rgba(255,246,250,0.07)), linear-gradient(90deg, transparent 17.6%, rgba(255,255,255,0.4) 18.8%, rgba(255,255,255,0.86) 19.7%, rgba(255,255,255,0.4) 20.6%, transparent 22%), linear-gradient(90deg, rgba(255,244,248,0.6) 0, rgba(255,244,248,0.16) 1%, transparent 2.6%, transparent 11%, rgba(255,255,255,0.1) 12%, rgba(255,255,255,0.24) 18.5%, rgba(255,255,255,0.1) 26%, transparent 36%, transparent 69%, rgba(255,255,255,0.13) 76%, transparent 83%, transparent 96.6%, rgba(214,244,252,0.52) 98.8%, rgba(214,244,252,0.3) 100%), linear-gradient(90deg, transparent 55%, rgba(40,150,170,0.1) 61%, transparent 67%), linear-gradient(90deg, rgba(16,14,40,0.5) 0, rgba(16,14,40,0.3) 3%, rgba(16,14,40,0.13) 8%, transparent 15%, transparent 55%, rgba(16,14,40,0.1) 66%, rgba(16,14,40,0.06) 75%, rgba(16,14,40,0.26) 87%, rgba(16,14,40,0.48) 95%, rgba(16,14,40,0.5) 100%), linear-gradient(180deg, transparent 0, rgba(56,108,136,0.72) 42%, rgba(40,92,120,0.9) 100%), linear-gradient(180deg, transparent 0, rgba(8,40,58,0.3) 100%), radial-gradient(ellipse 106px 33px at 50% 0, transparent 99.3%, #f3efec 100%), radial-gradient(ellipse 106px 33px at 50% 0, transparent 99.3%, #ffd84a 100%), radial-gradient(ellipse 106px 33px at 50% 0, transparent 99.3%, #fff3d6 100%), linear-gradient(#f3efec, #f3efec), linear-gradient(180deg, rgba(255,220,232,0.16) 0, transparent 22%, transparent 70%, rgba(30,0,14,0.18) 100%), linear-gradient(90deg, #3a0618 0, #74103a 1.2%, #a51b4c 2.6%, #77123a 5%, #6b0e33 7.5%, #93163f 10%, #c11f55 13.5%, #dc2d66 16.5%, #ec4a7d 18.2%, #f57aa0 19.8%, #e9497d 21.6%, #df3069 33%, #d4285f 42%, #cb245a 52%, #b71f51 60%, #bd2055 65%, #cf2a61 72%, #d83467 77%, #c0215a 82%, #93163f 88%, #690d30 93%, #4f0a24 96.5%, #7e1238 98.6%, #36051a 100%) !important;
  background-size: var(--dew-fine-size), 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 84px, 100% 150px, 100% 39px, 100% 39px, 100% 39px, 100% 12px, 100% 100%, 100% 100% !important;
  background-position: var(--dew-fine-zero), 0 0, 0 0, 0 0, 0 0, 0 0, 0 100%, 0 100%, 0 124px, 0 120.5px, 0 119px, 0 156px, 0 0, 0 0 !important;
  background-repeat: var(--dew-fine-rep), no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat !important;
  box-shadow: 12px 4px 16px -6px rgba(0,26,40,0.55) !important;
}

#outer #main.stats-index .listbox ul.index > li::before {
  content: "";
  position: absolute;
  z-index: 4;
  top: -37.8px;
  left: 14px;
  width: 184px;
  height: 57px;
  border-radius: 50%;
  background-color: #98a2a9;
  background-image: radial-gradient(ellipse 34px 1.8px at 52px 53.9px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 16px 1.3px at 138px 4.3px, rgba(255,255,255,0.8) 0, transparent 100%), radial-gradient(ellipse 10px 5px at 179px 30.5px, rgba(30,38,44,0.32) 0, transparent 100%), radial-gradient(ellipse 92px 28.5px at 50% 23.9px, transparent 99.3%, #f6f8f9 100%, #d5dce0 103%, #a7b1b7 108%, #7b858c 114%, #5c666d 120%), radial-gradient(ellipse 50% 50% at 50% 50%, transparent 92.73%, #4f5a61 93.33%, #aeb8be 94.53%, #f4f7f8 96.53%, #cfd6da 98.33%, #8c979e 99%, #5b656c 100%), radial-gradient(ellipse 0.9px 0.6px at 61.4px 33.3px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 2px 1.2px at 62px 33.8px, rgba(255,255,255,0.2) 0, rgba(255,255,255,0.1) 50%, rgba(60,72,80,0.4) 80%, transparent 100%), radial-gradient(ellipse 0.8px 0.5px at 143.5px 39.3px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.8px 1.1px at 144px 39.8px, rgba(255,255,255,0.2) 0, rgba(255,255,255,0.1) 50%, rgba(60,72,80,0.4) 80%, transparent 100%), radial-gradient(ellipse 0.6px 0.4px at 33.6px 41.4px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.4px 0.9px at 34px 41.8px, rgba(255,255,255,0.2) 0, rgba(255,255,255,0.1) 50%, rgba(60,72,80,0.4) 80%, transparent 100%), radial-gradient(ellipse 27px 11.5px at 114px 56.3px, transparent 86%, rgba(60,70,78,0.65) 90%, rgba(255,255,255,0.7) 94.5%, transparent 99%), radial-gradient(ellipse 48px 2.2px at 102px 23px, rgba(255,255,255,0.75) 0, transparent 100%), radial-gradient(ellipse 77.9px 24.2px at 92px 47.8px, transparent 84%, rgba(255,255,255,0.5) 85.5%, rgba(80,92,100,0.3) 87.5%, transparent 89%), radial-gradient(ellipse 58px 13px at 70px 35.8px, rgba(255,255,255,0.45) 0, transparent 100%), conic-gradient(from 20deg at 92px 47.8px, rgba(255,255,255,0.2) 0, rgba(0,0,0,0.06) 50deg, rgba(255,255,255,0.14) 110deg, rgba(0,0,0,0.08) 175deg, rgba(255,255,255,0.16) 230deg, rgba(0,0,0,0.06) 290deg, rgba(255,255,255,0.2) 360deg), radial-gradient(ellipse 77.9px 24.2px at 92px 47.8px, #d8dee1 0, #d0d7da 45%, #c3cbcf 80%, #b3bcc1 95%, #a1abb1 99%, #59636a 100.8%, #3b444a 102.6%, #6f7a81 104.2%, transparent 105%), linear-gradient(90deg, rgba(20,28,34,0.22) 0, transparent 45%, transparent 60%, rgba(255,255,255,0.2) 100%), radial-gradient(ellipse 85.9px 26.6px at 92px 28.5px, #9aa4ab 0, #8b959c 70%, #a6b0b6 84%, #c5cdd2 94%, #d9dfe2 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
}

#outer #main.stats-index .listbox ul.index > li::after {
  content: "";
  position: absolute;
  z-index: 3;
  top: -9.2px;
  left: 14px;
  width: 184px;
  height: 36.8px;
  border-top-left-radius: 0 0;
  border-top-right-radius: 0 0;
  border-bottom-right-radius: 92px 28.5px;
  border-bottom-left-radius: 92px 28.5px;
  background-image: linear-gradient(90deg, #3e474d 0, #8c979e 2%, #e3e8eb 6%, #a8b2b8 11%, #79848b 13%, #d9dfe2 17%, #ffffff 20%, #c1cace 24.5%, #8b969c 42%, #a9b3b9 55%, #6c777e 68%, #8a949b 78%, #c6ced3 86%, #737e85 93%, #384146 100%);
  box-shadow: inset 0 -2px 2px rgba(20,26,32,0.5), 0 1.5px 1.5px rgba(50,6,24,0.55);
}

#outer #main.stats-index .listbox li > dl > dt::before {
  content: "";
  position: absolute;
  z-index: 5;
  top: -40.5px;
  left: 87px;
  width: 38px;
  height: 66px;
  border-top-left-radius: 19px 20px;
  border-top-right-radius: 19px 20px;
  border-bottom-right-radius: 12px 10px;
  border-bottom-left-radius: 12px 10px;
  background-image: radial-gradient(circle 4.8px at 19px 47px, #ffffff 0, #e7ecee 32%, #a4aeb4 66%, #737d84 88%, transparent 100%),
    radial-gradient(ellipse 10px 11px at 19px 48px, transparent 70%, rgba(40,48,54,0.7) 78%, rgba(255,255,255,0.55) 86%, transparent 93%),
    radial-gradient(ellipse 12.5px 11px at 19px 17px, #8d979d 0, #87929a 58%, #555f66 78%, #f5f7f8 87%, #ccd3d7 94%, transparent 100%),
    linear-gradient(180deg, rgba(255,255,255,0.4) 0, transparent 30%, transparent 72%, rgba(0,0,0,0.14) 100%),
    linear-gradient(90deg, #7e888f 0, #e2e7ea 9%, #fbfcfc 20%, #d9dfe2 42%, #c2cace 68%, #e6eaed 86%, #6f7980 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,0.45), inset 0 0 0 2.2px rgba(90,100,108,0.22), 2px 4px 4px rgba(30,40,48,0.4);
  transform-origin: 19px 47px;
  transform: scale(1, 0.31) rotate(-30deg);
}

#outer #main.stats-index .listbox li > dl > dt::after {
  content: "";
  position: absolute;
  z-index: 2;
  top: 0;
  left: 0;
  width: 212px;
  height: 66px;
  border-top-left-radius: 21.2px 33px;
  border-top-right-radius: 21.2px 33px;
  border-bottom-right-radius: 106px 33px;
  border-bottom-left-radius: 106px 33px;
  background-image: radial-gradient(ellipse 88.3px 27.4px at 50% 0, transparent 98.2%, rgba(255,226,238,0.5) 99.1%, rgba(255,226,238,0.16) 99.8%, rgba(60,0,22,0.38) 100.6%, transparent 101.6%), radial-gradient(ellipse 92px 28.5px at 50% 0, transparent 98.2%, rgba(255,226,238,0.5) 99.1%, rgba(255,226,238,0.16) 99.8%, rgba(60,0,22,0.38) 100.6%, transparent 101.6%), radial-gradient(ellipse 94.9px 29.4px at 50% 0, transparent 98.2%, rgba(255,226,238,0.5) 99.1%, rgba(255,226,238,0.16) 99.8%, rgba(60,0,22,0.38) 100.6%, transparent 101.6%), radial-gradient(ellipse 97.6px 30.3px at 50% 0, transparent 98.2%, rgba(255,226,238,0.5) 99.1%, rgba(255,226,238,0.16) 99.8%, rgba(60,0,22,0.38) 100.6%, transparent 101.6%), radial-gradient(ellipse 100px 31px at 50% 0, transparent 98.2%, rgba(255,226,238,0.5) 99.1%, rgba(255,226,238,0.16) 99.8%, rgba(60,0,22,0.38) 100.6%, transparent 101.6%), var(--dew-fine), linear-gradient(90deg, transparent 17.6%, rgba(255,255,255,0.4) 18.8%, rgba(255,255,255,0.86) 19.7%, rgba(255,255,255,0.4) 20.6%, transparent 22%), linear-gradient(90deg, rgba(255,244,248,0.6) 0, rgba(255,244,248,0.16) 1%, transparent 2.6%, transparent 11%, rgba(255,255,255,0.1) 12%, rgba(255,255,255,0.24) 18.5%, rgba(255,255,255,0.1) 26%, transparent 36%, transparent 69%, rgba(255,255,255,0.13) 76%, transparent 83%, transparent 96.6%, rgba(214,244,252,0.52) 98.8%, rgba(214,244,252,0.3) 100%), radial-gradient(ellipse 106px 32.9px at 50% 0, transparent 70%, rgba(40,0,16,0.3) 88%, rgba(40,0,16,0.42) 97%, rgba(255,210,226,0.4) 100%), linear-gradient(180deg, transparent 0, rgba(40,0,16,0.3) 100%), radial-gradient(ellipse 92.8px 28.8px at 50% 0, transparent 62%, rgba(255,236,244,0.4) 84%, rgba(255,236,244,0.62) 94%, rgba(255,236,244,0.15) 103%, transparent 108%), linear-gradient(90deg, rgba(16,14,40,0.55) 0, rgba(16,14,40,0.2) 6%, transparent 16%, transparent 52%, rgba(16,14,40,0.18) 70%, rgba(16,14,40,0.5) 92%, rgba(16,14,40,0.6) 100%), linear-gradient(90deg, #3a0618 0, #74103a 1.2%, #a51b4c 2.6%, #77123a 5%, #6b0e33 7.5%, #93163f 10%, #c11f55 13.5%, #dc2d66 16.5%, #ec4a7d 18.2%, #f57aa0 19.8%, #e9497d 21.6%, #df3069 33%, #d4285f 42%, #cb245a 52%, #b71f51 60%, #bd2055 65%, #cf2a61 72%, #d83467 77%, #c0215a 82%, #93163f 88%, #690d30 93%, #4f0a24 96.5%, #7e1238 98.6%, #36051a 100%);
  background-size: 212px 31.4px, 212px 32.5px, 212px 33.4px, 212px 34.3px, 212px 35px, var(--dew-fine-size), 100% 100%, 100% 100%, 212px 34px, 100% 33px, 212px 40px, 100% 100%, 100% 100%;
  background-position: 0 3.5px, 0 7.5px, 0 11px, 0 14.5px, 0 18px, var(--dew-fine-zero), 0 0, 0 0, 0 33px, 0 0, 0 9px, 0 0, 0 0;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, var(--dew-fine-rep), no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat;
}

#outer #main.stats-index .listbox li > dl > dd::before {
  content: "";
  position: absolute;
  z-index: 1;
  top: 0;
  left: 0;
  width: 212px;
  bottom: 0;
  border-top-left-radius: 21.2px 33px;
  border-top-right-radius: 21.2px 33px;
  border-bottom-right-radius: 14px 14px;
  border-bottom-left-radius: 14px 14px;
  background-image: radial-gradient(ellipse 1px 0.8px at 13.7px 287.8px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.8px 1.1px at 14.7px 290px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 2.8px 2.7px at 15.1px 289.5px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 0.7px 0.6px at 198.6px 194.8px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.3px 0.8px at 199.3px 196.4px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 2.1px 2px at 199.6px 196px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 0.9px 0.8px at 106.2px 328.7px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.7px 1px at 107.2px 330.9px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 2.7px 2.6px at 107.6px 330.4px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 0.9px 0.7px at 15.1px 231.6px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.6px 0.9px at 16px 233.6px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 2.5px 2.4px at 16.3px 233.1px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 1.1px 0.9px at 15.3px 90.4px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.9px 1.2px at 16.4px 92.9px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 3.1px 2.9px at 16.8px 92.3px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 1px 0.9px at 184.2px 114.6px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.9px 1.2px at 185.3px 117.1px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 3px 2.9px at 185.7px 116.5px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 1px 0.8px at 20.6px 144px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.8px 1.1px at 21.6px 146.3px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 2.8px 2.7px at 22px 145.7px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 0.8px 0.6px at 194.6px 292.3px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.4px 0.8px at 195.4px 294.1px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 2.2px 2.1px at 195.7px 293.7px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 1px 0.8px at 191.9px 245.9px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 1.9px 1.1px at 193px 248.3px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 3px 2.8px at 193.4px 247.7px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 1.3px 1.1px at 186.5px 230.8px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 2.4px 1.5px at 187.9px 233.8px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 3.9px 3.7px at 188.4px 233.1px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 2.5px 82.3px at 187.6px 146.3px, rgba(60,0,25,0.12) 0, rgba(60,0,25,0.1) 60%, rgba(255,255,255,0.3) 82%, transparent 100%), radial-gradient(ellipse 1.1px 0.9px at 24.5px 290.9px, rgba(255,255,255,0.95) 0, transparent 100%), radial-gradient(ellipse 2.1px 1.3px at 25.7px 293.6px, rgba(255,255,255,0.55) 0, transparent 100%), radial-gradient(ellipse 3.3px 3.1px at 26.1px 292.9px, rgba(80,8,36,0.2) 0, rgba(80,8,36,0.14) 62%, transparent 100%), radial-gradient(ellipse 2.2px 94.6px at 25.4px 194.6px, rgba(60,0,25,0.12) 0, rgba(60,0,25,0.1) 60%, rgba(255,255,255,0.3) 82%, transparent 100%);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
}

#outer #main.stats-index .listbox li:nth-child(2n) > dl > dd::before {
  transform: scaleX(-1);
}

#outer #main.stats-index .listbox li:nth-child(2n) > dl > dt::before {
  transform: scale(1, 0.31) rotate(-21deg);
}

#outer #main.stats-index .listbox li:nth-child(3n) > dl > dt::before {
  transform: scale(1, 0.31) rotate(-39deg);
}

#outer #main.stats-index .listbox ul.index > li > dl {
  display: flex;
  flex-direction: column;
  justify-content: center;
  position: static;
  box-sizing: border-box;
  min-height: 197px;
  margin: 0 !important;
  padding: 8px 28px 40px !important;
  border: none !important;
  border-top-left-radius: 0 0;
  border-top-right-radius: 0 0;
  border-bottom-right-radius: 106px 33px;
  border-bottom-left-radius: 106px 33px;
  background-color: transparent !important;
  background-image: var(--dew-fine), linear-gradient(rgba(255,246,250,0.07), rgba(255,246,250,0.07)), linear-gradient(90deg, transparent 17.6%, rgba(255,255,255,0.4) 18.8%, rgba(255,255,255,0.86) 19.7%, rgba(255,255,255,0.4) 20.6%, transparent 22%), linear-gradient(90deg, rgba(255,244,248,0.6) 0, rgba(255,244,248,0.16) 1%, transparent 2.6%, transparent 11%, rgba(255,255,255,0.1) 12%, rgba(255,255,255,0.24) 18.5%, rgba(255,255,255,0.1) 26%, transparent 36%, transparent 69%, rgba(255,255,255,0.13) 76%, transparent 83%, transparent 96.6%, rgba(214,244,252,0.52) 98.8%, rgba(214,244,252,0.3) 100%), linear-gradient(90deg, transparent 55%, rgba(40,150,170,0.1) 61%, transparent 67%), linear-gradient(90deg, rgba(16,14,40,0.5) 0, rgba(16,14,40,0.3) 3%, rgba(16,14,40,0.13) 8%, transparent 15%, transparent 55%, rgba(16,14,40,0.1) 66%, rgba(16,14,40,0.06) 75%, rgba(16,14,40,0.26) 87%, rgba(16,14,40,0.48) 95%, rgba(16,14,40,0.5) 100%), radial-gradient(ellipse 106px 33px at 50% 0, #f3efec 99.3%, transparent 100%), linear-gradient(#f3efec, #f3efec), linear-gradient(#f3efec, #f3efec), radial-gradient(ellipse 106px 33px at 50% 0, #ffd84a 99.3%, transparent 100%), linear-gradient(#ffd84a, #ffd84a), radial-gradient(ellipse 106px 33px at 50% 0, #fff3d6 99.3%, transparent 100%), linear-gradient(#fff3d6, #fff3d6) !important;
  background-size: var(--dew-fine-size), 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 38px, 100% 160px, 100% 160px, 100% 34.5px, 100% 6px, 100% 33px, 100% 5px !important;
  background-position: var(--dew-fine-zero), 0 0, 0 0, 0 0, 0 0, 0 0, left 0 bottom 0, left 0 top 0, left 0 bottom 37.5px, left 0 bottom 0, left 0 bottom 34px, left 0 bottom 0, left 0 bottom 32.5px !important;
  background-repeat: var(--dew-fine-rep), no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat !important;
  box-shadow: none !important;
}

#outer #main.stats-index .listbox ul.index > li > dl > dt {
  min-height: 0;
  margin: 0 0 3px;
  line-height: 1.15;
  text-align: center;
}

#outer #main.stats-index .listbox ul.index > li > dl > dt a {
  display: flex;
  align-items: safe center;
  justify-content: center;
  position: absolute;
  z-index: 2;
  top: 72px;
  left: 61px;
  box-sizing: border-box;
  width: 90px;
  height: 72px;
  margin: 0;
  padding: 0 2px;
  overflow-x: visible;
  overflow-y: clip;
  color: #fdf6f8;
  font-size: 15px;
  font-weight: 400;
  letter-spacing: 0.01em;
  line-height: 18px;
  text-align: center;
  text-shadow: 0 0 1px rgba(110,0,40,0.7), 0 1px 1.5px rgba(80,0,28,0.4);
}

#outer #main.stats-index .listbox ul.index > li > dl > dt a:hover,
#outer #main.stats-index .listbox ul.index > li > dl > dt a:focus {
  color: #ffffff;
  text-shadow: 0 0 1px rgba(110,0,40,0.55), 0 0 6px rgba(255,236,244,0.75);
}

#outer #main.stats-index .listbox ul.index > li > dl > dt .words {
  color: #56707c;
  font-size: 0.78em;
}

#outer #main.stats-index .listbox ul.index > li > dl > dt .fandom {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
  color: #56707c;
  font-size: 0.74em;
}

#outer #main.stats-index .listbox ul.index > li > dl > dd {
  margin: 0 !important;
}

#outer #main.stats-index .listbox ul.index dl.stats {
  column-gap: 6px;
  margin-top: 5px !important;
  padding-top: 4px !important;
  border-top: 1px solid rgba(200,34,90,0.4) !important;
}

#outer #main.stats-index .listbox ul.index dl.stats dt {
  color: #8a1543;
  font-size: 9.5px;
  letter-spacing: 0.05em;
  line-height: 1.95;
  white-space: nowrap;
}

#outer #main.stats-index .listbox ul.index dl.stats dd {
  color: #0b3b4f;
  font-size: 1em;
  line-height: 1.5;
}

#outer #main.stats-index .listbox li > dl::before {
  content: "";
  display: block;
  position: absolute;
  z-index: -1;
  left: -150px;
  bottom: -70px;
  width: 512px;
  height: 230px;
  border-radius: 50%;
  background-image: radial-gradient(ellipse 34% 30% at 50% 66%, rgba(8,40,58,0.5) 0, rgba(8,40,58,0.22) 60%, transparent 100%),
    radial-gradient(ellipse 50% 50% at 50% 56%, rgba(206,234,246,0.62) 0, rgba(196,228,242,0.42) 40%, rgba(186,222,238,0.16) 72%, transparent 100%);
  filter: blur(14px);
}

#outer #main.stats-index .listbox li > dl::after,
#outer #main.stats-index .listbox li > dl > dd::after,
#outer #main.stats-index .listbox dl.stats::before,
#outer #main.stats-index .listbox dl.stats::after,
#outer #main.stats-index .listbox li > dl > dt .words::before,
#outer #main.stats-index .listbox li > dl > dt .words::after,
#outer #main.stats-index .listbox dl.stats dt.hits::before,
#outer #main.stats-index .listbox dl.stats dt.hits::after,
#outer #main.stats-index .listbox dl.stats dd.hits::before,
#outer #main.stats-index .listbox dl.stats dd.hits::after,
#outer #main.stats-index .listbox dl.stats dt.kudos::before,
#outer #main.stats-index .listbox dl.stats dt.kudos::after,
#outer #main.stats-index .listbox dl.stats dd.kudos::before,
#outer #main.stats-index .listbox dl.stats dd.kudos::after,
#outer #main.stats-index .listbox dl.stats dt.comments::before,
#outer #main.stats-index .listbox dl.stats dt.comments::after,
#outer #main.stats-index .listbox dl.stats dd.comments::before,
#outer #main.stats-index .listbox dl.stats dd.comments::after,
#outer #main.stats-index .listbox dl.stats dt.bookmarks::before,
#outer #main.stats-index .listbox dl.stats dt.bookmarks::after,
#outer #main.stats-index .listbox dl.stats dd.bookmarks::before,
#outer #main.stats-index .listbox dl.stats dd.bookmarks::after {
  content: "";
  display: block;
  position: absolute;
  margin: 0;
  padding: 0;
  border: none;
  background-color: transparent;
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 4px rgba(255,255,255,0.5), inset 0 1.5px 1px rgba(255,255,255,0.85), inset 0 -3px 4px rgba(16,60,88,0.28), 0 0 0 0.5px rgba(16,60,88,0.25), 2px 7px 9px -3px rgba(4,28,44,0.6);
}

#outer #main.stats-index .listbox li > dl::after {
  z-index: -1;
  left: -68.4px;
  bottom: 64px;
  width: 56.8px;
  height: 69.9px;
  border-top-left-radius: 6.3px 14.8px;
  border-top-right-radius: 29.8px 3.1px;
  border-bottom-right-radius: 6.3px 14.8px;
  border-bottom-left-radius: 29.8px 3.1px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 45.8px 28.7px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-2), var(--ice-c), conic-gradient(from 22.8deg at 47px 28.3px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.445) 2.5deg, rgba(104,160,194,0.445) 154.7deg, rgba(236,250,254,0.64) 155.9deg, rgba(20,70,100,0.36) 158.5deg, rgba(224,244,251,0.327) 159.8deg, rgba(204,233,247,0.327) 250.6deg, rgba(255,255,255,0.95) 253.1deg, rgba(242,251,254,0.62) 256.1deg, rgba(230,245,252,0.5) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-34deg);
}

#outer #main.stats-index .listbox li > dl > dd::after {
  z-index: -1;
  left: 186.8px;
  bottom: 100px;
  width: 54.5px;
  height: 63.8px;
  border-top-left-radius: 6.2px 9.7px;
  border-top-right-radius: 21.6px 2.8px;
  border-bottom-right-radius: 6.2px 9.7px;
  border-bottom-left-radius: 21.6px 2.8px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 41.1px 24.9px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-2), var(--ice-c), conic-gradient(from 32.6deg at 42.3px 24.5px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.402) 2.5deg, rgba(104,160,194,0.402) 144.9deg, rgba(236,250,254,0.57) 146.1deg, rgba(20,70,100,0.4) 148.7deg, rgba(224,244,251,0.279) 150deg, rgba(204,233,247,0.279) 242.3deg, rgba(255,255,255,0.95) 244.8deg, rgba(242,251,254,0.582) 247.8deg, rgba(230,245,252,0.462) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(24deg);
}

#outer #main.stats-index .listbox dl.stats::before {
  z-index: -1;
  left: 222.3px;
  bottom: 62px;
  width: 55.4px;
  height: 61.1px;
  border-top-left-radius: 4.8px 7.6px;
  border-top-right-radius: 28.3px 1.3px;
  border-bottom-right-radius: 4.8px 7.6px;
  border-bottom-left-radius: 28.3px 1.3px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 46.1px 15.3px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-c), conic-gradient(from 32.4deg at 47.3px 14.9px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.419) 2.5deg, rgba(104,160,194,0.419) 145.1deg, rgba(236,250,254,0.6) 146.3deg, rgba(20,70,100,0.38) 148.9deg, rgba(224,244,251,0.298) 150.2deg, rgba(204,233,247,0.298) 237.7deg, rgba(255,255,255,0.95) 240.2deg, rgba(242,251,254,0.597) 243.2deg, rgba(230,245,252,0.477) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-14deg);
}

#outer #main.stats-index .listbox dl.stats::after {
  z-index: -1;
  left: -115.7px;
  bottom: 40px;
  width: 63.4px;
  height: 69.1px;
  border-top-left-radius: 15.1px 10.7px;
  border-top-right-radius: 24.3px 6.6px;
  border-bottom-right-radius: 15.1px 10.7px;
  border-bottom-left-radius: 24.3px 6.6px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 37.9px 28.1px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-1), var(--ice-c), conic-gradient(from 54.8deg at 39.1px 27.7px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.376) 2.5deg, rgba(104,160,194,0.376) 122.7deg, rgba(236,250,254,0.53) 123.9deg, rgba(20,70,100,0.43) 126.5deg, rgba(224,244,251,0.251) 127.8deg, rgba(204,233,247,0.251) 227.9deg, rgba(255,255,255,0.95) 230.4deg, rgba(242,251,254,0.56) 233.4deg, rgba(230,245,252,0.44) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(38deg);
}

#outer #main.stats-index .listbox li > dl > dt .words::before {
  z-index: -1;
  left: 263.6px;
  bottom: 36px;
  width: 64.8px;
  height: 63.6px;
  border-top-left-radius: 24.1px 6.2px;
  border-top-right-radius: 20.5px 7.4px;
  border-bottom-right-radius: 24.1px 6.2px;
  border-bottom-left-radius: 20.5px 7.4px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 28.5px 20.2px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-2), var(--ice-c), conic-gradient(from 75.5deg at 29.7px 19.8px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.367) 2.5deg, rgba(104,160,194,0.367) 102deg, rgba(236,250,254,0.51) 103.2deg, rgba(20,70,100,0.44) 105.8deg, rgba(224,244,251,0.241) 107.1deg, rgba(204,233,247,0.241) 211.8deg, rgba(255,255,255,0.95) 214.3deg, rgba(242,251,254,0.552) 217.3deg, rgba(230,245,252,0.432) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-27deg);
}

#outer #main.stats-index .listbox li > dl > dt .words::after {
  z-index: -1;
  left: 130.3px;
  bottom: 90px;
  width: 47.4px;
  height: 53px;
  border-top-left-radius: 18.9px 2.1px;
  border-top-right-radius: 5.7px 7.1px;
  border-bottom-right-radius: 18.9px 2.1px;
  border-bottom-left-radius: 5.7px 7.1px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 9.8px 18.1px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-2), var(--ice-f), var(--ice-m), conic-gradient(from 83.6deg at 11px 17.7px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.509) 2.5deg, rgba(104,160,194,0.509) 93.9deg, rgba(236,250,254,0.75) 95.1deg, rgba(20,70,100,0.28) 97.7deg, rgba(224,244,251,0.395) 99deg, rgba(204,233,247,0.395) 235.1deg, rgba(255,255,255,0.95) 237.6deg, rgba(242,251,254,0.675) 240.6deg, rgba(230,245,252,0.555) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(12deg);
}

#outer #main.stats-index .listbox dl.stats dt.hits::before {
  z-index: 6;
  left: -42.8px;
  bottom: 30px;
  width: 57.6px;
  height: 62.7px;
  border-top-left-radius: 7.9px 8.6px;
  border-top-right-radius: 25.5px 2.7px;
  border-bottom-right-radius: 7.9px 8.6px;
  border-bottom-left-radius: 25.5px 2.7px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 42.7px 19.8px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-3), var(--ice-c), conic-gradient(from 42.9deg at 43.9px 19.4px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.447) 2.5deg, rgba(104,160,194,0.447) 134.6deg, rgba(236,250,254,0.65) 135.8deg, rgba(20,70,100,0.35) 138.4deg, rgba(224,244,251,0.379) 139.7deg, rgba(204,233,247,0.379) 230.6deg, rgba(255,255,255,0.95) 233.1deg, rgba(242,251,254,0.717) 236.1deg, rgba(230,245,252,0.597) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-22.7deg);
}

#outer #main.stats-index .listbox dl.stats dt.hits::after {
  z-index: 6;
  left: 18.7px;
  bottom: 8px;
  width: 50.6px;
  height: 58.2px;
  border-top-left-radius: 2.5px 6.3px;
  border-top-right-radius: 22.9px 0.7px;
  border-bottom-right-radius: 2.5px 6.3px;
  border-bottom-left-radius: 22.9px 0.7px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 44.5px 14.4px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-2), var(--ice-m), conic-gradient(from 21.2deg at 45.7px 14px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.468) 2.5deg, rgba(104,160,194,0.468) 156.3deg, rgba(236,250,254,0.68) 157.5deg, rgba(20,70,100,0.33) 160.1deg, rgba(224,244,251,0.405) 161.4deg, rgba(204,233,247,0.405) 248deg, rgba(255,255,255,0.95) 250.5deg, rgba(242,251,254,0.738) 253.5deg, rgba(230,245,252,0.618) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(3.4deg);
}

#outer #main.stats-index .listbox dl.stats dd.hits::before {
  z-index: 6;
  left: 74.8px;
  bottom: 2px;
  width: 62.3px;
  height: 71.3px;
  border-top-left-radius: 26.8px 4.9px;
  border-top-right-radius: 10.6px 12.3px;
  border-bottom-right-radius: 26.8px 4.9px;
  border-bottom-left-radius: 10.6px 12.3px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 16.5px 29.1px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-3), var(--ice-c), conic-gradient(from 79.6deg at 17.7px 28.7px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.42) 2.5deg, rgba(104,160,194,0.42) 97.9deg, rgba(236,250,254,0.6) 99.1deg, rgba(20,70,100,0.38) 101.7deg, rgba(224,244,251,0.345) 103deg, rgba(204,233,247,0.345) 237deg, rgba(255,255,255,0.95) 239.5deg, rgba(242,251,254,0.69) 242.5deg, rgba(230,245,252,0.57) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-12.2deg);
}

#outer #main.stats-index .listbox dl.stats dd.hits::after {
  z-index: 6;
  left: 138.7px;
  bottom: 8px;
  width: 58.6px;
  height: 66.5px;
  border-top-left-radius: 8.5px 10.3px;
  border-top-right-radius: 24.3px 3.6px;
  border-bottom-right-radius: 8.5px 10.3px;
  border-bottom-left-radius: 24.3px 3.6px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 42.2px 25.2px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-2), var(--ice-m), conic-gradient(from 39.4deg at 43.4px 24.8px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.482) 2.5deg, rgba(104,160,194,0.482) 138.1deg, rgba(236,250,254,0.7) 139.3deg, rgba(20,70,100,0.31) 141.9deg, rgba(224,244,251,0.422) 143.2deg, rgba(204,233,247,0.422) 236.5deg, rgba(255,255,255,0.95) 239deg, rgba(242,251,254,0.752) 242deg, rgba(230,245,252,0.632) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-4.5deg);
}

#outer #main.stats-index .listbox dl.stats dt.kudos::before {
  z-index: 6;
  left: 193px;
  bottom: 28px;
  width: 65.9px;
  height: 73.4px;
  border-top-left-radius: 17.5px 13.6px;
  border-top-right-radius: 28.9px 8.2px;
  border-bottom-right-radius: 17.5px 13.6px;
  border-bottom-left-radius: 28.9px 8.2px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 39.9px 31.5px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-c), conic-gradient(from 52deg at 41.1px 31.1px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.448) 2.5deg, rgba(104,160,194,0.448) 125.5deg, rgba(236,250,254,0.65) 126.7deg, rgba(20,70,100,0.35) 129.3deg, rgba(224,244,251,0.38) 130.6deg, rgba(204,233,247,0.38) 231.4deg, rgba(255,255,255,0.95) 233.9deg, rgba(242,251,254,0.718) 236.9deg, rgba(230,245,252,0.598) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(8deg);
}

#outer #main.stats-index .listbox dl.stats dt.kudos::after {
  z-index: 6;
  left: -42.6px;
  bottom: 66px;
  width: 53.3px;
  height: 54.8px;
  border-top-left-radius: 21.1px 5.9px;
  border-top-right-radius: 16.1px 7.7px;
  border-bottom-right-radius: 21.1px 5.9px;
  border-bottom-left-radius: 16.1px 7.7px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 21.9px 19.9px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-c), conic-gradient(from 74.4deg at 23.1px 19.5px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.433) 2.5deg, rgba(104,160,194,0.433) 103.1deg, rgba(236,250,254,0.62) 104.3deg, rgba(20,70,100,0.37) 106.9deg, rgba(224,244,251,0.362) 108.2deg, rgba(204,233,247,0.362) 218.7deg, rgba(255,255,255,0.95) 221.2deg, rgba(242,251,254,0.703) 224.2deg, rgba(230,245,252,0.583) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-21.2deg);
}

#outer #main.stats-index .listbox dl.stats dd.kudos::before {
  z-index: 7;
  left: -89.1px;
  bottom: -44px;
  width: 74.1px;
  height: 77.6px;
  border-top-left-radius: 31px 3.3px;
  border-top-right-radius: 11.1px 9.3px;
  border-bottom-right-radius: 31px 3.3px;
  border-bottom-left-radius: 11.1px 9.3px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 18.3px 22.7px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-3), var(--ice-c), conic-gradient(from 83.9deg at 19.5px 22.3px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.373) 2.5deg, rgba(104,160,194,0.373) 93.6deg, rgba(236,250,254,0.52) 94.8deg, rgba(20,70,100,0.44) 97.4deg, rgba(224,244,251,0.317) 98.7deg, rgba(204,233,247,0.317) 223.8deg, rgba(255,255,255,0.95) 226.3deg, rgba(242,251,254,0.714) 229.3deg, rgba(230,245,252,0.594) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(7deg);
}

#outer #main.stats-index .listbox dl.stats dd.kudos::after {
  z-index: 7;
  left: -24.1px;
  bottom: -36px;
  width: 68.1px;
  height: 85.7px;
  border-top-left-radius: 32.1px 2.3px;
  border-top-right-radius: 4.7px 15.7px;
  border-bottom-right-radius: 32.1px 2.3px;
  border-bottom-left-radius: 4.7px 15.7px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 7.6px 33.8px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-c), conic-gradient(from 85.9deg at 8.8px 33.4px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.455) 2.5deg, rgba(104,160,194,0.455) 91.6deg, rgba(236,250,254,0.66) 92.8deg, rgba(20,70,100,0.34) 95.4deg, rgba(224,244,251,0.431) 96.7deg, rgba(204,233,247,0.431) 254.8deg, rgba(255,255,255,0.95) 257.3deg, rgba(242,251,254,0.805) 260.3deg, rgba(230,245,252,0.685) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-22.6deg);
}

#outer #main.stats-index .listbox dl.stats dt.comments::before {
  z-index: 7;
  left: 36.4px;
  bottom: -42px;
  width: 71.2px;
  height: 83.6px;
  border-top-left-radius: 6px 13.2px;
  border-top-right-radius: 36.5px 2.2px;
  border-bottom-right-radius: 6px 13.2px;
  border-bottom-left-radius: 36.5px 2.2px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 60px 26.2px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-m), conic-gradient(from 24.3deg at 61.2px 25.8px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.465) 2.5deg, rgba(104,160,194,0.465) 153.2deg, rgba(236,250,254,0.67) 154.4deg, rgba(20,70,100,0.33) 157deg, rgba(224,244,251,0.445) 158.3deg, rgba(204,233,247,0.445) 246.6deg, rgba(255,255,255,0.95) 249.1deg, rgba(242,251,254,0.816) 252.1deg, rgba(230,245,252,0.696) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-9.2deg);
}

#outer #main.stats-index .listbox dl.stats dt.comments::after {
  z-index: 7;
  left: 101.1px;
  bottom: -34px;
  width: 69.9px;
  height: 77.7px;
  border-top-left-radius: 33.1px 1.8px;
  border-top-right-radius: 6.1px 9.6px;
  border-bottom-right-radius: 33.1px 1.8px;
  border-bottom-left-radius: 6.1px 9.6px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 9.6px 20.7px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-3), var(--ice-m), conic-gradient(from 86.9deg at 10.8px 20.3px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.489) 2.5deg, rgba(104,160,194,0.489) 90.6deg, rgba(236,250,254,0.71) 91.8deg, rgba(20,70,100,0.31) 94.4deg, rgba(224,244,251,0.479) 95.7deg, rgba(204,233,247,0.479) 238.2deg, rgba(255,255,255,0.95) 240.7deg, rgba(242,251,254,0.843) 243.7deg, rgba(230,245,252,0.723) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(4.5deg);
}

#outer #main.stats-index .listbox dl.stats dd.comments::before {
  z-index: 7;
  left: 154.9px;
  bottom: -44px;
  width: 86.2px;
  height: 86.4px;
  border-top-left-radius: 24.6px 11.5px;
  border-top-right-radius: 35.9px 7.9px;
  border-bottom-right-radius: 24.6px 11.5px;
  border-bottom-left-radius: 35.9px 7.9px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 49.9px 28.1px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-2), var(--ice-c), conic-gradient(from 64.9deg at 51.1px 27.7px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.433) 2.5deg, rgba(104,160,194,0.433) 112.6deg, rgba(236,250,254,0.62) 113.8deg, rgba(20,70,100,0.37) 116.4deg, rgba(224,244,251,0.401) 117.7deg, rgba(204,233,247,0.401) 215.1deg, rgba(255,255,255,0.95) 217.6deg, rgba(242,251,254,0.781) 220.6deg, rgba(230,245,252,0.661) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-17.6deg);
}

#outer #main.stats-index .listbox dl.stats dd.comments::after {
  z-index: 7;
  left: 222.4px;
  bottom: -38px;
  width: 75.3px;
  height: 76.6px;
  border-top-left-radius: 13.4px 9.4px;
  border-top-right-radius: 33.7px 3.7px;
  border-bottom-right-radius: 13.4px 9.4px;
  border-bottom-left-radius: 33.7px 3.7px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 52.7px 21.3px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-3), var(--ice-c), conic-gradient(from 55deg at 53.9px 20.9px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.381) 2.5deg, rgba(104,160,194,0.381) 122.5deg, rgba(236,250,254,0.54) 123.7deg, rgba(20,70,100,0.43) 126.3deg, rgba(224,244,251,0.33) 127.6deg, rgba(204,233,247,0.33) 218.8deg, rgba(255,255,255,0.95) 221.3deg, rgba(242,251,254,0.724) 224.3deg, rgba(230,245,252,0.604) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-17.9deg);
}

#outer #main.stats-index .listbox dl.stats dt.bookmarks::before {
  z-index: 7;
  left: 204.5px;
  bottom: 62px;
  width: 47px;
  height: 52.4px;
  border-top-left-radius: 23.5px 1.4px;
  border-top-right-radius: 4.7px 7.1px;
  border-bottom-right-radius: 23.5px 1.4px;
  border-bottom-left-radius: 4.7px 7.1px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 6.6px 14.7px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-2), var(--ice-f), var(--ice-m), conic-gradient(from 86.6deg at 7.8px 14.3px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.514) 2.5deg, rgba(104,160,194,0.514) 90.9deg, rgba(236,250,254,0.76) 92.1deg, rgba(20,70,100,0.28) 94.7deg, rgba(224,244,251,0.514) 96deg, rgba(204,233,247,0.514) 237.9deg, rgba(255,255,255,0.95) 240.4deg, rgba(242,251,254,0.871) 243.4deg, rgba(230,245,252,0.751) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(10.1deg);
}

#outer #main.stats-index .listbox dl.stats dt.bookmarks::after {
  z-index: 7;
  left: 270.3px;
  bottom: -20px;
  width: 71.5px;
  height: 79.5px;
  border-top-left-radius: 31.9px 9.2px;
  border-top-right-radius: 19.5px 15px;
  border-bottom-right-radius: 31.9px 9.2px;
  border-bottom-left-radius: 19.5px 15px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 25.9px 34px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-1), var(--ice-m), conic-gradient(from 74deg at 27.1px 33.6px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.499) 2.5deg, rgba(104,160,194,0.499) 103.5deg, rgba(236,250,254,0.73) 104.7deg, rgba(20,70,100,0.3) 107.3deg, rgba(224,244,251,0.494) 108.6deg, rgba(204,233,247,0.494) 231.1deg, rgba(255,255,255,0.95) 233.6deg, rgba(242,251,254,0.855) 236.6deg, rgba(230,245,252,0.735) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(-5.4deg);
}

#outer #main.stats-index .listbox dl.stats dd.bookmarks::before {
  z-index: 7;
  left: -146.7px;
  bottom: -26px;
  width: 73.4px;
  height: 80.2px;
  border-top-left-radius: 27.1px 11.3px;
  border-top-right-radius: 24.3px 12.6px;
  border-bottom-right-radius: 27.1px 11.3px;
  border-bottom-left-radius: 24.3px 12.6px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 33.6px 34.6px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-3), var(--ice-c), conic-gradient(from 67.3deg at 34.8px 34.2px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.402) 2.5deg, rgba(104,160,194,0.402) 110.2deg, rgba(236,250,254,0.57) 111.4deg, rgba(20,70,100,0.4) 114deg, rgba(224,244,251,0.358) 115.3deg, rgba(204,233,247,0.358) 227.5deg, rgba(255,255,255,0.95) 230deg, rgba(242,251,254,0.747) 233deg, rgba(230,245,252,0.627) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(11.8deg);
}

#outer #main.stats-index .listbox dl.stats dd.bookmarks::after {
  z-index: 7;
  left: 90.2px;
  bottom: 30px;
  width: 39.6px;
  height: 48.2px;
  border-top-left-radius: 3.9px 9.6px;
  border-top-right-radius: 21.1px 1.7px;
  border-bottom-right-radius: 3.9px 9.6px;
  border-bottom-left-radius: 21.1px 1.7px;
  background-image: radial-gradient(ellipse 3.2px 2.6px at 32.2px 18.3px, #fff 0, rgba(255,255,255,0.85) 35%, transparent 100%), var(--ice-1), var(--ice-c), conic-gradient(from 22deg at 33.4px 17.9px, rgba(255,255,255,0.9) 0, rgba(156,202,226,0.448) 2.5deg, rgba(104,160,194,0.448) 155.5deg, rgba(236,250,254,0.65) 156.7deg, rgba(20,70,100,0.35) 159.3deg, rgba(224,244,251,0.423) 160.6deg, rgba(204,233,247,0.423) 250.2deg, rgba(255,255,255,0.95) 252.7deg, rgba(242,251,254,0.798) 255.7deg, rgba(230,245,252,0.678) 357deg, rgba(255,255,255,0.9) 360deg);
  transform: rotate(2.2deg);
}

#outer #main.stats-index .listbox li:nth-child(2n) dl.stats dt.hits::before {
  left: -35.5px;
  bottom: 27.2px;
  transform: rotate(-13.5deg);
}

#outer #main.stats-index .listbox li:nth-child(2n) dl.stats dt.hits::after {
  left: 23.3px;
  bottom: 1.8px;
  transform: rotate(-1.2deg);
}

#outer #main.stats-index .listbox li:nth-child(2n) dl.stats dd.hits::before {
  left: 75.5px;
  bottom: 3.8px;
  transform: rotate(-18.4deg);
}

#outer #main.stats-index .listbox li:nth-child(2n) dl.stats dd.hits::after {
  left: 141.1px;
  bottom: 8px;
  transform: rotate(18.3deg);
}

#outer #main.stats-index .listbox li:nth-child(2n) dl.stats dt.kudos::before {
  left: 178.5px;
  bottom: 35.3px;
  transform: rotate(-17deg);
}

#outer #main.stats-index .listbox li:nth-child(2n) dl.stats dt.kudos::after {
  left: -31.6px;
  bottom: 66.1px;
  transform: rotate(17.5deg);
}

#outer #main.stats-index .listbox li:nth-child(2n) dl.stats dd.kudos::after {
  left: -40.6px;
  bottom: -38.9px;
  transform: rotate(-21.5deg);
}

#outer #main.stats-index .listbox li:nth-child(2n) dl.stats dt.comments::before {
  left: 39.1px;
  bottom: -41.5px;
  transform: rotate(-15.3deg);
}

#outer #main.stats-index .listbox li:nth-child(2n) dl.stats dt.comments::after {
  left: 85.6px;
  bottom: -40.7px;
  transform: rotate(-15.6deg);
}

#outer #main.stats-index .listbox li:nth-child(3n) dl.stats dt.hits::after {
  left: 14.9px;
  bottom: 7px;
  transform: rotate(10.6deg);
}

#outer #main.stats-index .listbox li:nth-child(3n) dl.stats dd.hits::before {
  left: 60px;
  bottom: 7.4px;
  transform: rotate(25.1deg);
}

#outer #main.stats-index .listbox li:nth-child(3n) dl.stats dt.kudos::before {
  left: 201.3px;
  bottom: 31.9px;
  transform: rotate(18.2deg);
}

#outer #main.stats-index .listbox li:nth-child(3n) dl.stats dd.kudos::before {
  left: -104.1px;
  bottom: -44.6px;
  transform: rotate(-21.9deg);
}

#outer #main.stats-index .listbox li:nth-child(3n) dl.stats dd.comments::before {
  left: 165.2px;
  bottom: -43.4px;
  transform: rotate(-20.5deg);
}

#outer #main.stats-index .listbox li:nth-child(3n) dl.stats dd.comments::after {
  left: 219.1px;
  bottom: -33.6px;
  transform: rotate(2.7deg);
}

#outer #main.stats-index .listbox li:nth-child(3n) dl.stats dt.bookmarks::before {
  left: 188.9px;
  bottom: 69px;
  transform: rotate(-23.1deg);
}

#header {
  padding-bottom: 34px;
}

#header:after {
  height: 64px;
  background-image: radial-gradient(ellipse 24px 4.5px at 446px 22.6px,rgba(255,250,250,.95) 0,rgba(255,165,195,.8) 38%,transparent 100%), radial-gradient(ellipse 60px 9px at 440px 21.4px,rgba(255,120,160,.45) 0,rgba(255,120,160,.18) 55%,transparent 100%), radial-gradient(ellipse 114px 14.5px at 330px 19.9px,rgba(255,255,255,.22) 0,rgba(255,255,255,.22) 90%,rgba(140,110,70,.32) 94%,rgba(255,255,255,.95) 97%,rgba(255,255,255,.4) 98.5%,transparent 100%), radial-gradient(ellipse 103px 12.5px at 320px 19px,rgba(70,45,25,.14) 0,rgba(70,45,25,.16) 74%,rgba(70,45,25,.5) 90%,rgba(70,45,25,.16) 96%,transparent 100%), radial-gradient(ellipse 182px 12px at 404px 19.6px,rgba(95,60,35,.3) 0,rgba(105,70,40,.15) 50%,transparent 100%), linear-gradient(93.34deg,rgba(110,80,45,0) 36.14px,rgba(110,80,45,.5) 36.74px,rgba(255,255,250,.8) 37.44px,rgba(255,255,250,0) 38.04px), linear-gradient(86.36deg,rgba(110,80,45,0) 36.13px,rgba(110,80,45,.5) 36.73px,rgba(255,255,250,.8) 37.43px,rgba(255,255,250,0) 38.03px), linear-gradient(95.71deg,rgba(110,80,45,0) 36.02px,rgba(110,80,45,.5) 36.62px,rgba(255,255,250,.8) 37.32px,rgba(255,255,250,0) 37.92px), linear-gradient(92.29deg,rgba(110,80,45,0) 35.07px,rgba(110,80,45,.5) 35.67px,rgba(255,255,250,.8) 36.37px,rgba(255,255,250,0) 36.97px), linear-gradient(87.71deg,rgba(110,80,45,0) 35.07px,rgba(110,80,45,.5) 35.67px,rgba(255,255,250,.8) 36.37px,rgba(255,255,250,0) 36.97px), radial-gradient(ellipse 92px 3px at 110px 2.4px,rgba(255,160,190,.4) 0,rgba(255,175,205,.25) 60%,transparent 100%), repeating-linear-gradient(90deg,rgba(225,210,180,0) 0,rgba(225,210,180,.35) 41px,rgba(225,210,180,0) 97px,rgba(225,210,180,0) 160px,rgba(225,210,180,.25) 201px,rgba(225,210,180,0) 247px), linear-gradient(180deg,rgba(255,255,255,0) 0,rgba(255,255,255,.95) 45%,rgba(255,255,255,0) 100%), linear-gradient(180deg,#f8f3e6 0,#f3ecdc 30%,#e4dac4 65%,#d4c8ae 88%,#dad0b9 100%), linear-gradient(90deg,rgba(255,255,255,.3) 0,rgba(255,255,255,0) 35%,rgba(110,80,40,0) 60%,rgba(110,80,40,.07) 100%), radial-gradient(ellipse 24px 5.2px at 168px 55px,rgba(160,105,40,.3) 0,rgba(190,140,60,.14) 30%,rgba(190,140,60,.1) 62%,rgba(160,110,45,.16) 80%,transparent 100%), repeating-linear-gradient(180.55deg,rgba(150,120,70,0) 0,rgba(150,120,70,.07) 1px,rgba(150,120,70,0) 2px,rgba(150,120,70,0) 6.3px,rgba(150,120,70,.05) 7.1px,rgba(150,120,70,0) 7.9px,rgba(150,120,70,0) 11.7px), repeating-linear-gradient(180.25deg,rgba(255,255,255,0) 0,rgba(255,255,255,.14) .8px,rgba(255,255,255,0) 1.7px,rgba(110,90,60,.05) 2.4px,rgba(255,255,255,0) 3.3px), linear-gradient(180deg,#e2d8c0 0,#e9e0cb 25%,#dfd4ba 80%,#c4b698 100%), linear-gradient(180deg,rgba(120,90,55,.35) 0,rgba(120,90,55,0) 2px), radial-gradient(ellipse 22% 12px at 12% 7px,rgba(255,255,255,.95) 0,rgba(255,255,255,.5) 45%,rgba(255,255,255,0) 100%), repeating-linear-gradient(179.85deg,rgba(255,255,255,0) 0,rgba(255,255,255,.22) 1.4px,rgba(255,255,255,0) 3.1px,rgba(255,255,255,0) 5.3px), repeating-linear-gradient(180.2deg,rgba(140,110,60,0) 0,rgba(140,110,60,.04) 1.8px,rgba(140,110,60,0) 3.6px,rgba(140,110,60,0) 8.9px), linear-gradient(180deg,#fffef9 0,#fbf7ec 35%,#f6efdf 80%,#f3ebd9 100%);
  background-size: 640px 34px, 640px 34px, 640px 34px, 640px 34px, 640px 34px, 400px 12px, 400px 11px, 400px 11px, 400px 15px, 400px 15px, 220px 7px, 100% 4px, 100% 4px, 100% 12px, 100% 100%, 1240px 64px, 100% 18px, 100% 18px, 100% 18px, 100% 3px, 100% 34px, 100% 34px, 100% 34px, 100% 34px;
  background-position: left 50% top 0, left 50% top 0, left 50% top 0, left 50% top 0, left 50% top 0, left 50% top 0, left 50% top 12px, left 50% top 23px, left 50% top 34px, left 50% top 49px, left 50% top 35px, 0 35px, 0 35px, 0 34px, 0 0, left 50% top 0, 0 46px, 0 46px, 0 46px, 0 0, 0 0, 0 0, 0 0, 0 0;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat;
  box-shadow: 0 9px 16px -7px rgba(120,60,30,.5), 0 2px 3px -1px rgba(120,80,40,.3);
}

#outer {
  --dew-fine: radial-gradient(ellipse 0.7px 0.6px at 56.87px 72.95px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.21px 0.64px at 57.69px 74.69px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.95px 1.89px at 57.53px 73.74px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.02px 1.97px at 58.08px 74.5px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 94.03px 71.19px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 0.97px 0.52px at 94.68px 72.6px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.56px 1.53px at 94.56px 71.83px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.62px 1.59px at 94.99px 72.45px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 30.24px 54.75px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 0.8px 0.46px at 30.78px 55.99px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.29px 1.35px at 30.68px 55.32px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.35px 1.4px at 31.04px 55.86px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 55.8px 22px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.02px 0.58px at 56.49px 23.57px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.64px 1.72px at 56.36px 22.72px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.7px 1.78px at 56.82px 23.4px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 6.08px 11.63px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 0.92px 0.49px at 6.71px 12.95px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.49px 1.43px at 6.59px 12.23px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.54px 1.49px at 7px 12.8px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 44.01px 23.42px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.07px 0.62px at 44.73px 25.09px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.72px 1.81px at 44.59px 24.18px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.79px 1.88px at 45.07px 24.91px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.71px 0.6px at 55.27px 58.9px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.48px 0.85px at 56.27px 61.19px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.38px 2.49px at 56.08px 59.94px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.48px 2.59px at 56.74px 60.94px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 102.38px 87.23px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 0.91px 0.52px at 103px 88.65px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.47px 1.54px at 102.88px 87.88px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.53px 1.6px at 103.3px 88.49px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 7.56px 66.72px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.23px 0.64px at 8.39px 68.46px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.98px 1.89px at 8.23px 67.51px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.06px 1.97px at 8.78px 68.27px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 60.15px 43.87px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.05px 0.59px at 60.86px 45.46px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.69px 1.73px at 60.73px 44.6px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.75px 1.8px at 61.2px 45.29px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 43.92px 21.86px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 0.63px 0.36px at 44.34px 22.82px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.01px 1.05px at 44.26px 22.3px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.05px 1.09px at 44.55px 22.72px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 6.02px 16.26px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.21px 0.7px at 6.84px 18.17px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.95px 2.07px at 6.68px 17.13px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.03px 2.16px at 7.23px 17.96px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 47.1px 11.74px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.1px 0.6px at 47.84px 13.38px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.77px 1.77px at 47.7px 12.49px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.84px 1.84px at 48.2px 13.2px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 51.31px 116.07px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.35px 0.71px at 52.22px 117.99px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.17px 2.09px at 52.05px 116.94px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.26px 2.17px at 52.66px 117.78px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 52.89px 15.94px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.02px 0.53px at 53.58px 17.38px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.64px 1.56px at 53.45px 16.6px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.7px 1.62px at 53.9px 17.22px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 60.78px 6.02px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.3px 0.7px at 61.66px 7.92px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.1px 2.07px at 61.49px 6.88px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.18px 2.15px at 62.08px 7.71px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 41.71px 10.91px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 0.91px 0.5px at 42.32px 12.27px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.47px 1.48px at 42.21px 11.53px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.53px 1.54px at 42.62px 12.13px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%);
  --dew-fine-size: 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 113px 97px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px, 89px 131px;
  --dew-fine-rep: repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat;
  --dew-fine-zero: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0;
  --dew-big: radial-gradient(ellipse 1.65px 1.68px at 50.33px 127.71px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.41px 2.38px at 52.64px 134.15px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 5.5px 7.01px at 52.2px 130.65px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 5.72px 7.29px at 53.74px 133.45px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.5px 1.34px at 129.53px 61.88px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.1px 1.9px at 131.63px 67.02px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 5px 5.58px at 131.23px 64.23px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 5.19px 5.81px at 132.63px 66.46px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.88px 1.72px at 47.1px 20.04px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.89px 2.43px at 49.73px 26.62px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 6.27px 7.16px at 49.23px 23.04px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 6.52px 7.45px at 50.99px 25.91px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.69px 1.32px at 135.15px 129.49px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.5px 1.86px at 137.52px 134.53px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 5.64px 5.48px at 137.07px 131.79px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 5.87px 5.7px at 138.64px 133.98px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.43px 1.2px at 92.63px 26.34px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.96px 1.7px at 94.64px 30.93px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.77px 5px at 94.26px 28.44px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.96px 5.2px at 95.59px 30.43px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.09px 0.97px at 116.36px 73.11px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.26px 1.38px at 117.89px 76.84px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.64px 4.06px at 117.59px 74.82px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 3.79px 4.22px at 118.61px 76.44px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.46px 1.52px at 49.38px 98.29px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.02px 2.16px at 51.42px 104.13px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.87px 6.34px at 51.03px 100.96px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 5.06px 6.6px at 52.39px 103.5px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.98px 0.86px at 82.55px 131.58px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.03px 1.21px at 83.92px 134.86px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.27px 3.57px at 83.66px 133.08px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 3.4px 3.72px at 84.57px 134.51px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.33px 1.34px at 86.06px 124.11px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.74px 1.9px at 87.92px 129.24px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.42px 5.58px at 87.56px 126.45px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.6px 5.81px at 88.8px 128.69px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.14px 1.06px at 128.38px 45.19px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.35px 1.5px at 129.98px 49.23px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.8px 4.4px at 129.67px 47.03px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 3.95px 4.57px at 130.74px 48.79px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.76px 1.43px at 44.01px 52.87px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.9) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.63px 2.03px at 46.47px 58.36px, rgba(255, 255, 255, 0.75) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 5.86px 5.97px at 46px 55.38px, rgba(255, 255, 255, 0.12) 0, rgba(255, 255, 255, 0.1) 52%, rgba(50, 115, 140, 0.34) 80%, rgba(50, 115, 140, 0.16) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 6.1px 6.21px at 47.65px 57.76px, rgba(70, 40, 40, 0.13) 0, rgba(70, 40, 40, 0.09) 60%, rgba(70, 40, 40, 0) 100%);
  --dew-big-size: 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 211px 173px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px, 157px 239px;
  --dew-big-rep: repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat;
  --dew-big-zero: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0;
  --dew-sparse: radial-gradient(ellipse 2.15px 2.01px at 230.1px 162.5px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.81) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.45px 2.85px at 233.11px 170.22px, rgba(255, 255, 255, 0.68) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 7.18px 8.38px at 232.54px 166.02px, rgba(255, 255, 255, 0.11) 0, rgba(255, 255, 255, 0.09) 52%, rgba(50, 115, 140, 0.31) 80%, rgba(50, 115, 140, 0.14) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 7.47px 8.72px at 234.55px 169.38px, rgba(70, 40, 40, 0.12) 0, rgba(70, 40, 40, 0.08) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.69px 1.33px at 230.84px 128.04px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.81) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.49px 1.88px at 233.2px 133.13px, rgba(255, 255, 255, 0.68) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 5.63px 5.53px at 232.75px 130.36px, rgba(255, 255, 255, 0.11) 0, rgba(255, 255, 255, 0.09) 52%, rgba(50, 115, 140, 0.31) 80%, rgba(50, 115, 140, 0.14) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 5.85px 5.75px at 234.33px 132.57px, rgba(70, 40, 40, 0.12) 0, rgba(70, 40, 40, 0.08) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.47px 1.51px at 62.11px 100.46px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.81) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.03px 2.14px at 64.16px 106.26px, rgba(255, 255, 255, 0.68) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.88px 6.3px at 63.77px 103.11px, rgba(255, 255, 255, 0.11) 0, rgba(255, 255, 255, 0.09) 52%, rgba(50, 115, 140, 0.31) 80%, rgba(50, 115, 140, 0.14) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 5.08px 6.55px at 65.14px 105.63px, rgba(70, 40, 40, 0.12) 0, rgba(70, 40, 40, 0.08) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.22px 1.27px at 82.63px 20.12px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.81) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.52px 1.8px at 84.34px 25px, rgba(255, 255, 255, 0.68) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.07px 5.3px at 84.01px 22.35px, rgba(255, 255, 255, 0.11) 0, rgba(255, 255, 255, 0.09) 52%, rgba(50, 115, 140, 0.31) 80%, rgba(50, 115, 140, 0.14) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.23px 5.51px at 85.15px 24.47px, rgba(70, 40, 40, 0.12) 0, rgba(70, 40, 40, 0.08) 60%, rgba(70, 40, 40, 0) 100%);
  --dew-sparse-size: 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px, 263px 211px;
  --dew-sparse-rep: repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat;
  --dew-sparse-zero: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0;
  --dew-glass: radial-gradient(ellipse 0.7px 0.71px at 39.55px 147.04px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.4px 1px at 40.5px 149.75px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.26px 2.95px at 40.32px 148.28px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.35px 3.07px at 40.95px 149.46px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.64px at 218.57px 139.26px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.36px 0.91px at 219.49px 141.72px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.2px 2.68px at 219.31px 140.38px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.28px 2.78px at 219.93px 141.45px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.38px 1.23px at 212.32px 43.26px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.84px 1.74px at 214.25px 47.96px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.59px 5.11px at 213.88px 45.4px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.77px 5.31px at 215.17px 47.45px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 28.28px 76.14px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.41px 0.79px at 29.23px 78.27px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.27px 2.31px at 29.05px 77.12px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.36px 2.41px at 29.68px 78.04px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 210.42px 67.36px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.35px 0.78px at 211.33px 69.47px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.18px 2.29px at 211.16px 68.32px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.27px 2.38px at 211.77px 69.24px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 20.13px 88.78px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 0.95px 0.58px at 20.77px 90.36px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.53px 1.71px at 20.65px 89.5px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.59px 1.78px at 21.07px 90.19px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.11px 1.13px at 44.5px 4.76px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.29px 1.6px at 46.05px 9.08px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.7px 4.69px at 45.75px 6.73px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 3.85px 4.88px at 46.79px 8.61px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.99px 0.83px at 87.53px 101.18px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.04px 1.18px at 88.92px 104.38px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.3px 3.48px at 88.65px 102.64px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 3.43px 3.62px at 89.58px 104.03px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.72px 0.71px at 32.77px 85.04px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.49px 1px at 33.78px 87.75px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.4px 2.95px at 33.59px 86.28px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.5px 3.07px at 34.26px 87.46px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.99px 0.96px at 87.01px 121.04px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.05px 1.36px at 88.39px 124.71px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.31px 3.99px at 88.13px 122.71px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 3.44px 4.15px at 89.06px 124.31px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.54px 1.33px at 179.44px 129.19px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.18px 1.88px at 181.6px 134.28px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 5.13px 5.53px at 181.19px 131.51px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 5.33px 5.76px at 182.62px 133.72px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.16px 1.16px at 10.72px 52.48px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.4px 1.64px at 12.34px 56.93px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.86px 4.83px at 12.03px 54.51px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.02px 5.03px at 13.12px 56.45px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.71px 0.64px at 204.36px 40.34px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.47px 0.91px at 205.35px 42.79px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.37px 2.67px at 205.16px 41.46px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.46px 2.77px at 205.83px 42.53px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.16px 0.98px at 157.84px 14.86px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.41px 1.38px at 159.47px 18.6px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.88px 4.07px at 159.16px 16.57px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.04px 4.23px at 160.25px 18.2px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.43px 1.19px at 28.5px 78.52px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.95px 1.69px at 30.5px 83.09px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.76px 4.97px at 30.12px 80.6px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.95px 5.17px at 31.46px 82.59px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.85px 0.85px at 114.65px 149.7px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.75px 1.21px at 115.83px 152.96px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.82px 3.55px at 115.61px 151.19px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.94px 3.69px at 116.4px 152.61px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.19px 1.17px at 67.11px 32.43px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.46px 1.66px at 68.77px 36.91px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.97px 4.88px at 68.46px 34.47px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.13px 5.07px at 69.57px 36.42px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.77px 0.7px at 32.11px 75.57px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.6px 0.98px at 33.2px 78.23px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.58px 2.9px at 32.99px 76.78px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.68px 3.01px at 33.71px 77.94px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 141.73px 20.74px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 0.94px 0.62px at 142.37px 22.41px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.52px 1.81px at 142.25px 21.51px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.58px 1.88px at 142.67px 22.23px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.07px 0.98px at 196.29px 156.3px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.2px 1.39px at 197.79px 160.05px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.56px 4.08px at 197.5px 158.02px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 3.7px 4.24px at 198.5px 159.65px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.33px 1.4px at 89.57px 115.21px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.74px 1.98px at 91.43px 120.56px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.42px 5.82px at 91.08px 117.65px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.6px 6.05px at 92.31px 119.98px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.82px 0.65px at 121.85px 75.79px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.69px 0.93px at 122.99px 78.29px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.72px 2.72px at 122.77px 76.93px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 2.83px 2.83px at 123.54px 78.02px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.11px 0.99px at 19.04px 120.03px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.3px 1.41px at 20.6px 123.84px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.71px 4.14px at 20.3px 121.77px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 3.86px 4.31px at 21.34px 123.43px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.94px 0.97px at 209.33px 55.31px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.94px 1.38px at 210.65px 59.04px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.13px 4.05px at 210.39px 57.01px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 3.25px 4.22px at 211.27px 58.63px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 0.7px 0.6px at 152.83px 75.07px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 0.95px 0.6px at 153.48px 76.68px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 1.54px 1.76px at 153.35px 75.81px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 1.6px 1.83px at 153.78px 76.51px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.39px 1.47px at 58.5px 56.98px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.88px 2.08px at 60.45px 62.61px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.64px 6.12px at 60.08px 59.55px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.83px 6.36px at 61.38px 62px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.46px 1.25px at 92.31px 99.64px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.01px 1.77px at 94.35px 104.43px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.85px 5.21px at 93.96px 101.82px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 5.05px 5.42px at 95.32px 103.91px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.27px 1.26px at 195.2px 89.51px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.62px 1.79px at 196.97px 94.35px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.22px 5.26px at 196.63px 91.72px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.39px 5.47px at 197.81px 93.82px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.11px 1.03px at 155.08px 33.91px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.29px 1.46px at 156.64px 37.86px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 3.7px 4.3px at 156.34px 35.71px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 3.85px 4.48px at 157.38px 37.43px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%), radial-gradient(ellipse 1.32px 1.44px at 105.43px 75.02px, rgba(255, 255, 255, 1) 0, rgba(255, 255, 255, 0.99) 40%, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 2.72px 2.05px at 107.27px 80.55px, rgba(255, 255, 255, 0.83) 0, rgba(255, 255, 255, 0) 100%), radial-gradient(ellipse 4.39px 6.02px at 106.92px 77.55px, rgba(255, 255, 255, 0.13) 0, rgba(255, 255, 255, 0.11) 52%, rgba(50, 115, 140, 0.37) 80%, rgba(50, 115, 140, 0.18) 92%, rgba(50, 115, 140, 0) 100%), radial-gradient(ellipse 4.56px 6.26px at 108.15px 79.95px, rgba(70, 40, 40, 0.14) 0, rgba(70, 40, 40, 0.1) 60%, rgba(70, 40, 40, 0) 100%);
  --dew-glass-size: 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px, 232px 170px;
  --dew-glass-pos: 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px, 0 60px;
  --frost: linear-gradient(28deg, rgba(255, 255, 255, 0) 46%, rgba(255, 255, 255, 0.55) 49%, rgba(255, 255, 255, 0.55) 51%, rgba(255, 255, 255, 0) 54%),
    linear-gradient(152deg, rgba(255, 255, 255, 0) 46%, rgba(255, 255, 255, 0.5) 49%, rgba(255, 255, 255, 0.5) 51%, rgba(255, 255, 255, 0) 54%),
    linear-gradient(90deg, rgba(255, 255, 255, 0) 46%, rgba(255, 255, 255, 0.4) 49%, rgba(255, 255, 255, 0.4) 51%, rgba(255, 255, 255, 0) 54%),
    linear-gradient(64deg, rgba(255, 255, 255, 0) 46%, rgba(255, 255, 255, 0.45) 49%, rgba(255, 255, 255, 0.45) 51%, rgba(255, 255, 255, 0) 54%),
    linear-gradient(116deg, rgba(255, 255, 255, 0) 46%, rgba(255, 255, 255, 0.45) 49%, rgba(255, 255, 255, 0.45) 51%, rgba(255, 255, 255, 0) 54%),
    radial-gradient(circle 1.1px at 4.14px 8.52px, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle 1.1px at 6.19px 2.02px, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle 1.1px at 5.66px 5.66px, rgba(255, 255, 255, 0.9) 0, rgba(255, 255, 255, 0) 100%);
  --frost-size: 13px 23px, 17px 29px, 11px 19px, 23px 13px, 19px 31px, 7px 11px, 13px 9px, 17px 19px;
  --frost-rep: repeat, repeat, repeat, repeat, repeat, repeat, repeat, repeat;
  --frost-zero: 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0;
  --fizz: radial-gradient(circle 1.5px at 100.2px 39.72px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 2.8px at 166.59px 18.13px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 3.31px at 55.63px 91.08px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.3px at 10.36px 46.92px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.91px at 10.37px 72.97px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 3.24px at 103.61px 74.29px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.68px at 41.65px 68.12px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.65px at 27.92px 111.1px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 2.5px at 76.97px 22.58px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 3.06px at 34.94px 41.58px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 2.68px at 77.93px 56.87px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 2.98px at 121.52px 99.36px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.63px at 150.31px 4.15px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%), radial-gradient(circle 1.42px at 118.68px 111.91px, rgba(255, 255, 255, 0.15) 0, rgba(255, 255, 255, 0.15) 55%, rgba(255, 255, 255, 0.9) 75%, rgba(255, 255, 255, 0) 100%);
  --fizz-size: 200px 120px, 200px 120px, 200px 120px, 200px 120px, 200px 120px, 200px 120px, 200px 120px, 200px 120px, 200px 120px, 200px 120px, 200px 120px, 200px 120px, 200px 120px, 200px 120px;
  --fizz-rep: repeat-x, repeat-x, repeat-x, repeat-x, repeat-x, repeat-x, repeat-x, repeat-x, repeat-x, repeat-x, repeat-x, repeat-x, repeat-x, repeat-x;
  --fizz-up: 0 26px, 0 26px, 0 26px, 0 26px, 0 26px, 0 26px, 0 26px, 0 26px, 0 26px, 0 26px, 0 26px, 0 26px, 0 26px, 0 26px;
}