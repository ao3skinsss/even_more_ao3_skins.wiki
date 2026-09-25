```css

html,
body {
  background: #f1f2e7;
}

body {
  color: #181825;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
}

#outer,
#outer.wrapper {
  background: radial-gradient(circle, rgba(24, 24, 37, 0.07) 0px, rgba(24, 24, 37, 0.07) 1px, rgba(24, 24, 37, 0) 1.6px), #f1f2e7 !important;
  background-size: 16px 16px, auto !important;
  color: #181825;
}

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
  color: #1874d2;
  text-decoration: none;
}

a:hover,
a:focus {
  color: #f2684a;
}

h1,
h2,
h3,
h4,
h5,
h6,
.heading {
  color: #181825;
}

#header {
  position: relative;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  margin: 0;
  padding: 0 1em 64px;
  background: #1874d2;
}

#header:before {
  content: "";
  order: 1;
  display: block;
  width: 66vw;
  height: 66vw;
  max-width: 250px;
  max-height: 250px;
  margin: -6px 1.2em 0 0;
  background: url(https://i.pinimg.com/originals/44/6c/30/446c307d821a00681ed32beb84f54c31.gif) no-repeat 50% 50%;
  background-size: contain;
}

#header:after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  bottom: -1px;
  height: 42px;
  padding: 0 0 0 80px;
  background-image: radial-gradient(circle at 40px 21px, #f1f2e7 0, #f1f2e7 19.7px, rgba(241, 242, 231, 0) 20.3px),
    radial-gradient(circle at 40px 0px, #1874d2 0, #1874d2 19.7px, rgba(24, 116, 210, 0) 20.3px),
    linear-gradient(90deg, #1874d2 19px, rgba(24, 116, 210, 0) 19px, rgba(241, 242, 231, 0) 21px, #f1f2e7 21px, #f1f2e7 59px, rgba(241, 242, 231, 0) 59px, rgba(24, 116, 210, 0) 61px, #1874d2 61px),
    linear-gradient(#f1f2e7, #f1f2e7);
  background-size: 80px 21px, 80px 21px, 80px 2px, 100% 21px;
  background-position: 50% 0, 50% 21px, 50% 20px, 0 21px;
  background-origin: padding-box, content-box, padding-box, padding-box;
  background-repeat: repeat-x, repeat-x, repeat-x, no-repeat;
}

#header .logo,
#header img.logo {
  display: none;
}

#header .heading {
  order: 2;
  float: none;
  margin: 0.2em 0 0.4em;
  padding: 0;
  text-align: center;
}

#header .heading a {
  display: block;
  max-width: 6.4em;
  margin: 0 auto;
  color: #f1f2e7;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 4em;
  font-weight: bold;
  line-height: 0.95;
  letter-spacing: 0.02em;
  text-transform: uppercase;
  text-shadow: 4px 4px 0 #181825;
}

#header .heading a:hover {
  color: #ffffff;
  text-shadow: 5px 5px 0 #f2684a;
}

#header .heading a:after {
  content: "a pod of stories";
  display: table;
  margin: 1em auto 0;
  padding: 0 0 0 0.3em;
  background: none;
  border-radius: 0;
  color: #f1f2e7;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.2em;
  font-weight: bold;
  letter-spacing: 0.3em;
  line-height: 1.3;
  text-shadow: none;
}

#header #greeting,
#header #login {
  order: 0;
  flex: 1 1 100%;
  float: none;
  display: flex;
  justify-content: flex-end;
  align-items: center;
  margin: 0;
  padding: 0.7em 0 0;
  position: relative;
  z-index: 20;
}

#header .user {
  padding: 0;
}

#header .user a,
#header #greeting a,
#header #login a {
  color: #f1f2e7;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.8em;
  font-weight: 600;
  letter-spacing: 0.06em;
  padding: 0.35em 0.8em;
}

#header #greeting .user > li > a:hover,
#header #greeting .dropdown:hover > a,
#header #greeting .open > a,
#header #login .open > a,
#header #login a:hover,
#header #login a:focus {
  background: #181825 !important;
  color: #f1f2e7 !important;
  border-radius: 999px !important;
}

#greeting p.icon {
  order: 2;
  padding: 0 0 0 0.3em;
}

#greeting img.icon {
  width: 2em;
  height: 2em;
  border-radius: 50%;
  box-shadow: 0 0 0 2px #181825;
}

#header > nav:last-of-type {
  order: 3;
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
  margin: 0.9em auto 0;
  padding: 0;
  background: transparent;
  box-shadow: none;
  border: none;
}

#header .primary > li,
#header .primary > li:first-of-type {
  float: none;
  margin: 0.25em;
}

#header .primary a,
#header .primary .dropdown > a {
  display: block;
  background: #181825;
  border-radius: 999px;
  color: #f1f2e7;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 0.86em;
  font-weight: bold;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  padding: 0.75em 1.35em;
  transition: background-color 0.2s ease, color 0.2s ease, transform 0.2s ease;
}

#header .primary .dropdown:hover > a,
#header .primary .open > a,
#header .primary a:hover,
#header .primary a:focus {
  background: #f1f2e7;
  color: #181825;
  transform: translateY(-2px);
}

#header .search {
  float: none;
}

#header #search .text,
#header #site_search {
  width: 11em;
  margin: 0;
  padding: 0.62em 1.1em;
  background: #f1f2e7;
  border: 2px solid #181825;
  border-radius: 999px;
  box-shadow: none;
  color: #181825;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.9em;
}

#header #search .text:focus {
  outline: none;
  background: #ffffff;
}

#header #search .button {
  margin-left: 0.35em;
  padding: 0.72em 1.2em;
  background: #f2684a;
  background-image: none;
  border: 2px solid #181825;
  border-radius: 999px;
  box-shadow: none;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", sans-serif;
  font-size: 0.8em;
  font-weight: bold;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}

#header #search .button:hover {
  background: #f5b83d;
}

#header .search .tip {
  display: none;
}

#header .menu,
#header .dropdown .menu,
#header #greeting .menu {
  background: #fcfdf7;
  background-image: none;
  border: 2px solid #181825;
  border-radius: 18px;
  box-shadow: 6px 6px 0 #181825;
  padding: 0.5em 0;
  margin-top: 10px;
  text-align: left;
}

#header .menu li {
  border: none;
  margin: 0 0.4em;
}

#header .dropdown .menu a,
#header .primary .menu a {
  display: block;
  background: transparent;
  border-radius: 12px;
  color: #181825;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.9em;
  font-weight: 600;
  letter-spacing: 0;
  text-transform: none;
  padding: 0.6em 0.9em;
  transform: none;
}

#header .dropdown .menu a:hover,
#header .dropdown .menu a:focus {
  background: #1874d2;
  color: #ffffff;
}

#header .dropdown .menu {
  top: auto;
}

#header .dropdown .menu:before {
  content: "";
  position: absolute;
  left: -2px;
  right: -2px;
  top: -14px;
  height: 14px;
  background: transparent;
}

#header #greeting .user > li > a {
  display: block;
}

#header .primary .dropdown > a,
#header #greeting .dropdown > a {
  position: relative;
}

#header .primary .dropdown:hover > a:after,
#header .primary .open > a:after,
#header #greeting .dropdown:hover > a:after,
#header #greeting .open > a:after {
  content: "";
  position: absolute;
  left: 50%;
  top: 100%;
  width: 0;
  height: 0;
  margin-left: -7px;
  border: 7px solid transparent;
  border-bottom: none;
  border-top-color: #181825;
}

#header .primary .dropdown:hover > a:after,
#header .primary .open > a:after {
  border-top-color: #f1f2e7;
}

#header .primary .dropdown:hover > a,
#header .primary .open > a {
  transform: none;
}

#header .dropdown:focus-within .menu {
  display: block;
}

#main {
  max-width: 62em;
  margin: 0 auto;
  padding: 1.2em 4vw 5em;
}

#main h2.heading {
  display: block;
  margin: 1em 0 0.6em;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 2.3em;
  font-weight: bold;
  letter-spacing: -0.01em;
  line-height: 1.15;
  text-align: center;
}

#main h2.heading a.tag,
#main h2.heading a {
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 1em;
  background: linear-gradient(180deg, rgba(24, 116, 210, 0) 58%, rgba(24, 116, 210, 0.35) 58%);
  border: none;
}

#main .navigation.actions,
#main ul.user.navigation.actions {
  float: none;
  text-align: center;
  margin: 0.4em 0;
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
  appearance: none;
  height: auto;
  line-height: 1.3;
  background: #181825;
  background-image: none;
  border: 2px solid #181825;
  border-radius: 999px;
  box-shadow: none;
  color: #f1f2e7;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 0.8em;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  text-shadow: none;
  padding: 0.62em 1.25em;
  margin: 0.2em 0.1em;
  transition: background-color 0.2s ease, color 0.2s ease, transform 0.2s ease, box-shadow 0.2s ease;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions button:hover,
#outer #main .actions input[type="submit"]:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .actions label:hover,
#outer #main .button:hover {
  background: #1874d2;
  border-color: #181825;
  color: #ffffff;
  transform: translateY(-2px);
  box-shadow: 0 3px 0 #181825;
}

#outer #main .actions span.current,
#outer #main .actions .current {
  background: #f1f2e7;
  color: #181825;
}

#outer #main #kudo_submit {
  background: #f2684a;
  color: #181825;
  box-shadow: 0 3px 0 #181825;
}

#outer #main #kudo_submit:hover {
  background: #f5b83d;
}

#outer #main ol.pagination {
  margin: 1.4em auto;
  text-align: center;
}

#outer #main ol.pagination li {
  display: inline-block;
  margin: 0.2em 0.1em;
  padding: 0;
}

#outer #main ol.pagination a,
#outer #main ol.pagination a:link,
#outer #main ol.pagination a:visited,
#outer #main ol.pagination .current,
#outer #main ol.pagination span.disabled,
#outer #main ol.pagination .gap {
  display: inline-block;
  min-width: 2.6em;
  height: auto;
  line-height: 2.45em;
  padding: 0 0.5em;
  box-sizing: border-box;
  border: 2px solid #181825;
  border-radius: 999px;
  background: #fcfdf7;
  background-image: none;
  box-shadow: none;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", sans-serif;
  font-size: 0.85em;
  font-weight: bold;
  text-align: center;
}

#outer #main ol.pagination li.previous a,
#outer #main ol.pagination li.next a,
#outer #main ol.pagination li.previous a:link,
#outer #main ol.pagination li.next a:link,
#outer #main ol.pagination li.previous span,
#outer #main ol.pagination li.next span {
  padding: 0 1.1em;
  text-transform: uppercase;
  letter-spacing: 0.06em;
}

#outer #main ol.pagination .current {
  background: #181825;
  color: #f1f2e7;
}

#outer #main ol.pagination span.disabled {
  opacity: 0.35;
}

#outer #main ol.pagination .gap {
  border: none;
  background: transparent;
  min-width: 1.4em;
}

#outer #main ol.pagination a:hover {
  background: #1874d2;
  color: #ffffff;
}

#outer #main ol.index {
  margin-top: 1.6em;
}

#outer #main li.blurb {
  display: flow-root;
  position: relative;
  margin: 0 0 2em;
  padding: 1.6em 2em 1.5em;
  background: #181825;
  border: none;
  border-radius: 28px;
  box-shadow: 0 0 0 0 rgba(24, 24, 37, 0);
  color: #e7ebd2;
  overflow: hidden;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

#outer #main li.blurb:hover {
  transform: translateY(-3px);
  box-shadow: 0 10px 0 -2px #1874d2;
}

#outer #main li.blurb:after {
  content: "";
  position: absolute;
  top: 22px;
  right: 24px;
  width: 64px;
  height: 27px;
  visibility: visible;
  background: #e7ebd2;
  border-radius: 50%;
  transform: rotate(-16deg);
}

#outer #main li.blurb .header {
  display: flex;
  flex-direction: column;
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
  order: -1;
  position: static;
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  top: auto;
  left: auto;
  width: auto;
  height: auto;
  margin: 0 56px 0.8em -13px;
  padding: 0;
  list-style: none;
}

#outer #main .blurb ul.required-tags li {
  position: static;
  display: block;
  float: none;
  top: auto;
  left: auto;
  flex: 1 1 50px;
  width: auto;
  min-width: 50px;
  max-width: 56px;
  height: auto;
  margin: 0 6px 8px 0;
  padding: 0;
  background: none;
  border: none;
}

#outer #main .blurb ul.required-tags li:last-child {
  margin-right: 0;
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
  width: auto;
  height: auto;
  min-height: 30px;
  margin: 0;
  padding: 30px 0 0;
  border: none;
  border-radius: 0;
  background: none;
  box-shadow: none;
  color: #181825;
  font-size: 0;
  line-height: 0;
  text-align: center;
  overflow: visible;
  transition: transform 0.2s ease;
}

#outer #main .blurb ul.required-tags li > a:hover > span,
#outer #main .blurb ul.required-tags li > a:focus > span {
  transform: translateY(-2px);
}

#outer #main .blurb ul.required-tags li > a > span:before,
#outer #main .blurb ul.required-tags li > a > span:after {
  content: "";
  position: absolute;
  display: block;
  box-sizing: border-box;
}

#outer #main .blurb ul.required-tags li > a > span > span.text {
  position: static;
  display: flex;
  justify-content: center;
  width: auto;
  height: auto;
  margin: 4px 4px 0;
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

#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto > span.text {
  margin: 4px -4px 0;
}

#outer #main .blurb ul.required-tags li > a > span > span.text:before {
  display: block;
  color: rgba(231, 235, 210, 0.85);
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 9px;
  font-weight: bold;
  letter-spacing: 0.02em;
  line-height: 11px;
  text-align: center;
  text-transform: uppercase;
  white-space: normal;
  word-break: normal;
  overflow-wrap: normal;
}

#outer #main .blurb ul.required-tags li > a > span.rating-general-audience > span.text:before {
  content: "general";
}

#outer #main .blurb ul.required-tags li > a > span.rating-teen > span.text:before {
  content: "teen";
}

#outer #main .blurb ul.required-tags li > a > span.rating-mature > span.text:before {
  content: "mature";
}

#outer #main .blurb ul.required-tags li > a > span.rating-explicit > span.text:before {
  content: "explicit";
}

#outer #main .blurb ul.required-tags li > a > span.rating-notrated > span.text:before {
  content: "not rated";
}

#outer #main .blurb ul.required-tags li > a > span.warning-no > span.text:before {
  content: "no warnings";
}

#outer #main .blurb ul.required-tags li > a > span.warning-yes > span.text:before {
  content: "warnings";
}

#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto > span.text:before {
  content: "chose not to warn";
}

#outer #main .blurb ul.required-tags li > a > span.category-gen > span.text:before {
  content: "gen";
}

#outer #main .blurb ul.required-tags li > a > span.category-het > span.text:before {
  content: "f/m";
}

#outer #main .blurb ul.required-tags li > a > span.category-slash > span.text:before {
  content: "m/m";
}

#outer #main .blurb ul.required-tags li > a > span.category-femslash > span.text:before {
  content: "f/f";
}

#outer #main .blurb ul.required-tags li > a > span.category-multi > span.text:before {
  content: "multi";
}

#outer #main .blurb ul.required-tags li > a > span.category-other > span.text:before {
  content: "other";
}

#outer #main .blurb ul.required-tags li > a > span.category-none > span.text:before {
  content: "no category";
}

#outer #main .blurb ul.required-tags li > a > span.complete-yes > span.text:before {
  content: "complete";
}

#outer #main .blurb ul.required-tags li > a > span.complete-no > span.text:before {
  content: "wip";
}

#outer #main .blurb ul.required-tags li > a > span.external-work > span.text:before {
  content: "external";
}

#outer #main .blurb ul.required-tags li > a > span.rating-general-audience {
  background-image: linear-gradient(90deg, rgba(92, 200, 160, 0) 2px, #5cc8a0 2px, #5cc8a0 7px, rgba(92, 200, 160, 0) 7px), linear-gradient(90deg, rgba(231, 235, 210, 0) 9px, rgba(231, 235, 210, 0.2) 9px, rgba(231, 235, 210, 0.2) 14px, rgba(231, 235, 210, 0) 14px), linear-gradient(90deg, rgba(231, 235, 210, 0) 16px, rgba(231, 235, 210, 0.2) 16px, rgba(231, 235, 210, 0.2) 21px, rgba(231, 235, 210, 0) 21px), linear-gradient(90deg, rgba(231, 235, 210, 0) 23px, rgba(231, 235, 210, 0.2) 23px, rgba(231, 235, 210, 0.2) 28px, rgba(231, 235, 210, 0) 28px);
  background-size: 30px 6px, 30px 12px, 30px 18px, 30px 24px;
  background-position: 50% 21px, 50% 15px, 50% 9px, 50% 3px;
  background-repeat: no-repeat;
}

#outer #main .blurb ul.required-tags li > a > span.rating-teen {
  background-image: linear-gradient(90deg, rgba(24, 116, 210, 0) 2px, #1874d2 2px, #1874d2 7px, rgba(24, 116, 210, 0) 7px), linear-gradient(90deg, rgba(24, 116, 210, 0) 9px, #1874d2 9px, #1874d2 14px, rgba(24, 116, 210, 0) 14px), linear-gradient(90deg, rgba(231, 235, 210, 0) 16px, rgba(231, 235, 210, 0.2) 16px, rgba(231, 235, 210, 0.2) 21px, rgba(231, 235, 210, 0) 21px), linear-gradient(90deg, rgba(231, 235, 210, 0) 23px, rgba(231, 235, 210, 0.2) 23px, rgba(231, 235, 210, 0.2) 28px, rgba(231, 235, 210, 0) 28px);
  background-size: 30px 6px, 30px 12px, 30px 18px, 30px 24px;
  background-position: 50% 21px, 50% 15px, 50% 9px, 50% 3px;
  background-repeat: no-repeat;
}

#outer #main .blurb ul.required-tags li > a > span.rating-mature {
  background-image: linear-gradient(90deg, rgba(245, 184, 61, 0) 2px, #f5b83d 2px, #f5b83d 7px, rgba(245, 184, 61, 0) 7px), linear-gradient(90deg, rgba(245, 184, 61, 0) 9px, #f5b83d 9px, #f5b83d 14px, rgba(245, 184, 61, 0) 14px), linear-gradient(90deg, rgba(245, 184, 61, 0) 16px, #f5b83d 16px, #f5b83d 21px, rgba(245, 184, 61, 0) 21px), linear-gradient(90deg, rgba(231, 235, 210, 0) 23px, rgba(231, 235, 210, 0.2) 23px, rgba(231, 235, 210, 0.2) 28px, rgba(231, 235, 210, 0) 28px);
  background-size: 30px 6px, 30px 12px, 30px 18px, 30px 24px;
  background-position: 50% 21px, 50% 15px, 50% 9px, 50% 3px;
  background-repeat: no-repeat;
}

#outer #main .blurb ul.required-tags li > a > span.rating-explicit {
  background-image: linear-gradient(90deg, rgba(242, 104, 74, 0) 2px, #f2684a 2px, #f2684a 7px, rgba(242, 104, 74, 0) 7px), linear-gradient(90deg, rgba(242, 104, 74, 0) 9px, #f2684a 9px, #f2684a 14px, rgba(242, 104, 74, 0) 14px), linear-gradient(90deg, rgba(242, 104, 74, 0) 16px, #f2684a 16px, #f2684a 21px, rgba(242, 104, 74, 0) 21px), linear-gradient(90deg, rgba(242, 104, 74, 0) 23px, #f2684a 23px, #f2684a 28px, rgba(242, 104, 74, 0) 28px);
  background-size: 30px 6px, 30px 12px, 30px 18px, 30px 24px;
  background-position: 50% 21px, 50% 15px, 50% 9px, 50% 3px;
  background-repeat: no-repeat;
}

#outer #main .blurb ul.required-tags li > a > span.rating-notrated {
  background-image: linear-gradient(90deg, rgba(231, 235, 210, 0) 2px, rgba(231, 235, 210, 0.2) 2px, rgba(231, 235, 210, 0.2) 7px, rgba(231, 235, 210, 0) 7px), linear-gradient(90deg, rgba(231, 235, 210, 0) 9px, rgba(231, 235, 210, 0.2) 9px, rgba(231, 235, 210, 0.2) 14px, rgba(231, 235, 210, 0) 14px), linear-gradient(90deg, rgba(231, 235, 210, 0) 16px, rgba(231, 235, 210, 0.2) 16px, rgba(231, 235, 210, 0.2) 21px, rgba(231, 235, 210, 0) 21px), linear-gradient(90deg, rgba(231, 235, 210, 0) 23px, rgba(231, 235, 210, 0.2) 23px, rgba(231, 235, 210, 0.2) 28px, rgba(231, 235, 210, 0) 28px);
  background-size: 30px 6px, 30px 12px, 30px 18px, 30px 24px;
  background-position: 50% 21px, 50% 15px, 50% 9px, 50% 3px;
  background-repeat: no-repeat;
}

#outer #main .blurb ul.required-tags li > a > span.warning-yes:before {
  left: 50%;
  margin-left: -13px;
  top: 3px;
  width: 0;
  height: 0;
  border-left: 13px solid transparent;
  border-right: 13px solid transparent;
  border-bottom: 24px solid #f2684a;
}

#outer #main .blurb ul.required-tags li > a > span.warning-yes:after {
  content: "!";
  left: 0;
  top: 4px;
  width: 100%;
  height: 30px;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 14px;
  font-weight: bold;
  line-height: 30px;
  text-align: center;
}

#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto:before {
  left: 50%;
  margin-left: -13px;
  top: 3px;
  width: 0;
  height: 0;
  border-left: 13px solid transparent;
  border-right: 13px solid transparent;
  border-bottom: 24px solid #f5b83d;
}

#outer #main .blurb ul.required-tags li > a > span.warning-choosenotto:after {
  content: "?";
  left: 0;
  top: 4px;
  width: 100%;
  height: 30px;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 13px;
  font-weight: bold;
  line-height: 30px;
  text-align: center;
}

#outer #main .blurb ul.required-tags li > a > span.warning-no:before {
  left: 50%;
  margin-left: -13px;
  top: 3px;
  width: 0;
  height: 0;
  border-left: 13px solid transparent;
  border-right: 13px solid transparent;
  border-bottom: 24px solid rgba(231, 235, 210, 0.35);
}

#outer #main .blurb ul.required-tags li > a > span.warning-no:after {
  left: 50%;
  margin-left: -7.96px;
  top: 9.3px;
  width: 0;
  height: 0;
  border-left: 7.96px solid transparent;
  border-right: 7.96px solid transparent;
  border-bottom: 14.7px solid #181825;
}

#outer #main .blurb ul.required-tags li > a > span.category-het:before {
  left: 50%;
  margin-left: -14px;
  top: 5px;
  width: 20px;
  height: 20px;
  border: 3px solid #f2684a;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.category-het:after {
  left: 50%;
  margin-left: -6px;
  top: 5px;
  width: 20px;
  height: 20px;
  border: 3px solid #1874d2;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.category-slash:before {
  left: 50%;
  margin-left: -14px;
  top: 5px;
  width: 20px;
  height: 20px;
  border: 3px solid #1874d2;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.category-slash:after {
  left: 50%;
  margin-left: -6px;
  top: 5px;
  width: 20px;
  height: 20px;
  border: 3px solid #1874d2;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.category-femslash:before {
  left: 50%;
  margin-left: -14px;
  top: 5px;
  width: 20px;
  height: 20px;
  border: 3px solid #f2684a;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.category-femslash:after {
  left: 50%;
  margin-left: -6px;
  top: 5px;
  width: 20px;
  height: 20px;
  border: 3px solid #f2684a;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.category-gen:before {
  border: 3px solid #5cc8a0;
  left: 50%;
  margin-left: -11px;
  top: 4px;
  width: 22px;
  height: 22px;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.category-none:before {
  border: 2.5px dashed rgba(231, 235, 210, 0.35);
  left: 50%;
  margin-left: -11px;
  top: 4px;
  width: 22px;
  height: 22px;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.category-other:before {
  border: 3px solid #f5b83d;
  left: 50%;
  margin-left: -11px;
  top: 4px;
  width: 22px;
  height: 22px;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.category-other:after {
  left: 50%;
  margin-left: -3px;
  top: 12px;
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: #f5b83d;
}

#outer #main .blurb ul.required-tags li > a > span.category-multi {
  background-image: radial-gradient(circle at 15px 9.5px, rgba(245, 184, 61, 0) 4.6px, #f5b83d 5px, #f5b83d 7.5px, rgba(245, 184, 61, 0) 7.9px);
  background-size: 30px 30px;
  background-position: 50% 0;
  background-repeat: no-repeat;
}

#outer #main .blurb ul.required-tags li > a > span.category-multi:before {
  left: 50%;
  margin-left: -14px;
  top: 12px;
  width: 15px;
  height: 15px;
  border: 2.5px solid #f2684a;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.category-multi:after {
  left: 50%;
  margin-left: -1px;
  top: 12px;
  width: 15px;
  height: 15px;
  border: 2.5px solid #1874d2;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.complete-yes:before {
  border: 3px solid #5cc8a0;
  left: 50%;
  margin-left: -12px;
  top: 3px;
  width: 24px;
  height: 24px;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.complete-yes:after {
  top: 7.5px;
  width: 5.5px;
  height: 10px;
  border: solid #5cc8a0;
  border-width: 0 2.5px 2.5px 0;
  transform: rotate(45deg);
  background: none;
  left: 50%;
  margin-left: -2.5px;
}

#outer #main .blurb ul.required-tags li > a > span.complete-no:before {
  background: conic-gradient(#e7ebd2 0 50%, rgba(231, 235, 210, 0.2) 50% 100%);
  left: 50%;
  margin-left: -12px;
  top: 3px;
  width: 24px;
  height: 24px;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.complete-no:after {
  left: 50%;
  margin-left: -9px;
  top: 6px;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #181825;
}

#outer #main .blurb ul.required-tags li > a > span.external-work:before {
  border: 3px solid rgba(231, 235, 210, 0.35);
  left: 50%;
  margin-left: -12px;
  top: 3px;
  width: 24px;
  height: 24px;
  border-radius: 50%;
}

#outer #main .blurb ul.required-tags li > a > span.external-work:after {
  top: 9px;
  width: 12px;
  height: 12px;
  background-image: linear-gradient(135deg, rgba(231, 235, 210, 0) 43%, #e7ebd2 43%, #e7ebd2 57%, rgba(231, 235, 210, 0) 57%), linear-gradient(#e7ebd2, #e7ebd2), linear-gradient(#e7ebd2, #e7ebd2);
  background-size: 12px 12px, 9px 2.5px, 2.5px 9px;
  background-position: 0 0, 3px 0, 9.5px 0;
  background-repeat: no-repeat;
  left: 50%;
  margin-left: -6px;
}

#outer #main .blurb p.datetime {
  order: 5;
  position: static;
  margin: 0.4em 0 0;
  color: rgba(231, 235, 210, 0.5);
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

#outer #main .blurb h4.heading {
  font-size: 0;
  line-height: 1.1;
}

#outer #main .blurb h4.heading a:first-of-type {
  display: block;
  margin: 0 0 0.25em 0;
  color: #f1f2e7;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 30px;
  font-weight: bold;
  letter-spacing: -0.005em;
  line-height: 1.08;
  border: none;
}

#outer #main .blurb h4.heading a:first-of-type:hover {
  color: #7db7f0;
}

#outer #main .blurb h4.heading a[rel="author"] {
  display: inline-block;
  color: #7db7f0;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 14px;
  font-weight: 600;
  border: none;
}

#outer #main .blurb h4.heading a:first-of-type + a[rel="author"]:before {
  content: "by ";
  color: rgba(231, 235, 210, 0.55);
  font-weight: normal;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: "\00a0&\00a0";
  color: rgba(231, 235, 210, 0.55);
}

#outer #main .blurb h5.fandoms {
  margin: 0.3em 0 0;
  font-size: 0;
}

#outer #main .blurb h5.fandoms a.tag {
  color: #f2684a;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 13px;
  font-weight: bold;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  border: none;
}

#outer #main .blurb ul.tags {
  margin: 1.1em 0 0.2em;
  padding: 0;
  line-height: 1.5;
}

#outer #main .blurb ul.tags li {
  display: inline-block;
  margin: 0 0.3em 0.45em 0;
  padding: 0;
}

#outer #main .blurb ul.tags li:after {
  content: none;
}

#outer #main .blurb .tags a.tag {
  display: inline-block;
  padding: 0.22em 0.75em;
  border: 1px solid rgba(231, 235, 210, 0.28);
  border-radius: 999px;
  color: #e7ebd2;
  font-size: 0.84em;
  font-weight: 500;
}

#outer #main .blurb .tags a.tag:hover {
  background: #e7ebd2;
  color: #181825;
}

#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong {
  border-color: #f2684a;
  color: #f2684a;
  font-weight: 700;
}

#outer #main .blurb .tags li.relationships a.tag {
  background: #e7ebd2;
  border-color: #e7ebd2;
  color: #181825;
  font-weight: 700;
}

#outer #main .blurb .tags li.freeforms a.tag {
  color: rgba(231, 235, 210, 0.85);
  border-style: dashed;
}

#outer #main .blurb blockquote.summary {
  margin: 0.8em 0 0;
  padding: 0;
  border: none;
  color: #e7ebd2;
  font-family: Charter, "Iowan Old Style", "Palatino Linotype", Georgia, serif;
  font-size: 1.04em;
  font-style: normal;
  line-height: 1.7;
}

#outer #main .blurb dl.stats {
  float: none;
  clear: both;
  margin: 1.3em -2em 0.4em;
  padding: 2.4em 2em 1.2em;
  background: #e7ebd2;
  border: none;
  border-top-left-radius: 100% 44px;
  text-align: right;
  line-height: 2;
}

#outer #main .blurb dl.stats:last-child {
  margin-bottom: -1.5em;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  float: none;
  margin: 0;
  padding: 0;
  border: none;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 12px;
}

#outer #main .blurb dl.stats dt {
  color: #5c5e6b;
  font-weight: 500;
  margin-right: 0.3em;
}

#outer #main .blurb dl.stats dd {
  color: #181825;
  font-weight: 700;
  margin-right: 1.1em;
}

#outer #main .blurb dl.stats dd a {
  color: #181825;
  border: none;
}

#outer #main .blurb dl.stats dd a:hover {
  color: #1874d2;
}

#outer #main ul.work.navigation.actions {
  float: none;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  margin: 0.8em 0 1.4em;
  padding: 0;
}

#outer #main ul.work.navigation.actions li {
  padding: 0;
}

#outer #main ul.work.navigation.actions .hidden,
#outer #main #chapter_index.hidden {
  display: none;
}

#outer #main dl.work.meta {
  display: grid;
  grid-template-columns: auto 1fr;
  float: none;
  max-width: 48rem;
  margin: 0.6em auto 2.4em;
  padding: 1.5em 1.8em 1.1em;
  background: #fcfdf7;
  border: 3px solid #181825;
  border-radius: 24px;
  box-shadow: 8px 8px 0 #181825;
  box-sizing: border-box;
  overflow: visible;
}

#outer #main dl.work.meta > dt {
  grid-column: 1;
  float: none;
  clear: none;
  width: auto;
  margin: 0;
  padding: 0.35em 1.4em 0.5em 0;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", sans-serif;
  font-size: 0.72em;
  font-weight: bold;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  text-align: right;
  line-height: 2.2;
}

#outer #main dl.work.meta > dd {
  grid-column: 2;
  float: none;
  clear: none;
  width: auto;
  margin: 0;
  padding: 0.25em 0 0.5em;
  color: #181825;
  font-size: 0.94em;
  overflow-wrap: break-word;
}

#outer #main dl.work.meta dd ul,
#outer #main dl.work.meta dd li {
  display: inline;
  margin: 0;
  padding: 0;
}

#outer #main dl.work.meta a.tag {
  color: #1874d2;
  font-weight: 600;
}

#outer #main dl.work.meta dd.relationship a.tag {
  color: #181825;
  font-weight: 800;
  background: linear-gradient(180deg, rgba(24, 116, 210, 0) 60%, rgba(24, 116, 210, 0.3) 60%);
}

#outer #main dl.work.meta dd.fandom a.tag {
  color: #f2684a;
}

#outer #main dl.work.meta dl.stats {
  display: block;
  margin: 0;
  padding: 0;
  text-align: left;
}

#outer #main dl.work.meta dd.stats {
  text-align: left;
}

#outer #main dl.work.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dd {
  float: none;
  margin: 0;
  padding: 0;
  font-size: 0.86em;
}

#outer #main dl.work.meta dl.stats dt {
  color: #5c5e6b;
  margin-right: 0.3em;
}

#outer #main dl.work.meta dl.stats dd {
  color: #181825;
  font-weight: 700;
  margin-right: 1.1em;
}

#workskin {
  max-width: 44rem;
  margin: 0 auto 2em;
  padding: 1.4em 3.6vw 2.6em;
  font-size: 1.1em;
  background: #fcfdf7;
  border: 3px solid #181825;
  border-radius: 28px;
  box-shadow: 10px 10px 0 #181825;
  box-sizing: border-box;
}

#workskin .preface {
  margin: 0;
  padding: 0;
  border: none;
  background: transparent;
}

#workskin .preface h2.title {
  margin: 0.6em 0 0.1em;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 2.6em;
  font-weight: bold;
  line-height: 1.05;
  letter-spacing: -0.01em;
  text-align: center;
}

#workskin .preface h3.byline {
  margin: 0 0 1.2em;
  text-align: center;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.85em;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
}

#workskin .preface h3.byline a {
  color: #1874d2;
}

#workskin .chapter .preface {
  margin: 0;
}

#workskin .chapter h3.title {
  margin: 1.6em 0 0.9em;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 1.5em;
  font-weight: bold;
  text-align: center;
}

#workskin .chapter h3.title a {
  display: inline-block;
  margin-right: 0.15em;
  padding: 0.2em 0.75em;
  background: #181825;
  border-radius: 999px;
  color: #f1f2e7;
  font-size: 0.62em;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  vertical-align: 0.2em;
}

#outer #main .notes,
#outer #main .summary.module,
#outer #main #workskin .summary,
#outer #main .end.notes {
  position: relative;
  margin: 1.2em 0;
  padding: 1.2em 1.4em 1em;
  background: #f1f2e7;
  border: 2px solid #181825;
  border-radius: 18px;
  box-shadow: none;
  color: #181825;
  font-size: 0.9em;
}

#outer #main .notes h3.heading,
#outer #main .summary h3.heading {
  display: inline-block;
  margin: 0 0 0.6em;
  padding: 0.25em 0.8em;
  background: #1874d2;
  border-radius: 999px;
  color: #ffffff;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", sans-serif;
  font-size: 0.72em;
  font-weight: bold;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

#outer #main .notes blockquote,
#outer #main .summary blockquote {
  margin: 0;
  padding: 0;
  border: none;
  background: transparent;
  font-style: normal;
}

.userstuff {
  color: #22222e;
  font-family: Charter, "Iowan Old Style", "Palatino Linotype", Georgia, serif;
  line-height: 1.8;
}

#workskin .userstuff p {
  margin: 1.05em 0;
}

#workskin .userstuff.module > p:first-of-type:first-letter {
  float: left;
  margin: 0.08em 0.14em 0 0;
  padding: 0.12em 0.3em 0.06em;
  background: #181825;
  border-radius: 999px;
  color: #f1f2e7;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", sans-serif;
  font-size: 2.6em;
  font-weight: bold;
  line-height: 1;
}

.userstuff a {
  color: #1874d2;
  text-decoration: underline;
  text-decoration-thickness: 2px;
  text-underline-offset: 0.15em;
}

.userstuff blockquote {
  margin: 1.4em 0;
  padding: 0.6em 1.4em;
  background: #f1f2e7;
  border: 2px solid #181825;
  border-radius: 16px;
}

#outer .userstuff hr {
  width: 7em;
  max-width: 40%;
  height: 3px;
  margin: 2.2em auto;
  border: none;
  border-radius: 3px;
  background: rgba(24, 24, 37, 0.3);
}

#outer #main #feedback .actions,
#outer #main .feedback .actions {
  float: none;
  text-align: center;
  margin: 1.5em 0;
}

#outer #main #kudos p.kudos {
  margin: 1.8em 0 1.5em;
  padding: 1.5em 1.8em 1.4em;
  background: #181825;
  border-radius: 24px;
  color: rgba(231, 235, 210, 0.8);
  font-size: 0.95em;
  line-height: 1.9;
  text-align: center;
}

#outer #main #kudos p.kudos:before {
  content: "the pod says thanks";
  display: block;
  margin: 0 0 0.6em;
  color: #f2684a;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", sans-serif;
  font-size: 1.05em;
  font-weight: bold;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

#outer #main #kudos a {
  color: #f1f2e7;
  font-weight: 700;
}

#outer #main #kudos a:hover {
  color: #7db7f0;
}

#outer #main .post.comment,
#outer #main #add_comment fieldset {
  background: transparent;
  border: none;
  box-shadow: none;
}

#outer #main #add_comment h4.heading {
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", sans-serif;
  font-size: 1em;
  font-weight: bold;
}

#outer #main .footnote,
#outer #main .character_counter {
  color: #5c5e6b;
}

#outer #main textarea,
#outer #main input[type="text"] {
  background: #fcfdf7;
  border: 2px solid #181825;
  border-radius: 18px;
  box-shadow: none;
  color: #181825;
  padding: 0.9em 1.1em;
}

#outer #main textarea:focus {
  outline: none;
  box-shadow: 5px 5px 0 #1874d2;
}

#outer #main ol.thread,
#outer #main .thread li {
  background: transparent;
}

#outer #main li.comment {
  position: relative;
  margin: 1.4em 0;
  padding: 1.3em 1.5em 1em;
  background: #fcfdf7;
  border: 2px solid #181825;
  border-radius: 22px;
  box-shadow: 6px 6px 0 #181825;
  overflow: hidden;
}

#outer #main li.comment h4.heading.byline {
  margin: 0 0 0.5em 70px;
  padding: 0;
  background: transparent;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", sans-serif;
  font-size: 1.2em;
  font-weight: bold;
}

#outer #main li.comment h4.heading a {
  color: #181825;
}

#outer #main li.comment .posted.datetime {
  display: block;
  margin-top: 0.3em;
  color: #5c5e6b;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.6em;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

#outer #main li.comment div.icon {
  position: absolute;
  top: 1.3em;
  left: 1.5em;
  float: none;
  width: 52px;
  height: 52px;
  margin: 0;
  border-radius: 50%;
  padding: 0;
  border: none;
  overflow: hidden;
  box-shadow: 0 0 0 3px #181825;
}

#outer #main li.comment .icon img,
#outer #main li.comment .icon a {
  position: static;
  display: block;
  width: 52px;
  height: 52px;
  border: none;
}

#outer #main li.comment blockquote.userstuff {
  margin: 0 0 0 70px;
  padding: 0;
  border: none;
  background: transparent;
  font-style: normal;
  color: #22222e;
}

#outer #main li.comment ul.actions {
  float: none;
  text-align: right;
  margin: 0.6em 0 0;
}

#footer {
  position: relative;
  float: none;
  box-sizing: border-box;
  width: 100%;
  margin-top: 3em;
  padding: 4.2em 3em 3em;
  background: #181825;
  border: none;
  color: rgba(231, 235, 210, 0.6);
}

#footer:before {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  top: -1px;
  height: 42px;
  padding: 0 0 0 80px;
  background-image: radial-gradient(circle at 40px 21px, #181825 0, #181825 19.7px, rgba(24, 24, 37, 0) 20.3px),
    radial-gradient(circle at 40px 0px, #f1f2e7 0, #f1f2e7 19.7px, rgba(241, 242, 231, 0) 20.3px),
    linear-gradient(90deg, #f1f2e7 19px, rgba(241, 242, 231, 0) 19px, rgba(24, 24, 37, 0) 21px, #181825 21px, #181825 59px, rgba(24, 24, 37, 0) 59px, rgba(241, 242, 231, 0) 61px, #f1f2e7 61px),
    linear-gradient(#f1f2e7, #f1f2e7);
  background-size: 80px 21px, 80px 21px, 80px 2px, 100% 21px;
  background-position: 50% 0, 50% 21px, 50% 20px, 0 0;
  background-origin: padding-box, content-box, padding-box, padding-box;
  background-repeat: repeat-x, repeat-x, repeat-x, no-repeat;
}

#footer .heading {
  color: #f2684a;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", sans-serif;
  font-size: 0.8em;
  font-weight: bold;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  border-bottom: 2px solid rgba(231, 235, 210, 0.15);
  padding-bottom: 0.5em;
}

#footer a,
#footer button {
  background: none;
  background-image: none;
  border: none;
  box-shadow: none;
  color: rgba(231, 235, 210, 0.75);
  font-size: 0.88em;
  padding: 0;
  text-decoration: none;
}

#footer a:hover,
#footer button:hover {
  color: #7db7f0;
}

#outer a.tag,
#outer li.relationships a {
  border: none;
  text-decoration: none;
}

#outer a.tag:hover {
  color: #f2684a;
}

#outer #main .blurb .tags li.warnings a.tag[href*="No%20Archive%20Warnings"] {
  border-color: rgba(231, 235, 210, 0.28);
  color: rgba(231, 235, 210, 0.55);
  font-weight: 500;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Choose"] {
  border-color: #f5b83d;
  color: #f5b83d;
}

#outer #main dl.work.meta dd.warning a.tag {
  color: #f2684a;
}

#outer #main dl.work.meta dd.warning a.tag[href*="No%20Archive%20Warnings"] {
  color: #5c5e6b;
  font-weight: 500;
}

#outer #main dl.stats {
  white-space: nowrap;
}

#outer #main dl.stats dt,
#outer #main dl.stats dd,
#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd,
#outer #main dl.work.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dd {
  display: inline;
}

#outer #main dl.stats dd,
#outer #main .blurb dl.stats dd,
#outer #main dl.work.meta dl.stats dd {
  white-space: normal;
}

#outer #main dl.stats dd:after {
  content: " ";
}

#workskin .preface h3,
#workskin .chapter .preface h3,
#outer #main .notes h3.heading,
#outer #main .summary h3.heading {
  border: none;
}

#workskin .chapter h3.title a,
#workskin .preface a,
#outer #main li.comment h4.heading a {
  border: none;
}

#outer #main abbr {
  border: none;
  text-decoration: none;
}

#outer #main #kudos a {
  border: none;
  text-decoration: none;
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

#outer #main .blurb blockquote.summary,
#outer #main .blurb blockquote.summary p {
  text-align: left;
}

#footer ul.navigation {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  float: none;
  width: auto;
  margin: 0 auto;
  max-width: 64em;
}

#footer .module,
#footer li.module {
  float: none;
  flex: 1 1 10em;
  max-width: none;
  width: auto;
  margin: 0 1em 2em;
}

#footer .heading {
  word-break: normal;
  overflow-wrap: normal;
}

#outer #main li.blurb .header ul.required-tags {
  margin: 0 56px 0.8em -13px;
}

#outer #main ol.pagination li.previous a,
#outer #main ol.pagination li.next a,
#outer #main ol.pagination li.previous span,
#outer #main ol.pagination li.next span {
  line-height: 2.45em;
}

#header .primary .dropdown .menu a,
#header .primary .dropdown:hover .menu a,
#header .primary .open .menu a,
#header #greeting .dropdown .menu a,
#header #greeting .dropdown:hover .menu a {
  color: #181825;
  background: transparent;
  text-shadow: none;
  transform: none;
}

#header .primary .dropdown:hover .menu a:hover,
#header .primary .dropdown .menu a:focus,
#header #greeting .dropdown:hover .menu a:hover,
#header #greeting .dropdown .menu a:focus {
  background: #1874d2;
  color: #ffffff;
}

#header #greeting .menu a,
#header #login .menu a {
  display: block;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.9em;
  letter-spacing: 0.02em;
  text-transform: none;
  padding: 0.6em 0.9em;
}

#outer #main .blurb h4.heading a:first-of-type:visited {
  color: #c9ccbc;
}

#outer #main li.blurb .actions a,
#outer #main li.blurb .actions a:link,
#outer #main li.blurb .actions a:visited,
#outer #main li.blurb .actions input[type="submit"],
#outer #main li.blurb .actions button,
#outer #main li.blurb form input[type="submit"] {
  background: transparent;
  border-color: #e7ebd2;
  color: #e7ebd2;
}

#outer #main li.blurb .actions a:hover,
#outer #main li.blurb .actions input[type="submit"]:hover,
#outer #main li.blurb .actions button:hover,
#outer #main li.blurb form input[type="submit"]:hover {
  background: #e7ebd2;
  border-color: #e7ebd2;
  color: #181825;
  box-shadow: 0 3px 0 #1874d2;
}

#outer #main li.blurb fieldset .actions input[type="submit"],
#outer #main li.blurb fieldset input[type="submit"],
#outer #main li.blurb fieldset button {
  background: #181825;
  border-color: #181825;
  color: #f1f2e7;
}

#outer #main li.blurb fieldset .actions input[type="submit"]:hover,
#outer #main li.blurb fieldset input[type="submit"]:hover,
#outer #main li.blurb fieldset button:hover {
  background: #1874d2;
  border-color: #181825;
  color: #ffffff;
  box-shadow: 0 3px 0 #181825;
}

html body,
body.javascript {
  background: #f1f2e7 !important;
}

h1,
h2,
h3 {
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: -0.005em;
}

.wrapper {
  box-shadow: none;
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

#outer #main .module,
#outer #main .primary.header,
#outer #main .primary.header.module {
  float: none;
  width: auto;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  display: flow-root;
}

#outer #admin-banner,
#outer .announcement {
  position: relative;
  box-sizing: border-box;
  width: 92%;
  margin: 1em auto;
  max-width: 58em;
  padding: 1em 3em 1em 1.4em;
  background: #dcebfb;
  border: 2px solid #181825;
  border-left: 4px solid #1874d2;
  border-radius: 12px;
  box-shadow: none;
  color: #0f2f55;
}

#outer #admin-banner.alert {
  border-left-color: #f5b83d;
}

#outer #admin-banner.event {
  border-left-color: #f2684a;
}

#outer #admin-banner .userstuff {
  padding: 0;
  background: transparent;
  background-image: none;
  border: none;
  box-shadow: none;
}

#outer #admin-banner .userstuff,
#outer #admin-banner .userstuff p {
  margin: 0;
  color: #0f2f55;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.95em;
  line-height: 1.6;
}

#outer #admin-banner a {
  color: #0f2f55;
  text-decoration: underline;
}

#outer #admin-banner p.submit {
  position: absolute;
  top: 0.5em;
  right: 0.6em;
  margin: 0;
  padding: 0;
}

#outer #admin-banner .showme.action {
  width: 2em;
  height: 2em;
  margin: 0;
  padding: 0;
  background: transparent;
  background-image: none;
  border: none;
  border-radius: 50%;
  box-shadow: none;
  color: #0f2f55;
  font-size: 1.1em;
  line-height: 2em;
  cursor: pointer;
}

#outer #admin-banner .showme.action:hover {
  background: #1874d2;
  color: #ffffff;
}

#outer #header h2.collections {
  order: 4;
  flex: 1 1 100%;
  width: 100%;
  box-sizing: border-box;
  margin: 0.8em 0 0;
  padding: 0.5em 1em;
  background-color: #fcfdf7 !important;
  border: none;
  border-radius: 0;
  color: #181825 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: -0.005em;
  font-size: 1.5em;
  text-align: center;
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
  width: 18em;
  margin-top: 0.4em;
  padding: 0.9em 1em;
  background: #fcfdf7;
  background-image: none;
  border: 2px solid #181825;
  border-radius: 20px;
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.35);
  color: #181825;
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

#header #small_login label {
  color: #181825;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.85em;
  letter-spacing: 0.02em;
  text-transform: none;
  padding: 0;
}

#header #small_login input[type="text"],
#header #small_login input[type="password"] {
  box-sizing: border-box;
  width: 100%;
  padding: 0.5em 0.8em;
  background: #fcfdf7;
  border: 2px solid #181825;
  border-radius: 12px;
  box-shadow: none;
  color: #181825;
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
  color: #181825;
  padding: 0;
}

#header #small_login input[type="submit"] {
  width: auto;
  padding: 0.55em 1.3em;
  background: #1874d2;
  background-image: none;
  border: none;
  border-radius: 999px;
  box-shadow: none;
  color: #ffffff;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
}

#header #small_login .footnote {
  float: none;
  padding: 0.6em 0 0;
  font-size: 0.8em;
}

#header #small_login .footnote li {
  float: none;
  display: inline-block;
  margin-right: 0.8em;
}

#header #small_login .footnote a {
  color: #1874d2;
  font-size: 1em;
  letter-spacing: 0;
  text-transform: none;
  padding: 0;
  border: none;
}

#outer #dashboard,
#outer #dashboard.region.own,
#outer #inner #dashboard,
#dashboard,
#dashboard.region.own {
  background: #fcfdf7 !important;
  background-image: none !important;
  border: 2px solid #181825 !important;
  border-radius: 20px !important;
  box-shadow: 5px 5px 0 #181825 !important;
  padding: 0.7em 0.8em 0.9em !important;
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
#outer #dashboard .landmark.heading,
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
#outer #dashboard ul.navigation.actions,
#dashboard ul {
  margin: 0.5em 0 0 !important;
  padding: 0.5em 0 0 !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(24, 24, 37, 0.14) !important;
  text-align: left;
}

#outer #dashboard ul.navigation.actions:first-of-type,
#dashboard ul.navigation.actions:first-of-type {
  border-top: none !important;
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
  border-radius: 999px;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-size: 0.85em;
  font-weight: bold;
  letter-spacing: 0.04em;
  line-height: 1.4;
  padding: 0.45em 0.8em;
  margin: 0.1em 0;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus,
#dashboard a:hover,
#dashboard a:focus {
  background: #1874d2;
  color: #ffffff;
  text-decoration: none;
  text-shadow: none;
}

#outer #dashboard .current,
#outer #dashboard span.current,
#dashboard .current,
#dashboard span.current {
  background: #181825 !important;
  color: #f1f2e7 !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #dashboard .secondary,
#dashboard .secondary {
  position: absolute;
  z-index: 60;
  min-width: 12em;
  padding: 0.4em !important;
  background: #fcfdf7 !important;
  border: 2px solid #181825 !important;
  border-radius: 12px !important;
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.35) !important;
}

#outer #main .primary.header {
  position: relative;
  min-height: 72px;
  margin-bottom: 1.4em;
}

#outer #main .primary.header h2.heading {
  margin: 0.2em 0 0.4em 88px;
  padding: 0 0 0.3em;
  border: none;
  text-align: left;
  font-size: 2.2em;
}

#outer #main .primary.header p.icon {
  position: absolute;
  top: 0;
  left: 0;
  float: none;
  width: 68px;
  height: 68px;
  margin: 0;
  padding: 0;
  overflow: hidden;
  border-radius: 50%;
  background: transparent;
  box-shadow: 0 0 0 3px #181825;
}

#outer #main .primary.header p.icon img {
  display: block;
  width: 68px;
  height: 68px;
  border: none;
  border-radius: 50%;
}

#outer #main .primary.header ul.navigation.actions {
  float: none;
  text-align: left;
  margin: 0 0 0 88px;
  padding: 0;
}

#outer #main .home .header .userstuff,
#outer #main .home .header dl.stats {
  margin-left: 88px;
}

#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox,
#outer #main fieldset fieldset.listbox {
  display: flow-root;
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
#outer #main ul.media .listbox > .heading,
#outer #main .fandom.listbox > .heading {
  display: block;
  margin: 0 0 0.6em;
  padding: 0 0 0.35em;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 3px solid #181825 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #181825 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: -0.005em;
  font-size: 1.45em;
  text-shadow: none;
}

#outer #main .listbox > .heading a,
#outer #main ul.media .listbox > .heading a {
  background: transparent !important;
  color: #181825 !important;
  border: none;
}

#outer #main .listbox > .heading a:hover {
  color: #f2684a !important;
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

#outer #main .listbox ol.index > li:not(.blurb),
#outer #main .listbox ul.index > li:not(.blurb) {
  padding: 0.35em 0;
  color: #5c5e6b;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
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
  padding: 1.2em 1.4em;
  background: #fcfdf7 !important;
  border: 2px solid #181825 !important;
  border-radius: 20px;
  box-shadow: 5px 5px 0 #181825 !important;
}

#outer a.tag {
  background: none;
  border: none;
  text-decoration: none;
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

#outer #main .bookmark .user .meta,
#outer #main .bookmark .user .meta a {
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
}

#outer #main h6.meta.heading {
  display: inline;
  margin: 0 0.4em 0 0;
  color: #5c5e6b;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.66em;
}

.autocomplete .dropdown,
.autocomplete .dropdown ul,
.autocomplete div.dropdown ul {
  background: #fcfdf7;
  border: 2px solid #181825;
  border-radius: 12px;
  box-shadow: 0 16px 36px rgba(0, 0, 0, 0.35);
  color: #181825;
}

.autocomplete .dropdown ul li,
.autocomplete div.dropdown ul li {
  background: transparent;
  color: #181825;
  border: none;
}

.autocomplete .dropdown ul li.selected,
.autocomplete .dropdown ul li:hover,
.autocomplete div.dropdown li:hover {
  background: #1874d2;
  color: #ffffff;
}

#outer #main ul.autocomplete,
#outer #main form ul.autocomplete {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  margin: 0;
  padding: 0.25em 0.35em;
  background: #fcfdf7 !important;
  border: 2px solid #181825 !important;
  border-radius: 12px;
  box-shadow: none !important;
}

#outer #main ul.autocomplete:focus-within {
  border-color: #181825 !important;
  box-shadow: 4px 4px 0 #1874d2 !important;
}

#outer #main ul.autocomplete li.input {
  flex: 1 1 8em;
  min-width: 8em;
  margin: 0;
  padding: 0;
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

#outer #main li.added.tag,
#outer #main form li.added.tag,
li.added.tag {
  display: inline-block;
  margin: 0.2em 0.3em 0.2em 0;
  padding: 0.25em 0.4em 0.25em 0.8em;
  background: #fcfdf7 !important;
  border: 2px solid #181825 !important;
  border-radius: 999px !important;
  color: #181825 !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.88em;
}

#outer #main li.added.tag .delete a,
li.added.tag .delete a {
  margin-left: 0.3em;
  padding: 0 0.35em;
  background: transparent;
  border: none;
  border-radius: 50%;
  color: #181825;
  box-shadow: none;
}

#outer #main li.added.tag .delete a:hover {
  background: #f2684a;
  color: #ffffff;
}

#outer #main ul.autocomplete li.input input,
#outer #main form ul.autocomplete li.input input,
#outer #main form ul.autocomplete li.input input[type="text"] {
  width: 100%;
  min-width: 0;
  margin: 0;
  padding: 0.35em 0.4em;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  outline: none;
}

input,
textarea,
select {
  background: #fcfdf7;
  color: #181825;
  border: 2px solid #181825;
  border-radius: 12px;
  box-shadow: none;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
}

input:focus,
textarea:focus,
select:focus,
input:active,
textarea:active,
select:active {
  background: #fcfdf7 !important;
  background-image: none !important;
  color: #181825 !important;
  border-color: #181825 !important;
  box-shadow: 4px 4px 0 #1874d2 !important;
  outline: none !important;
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
  background: #fcfdf7 !important;
  background-image: none !important;
  color: #181825 !important;
  border: 2px solid #181825 !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
  padding: 0.5em 0.8em;
}

#outer #main form input[type="text"]:focus,
#outer #main form input[type="password"]:focus,
#outer #main form textarea:focus,
#outer #main form select:focus {
  border-color: #181825 !important;
  box-shadow: 4px 4px 0 #1874d2 !important;
}

#outer #main select option,
select option {
  background: #fcfdf7;
  color: #181825;
}

#outer input[type="file"],
#outer #main input[type="file"] {
  max-width: 100% !important;
  padding: 0.55em 0.7em !important;
  background: #fcfdf7 !important;
  background-image: none !important;
  border: 2px solid #181825 !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  color: #181825 !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif !important;
  font-size: 0.92em !important;
  cursor: pointer !important;
}

#outer input[type="file"]::file-selector-button {
  appearance: none;
  margin: 0 1em 0 0;
  padding: 0.55em 1.2em;
  background: #1874d2;
  background-image: none;
  border: none;
  border-radius: 999px;
  box-shadow: none;
  color: #ffffff;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.8em;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
}

#outer input[type="file"]::-webkit-file-upload-button {
  appearance: none;
  margin: 0 1em 0 0;
  padding: 0.55em 1.2em;
  background: #1874d2;
  background-image: none;
  border: none;
  border-radius: 999px;
  box-shadow: none;
  color: #ffffff;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.8em;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
}

#outer input[type="file"]::file-selector-button:hover {
  background: #f2684a;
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

#outer #main form fieldset {
  margin: 0 0 1.4em;
  padding: 1.2em 1.4em;
  background: #fcfdf7 !important;
  border: 2px solid #181825 !important;
  border-radius: 20px !important;
  box-shadow: 5px 5px 0 #181825 !important;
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
  border-color: rgba(24, 24, 37, 0.14) !important;
  box-shadow: none !important;
}

#outer #main form dd.required,
#outer #main .post .required .warnings {
  color: #181825;
}

#outer #main form fieldset fieldset {
  border: none !important;
  padding: 0;
}

#outer #main form dt {
  padding-top: 0.55em;
  border-bottom: none;
}

#outer #main form dt,
#outer #main form dt label,
#outer #main .post dt {
  color: #181825 !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
}

#outer #main form .footnote,
#outer #main form .character_counter,
#outer #main .footnote,
#outer #main .character_counter {
  color: #5c5e6b !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.85em;
}

#outer #main form .heading,
#outer #main form h3,
#outer #main form h4,
#outer #main .post .heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #181825 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: -0.005em;
  font-size: 1.25em;
  margin: 0 0 0.6em;
}

#outer #main form ul li {
  padding: 0.3em 0;
}

#outer #main .filters label,
#outer #main #inbox-filters label,
#outer #main fieldset label,
#outer #main form label {
  color: #181825;
  cursor: pointer;
}

#outer #main fieldset legend,
#outer #main form legend {
  color: #181825;
}

#outer #main .indicator,
#outer #main .filters .indicator,
#outer #main #work-filters .indicator,
#outer #main #bookmark-filters .indicator,
#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"],
#outer #main .filters input[type="checkbox"],
#outer #main .filters input[type="radio"],
#outer #main #inbox-filters input[type="checkbox"],
#outer #main #inbox-filters input[type="radio"],
#header #small_login input[type="checkbox"] {
  appearance: none !important;
  -webkit-appearance: none !important;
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
  border: 2px solid #181825 !important;
  border-radius: 5px !important;
  background: #fcfdf7 !important;
  background-image: none !important;
  box-shadow: none !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
  vertical-align: middle !important;
  cursor: pointer !important;
}

#outer #main input[type="radio"],
#outer #main .filters input[type="radio"],
#outer #main #inbox-filters input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked,
#outer #main .filters input[type="checkbox"]:checked,
#outer #main .filters input[type="radio"]:checked,
#outer #main #inbox-filters input[type="radio"]:checked,
#header #small_login input[type="checkbox"]:checked {
  background: #181825 !important;
  border-color: #181825 !important;
}

#outer #main input[type="radio"]:checked {
  box-shadow: inset 0 0 0 3px #fcfdf7 !important;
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
  border: solid #f1f2e7;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

#outer #main .actions label input[type="checkbox"] {
  border: 2px solid #f1f2e7 !important;
  background: transparent !important;
}

#outer #main .actions label input[type="checkbox"]:checked {
  background: #f1f2e7 !important;
  border-color: #f1f2e7 !important;
}

#outer #main .actions label input[type="checkbox"]:checked:after {
  border-color: #181825;
}

#outer #main .exclude input[type="checkbox"]:checked,
#outer #main .filters .exclude input[type="checkbox"]:checked {
  background: #f2684a !important;
  border-color: #f2684a !important;
}

#outer #main .exclude input[type="checkbox"]:checked:after {
  top: 3px;
  left: 3px;
  width: 8px;
  height: 8px;
  border: none;
  transform: none;
  background: linear-gradient(45deg, rgba(0, 0, 0, 0) 42%, #ffffff 42%, #ffffff 58%, rgba(0, 0, 0, 0) 58%), linear-gradient(-45deg, rgba(0, 0, 0, 0) 42%, #ffffff 42%, #ffffff 58%, rgba(0, 0, 0, 0) 58%);
}

#outer #main input[type="checkbox"]:disabled,
#outer #main input[type="radio"]:disabled {
  opacity: 0.35 !important;
  cursor: default !important;
}

#outer #main input:checked + .indicator + span,
#outer #main .filters input:checked ~ span {
  color: #181825;
  font-weight: bold;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message {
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
  margin: 0.5em 0 0 !important;
  padding: 0.5em 0.9em !important;
  background: #fde2da !important;
  background-image: none !important;
  border: none !important;
  border-left: 3px solid #f2684a !important;
  border-radius: 8px !important;
  box-shadow: none !important;
  color: #7a2413 !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif !important;
  font-size: 0.85em !important;
  font-weight: normal !important;
  line-height: 1.5 !important;
  white-space: normal !important;
  box-sizing: border-box !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after,
#outer .LV_validation_message.LV_invalid:before,
#outer .LV_validation_message.LV_invalid:after {
  display: none !important;
  content: none !important;
}

#outer .LV_valid,
#outer .LV_validation_message.LV_valid,
#outer .LV_validation_message:empty {
  display: none !important;
}

#outer .LV_invalid_field,
#outer input.LV_invalid_field,
#outer textarea.LV_invalid_field,
#outer #main form input.LV_invalid_field {
  border-color: #f2684a !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled {
  opacity: 0.4 !important;
  cursor: default !important;
  transform: none !important;
}

#outer #main button:disabled:hover,
#outer #main input[type="submit"]:disabled:hover {
  box-shadow: none !important;
}

#outer #main .actions label {
  display: inline-block;
  line-height: 1.3;
}

#outer #main a.hidden,
#outer #main .actions a.hidden,
#outer #main .action.hidden,
#outer #main li.hidden:not(.narrow-shown),
#outer .actions a.hidden,
#outer a.hidden {
  display: none !important;
}

#outer #main [style*="display: none"],
#outer #main [style*="display:none"] {
  display: none !important;
}

#outer #main input[type="hidden"] {
  display: none !important;
}

#outer #main ul.expandable.secondary,
#outer #main #chapter_index,
#outer #main .work.navigation .download .secondary {
  padding: 0.5em !important;
  background: #fcfdf7 !important;
  border: 2px solid #181825 !important;
  border-radius: 20px !important;
  box-shadow: 0 18px 44px rgba(0, 0, 0, 0.4) !important;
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

#outer #main ul.expandable.secondary li a,
#outer #main #chapter_index li a {
  background: transparent !important;
  color: #181825 !important;
  border-color: transparent !important;
  box-shadow: none !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover {
  background: #1874d2 !important;
  color: #ffffff !important;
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
  color: rgba(231, 235, 210, 0.6);
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.66em;
  line-height: 1.8;
  text-align: left;
}

#outer #main li.blurb .user.module h4.viewed span {
  color: #e7ebd2;
}

#outer #main li.blurb ul.series {
  margin: 0.8em 0 0;
  padding: 0;
  color: rgba(231, 235, 210, 0.6);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.88em;
}

#outer #main li.blurb ul.series a {
  color: #7db7f0;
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
  margin-right: 0.5em;
  padding: 0.25em 0.8em;
  border: 2px solid #e7ebd2;
  border-radius: 999px;
  color: #e7ebd2;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 10px;
  line-height: 1.4;
  clip: auto;
  position: static;
}

#outer #main .bookmark p.status .rec span.text {
  background: #f5b83d;
  border-color: #f5b83d;
  color: #181825;
}

#outer #main .bookmark p.status .private span.text {
  border-style: dashed;
}

#outer #main .bookmark p.status .count a {
  display: inline-block;
  min-width: 1.8em;
  padding: 0.2em 0.5em;
  border-radius: 999px;
  background: #e7ebd2;
  color: #181825;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.75em;
  font-weight: bold;
  text-align: center;
}

#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user {
  clear: both;
  margin: 1.2em 0 0;
  padding: 1em 0 0;
  background: transparent;
  border: none;
  border-top: 1px dashed rgba(231, 235, 210, 0.3);
  border-radius: 0;
  box-shadow: none;
}

#outer #main .bookmark .user h5.byline.heading {
  display: inline;
  margin: 0;
  color: rgba(231, 235, 210, 0.6);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.85em;
  font-weight: normal;
}

#outer #main .bookmark .user h5.byline a {
  color: #7db7f0;
  font-weight: bold;
}

#outer #main .bookmark .user p.datetime,
#outer #main li.bookmark .user p.datetime {
  position: static;
  display: inline;
  float: none;
  margin: 0 0 0 0.6em;
  color: rgba(231, 235, 210, 0.6);
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 10px;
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
  color: #e7ebd2;
  font-family: Charter, "Iowan Old Style", "Palatino Linotype", Georgia, serif;
  font-style: italic;
}

#outer #main .bookmark .user h6.meta.heading {
  color: rgba(231, 235, 210, 0.6);
}

#outer #main .bookmark .user ul.meta a.tag {
  color: #7db7f0;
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
  border-top: 1px dashed rgba(231, 235, 210, 0.3);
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

#outer #main li.user.short.blurb .header p.status {
  margin: 0.3em 0 0;
}

#outer #main li.user.short.blurb blockquote.summary {
  margin-top: 0.4em;
  font-style: italic;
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
  box-shadow: 0 0 0 3px #181825;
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
  margin: 1em 0 1.6em;
  padding: 1.3em 1.6em;
  background: #fcfdf7;
  border: 2px solid #181825;
  border-radius: 20px;
  box-shadow: 5px 5px 0 #181825;
  color: #181825;
  font-size: 0.95em;
}

#outer #main dl.meta:not(.work) > dt {
  clear: left;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.72em;
  padding-top: 0.45em;
}

#outer #main dl.meta:not(.work) > dd {
  color: #181825;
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

#outer #main dl.meta:not(.work) dl.stats dt {
  color: #5c5e6b;
  margin-right: 0.35em;
}

#outer #main dl.meta:not(.work) dl.stats dd {
  color: #181825;
  margin-right: 1.2em;
}

#outer #main dl.meta blockquote.userstuff {
  margin: 0;
  padding: 0;
  border: none;
  background: transparent;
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
  border-color: rgba(24, 24, 37, 0.14) !important;
  box-shadow: none !important;
}

#outer #main ol.comment.index,
#outer #main ul.comment.index,
#outer #main .comment.index,
#outer #main .inbox ol.comment,
#outer #main fieldset.comments,
#outer #main form.inbox fieldset,
#outer #main .thread,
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
  margin: 0 0 1em !important;
  padding: 0 !important;
  text-align: left;
}

#outer #main form.inbox fieldset.actions ul {
  float: none;
  padding: 0;
}

#outer #main form.inbox fieldset.actions li {
  display: inline-block;
  margin: 0.2em 0.2em 0.2em 0;
}

#outer #main form.inbox fieldset.actions a.check_all,
#outer #main form.inbox fieldset.actions a.check_none {
  cursor: pointer;
}

#outer #main li.comment.unread {
  border-color: #f2684a !important;
  box-shadow: inset 4px 0 0 #f2684a !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main li.comment .unread,
#outer #main li.comment span.replied {
  display: inline-block;
  padding: 0.5em 1em;
  background: transparent;
  background-image: none;
  border: 2px solid #e7ebd2;
  border-radius: 999px;
  box-shadow: none;
  color: #f2684a;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.68em;
  vertical-align: middle;
}

#outer #main .comment .actions .replied,
#outer #main li.comment span.replied {
  color: #2f9e75;
  border-color: #2f9e75;
}

#outer #main .comment .actions label,
#outer #main li.comment .actions label {
  cursor: pointer;
}

#outer #main .inbox li,
#outer #main div.comment {
  overflow: hidden;
}

#outer #main ul.abbreviated.comment {
  margin: 0;
  padding: 0;
}

#outer #main ul.abbreviated.comment li.comment h4.heading.byline {
  font-size: 1em;
}

#outer #main li.comment .icon .visitor,
#outer #main li.comment .icon .anonymous {
  display: block;
  width: 100%;
  height: 100%;
  background: #181825;
}

#outer #main li.comment p.edited.datetime {
  margin: 0.4em 0 0 70px;
  color: #5c5e6b;
  font-size: 0.8em;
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
#outer #main.filtered > ol.work.index,
#outer #main.filtered > ol.bookmark.index {
  flex: 6 1 30em;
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
#outer #main.filtered > form.filters {
  flex: 1 1 15em;
  width: 16em;
  max-width: 100%;
  min-width: 0;
  order: 3;
  float: none;
}

#outer #main.filtered > .pagination,
#outer #main.filtered > ol.pagination {
  order: 4;
}

#outer #main.filtered > h4.landmark {
  order: 4;
}

#outer #main.filtered > .pagination:first-of-type,
#outer #main.filtered > h4.landmark:first-of-type {
  order: 0;
}

#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters {
  padding: 1.2em 1.2em 1.4em;
  background: #fcfdf7 !important;
  background-image: none !important;
  border: 2px solid #181825 !important;
  border-radius: 20px !important;
  box-shadow: 5px 5px 0 #181825 !important;
  box-sizing: border-box;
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

#outer #main .filters dt.heading {
  margin-top: 1.3em;
  padding-top: 1em !important;
  border-top: 1px solid rgba(24, 24, 37, 0.14) !important;
}

#outer #main .filters h4.heading,
#outer #main .filters dt.heading h4,
#outer #main #inbox-filters dt {
  display: inline;
  color: #181825 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: -0.005em;
  font-size: 1.2em;
}

#outer #main #inbox-filters dt {
  display: block;
  margin-top: 0.8em;
  font-size: 1.05em;
}

#outer #main .filters dt label,
#outer #main .filters dt.sort label,
#outer #main .filters dt.search label,
#outer #main .filters dt.autocomplete label,
#outer #main .filters .range dt label {
  color: #181825 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.7em;
}

#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander {
  display: block;
  width: 100% !important;
  margin: 0.2em 0 0;
  padding: 0.45em 0 0.45em 1.4em !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #181825 !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif !important;
  font-size: 0.9em !important;
  font-weight: 600 !important;
  letter-spacing: 0.02em !important;
  text-align: left;
  text-transform: none !important;
  cursor: pointer;
  position: relative;
}

#outer #main .filters .expander:before {
  content: "▸";
  position: absolute;
  left: 0.2em;
  top: 0.45em;
  color: #f2684a;
}

#outer #main .filters .expanded .expander:before {
  content: "▾";
}

#outer #main .filters .expander:hover {
  color: #f2684a !important;
}

#outer #main .filters ul li,
#outer #main #inbox-filters ul li {
  display: block;
  padding: 0.25em 0 0.25em 0.2em !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label {
  color: #181825 !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.9em;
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

#outer.filtering #main form.filters,
#outer.filtering #main #work-filters,
#outer.filtering #main #bookmark-filters {
  background: #fcfdf7 !important;
}

#outer #main.stats-index > .navigation.actions,
#outer #main.stats-index > .module.actions,
#outer #main.stats-index ol.year.actions,
#outer #main.stats-index > h3.heading {
  display: none !important;
}

#outer #main.stats-index > h2.heading {
  margin-bottom: 0.2em;
}

#outer #main.stats-index dl.statistics {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  float: none;
  width: 100% !important;
  max-width: 100% !important;
  margin: 1.4em 0 0 !important;
  padding: 1.2em 2em 1.4em !important;
  background: #fcfdf7 !important;
  border: 2px solid #181825 !important;
  border-radius: 20px !important;
  box-shadow: 5px 5px 0 #181825 !important;
  box-sizing: border-box !important;
  overflow: visible !important;
}

#outer #main.stats-index dl.statistics dt {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 14px 2em 14px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(24, 24, 37, 0.14) !important;
  color: #5c5e6b !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.8em !important;
  line-height: 1.3 !important;
}

#outer #main.stats-index dl.statistics dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 10px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(24, 24, 37, 0.14) !important;
  color: #181825 !important;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  font-size: 1.8em !important;
  line-height: 1 !important;
  text-align: right !important;
}

#outer #main.stats-index dl.statistics dt:last-of-type,
#outer #main.stats-index dl.statistics dd:last-of-type {
  border-bottom: none !important;
}

#outer #main.stats-index .statistics.index,
#outer #main.stats-index ul.statistics {
  margin: 2em 0 0;
  padding: 0;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main.stats-index .statistics.index > li.listbox {
  margin: 0 0 1.6em;
  padding: 1.2em 1.6em;
  background: #fcfdf7 !important;
  border: 2px solid #181825 !important;
  border-radius: 20px;
  box-shadow: 5px 5px 0 #181825 !important;
}

#outer #main.stats-index .index ul.index > li {
  padding: 0.9em 0 !important;
  margin: 0;
  border-bottom: 1px solid rgba(24, 24, 37, 0.14);
  color: #181825;
}

#outer #main.stats-index .index ul.index > li:last-child {
  border-bottom: none;
}

#outer #main.stats-index .index ul.index dl > dt {
  float: none;
  margin: 0;
  font-family: Charter, "Iowan Old Style", "Palatino Linotype", Georgia, serif;
  font-size: 1.08em;
}

#outer #main.stats-index .index ul.index dl > dt a {
  color: #181825;
}

#outer #main.stats-index .index ul.index dl > dt .words {
  color: #5c5e6b;
  font-size: 0.85em;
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

#outer #main.stats-index dl.stats dt {
  color: #5c5e6b !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif !important;
  font-size: 0.85em !important;
  margin-right: 0.3em !important;
}

#outer #main.stats-index dl.stats dd {
  color: #181825 !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif !important;
  font-size: 0.85em !important;
  font-weight: bold !important;
  margin-right: 1.2em !important;
}

#stat_chart {
  display: block;
  position: relative;
  box-sizing: border-box;
  width: 100%;
  height: 340px;
  margin: 1.8em 0 0;
  padding: 0;
  overflow: hidden;
  background: #fcfdf7;
  border: 2px solid #181825;
  border-radius: 20px;
  box-shadow: 5px 5px 0 #181825;
}

#stat_chart svg > rect {
  display: none;
}

#stat_chart svg rect[fill="#993333"],
#stat_chart svg g[clip-path] > g:nth-of-type(2) rect {
  fill: #1874d2;
}

#stat_chart svg g[clip-path] rect[fill="#cccccc"] {
  fill: rgba(24, 24, 37, 0.12);
}

#stat_chart svg g[clip-path] rect[fill="#333333"] {
  fill: #181825;
}

#stat_chart svg text {
  fill: #181825;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
}

#stat_chart svg > g:first-of-type text {
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

#stat_chart svg path[fill="#ffffff"] {
  fill: #fcfdf7;
  stroke: #181825;
  stroke-width: 2px;
}

#outer #main .splash {
  display: flex;
  flex-wrap: wrap;
  align-items: stretch;
  justify-content: space-between;
  column-gap: 2em;
}

#outer #main .splash > .module,
#outer #main .splash > div.module {
  box-sizing: border-box;
  float: none;
  width: auto;
  min-width: 0;
  margin: 0 0 2em;
  padding: 1.4em 1.6em;
  background: #fcfdf7 !important;
  background-image: none !important;
  border: 2px solid #181825 !important;
  border-radius: 20px !important;
  box-shadow: 5px 5px 0 #181825 !important;
}

#outer #main .splash > .favorite {
  order: 1;
  flex: 1 1 100%;
  max-width: 100%;
}

#outer #main .splash > .browse {
  order: 2;
  flex: 1 1 22em;
  max-width: 100%;
}

#outer #main .splash > .latest.messages {
  order: 3;
  flex: 1 1 22em;
  max-width: 100%;
}

#outer #main .splash > .random.readings {
  order: 4;
  flex: 1 1 100%;
  width: 100%;
}

#outer #main .news,
#outer #main .splash .news,
#outer #main ul.news,
#outer #main .splash .social,
#outer #main .social,
#outer #main .follow {
  display: none !important;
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
  border-bottom: 3px solid #181825;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: -0.005em;
  font-size: 1.4em;
}

#outer #main .splash > .module > .heading .link {
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.5em;
}

#outer #main .splash > .module > .heading .link a {
  color: #1874d2;
  font-size: 1em;
}

#outer #main .splash > .module > p.note {
  margin: 0 0 1em;
  color: #5c5e6b;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.9em;
}

#outer #main .splash .favorite ul {
  margin: 0;
  padding: 0;
  list-style: none;
}

#outer #main .splash .favorite li {
  display: inline-block;
  margin: 0 0.4em 0.5em 0;
  padding: 0;
  background: transparent;
}

#outer #main .splash .favorite li a,
#outer #main .splash .favorite li:nth-of-type(odd) a,
#outer #main .splash .favorite li:nth-of-type(even) a {
  display: inline-block;
  padding: 0.4em 1em;
  background: #fcfdf7;
  background-image: none;
  border: 2px solid #181825;
  border-radius: 999px;
  box-shadow: none;
  color: #181825;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.92em;
  font-weight: 600;
}

#outer #main .splash .favorite li a:hover,
#outer #main .splash .favorite li a:focus {
  background: #1874d2;
  border-color: #1874d2;
  color: #ffffff;
  text-shadow: none;
}

#outer #main .splash .browse ul {
  display: block;
  columns: 3 11em;
  column-gap: 1.6em;
  margin: 0;
  padding: 0;
  list-style: none;
  border-top: 3px solid #181825;
}

#outer #main .splash .browse li {
  display: block;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(24, 24, 37, 0.14);
  page-break-inside: avoid;
}

#outer #main .splash .browse li a {
  display: block;
  position: relative;
  padding: 0.7em 0 0.7em 1.3em;
  background: none;
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: -0.005em;
  font-size: 1.1em;
  line-height: 1.3;
}

#outer #main .splash .browse li a:before {
  color: #f2684a;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.55em;
  line-height: 1.4;
  white-space: nowrap;
  position: absolute;
  left: 0;
  top: 50%;
  margin-top: -0.7em;
}

#outer #main .splash .browse li a:before {
  content: "\25CF";
  font-size: 0.8em;
  color: #181825;
}

#outer #main .splash .browse li a:hover,
#outer #main .splash .browse li a:focus {
  color: #f2684a;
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
  padding: 0.4em 1.6em;
  background: #fcfdf7;
  border: 2px solid #181825;
  border-radius: 20px;
  box-shadow: 5px 5px 0 #181825;
  box-sizing: border-box;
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
  border-bottom: 1px solid rgba(24, 24, 37, 0.14);
  color: #5c5e6b;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.95em;
  line-height: 1.5;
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
  border-bottom: 1px solid rgba(24, 24, 37, 0.14);
}

#outer #main.subscriptions-index dl.subscription.index dt:last-of-type,
#outer #main.subscriptions-index dl.subscription.index dd:last-of-type {
  border-bottom: none;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #181825;
  font-family: Charter, "Iowan Old Style", "Palatino Linotype", Georgia, serif;
  font-size: 1.15em;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #1874d2;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.9em;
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
  font-size: 0.66em;
  white-space: nowrap;
}

#outer #main.works-navigate h2.heading {
  margin: 0.8em 0 0;
  padding-bottom: 0.4em;
}

#outer #main.works-navigate ol.chapter.index {
  margin: 1.2em 0 0;
  padding: 0.4em 1.6em;
  list-style: none;
  background: #fcfdf7;
  border: 2px solid #181825;
  border-radius: 20px;
  box-shadow: 5px 5px 0 #181825;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block;
  margin: 0;
  padding: 0.9em 0;
  background: transparent;
  border-bottom: 1px solid rgba(24, 24, 37, 0.14);
}

#outer #main.works-navigate ol.chapter.index li:last-child {
  border-bottom: none;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #181825;
  font-family: Charter, "Iowan Old Style", "Palatino Linotype", Georgia, serif;
  font-size: 1.1em;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #f2684a;
}

#outer #main.works-navigate .datetime {
  margin-left: 0.8em;
  color: #5c5e6b;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.66em;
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
  color: #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: -0.005em;
  font-size: 1.2em;
  text-align: left;
}

th,
thead td {
  background: transparent;
  color: #f2684a;
  border-bottom: 3px solid #181825;
  font-family: Futura, "Futura PT", "Century Gothic", "Avenir Next", "Trebuchet MS", sans-serif;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  font-size: 0.72em;
  text-align: left;
  padding: 0.6em 0.8em;
}

td {
  background: transparent;
  border-bottom: 1px solid rgba(24, 24, 37, 0.14);
  color: #181825;
  padding: 0.6em 0.8em;
}

#workskin .userstuff table,
#workskin .userstuff td,
#workskin .userstuff th {
  background: transparent;
  color: #181825;
  border-color: rgba(24, 24, 37, 0.14);
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp {
  background: #f1f2e7;
  color: #181825;
  border: 1px solid rgba(24, 24, 37, 0.14);
  border-radius: 6px;
  padding: 0.15em 0.4em;
  font-family: ui-monospace, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace;
  font-size: 0.9em;
}

#workskin .userstuff pre {
  padding: 1em 1.2em;
  overflow-x: auto;
}

#workskin .userstuff pre code {
  padding: 0;
  border: none;
  background: transparent;
}

#outer .notice,
#outer #main .notice,
#outer #main p.notice,
#outer #main div.notice,
#outer #main ul.notice,
#outer #main dd.notice,
#outer #main .flash.notice,
#outer #main .comment_notice,
#outer #main .kudos_notice {
  margin: 1em 0;
  padding: 0.8em 1.1em;
  background: #dcebfb !important;
  background-image: none !important;
  border: none !important;
  border-left: 4px solid #1874d2 !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  color: #0f2f55 !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  text-shadow: none !important;
}

#outer #main .notice p,
#outer #main .notice li {
  background: transparent !important;
  color: #0f2f55 !important;
}

#outer #main .notice a {
  color: #0f2f55 !important;
  text-decoration: underline;
}

#outer .caution,
#outer #main .caution,
#outer #main .flash.caution,
#outer #main .caution.notice {
  background: #fdf1d6 !important;
  background-image: none !important;
  border: none !important;
  border-left: 4px solid #f5b83d !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  color: #5a3b00 !important;
}

#outer #main .caution p {
  color: #5a3b00 !important;
}

#outer .error,
#outer #main .error,
#outer #main div.error,
#outer #main .flash.error,
#outer #main .flash.alert,
#outer #main .comment_error,
#outer #main .kudos_error {
  margin: 1em 0;
  padding: 0.8em 1.1em;
  background: #fde2da !important;
  background-image: none !important;
  border: none !important;
  border-left: 4px solid #f2684a !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  color: #7a2413 !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
}

#outer #main .error h4,
#outer #main .error li,
#outer #main .error p {
  color: #7a2413 !important;
  background: transparent !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
}

#outer #main .error h4 {
  margin: 0 0 0.3em;
  font-weight: bold;
}

#outer #main .flash:empty {
  display: none;
}

#outer #main p.muted.notice {
  display: none !important;
}

#modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content {
  background: #fcfdf7 !important;
  color: #181825 !important;
  border: 2px solid #181825 !important;
  border-radius: 20px !important;
  box-shadow: 0 24px 70px rgba(0, 0, 0, 0.55) !important;
}

#modal .content,
#modal .userstuff {
  color: #181825;
}

#outer #tos_prompt a,
#modal a {
  color: #1874d2 !important;
  text-decoration: underline;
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
  border: 1px solid #181825;
  border-radius: 50%;
  color: #f2684a;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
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
}

#outer .symbol.question a img,
#outer span.question img {
  filter: brightness(0);
}

#outer img[src*="lockblue"],
#outer img[src*="lockred"] {
  display: inline-block;
  box-sizing: content-box;
  width: 0;
  height: 0;
  margin: 0 0 0 0.35em;
  padding: 0.5em 0.42em;
  border: none;
  border-radius: 0 0 0.16em 0.16em;
  box-shadow: none;
  filter: none;
  font-size: 18px;
  vertical-align: -0.1em;
  background-color: transparent;
  background-image: linear-gradient(#f1f2e7, #f1f2e7),
    radial-gradient(circle, #f1f2e7 0.075em, rgba(241, 242, 231, 0) 0.09em),
    linear-gradient(#1874d2, #1874d2),
    linear-gradient(90deg, rgba(24, 24, 37, 0) 0.15em, #181825 0.15em, #181825 0.26em, rgba(24, 24, 37, 0) 0.26em, rgba(24, 24, 37, 0) 0.58em, #181825 0.58em, #181825 0.69em, rgba(24, 24, 37, 0) 0.69em),
    radial-gradient(circle at 50% 100%, rgba(24, 24, 37, 0) 0.155em, #181825 0.165em, #181825 0.265em, rgba(24, 24, 37, 0) 0.275em);
  background-size: 0.08em 0.2em, 0.24em 0.24em, 100% 0.58em, 100% 0.16em, 100% 0.3em;
  background-position: 50% 0.64em, 50% 0.5em, 0 100%, 0 0.29em, 0 0;
  background-repeat: no-repeat;
}

#outer img[src*="lockred"] {
  background-image: linear-gradient(#181825, #181825),
    radial-gradient(circle, #181825 0.075em, rgba(24, 24, 37, 0) 0.09em),
    linear-gradient(#f2684a, #f2684a),
    linear-gradient(90deg, rgba(24, 24, 37, 0) 0.15em, #181825 0.15em, #181825 0.26em, rgba(24, 24, 37, 0) 0.26em, rgba(24, 24, 37, 0) 0.58em, #181825 0.58em, #181825 0.69em, rgba(24, 24, 37, 0) 0.69em),
    radial-gradient(circle at 50% 100%, rgba(24, 24, 37, 0) 0.155em, #181825 0.165em, #181825 0.265em, rgba(24, 24, 37, 0) 0.275em);
}

#outer #main li.blurb img[src*="lockblue"],
#outer #main li.blurb img[src*="lockred"] {
  font-size: 17px;
  background-image: linear-gradient(#f1f2e7, #f1f2e7),
    radial-gradient(circle, #f1f2e7 0.075em, rgba(241, 242, 231, 0) 0.09em),
    radial-gradient(ellipse 0.95em 0.2em at 100% 100%, #e7ebd2 98%, rgba(231, 235, 210, 0) 100%),
    linear-gradient(#1874d2, #1874d2),
    linear-gradient(90deg, rgba(231, 235, 210, 0) 0.15em, #e7ebd2 0.15em, #e7ebd2 0.26em, rgba(231, 235, 210, 0) 0.26em, rgba(231, 235, 210, 0) 0.58em, #e7ebd2 0.58em, #e7ebd2 0.69em, rgba(231, 235, 210, 0) 0.69em),
    radial-gradient(circle at 50% 100%, rgba(231, 235, 210, 0) 0.155em, #e7ebd2 0.165em, #e7ebd2 0.265em, rgba(231, 235, 210, 0) 0.275em);
  background-size: 0.08em 0.16em, 0.24em 0.24em, 100% 0.58em, 100% 0.58em, 100% 0.16em, 100% 0.3em;
  background-position: 50% 0.62em, 50% 0.48em, 0 100%, 0 100%, 0 0.29em, 0 0;
}

#outer #main li.blurb img[src*="lockred"] {
  background-image: linear-gradient(#181825, #181825),
    radial-gradient(circle, #181825 0.075em, rgba(24, 24, 37, 0) 0.09em),
    radial-gradient(ellipse 0.95em 0.2em at 100% 100%, #e7ebd2 98%, rgba(231, 235, 210, 0) 100%),
    linear-gradient(#f2684a, #f2684a),
    linear-gradient(90deg, rgba(231, 235, 210, 0) 0.15em, #e7ebd2 0.15em, #e7ebd2 0.26em, rgba(231, 235, 210, 0) 0.26em, rgba(231, 235, 210, 0) 0.58em, #e7ebd2 0.58em, #e7ebd2 0.69em, rgba(231, 235, 210, 0) 0.69em),
    radial-gradient(circle at 50% 100%, rgba(231, 235, 210, 0) 0.155em, #e7ebd2 0.165em, #e7ebd2 0.265em, rgba(231, 235, 210, 0) 0.275em);
}

#workskin .preface h2.title img[src*="lockblue"],
#workskin .preface h2.title img[src*="lockred"] {
  font-size: 0.6em;
  margin: 0 0.3em 0 0;
  vertical-align: 0;
}

#outer #main .skins .icon,
#outer #main li.skin .icon,
#outer #main .skins p.icon {
  display: none !important;
}

#outer #main form dd.icon,
#outer #main form p.icon {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main form dd.icon img,
#outer #main form p.icon img {
  border-radius: 12px;
  box-shadow: 0 0 0 3px #181825;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar {
  background: #fcfdf7 !important;
  background-image: none !important;
  border-color: rgba(24, 24, 37, 0.14) !important;
  box-shadow: none !important;
}

#outer .mce-btn button,
#outer .mce-menubtn button {
  color: #181825 !important;
  background: transparent !important;
  border: none !important;
}

#outer .mce-ico {
  filter: brightness(0) !important;
}

#footer .menu li form.button_to,
#footer ul li form.button_to,
#footer li form.button_to {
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

#footer li {
  background: transparent;
  border: none;
}

#footer .module li,
#footer ul.menu li {
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.88em;
  line-height: 1.5;
}

#footer .module li a,
#footer .module li button,
#footer .module li input[type="submit"],
#footer ul.menu li a {
  font-size: 1em;
}

#outer #main #inbox-form ol.comment.index {
  margin-top: 0.4em;
}

#outer #main li.comment h4.byline .posted,
#outer #main li.comment h4.heading .posted.datetime {
  margin-left: 0.8em;
}

#outer #main .dynamic form,
#outer #main .toggled form {
  color: #181825;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  line-height: 1.4;
}

#outer #main form p.note {
  padding-left: 0;
  color: #5c5e6b;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.9em;
}

#header .heading a {
  text-shadow: none;
}

#header .heading a span {
  display: block;
  background-color: transparent;
  background-image: linear-gradient(#181825, #181825),
    radial-gradient(ellipse 3.2em 0.9em at 50% 1.3em, #f1f2e7 0, #f1f2e7 99.3%, #181825 100%),
    linear-gradient(#f1f2e7, #f1f2e7);
  background-size: 100% 0.95em, 7em 0.95em, 100% 100%;
  background-position: 0 0, 50% 0.95em, 0 0;
  background-repeat: no-repeat;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  text-shadow: none;
  filter: drop-shadow(4px 4px 0 #0d4c91);
}

#header .heading a:hover {
  text-shadow: none;
}

#header .heading a:hover span {
  filter: drop-shadow(5px 5px 0 #f2684a);
}

#header .heading a:after {
  -webkit-text-fill-color: #f1f2e7;
  text-shadow: 2px 2px 0 #0d4c91;
}

#header .heading a:hover:after {
  text-shadow: 2px 2px 0 #f2684a;
}

#main h2.heading {
  background: linear-gradient(180deg, #181825 0%, #181825 70%, #1874d2 70%, #1874d2 100%);
  background-size: 100% 1.15em;
  background-repeat: repeat-y;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

#main h2.heading a {
  -webkit-text-fill-color: #181825;
}

#outer #main .blurb h4.heading a:hover,
#outer #main .blurb h5.fandoms a:hover,
#outer #main dl.work.meta dd a:hover,
#outer #main .userstuff a:hover,
#outer #main .listbox .index a:hover,
#outer #main .preface a:hover {
  text-decoration-line: underline;
  text-decoration-style: wavy;
  text-decoration-color: currentColor;
  text-decoration-thickness: 1.5px;
  text-underline-offset: 6px;
  border-bottom-color: transparent;
  background-image: none;
}

#outer #chapters .userstuff.module,
#outer #chapters > .userstuff {
  position: relative;
  padding-bottom: 124px;
  background-image: radial-gradient(closest-side, rgba(255, 255, 255, 0.97) 0, rgba(255, 255, 255, 0.97) 70%, rgba(255, 255, 255, 0) 100%), conic-gradient(from 180deg at 50% -29.8px, #181825 0deg 6.71deg, rgba(24, 24, 37, 0) 7.31deg 352.69deg, #181825 353.29deg), radial-gradient(closest-side, rgba(24, 116, 210, 0) 74%, rgba(24, 116, 210, 0.9) 78.0%, rgba(24, 116, 210, 0.9) 92.0%, rgba(24, 116, 210, 0) 96%), radial-gradient(closest-side, rgba(24, 116, 210, 0) 80%, rgba(24, 116, 210, 0.55) 83.0%, rgba(24, 116, 210, 0.55) 91.0%, rgba(24, 116, 210, 0) 94%), radial-gradient(closest-side, rgba(24, 116, 210, 0) 84%, rgba(24, 116, 210, 0.32) 86.5%, rgba(24, 116, 210, 0.32) 91.5%, rgba(24, 116, 210, 0) 94%), radial-gradient(closest-side, rgba(24, 116, 210, 0) 86%, rgba(24, 116, 210, 0.16) 88.0%, rgba(24, 116, 210, 0.16) 92.0%, rgba(24, 116, 210, 0) 94%);
  background-size: 22px 7px, 15px 34px, 34px 9px, 82px 14px, 150px 22px, 236px 32px;
  background-position: center bottom 28px, center bottom 32px, center bottom 27px, center bottom 24px, center bottom 19px, center bottom 13px;
  background-repeat: no-repeat, no-repeat, no-repeat, no-repeat, no-repeat, no-repeat;
}

#outer #chapters .userstuff.module:before,
#outer #chapters > .userstuff:before,
#outer #chapters .userstuff.module:after,
#outer #chapters > .userstuff:after {
  content: "";
  display: block;
  visibility: visible;
  position: absolute;
  left: 50%;
  bottom: 63px;
  width: 78px;
  height: 30px;
  background-color: transparent;
}

#outer #chapters .userstuff.module:after,
#outer #chapters > .userstuff:after {
  margin-left: -3px;
  border-top-left-radius: 100% 100%;
  border-bottom-right-radius: 100% 100%;
  transform-origin: 0 100%;
  transform: rotate(-13deg);
  background-image: radial-gradient(ellipse 70.0% 22.9% at 40.0% 7.1%, #fcfdf7 0, #fcfdf7 98%, #181825 100%);
}

#outer #chapters .userstuff.module:before,
#outer #chapters > .userstuff:before {
  margin-left: -75px;
  border-top-right-radius: 100% 100%;
  border-bottom-left-radius: 100% 100%;
  transform-origin: 100% 100%;
  transform: rotate(13deg);
  background-image: radial-gradient(ellipse 70.0% 22.9% at 60.0% 7.1%, #fcfdf7 0, #fcfdf7 98%, #181825 100%);
}

#outer #main li.comment.unread {
  z-index: 0;
  overflow: hidden;
}

#outer #main li.comment.unread:before {
  content: "";
  position: absolute;
  z-index: -1;
  top: 1.3em;
  left: 1.5em;
  width: 124px;
  height: 124px;
  margin: -36px 0 0 -36px;
  background: radial-gradient(circle closest-side, rgba(242, 104, 74, 0) 33px, rgba(242, 104, 74, 0.7) 34px, rgba(242, 104, 74, 0.7) 35.5px, rgba(242, 104, 74, 0) 36.5px),
    radial-gradient(circle closest-side, rgba(242, 104, 74, 0) 41px, rgba(242, 104, 74, 0.45) 42px, rgba(242, 104, 74, 0.45) 43.5px, rgba(242, 104, 74, 0) 44.5px),
    radial-gradient(circle closest-side, rgba(242, 104, 74, 0) 49px, rgba(242, 104, 74, 0.22) 50px, rgba(242, 104, 74, 0.22) 51.5px, rgba(242, 104, 74, 0) 52.5px);
  transition: transform 0.7s ease, opacity 0.7s ease;
}

#outer #main li.comment.unread:hover:before {
  transform: scale(1.35);
  opacity: 0;
}

#footer {
  padding-top: 196px;
}

#footer ul.navigation:before {
  content: "";
  position: absolute;
  top: 64px;
  left: 50%;
  box-sizing: border-box;
  width: 112px;
  height: 112px;
  margin: 0 0 0 -56px;
  padding: 9px;
  border-radius: 50%;
  background-color: #e7ebd2;
  background-image: linear-gradient(135deg, rgba(255, 255, 255, 0.35) 0%, rgba(255, 255, 255, 0) 38%),

    url(https://i.pinimg.com/originals/5d/b6/8c/5db68cc680114bab1b25ca621db26dca.gif),
    radial-gradient(circle 56px at 50% 50%, rgba(0, 0, 0, 0) 46px, #181825 47px, #181825 48.5px, rgba(0, 0, 0, 0) 49.5px),
    radial-gradient(circle 2.5px at 56.0px 4.5px, #181825 80%, rgba(24, 24, 37, 0) 100%),
    radial-gradient(circle 2.5px at 92.4px 19.6px, #181825 80%, rgba(24, 24, 37, 0) 100%),
    radial-gradient(circle 2.5px at 107.5px 56.0px, #181825 80%, rgba(24, 24, 37, 0) 100%),
    radial-gradient(circle 2.5px at 92.4px 92.4px, #181825 80%, rgba(24, 24, 37, 0) 100%),
    radial-gradient(circle 2.5px at 56.0px 107.5px, #181825 80%, rgba(24, 24, 37, 0) 100%),
    radial-gradient(circle 2.5px at 19.6px 92.4px, #181825 80%, rgba(24, 24, 37, 0) 100%),
    radial-gradient(circle 2.5px at 4.5px 56.0px, #181825 80%, rgba(24, 24, 37, 0) 100%),
    radial-gradient(circle 2.5px at 19.6px 19.6px, #181825 80%, rgba(24, 24, 37, 0) 100%);
  background-repeat: no-repeat;
  background-size: 100% 100%, 118% 118%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 100%;
  background-position: 0 0, 50% 42%, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0, 0 0;
  background-origin: content-box, content-box, border-box, border-box, border-box, border-box, border-box, border-box, border-box, border-box, border-box;
  background-clip: content-box, content-box, border-box, border-box, border-box, border-box, border-box, border-box, border-box, border-box, border-box;
  box-shadow: 0 0 0 3px #e7ebd2, 6px 6px 0 3px #1874d2;
}