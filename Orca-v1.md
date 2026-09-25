```css

html {
  background: #02060f;
}

body {
  background: #02060f;
  color: #dfe6e1;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif;
}

#outer,
#outer.wrapper {
  background: linear-gradient(180deg, #1874d2 0px, #1874d2 330px, #1669c4 390px, #115aad 470px, #0c4889 600px, #093a70 800px, #072b55 1100px, #051e3e 1500px, #03132a 2100px, #020b1a 2900px, #02060f 3800px) no-repeat, #02060f !important;
  background-size: 100% 3800px !important;
  color: #dfe6e1;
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
  color: #9dd1ff;
  text-decoration: none;
}

a:hover,
a:focus {
  color: #f3f7dc;
  text-shadow: 0 0 14px rgba(157, 209, 255, 0.55);
}

h1,
h2,
h3,
h4,
h5,
h6,
.heading {
  color: #f3f7dc;
}

#header {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 0;
  padding: 0 0 1.6em;
  background: transparent;
}

#header:before {
  content: "";
  order: 1;
  display: block;
  width: 72vw;
  height: 72vw;
  max-width: 300px;
  max-height: 300px;
  margin: 0 auto -0.4em;
  background: url(https://i.pinimg.com/originals/44/6c/30/446c307d821a00681ed32beb84f54c31.gif) no-repeat 50% 50%;
  background-size: contain;
}

#header:after {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  z-index: 1;
  background: linear-gradient(180deg, rgba(243, 247, 220, 0.38) 0px, rgba(243, 247, 220, 0.10) 5px, rgba(243, 247, 220, 0) 22px),
    radial-gradient(ellipse 70% 42% at 50% -8%, rgba(255, 255, 255, 0.30), rgba(255, 255, 255, 0) 70%),
    radial-gradient(ellipse 3.2% 95% at 16% 0%, rgba(255, 255, 255, 0.13), rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 1.6% 80% at 27% 0%, rgba(255, 255, 255, 0.10), rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 4.5% 110% at 39% 0%, rgba(255, 255, 255, 0.10), rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 2.2% 95% at 57% 0%, rgba(255, 255, 255, 0.12), rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 5% 120% at 70% 0%, rgba(255, 255, 255, 0.09), rgba(255, 255, 255, 0) 100%),
    radial-gradient(ellipse 1.8% 85% at 84% 0%, rgba(255, 255, 255, 0.12), rgba(255, 255, 255, 0) 100%),
    radial-gradient(circle 3px at 21% 62%, rgba(243, 247, 220, 0.55), rgba(243, 247, 220, 0) 100%),
    radial-gradient(circle 2px at 23% 55%, rgba(243, 247, 220, 0.5), rgba(243, 247, 220, 0) 100%),
    radial-gradient(circle 4px at 79% 48%, rgba(243, 247, 220, 0.45), rgba(243, 247, 220, 0) 100%),
    radial-gradient(circle 2px at 81% 40%, rgba(243, 247, 220, 0.5), rgba(243, 247, 220, 0) 100%),
    radial-gradient(circle 2px at 77% 33%, rgba(243, 247, 220, 0.4), rgba(243, 247, 220, 0) 100%);
  background-repeat: no-repeat;
}

#header .logo,
#header img.logo {
  display: none;
}

#header .heading {
  order: 2;
  position: relative;
  z-index: 2;
  float: none;
  margin: 0;
  padding: 0 1em;
  text-align: center;
}

#header .heading a {
  display: block;
  color: #f3f7dc;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-size: 2.55em;
  font-weight: normal;
  line-height: 1.15;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  text-shadow: 0 2px 22px rgba(3, 26, 64, 0.55);
}

#header .heading a:after {
  content: "a pod of stories · sixty fathoms deep";
  display: block;
  margin-top: 0.75em;
  color: rgba(231, 235, 210, 0.78);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.24em;
  letter-spacing: 0.55em;
  text-transform: uppercase;
  text-shadow: none;
}

#header .heading a:hover {
  color: #ffffff;
  text-shadow: 0 0 28px rgba(243, 247, 220, 0.55);
}

#header #greeting,
#header #login {
  order: 0;
  align-self: flex-end;
  position: relative;
  z-index: 4;
  float: none;
  margin: 0;
  padding: 0.75em 1.1em 0 0;
}

#header .user {
  padding: 0;
}

#header .user a,
#header #greeting a,
#header #login a {
  color: rgba(243, 247, 220, 0.9);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.72em;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  padding: 0.3em 0.7em;
}

#header #greeting .user > li > a:hover,
#header #greeting .dropdown:hover > a,
#header #greeting .open > a,
#header #login .open > a,
#header #login a:hover,
#header #login a:focus {
  background: rgba(2, 12, 30, 0.28) !important;
  color: #ffffff !important;
  border-radius: 999px !important;
}

#greeting p.icon {
  padding: 0.1em 0 0 0.3em;
}

#greeting img.icon {
  width: 1.9em;
  height: 1.9em;
  border-radius: 50%;
  box-shadow: 0 0 0 2px rgba(243, 247, 220, 0.85), 0 0 0 5px rgba(243, 247, 220, 0.18);
}

#header #greeting {
  display: flex;
  flex-direction: row;
  align-items: center;
}

#header #greeting ul.user {
  order: 2;
  float: none;
}

#header #greeting p.icon {
  order: 1;
  float: none;
  margin: 0 0.45em 0 0;
  padding: 0;
  line-height: 0;
}

#header #greeting p.icon a,
#header #greeting img.icon {
  display: block;
}

#header > nav:last-of-type {
  order: 3;
  position: relative;
  z-index: 5;
  width: 100%;
}

#header .primary {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  float: none;
  width: auto;
  max-width: 58em;
  margin: 1.3em auto 0;
  padding: 0.25em 0.5em;
  background: transparent;
  box-shadow: none;
  border-top: 1px solid rgba(231, 235, 210, 0.32);
  border-bottom: 1px solid rgba(231, 235, 210, 0.32);
}

#header .primary > li,
#header .primary > li:first-of-type {
  float: none;
  margin: 0;
}

#header .primary > li.dropdown + li.dropdown:before {
  content: "◦";
  color: rgba(231, 235, 210, 0.5);
  padding: 0 0.15em;
}

#header .primary a,
#header .primary .dropdown > a {
  display: inline-block;
  color: #f3f7dc;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.78em;
  font-weight: 500;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  padding: 0.75em 1em;
}

#header .primary .dropdown:hover > a,
#header .primary .open > a,
#header .primary a:hover,
#header .primary a:focus {
  background: transparent;
  color: #ffffff;
  text-shadow: 0 0 16px rgba(243, 247, 220, 0.8);
}

#header .search {
  float: none;
  margin: 0.25em 0 0.25em 0.6em;
}

#header #search .text,
#header #site_search {
  width: 11em;
  margin: 0;
  padding: 0.4em 1em;
  background: rgba(2, 14, 34, 0.32);
  border: 1px solid rgba(231, 235, 210, 0.4);
  border-radius: 999px;
  box-shadow: none;
  color: #f3f7dc;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.85em;
}

#header #search .text:focus {
  outline: none;
  border-color: #f3f7dc;
  background: rgba(2, 14, 34, 0.5);
  color: #ffffff;
}

#header #search .button {
  margin-left: 0.4em;
  padding: 0.45em 1.1em;
  background: #f3f7dc;
  background-image: none;
  border: none;
  border-radius: 999px;
  box-shadow: none;
  color: #0b3f7c;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.72em;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#header #search .button:hover {
  background: #ffffff;
  color: #062a55;
}

#header .search .tip {
  display: none;
}

#header .menu,
#header .dropdown .menu,
#header #greeting .menu {
  background: rgba(3, 18, 42, 0.97);
  background-image: none;
  border: 1px solid rgba(157, 209, 255, 0.28);
  border-radius: 16px;
  box-shadow: 0 22px 48px rgba(0, 0, 0, 0.55);
  padding: 0.5em 0;
  text-align: left;
}

#header .menu li {
  border: none;
  margin: 0 0.4em;
}

#header .dropdown .menu a,
#header .primary .menu a {
  display: block;
  color: #e7ebd2;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.86em;
  letter-spacing: 0.04em;
  text-transform: none;
  padding: 0.6em 0.9em;
  border-radius: 10px;
}

#header .dropdown .menu a:hover,
#header .dropdown .menu a:focus {
  background: rgba(24, 116, 210, 0.45);
  color: #ffffff;
  text-shadow: none;
}

#main {
  max-width: 62em;
  margin: 0 auto;
  padding: 1em 4vw 5em;
}

#main h2.heading {
  display: block;
  margin: 1.2em 0 0.3em;
  color: #f3f7dc;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-size: 2.1em;
  font-weight: normal;
  letter-spacing: 0.02em;
  line-height: 1.25;
  text-align: center;
}

#main h2.heading a.tag,
#main h2.heading a {
  color: #9dd1ff;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-size: 1em;
  font-style: italic;
  letter-spacing: 0.01em;
  text-transform: none;
  border: none;
}

#main h2.heading:after,
#outer .userstuff hr:after {
  content: "";
  display: block;
  width: 220px;
  height: 23px;
  margin: 0.5em auto 0.85em;
  background: radial-gradient(ellipse 15px 1.4px at 50% 50%, #ffffff 0, rgba(243, 247, 220, 0.9) 30%, rgba(243, 247, 220, 0) 100%),
    radial-gradient(ellipse 1.4px 11px at 50% 50%, #ffffff 0, rgba(243, 247, 220, 0.9) 30%, rgba(243, 247, 220, 0) 100%),
    radial-gradient(circle 7px at 50% 50%, rgba(255, 255, 255, 0.75) 0, rgba(243, 247, 220, 0.25) 45%, rgba(243, 247, 220, 0) 100%),
    radial-gradient(ellipse 60px 5px at 50% 50%, rgba(157, 209, 255, 0.35), rgba(157, 209, 255, 0) 100%),
    linear-gradient(90deg, rgba(231, 235, 210, 0), rgba(231, 235, 210, 0.55) 30%, rgba(231, 235, 210, 0.55) 70%, rgba(231, 235, 210, 0));
  background-repeat: no-repeat;
  background-size: 100% 100%, 100% 100%, 100% 100%, 100% 100%, 100% 1px;
  background-position: 0 0, 0 0, 0 0, 0 0, 0 11px;
}

#main > p,
#main .index + p,
p.muted.notice {
  color: #b8c7d2;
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
  background: rgba(3, 20, 46, 0.42);
  background-image: none;
  border: 1px solid rgba(231, 235, 210, 0.42);
  border-radius: 999px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.10);
  color: #f3f7dc;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.74em;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  text-shadow: none;
  padding: 0.62em 1.35em;
  margin: 0.2em 0.1em;
  transition: background-color 0.25s ease, color 0.25s ease, box-shadow 0.25s ease;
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
  background: #f3f7dc;
  border-color: #f3f7dc;
  color: #06284f;
  box-shadow: 0 0 22px rgba(243, 247, 220, 0.35);
  text-shadow: none;
}

#outer #main .actions span.current,
#outer #main .actions .current {
  background: rgba(24, 116, 210, 0.55);
  border-color: rgba(157, 209, 255, 0.7);
  color: #ffffff;
}

#outer #main #kudo_submit {
  background: #1874d2;
  border-color: #9dd1ff;
  color: #ffffff;
  box-shadow: 0 0 0 4px rgba(24, 116, 210, 0.22), inset 0 1px 0 rgba(255, 255, 255, 0.25);
}

#outer #main #kudo_submit:hover {
  background: #f3f7dc;
  color: #06284f;
}

#outer #main ol.pagination {
  margin: 1.4em auto;
  text-align: center;
}

#outer #main ol.pagination li {
  display: inline-block;
  margin: 0.2em 0.12em;
  padding: 0;
}

#outer #main ol.pagination a,
#outer #main ol.pagination a:link,
#outer #main ol.pagination a:visited,
#outer #main ol.pagination .current,
#outer #main ol.pagination span.disabled,
#outer #main ol.pagination .gap {
  display: inline-block;
  min-width: 2.5em;
  height: auto;
  line-height: 2.5em;
  padding: 0 0.3em;
  box-sizing: border-box;
  border: 1px solid rgba(231, 235, 210, 0.3);
  border-radius: 999px;
  background: rgba(3, 20, 46, 0.35);
  background-image: none;
  box-shadow: none;
  color: #e7ebd2;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.8em;
  text-align: center;
}

#outer #main ol.pagination li.previous a,
#outer #main ol.pagination li.next a,
#outer #main ol.pagination li.previous a:link,
#outer #main ol.pagination li.next a:link,
#outer #main ol.pagination li.previous span,
#outer #main ol.pagination li.next span {
  padding: 0 1.2em;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  font-size: 0.7em;
  line-height: 2.85em;
}

#outer #main ol.pagination .current {
  background: #f3f7dc;
  border-color: #f3f7dc;
  color: #06284f;
  font-weight: 600;
  box-shadow: 0 0 18px rgba(243, 247, 220, 0.4);
}

#outer #main ol.pagination span.disabled,
#outer #main ol.pagination .gap {
  opacity: 0.4;
  border-style: dashed;
}

#outer #main ol.pagination .gap {
  border: none;
  background: transparent;
  min-width: 1.5em;
}

#outer #main ol.pagination a:hover {
  background: rgba(243, 247, 220, 0.14);
  border-color: #f3f7dc;
  color: #ffffff;
}

#outer #main ol.index {
  margin-top: 1.4em;
}

#outer #main li.blurb {
  display: flow-root;
  position: relative;
  margin: 0 0 1.9em;
  padding: 1.7em 2em 1.3em;
  background: linear-gradient(180deg, rgba(14, 52, 102, 0.62), rgba(3, 16, 38, 0.66));
  border: 1px solid rgba(157, 209, 255, 0.18);
  border-radius: 24px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.12), 0 26px 50px -24px rgba(0, 0, 0, 0.7);
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

#outer #main li.blurb:hover {
  border-color: rgba(157, 209, 255, 0.45);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.18), 0 26px 50px -24px rgba(0, 0, 0, 0.7), 0 0 34px rgba(24, 116, 210, 0.28);
}

#outer #main li.blurb:after {
  content: "";
  position: absolute;
  top: 16px;
  right: 18px;
  width: 26px;
  height: 36px;
  visibility: visible;
  background: radial-gradient(circle 5px at 8px 29px, rgba(157, 209, 255, 0) 58%, rgba(157, 209, 255, 0.6) 64%, rgba(157, 209, 255, 0) 80%),
    radial-gradient(circle 4px at 19px 16px, rgba(157, 209, 255, 0) 55%, rgba(157, 209, 255, 0.5) 62%, rgba(157, 209, 255, 0) 80%),
    radial-gradient(circle 3px at 10px 4px, rgba(157, 209, 255, 0) 50%, rgba(157, 209, 255, 0.45) 60%, rgba(157, 209, 255, 0) 82%);
  background-repeat: no-repeat;
}

#outer #main li.blurb .header {
  display: flex;
  flex-direction: column;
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
  width: auto;
  margin: 0 2.2em 0.9em 0;
  padding: 0;
  list-style: none;
}

#outer #main .blurb ul.required-tags li,
#outer #main .blurb ul.required-tags li a,
#outer #main .blurb ul.required-tags li span {
  position: static;
  display: inline;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0;
  background: none;
  border: none;
}

#outer #main .blurb ul.required-tags li {
  display: inline-block;
  margin: 0 1.2em 0.25em 0;
}

#outer #main .blurb ul.required-tags li span.text {
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 10.5px;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #b8cfe0;
}

#outer #main .blurb ul.required-tags li span.text:before {
  content: "●";
  margin-right: 0.55em;
  color: #9dd1ff;
  font-size: 0.9em;
}

#outer #main .blurb .required-tags .rating-explicit .text,
#outer #main .blurb .required-tags .warning-yes .text {
  color: #ffb3a7;
}

#outer #main .blurb .required-tags .rating-explicit .text:before,
#outer #main .blurb .required-tags .warning-yes .text:before {
  color: #ff8a7a;
}

#outer #main .blurb .required-tags .rating-mature .text:before,
#outer #main .blurb .required-tags .warning-choosenotto .text:before,
#outer #main .blurb .required-tags .complete-no .text:before {
  color: #f6c177;
}

#outer #main .blurb .required-tags .rating-general-audience .text:before,
#outer #main .blurb .required-tags .complete-yes .text:before {
  color: #7fe3d4;
}

#outer #main .blurb .required-tags .warning-no .text,
#outer #main .blurb .required-tags .category-none .text {
  color: rgba(184, 207, 224, 0.6);
}

#outer #main .blurb .required-tags .warning-no .text:before {
  color: rgba(184, 207, 224, 0.45);
}

#outer #main .blurb .required-tags .category .text:before {
  color: #e7ebd2;
}

#outer #main .blurb p.datetime {
  order: 5;
  position: static;
  margin: 0.45em 0 0;
  text-align: center;
  color: rgba(184, 207, 224, 0.62);
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 10px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main .blurb h4.heading {
  font-size: 0;
  text-align: center;
  line-height: 1.2;
}

#outer #main .blurb h4.heading a:first-of-type {
  display: inline-block;
  margin: 0.2em 0 0.3em;
  color: #f3f7dc;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-size: 30px;
  font-weight: normal;
  letter-spacing: 0.01em;
  line-height: 1.15;
  border: none;
}

#outer #main .blurb h4.heading a:first-of-type:hover {
  color: #ffffff;
  text-shadow: 0 0 24px rgba(157, 209, 255, 0.7);
}

#outer #main .blurb h4.heading a[rel="author"] {
  display: inline-block;
  color: #9dd1ff;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  border: none;
}

#outer #main .blurb h4.heading a:first-of-type + a[rel="author"]:before {
  content: "by ";
  display: inline;
  margin: 0 0.35em 0 0;
  color: rgba(231, 235, 210, 0.6);
  font-family: Didot, "Bodoni 72", Georgia, serif;
  font-size: 15px;
  font-style: italic;
  letter-spacing: 0.02em;
  text-transform: none;
}

#outer #main .blurb h4.heading a:first-of-type {
  display: block;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: "\00a0&\00a0";
  color: rgba(231, 235, 210, 0.6);
  letter-spacing: 0.1em;
}

#outer #main .blurb h5.fandoms {
  margin: 0.35em 0 0;
  text-align: center;
  font-size: 0;
}

#outer #main .blurb h5.fandoms a.tag {
  color: #7fe3d4;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif;
  font-size: 15px;
  font-style: italic;
  letter-spacing: 0.02em;
  border: none;
}

#outer #main .blurb ul.tags {
  margin: 1.3em 0 0.4em;
  padding: 0;
  line-height: 1.75;
}

#outer #main .blurb ul.tags li {
  padding: 0;
}

#outer #main .blurb ul.tags li:after {
  content: " · ";
  color: rgba(157, 209, 255, 0.4);
}

#outer #main .blurb ul.tags li:last-child:after {
  content: "";
}

#outer #main .blurb .tags a.tag {
  color: #b8cfe0;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.9em;
  border: none;
}

#outer #main .blurb .tags a.tag:hover {
  color: #ffffff;
}

#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong {
  color: #ffb3a7;
  font-weight: 600;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"],
#outer #main .blurb .tags li.warnings:first-child a.tag[href*="No"] {
  color: rgba(184, 207, 224, 0.55);
  font-weight: normal;
}

#outer #main .blurb .tags li.relationships a.tag {
  color: #f3f7dc;
  font-weight: 600;
}

#outer #main .blurb .tags li.freeforms a.tag {
  color: #9fb4c4;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif;
  font-style: italic;
  font-size: 0.95em;
}

#outer #main .blurb blockquote.summary {
  margin: 0.9em 0 0;
  padding: 0;
  border: none;
  color: #dfe6e1;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif;
  font-size: 1.02em;
  font-style: normal;
  line-height: 1.75;
}

#outer #main .blurb dl.stats {
  float: none;
  clear: both;
  margin: 1.1em 0 0;
  padding: 0.9em 0 0;
  border-top: 1px solid rgba(157, 209, 255, 0.16);
  text-align: center;
  line-height: 2;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  display: inline-block;
  float: none;
  margin: 0;
  padding: 0;
  border: none;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 10.5px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
}

#outer #main .blurb dl.stats dt {
  color: rgba(184, 207, 224, 0.62);
  margin-right: 0.45em;
}

#outer #main .blurb dl.stats dd {
  color: #f3f7dc;
  font-weight: 600;
  margin-right: 1.6em;
}

#outer #main .blurb dl.stats dd a {
  color: #f3f7dc;
  border: none;
}

#outer #main ul.work.navigation.actions {
  float: none;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  margin: 0.8em 0 1.2em;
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
  margin: 0 auto 1.4em;
  padding: 1.6em 2em 1.2em;
  background: linear-gradient(180deg, rgba(14, 52, 102, 0.55), rgba(4, 20, 44, 0.6));
  border: 1px solid rgba(157, 209, 255, 0.18);
  border-radius: 24px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.10);
  box-sizing: border-box;
}

#outer #main dl.work.meta > dt {
  grid-column: 1;
  float: none;
  clear: none;
  width: auto;
  margin: 0;
  padding: 0.3em 1.6em 0.55em 0;
  color: rgba(184, 207, 224, 0.7);
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.68em;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  text-align: right;
  line-height: 2.3;
}

#outer #main dl.work.meta > dd {
  grid-column: 2;
  float: none;
  clear: none;
  width: auto;
  margin: 0;
  padding: 0.2em 0 0.55em;
  color: #dfe6e1;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.92em;
  overflow-wrap: break-word;
}

#outer #main dl.work.meta dd ul,
#outer #main dl.work.meta dd li {
  display: inline;
  margin: 0;
  padding: 0;
}

#outer #main dl.work.meta a.tag {
  color: #9dd1ff;
  border: none;
}

#outer #main dl.work.meta dd.relationship a.tag {
  color: #f3f7dc;
  font-weight: 600;
}

#outer #main dl.work.meta dd.fandom a.tag {
  color: #7fe3d4;
}

#outer #main dl.work.meta dd.freeform a.tag {
  color: #9fb4c4;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif;
  font-style: italic;
}

#outer #main dl.work.meta dl.stats {
  display: block;
  margin: 0;
  padding: 0;
}

#outer #main dl.work.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dd {
  display: inline-block;
  float: none;
  margin: 0;
  padding: 0;
  font-size: 0.82em;
  letter-spacing: 0.08em;
}

#outer #main dl.work.meta dl.stats dt {
  color: rgba(184, 207, 224, 0.62);
  margin-right: 0.35em;
}

#outer #main dl.work.meta dl.stats dd {
  color: #f3f7dc;
  margin-right: 1.2em;
}

#workskin {
  max-width: 44rem;
  margin: 0 auto;
  padding: 0 0.5em 2em;
  font-size: 1.12em;
  background: transparent;
}

#workskin .preface {
  margin: 0;
  padding: 0;
  border: none;
  background: transparent;
}

#workskin .preface h2.title {
  margin: 1em 0 0.15em;
  color: #f3f7dc;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-size: 2.5em;
  font-weight: normal;
  line-height: 1.12;
  text-align: center;
  text-shadow: 0 0 30px rgba(24, 116, 210, 0.45);
}

#workskin .preface h3.byline {
  margin: 0.8em 0 1.6em;
  text-align: center;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.72em;
  letter-spacing: 0.3em;
  text-transform: uppercase;
}

#workskin .preface h3.byline a {
  color: #9dd1ff;
}

#workskin .chapter .preface {
  margin: 0;
}

#workskin .chapter h3.title {
  margin: 1.4em 0 0.8em;
  color: #e7ebd2;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-size: 1.55em;
  font-weight: normal;
  font-style: italic;
  text-align: center;
}

#workskin .chapter h3.title a {
  color: #9dd1ff;
  font-style: normal;
}

#outer #main .notes,
#outer #main .summary.module,
#outer #main #workskin .summary,
#outer #main .end.notes {
  margin: 1em 0;
  padding: 1.1em 1.5em 1.1em;
  background: rgba(3, 20, 46, 0.42);
  border: 1px solid rgba(157, 209, 255, 0.14);
  border-radius: 18px;
  box-shadow: none;
  color: #cfd9dd;
  font-size: 0.9em;
}

#outer #main .notes h3.heading,
#outer #main .summary h3.heading {
  margin: 0 0 0.4em;
  color: #7fe3d4;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.68em;
  font-weight: 600;
  letter-spacing: 0.3em;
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

#outer #main .notes p {
  color: #cfd9dd;
}

.userstuff {
  color: #e3e9e4;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif;
  line-height: 1.85;
}

#workskin .userstuff p {
  margin: 1.1em 0;
}

#workskin .userstuff.module > p:first-of-type:first-letter {
  float: left;
  margin: 0.07em 0.1em 0 0;
  color: #f3f7dc;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-size: 4.3em;
  line-height: 0.8;
  text-shadow: 0 0 24px rgba(24, 116, 210, 0.95);
}

#workskin .userstuff.module > p:first-of-type:first-line {
  font-variant: small-caps;
  letter-spacing: 0.06em;
}

.userstuff a {
  color: #9dd1ff;
  text-decoration: underline;
  text-decoration-color: rgba(157, 209, 255, 0.4);
}

.userstuff blockquote {
  margin: 1.4em 0;
  padding: 0.2em 1.4em;
  border-left: 1px solid rgba(157, 209, 255, 0.5);
  color: #cfd9dd;
  font-style: italic;
}

#outer .userstuff hr {
  height: 22px;
  margin: 2.6em auto;
  border: none;
  background: transparent;
  overflow: visible;
}

#outer .userstuff hr:after {
  margin: 0 auto;
}

#outer #main #feedback .actions,
#outer #main .feedback .actions {
  float: none;
  text-align: center;
  margin: 1.5em 0;
}

#outer #main #kudos p.kudos {
  margin: 1.5em 0;
  padding: 1.5em 1.9em 1.3em;
  background: rgba(3, 20, 46, 0.5);
  border: 1px solid rgba(157, 209, 255, 0.16);
  border-radius: 22px;
  color: #b8cfe0;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif;
  font-size: 0.95em;
  line-height: 1.9;
  text-align: center;
}

#outer #main #kudos p.kudos:before {
  content: "ripples from the pod";
  display: block;
  margin-bottom: 0.6em;
  color: #7fe3d4;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.66em;
  font-weight: 600;
  letter-spacing: 0.4em;
  text-transform: uppercase;
}

#outer #main #kudos a {
  color: #f3f7dc;
}

#outer #main .post.comment,
#outer #main #add_comment fieldset {
  background: transparent;
  border: none;
  box-shadow: none;
}

#outer #main #add_comment fieldset legend {
  color: #f3f7dc;
  font-family: Didot, "Bodoni 72", Georgia, serif;
  font-size: 1.3em;
}

#outer #main #add_comment h4.heading {
  color: #b8cfe0;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.85em;
}

#outer #main .footnote,
#outer #main .character_counter {
  color: rgba(184, 207, 224, 0.6);
}

#outer #main textarea,
#outer #main input[type="text"] {
  background: rgba(2, 12, 30, 0.55);
  border: 1px solid rgba(157, 209, 255, 0.28);
  border-radius: 16px;
  box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.35);
  color: #f3f7dc;
  padding: 0.8em 1em;
}

#outer #main textarea:focus {
  border-color: #9dd1ff;
  outline: none;
  box-shadow: inset 0 2px 10px rgba(0, 0, 0, 0.35), 0 0 0 4px rgba(24, 116, 210, 0.3);
}

#outer #main ol.thread,
#outer #main .thread li {
  background: transparent;
}

#outer #main li.comment {
  position: relative;
  margin: 1.2em 0;
  padding: 1.3em 1.6em 1em;
  background: rgba(3, 20, 46, 0.5);
  border: 1px solid rgba(157, 209, 255, 0.16);
  border-radius: 22px;
  box-shadow: none;
  overflow: hidden;
}

#outer #main li.comment h4.heading.byline {
  margin: 0 0 0.6em 70px;
  padding: 0;
  background: transparent;
  color: #f3f7dc;
  font-family: Didot, "Bodoni 72", Georgia, serif;
  font-size: 1.2em;
  font-weight: normal;
}

#outer #main li.comment h4.heading a {
  color: #f3f7dc;
}

#outer #main li.comment .posted.datetime {
  display: block;
  margin-top: 0.3em;
  color: rgba(184, 207, 224, 0.55);
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.55em;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main li.comment div.icon {
  position: absolute;
  top: 1.3em;
  left: 1.6em;
  float: none;
  width: 52px;
  height: 52px;
  margin: 0;
  border-radius: 50%;
  padding: 0;
  border: none;
  overflow: hidden;
  box-shadow: 0 0 0 2px rgba(231, 235, 210, 0.8), 0 0 0 6px rgba(24, 116, 210, 0.35);
}

#outer #main li.comment .icon img {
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
  font-style: normal;
  color: #e3e9e4;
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
  margin-top: 2em;
  padding: 5em 3em 3.5em;
  background: transparent;
  border: none;
  color: rgba(184, 207, 224, 0.6);
}

#footer:before {
  content: "— the abyssal zone · 4,000 m —";
  display: block;
  margin: 0 0 2.4em;
  color: rgba(127, 227, 212, 0.8);
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.72em;
  letter-spacing: 0.5em;
  text-align: center;
  text-transform: uppercase;
}

#footer:after {
  content: "";
  position: absolute;
  top: 1.2em;
  left: 50%;
  width: 3px;
  height: 3px;
  border-radius: 50%;
  background: rgba(127, 227, 212, 0.9);
  box-shadow: -310px 30px 2px rgba(127, 227, 212, 0.6), -220px -4px 1px rgba(157, 209, 255, 0.5), -140px 44px 2px rgba(127, 227, 212, 0.35), -60px 12px 1px rgba(157, 209, 255, 0.6), 80px 36px 2px rgba(127, 227, 212, 0.45), 170px 2px 1px rgba(157, 209, 255, 0.55), 260px 40px 2px rgba(127, 227, 212, 0.5), 340px 14px 1px rgba(157, 209, 255, 0.4), 420px 48px 2px rgba(127, 227, 212, 0.3), -420px 50px 2px rgba(157, 209, 255, 0.3);
}

#footer .heading {
  color: #7fe3d4;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.7em;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  border-bottom: 1px solid rgba(127, 227, 212, 0.18);
  padding-bottom: 0.5em;
}

#footer a,
#footer button {
  background: none;
  background-image: none;
  border: none;
  box-shadow: none;
  color: rgba(184, 207, 224, 0.7);
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.85em;
  padding: 0;
}

#footer a:hover,
#footer button:hover {
  color: #f3f7dc;
}

#outer a.tag,
#outer li.relationships a,
#outer #main .blurb .tags a.tag {
  background: none;
  border: none;
  text-decoration: none;
}

#outer a.tag:hover,
#outer li.relationships a:hover {
  background: none;
  color: #ffffff;
  text-shadow: 0 0 14px rgba(157, 209, 255, 0.7);
}

#outer #main .blurb .tags li.warnings a.tag[href*="No%20Archive%20Warnings"],
#outer #main dl.work.meta dd.warning a.tag[href*="No%20Archive%20Warnings"] {
  color: rgba(184, 207, 224, 0.55);
  font-weight: normal;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Choose"],
#outer #main dl.work.meta dd.warning a.tag[href*="Choose"] {
  color: #f6c177;
}

#outer #main dl.work.meta dd.warning a.tag {
  color: #ffb3a7;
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

#outer #main abbr {
  border: none;
  text-decoration: none;
}

#outer #main #kudos a,
#footer a,
#footer button {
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

#workskin .chapter h3.title a,
#workskin .preface a,
#outer #main li.comment h4.heading a {
  border: none;
}

#outer #main .blurb blockquote.summary,
#outer #main .blurb blockquote.summary p {
  text-align: left;
}

#outer #main li.comment .posted.datetime {
  margin-top: 0.5em;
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
  letter-spacing: 0.2em;
}

#outer #main li.blurb .header ul.required-tags {
  margin: 0 2.4em 0.9em 0;
}

#header .primary .dropdown .menu a,
#header .primary .dropdown:hover .menu a,
#header .primary .open .menu a,
#header #greeting .dropdown .menu a,
#header #greeting .dropdown:hover .menu a {
  color: #e7ebd2;
  background: transparent;
  text-shadow: none;
  transform: none;
}

#header .primary .dropdown:hover .menu a:hover,
#header .primary .dropdown .menu a:focus,
#header #greeting .dropdown:hover .menu a:hover,
#header #greeting .dropdown .menu a:focus {
  background: rgba(24, 116, 210, 0.45);
  color: #ffffff;
}

#header #greeting .menu a,
#header #login .menu a {
  display: block;
  font-family: "Avenir Next", Avenir, "Segoe UI", sans-serif;
  font-size: 0.86em;
  letter-spacing: 0.02em;
  text-transform: none;
  padding: 0.6em 0.9em;
}

#outer #main .blurb h4.heading a:first-of-type:visited {
  color: #b9c6cc;
}

html body,
body.javascript {
  background: #02060f !important;
}

h1,
h2,
h3 {
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-weight: normal;
  letter-spacing: 0.01em;
}

.wrapper {
  box-shadow: none;
}

#outer #inner {
  position: relative;
  z-index: 1;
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
  background: rgba(24, 116, 210, 0.25);
  border: 1px solid rgba(157, 209, 255, 0.18);
  border-left: 4px solid #9dd1ff;
  border-radius: 12px;
  box-shadow: none;
  color: #e8f1f7;
}

#outer #admin-banner.alert {
  border-left-color: #f6c177;
}

#outer #admin-banner.event {
  border-left-color: #7fe3d4;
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
  color: #e8f1f7;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.95em;
  line-height: 1.6;
}

#outer #admin-banner a {
  color: #e8f1f7;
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
  color: #e8f1f7;
  font-size: 1.1em;
  line-height: 2em;
  cursor: pointer;
}

#outer #admin-banner .showme.action:hover {
  background: rgba(24, 116, 210, 0.45);
  color: #ffffff;
}

#outer #header h2.collections {
  order: 4;
  flex: 1 1 100%;
  width: 100%;
  box-sizing: border-box;
  margin: 0.8em 0 0;
  padding: 0.5em 1em;
  background-color: #061a36 !important;
  border: none;
  border-radius: 0;
  color: #f3f7dc !important;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-weight: normal;
  letter-spacing: 0.01em;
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
  background: #061a36;
  background-image: none;
  border: 1px solid rgba(157, 209, 255, 0.18);
  border-radius: 20px;
  box-shadow: 0 18px 40px rgba(0, 0, 0, 0.35);
  color: #dfe6e1;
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
  color: #dfe6e1;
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
  background: rgba(2, 12, 30, 0.55);
  border: 1px solid rgba(157, 209, 255, 0.3);
  border-radius: 12px;
  box-shadow: none;
  color: #f3f7dc;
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
  color: #dfe6e1;
  padding: 0;
}

#header #small_login input[type="submit"] {
  width: auto;
  padding: 0.55em 1.3em;
  background: #9dd1ff;
  background-image: none;
  border: none;
  border-radius: 999px;
  box-shadow: none;
  color: #06284f;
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
  color: #9dd1ff;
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
  background: rgba(3, 20, 46, 0.45) !important;
  background-image: none !important;
  border: 1px solid rgba(157, 209, 255, 0.18) !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08) !important;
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
  border-top: 1px solid rgba(157, 209, 255, 0.16) !important;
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
  color: #dfe6e1;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.82em;
  letter-spacing: 0.06em;
  line-height: 1.4;
  padding: 0.45em 0.8em;
  margin: 0.1em 0;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus,
#dashboard a:hover,
#dashboard a:focus {
  background: rgba(24, 116, 210, 0.45);
  color: #ffffff;
  text-decoration: none;
  text-shadow: none;
}

#outer #dashboard .current,
#outer #dashboard span.current,
#dashboard .current,
#dashboard span.current {
  background: rgba(24, 116, 210, 0.55) !important;
  color: #ffffff !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #dashboard .secondary,
#dashboard .secondary {
  position: absolute;
  z-index: 60;
  min-width: 12em;
  padding: 0.4em !important;
  background: #061a36 !important;
  border: 1px solid rgba(157, 209, 255, 0.18) !important;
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

#outer #main .primary.header h2.heading:after {
  display: none;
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
  box-shadow: 0 0 0 2px rgba(231, 235, 210, 0.8), 0 0 0 6px rgba(24, 116, 210, 0.3);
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
  border-bottom: 1px solid rgba(157, 209, 255, 0.28) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #f3f7dc !important;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-weight: normal;
  letter-spacing: 0.01em;
  font-size: 1.45em;
  text-shadow: none;
}

#outer #main .listbox > .heading a,
#outer #main ul.media .listbox > .heading a {
  background: transparent !important;
  color: #f3f7dc !important;
  border: none;
}

#outer #main .listbox > .heading a:hover {
  color: #f3f7dc !important;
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
  color: rgba(184, 207, 224, 0.62);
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
  background: rgba(3, 20, 46, 0.5) !important;
  border: 1px solid rgba(157, 209, 255, 0.18) !important;
  border-radius: 20px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08) !important;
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
  color: rgba(184, 207, 224, 0.62);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-size: 0.66em;
}

.autocomplete .dropdown,
.autocomplete .dropdown ul,
.autocomplete div.dropdown ul {
  background: #061a36;
  border: 1px solid rgba(157, 209, 255, 0.18);
  border-radius: 12px;
  box-shadow: 0 16px 36px rgba(0, 0, 0, 0.35);
  color: #dfe6e1;
}

.autocomplete .dropdown ul li,
.autocomplete div.dropdown ul li {
  background: transparent;
  color: #dfe6e1;
  border: none;
}

.autocomplete .dropdown ul li.selected,
.autocomplete .dropdown ul li:hover,
.autocomplete div.dropdown li:hover {
  background: rgba(24, 116, 210, 0.45);
  color: #ffffff;
}

#outer #main ul.autocomplete,
#outer #main form ul.autocomplete {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  margin: 0;
  padding: 0.25em 0.35em;
  background: rgba(2, 12, 30, 0.55) !important;
  border: 1px solid rgba(157, 209, 255, 0.3) !important;
  border-radius: 12px;
  box-shadow: none !important;
}

#outer #main ul.autocomplete:focus-within {
  border-color: #9dd1ff !important;
  box-shadow: 0 0 0 3px rgba(24, 116, 210, 0.35) !important;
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
  background: rgba(24, 116, 210, 0.3) !important;
  border: 1px solid rgba(157, 209, 255, 0.35) !important;
  border-radius: 999px !important;
  color: #f3f7dc !important;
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
  color: #f3f7dc;
  box-shadow: none;
}

#outer #main li.added.tag .delete a:hover {
  background: #ff8a7a;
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
  background: rgba(2, 12, 30, 0.55);
  color: #f3f7dc;
  border: 1px solid rgba(157, 209, 255, 0.3);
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
  background: rgba(2, 12, 30, 0.55) !important;
  background-image: none !important;
  color: #f3f7dc !important;
  border-color: #9dd1ff !important;
  box-shadow: 0 0 0 3px rgba(24, 116, 210, 0.35) !important;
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
  background: rgba(2, 12, 30, 0.55) !important;
  background-image: none !important;
  color: #f3f7dc !important;
  border: 1px solid rgba(157, 209, 255, 0.3) !important;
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
  border-color: #9dd1ff !important;
  box-shadow: 0 0 0 3px rgba(24, 116, 210, 0.35) !important;
}

#outer #main select option,
select option {
  background: #061a36;
  color: #f3f7dc;
}

#outer input[type="file"],
#outer #main input[type="file"] {
  max-width: 100% !important;
  padding: 0.55em 0.7em !important;
  background: rgba(2, 12, 30, 0.55) !important;
  background-image: none !important;
  border: 1px solid rgba(157, 209, 255, 0.3) !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  color: #f3f7dc !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif !important;
  font-size: 0.92em !important;
  cursor: pointer !important;
}

#outer input[type="file"]::file-selector-button {
  appearance: none;
  margin: 0 1em 0 0;
  padding: 0.55em 1.2em;
  background: #9dd1ff;
  background-image: none;
  border: none;
  border-radius: 999px;
  box-shadow: none;
  color: #06284f;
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
  background: #9dd1ff;
  background-image: none;
  border: none;
  border-radius: 999px;
  box-shadow: none;
  color: #06284f;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.8em;
  font-weight: bold;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  cursor: pointer;
}

#outer input[type="file"]::file-selector-button:hover {
  background: #f3f7dc;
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
  background: rgba(3, 20, 46, 0.5) !important;
  border: 1px solid rgba(157, 209, 255, 0.18) !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08) !important;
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
  border-color: rgba(157, 209, 255, 0.16) !important;
  box-shadow: none !important;
}

#outer #main form dd.required,
#outer #main .post .required .warnings {
  color: #dfe6e1;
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
  color: #9fc9ea !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
}

#outer #main form .footnote,
#outer #main form .character_counter,
#outer #main .footnote,
#outer #main .character_counter {
  color: rgba(184, 207, 224, 0.62) !important;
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
  color: #f3f7dc !important;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-weight: normal;
  letter-spacing: 0.01em;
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
  color: #dfe6e1;
  cursor: pointer;
}

#outer #main fieldset legend,
#outer #main form legend {
  color: #f3f7dc;
}

#outer #main form.verbose fieldset > legend:not(.landmark),
#outer #main .verbose form fieldset > legend:not(.landmark),
#outer #main form.single fieldset > legend:not(.landmark) {
  float: left;
  display: flex;
  flex-wrap: nowrap;
  align-items: center;
  box-sizing: border-box;
  width: 100%;
  height: auto;
  margin: 0 0 0.9em;
  padding: 0;
  background: none;
  border: none;
  border-radius: 0;
  box-shadow: none;
  opacity: 1;
  color: #7fe3d4;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.78em;
  font-weight: 600;
  letter-spacing: 0.32em;
  line-height: 1.6;
  text-transform: uppercase;
}

#outer #main form.verbose fieldset > legend:not(.landmark):after,
#outer #main .verbose form fieldset > legend:not(.landmark):after,
#outer #main form.single fieldset > legend:not(.landmark):after {
  content: "";
  flex: 1 1 auto;
  min-width: 2em;
  height: 1px;
  margin-left: 1.2em;
  background: linear-gradient(90deg, rgba(127, 227, 212, 0.45), rgba(127, 227, 212, 0));
}

#outer #main form.verbose fieldset > legend:not(.landmark) + *,
#outer #main .verbose form fieldset > legend:not(.landmark) + *,
#outer #main form.single fieldset > legend:not(.landmark) + * {
  clear: both;
}

#outer #main form.verbose fieldset > legend:not(.landmark) + .landmark,
#outer #main .verbose form fieldset > legend:not(.landmark) + .landmark,
#outer #main form.single fieldset > legend:not(.landmark) + .landmark {
  margin: 0;
}

#outer #main form.verbose fieldset > dl,
#outer #main .verbose form fieldset > dl {
  margin-left: 0;
  margin-right: 0;
  padding-left: 0;
  padding-right: 0;
}

#outer #main form.verbose fieldset > legend:not(.landmark) + dl,
#outer #main .verbose form fieldset > legend:not(.landmark) + dl,
#outer #main form.single fieldset > legend:not(.landmark) + dl,
#outer #main form.verbose fieldset > legend:not(.landmark) + .landmark + dl,
#outer #main .verbose form fieldset > legend:not(.landmark) + .landmark + dl,
#outer #main form.single fieldset > legend:not(.landmark) + .landmark + dl {
  margin-top: 0;
  padding-top: 0;
}

#outer #main form.verbose fieldset > legend:not(.landmark) + h3.heading:not(.landmark),
#outer #main .verbose form fieldset > legend:not(.landmark) + h3.heading:not(.landmark),
#outer #main form.single fieldset > legend:not(.landmark) + h3.heading:not(.landmark),
#outer #main form.verbose fieldset > legend:not(.landmark) + h3.heading:not(.landmark) label,
#outer #main .verbose form fieldset > legend:not(.landmark) + h3.heading:not(.landmark) label,
#outer #main form.single fieldset > legend:not(.landmark) + h3.heading:not(.landmark) label {
  margin: 0.35em 0 0.3em;
  color: #9fc9ea !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 1em;
  letter-spacing: 0;
}

#outer #main form.verbose fieldset > legend:not(.landmark) + h3.heading:not(.landmark) label,
#outer #main .verbose form fieldset > legend:not(.landmark) + h3.heading:not(.landmark) label,
#outer #main form.single fieldset > legend:not(.landmark) + h3.heading:not(.landmark) label {
  margin: 0;
}

#outer #main form.verbose fieldset fieldset,
#outer #main .verbose form fieldset fieldset {
  border-radius: 0 !important;
}

#outer #main form.verbose fieldset fieldset > legend:not(.landmark),
#outer #main .verbose form fieldset fieldset > legend:not(.landmark) {
  margin-top: 1em;
  color: #9fc9ea;
}

#outer #main form.verbose fieldset fieldset > legend:not(.landmark):after,
#outer #main .verbose form fieldset fieldset > legend:not(.landmark):after {
  background: linear-gradient(90deg, rgba(157, 209, 255, 0.3), rgba(157, 209, 255, 0));
}

#outer #main form fieldset > legend .action {
  margin: 0 0 0 1.4em;
  padding: 0.5em 1.15em;
  font-size: 0.95em;
  letter-spacing: 0.16em;
  line-height: 1.2;
  white-space: nowrap;
}

#outer #main form fieldset > legend a.help {
  margin-left: 0.8em;
  letter-spacing: 0;
}

#outer #main form fieldset > legend span.symbol.question {
  font-size: 1.05em;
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
  border: 1px solid #9dd1ff !important;
  border-radius: 5px !important;
  background: rgba(2, 12, 30, 0.5) !important;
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
  background: #9dd1ff !important;
  border-color: #9dd1ff !important;
}

#outer #main input[type="radio"]:checked {
  box-shadow: inset 0 0 0 3px #061a36 !important;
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
  border: solid #06284f;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}

#outer #main .actions label input[type="checkbox"] {
  border: 1px solid #9dd1ff !important;
  background: transparent !important;
}

#outer #main .actions label input[type="checkbox"]:checked {
  background: #9dd1ff !important;
  border-color: #9dd1ff !important;
}

#outer #main .actions label input[type="checkbox"]:checked:after {
  border-color: #06284f;
}

#outer #main .exclude input[type="checkbox"]:checked,
#outer #main .filters .exclude input[type="checkbox"]:checked {
  background: #ff8a7a !important;
  border-color: #ff8a7a !important;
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
  color: #f3f7dc;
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
  background: rgba(255, 138, 122, 0.14) !important;
  background-image: none !important;
  border: none !important;
  border-left: 3px solid #ff8a7a !important;
  border-radius: 8px !important;
  box-shadow: none !important;
  color: #ffd6cf !important;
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
  border-color: #ff8a7a !important;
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

#outer #main form a.hidden[style*="display: inline"],
#outer #main form a.hidden[style*="display:inline"] {
  display: inline-block !important;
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
  background: #061a36 !important;
  border: 1px solid rgba(157, 209, 255, 0.18) !important;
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
  color: #dfe6e1 !important;
  border-color: transparent !important;
  box-shadow: none !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover {
  background: rgba(24, 116, 210, 0.45) !important;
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
  color: rgba(184, 207, 224, 0.62);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-size: 0.66em;
  line-height: 1.8;
  text-align: left;
}

#outer #main li.blurb .user.module h4.viewed span {
  color: #dfe6e1;
}

#outer #main li.blurb ul.series {
  margin: 0.8em 0 0;
  padding: 0;
  color: rgba(184, 207, 224, 0.62);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.88em;
}

#outer #main li.blurb ul.series a {
  color: #9dd1ff;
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
  border: 1px solid rgba(157, 209, 255, 0.45);
  border-radius: 999px;
  color: #b8cfe0;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-size: 10px;
  line-height: 1.4;
  clip: auto;
  position: static;
}

#outer #main .bookmark p.status .rec span.text {
  background: #7fe3d4;
  border-color: #7fe3d4;
  color: #06284f;
}

#outer #main .bookmark p.status .private span.text {
  border-style: dashed;
}

#outer #main .bookmark p.status .count a {
  display: inline-block;
  min-width: 1.8em;
  padding: 0.2em 0.5em;
  border-radius: 999px;
  background: rgba(243, 247, 220, 0.15);
  color: #f3f7dc;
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
  border-top: 1px dashed rgba(157, 209, 255, 0.22);
  border-radius: 0;
  box-shadow: none;
}

#outer #main .bookmark .user h5.byline.heading {
  display: inline;
  margin: 0;
  color: rgba(184, 207, 224, 0.62);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.85em;
  font-weight: normal;
}

#outer #main .bookmark .user h5.byline a {
  color: #9dd1ff;
  font-weight: bold;
}

#outer #main .bookmark .user p.datetime,
#outer #main li.bookmark .user p.datetime {
  position: static;
  display: inline;
  float: none;
  margin: 0 0 0 0.6em;
  color: rgba(184, 207, 224, 0.62);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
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
  color: #dfe6e1;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif;
  font-style: italic;
}

#outer #main .bookmark .user h6.meta.heading {
  color: rgba(184, 207, 224, 0.62);
}

#outer #main .bookmark .user ul.meta a.tag {
  color: #9dd1ff;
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
  border-top: 1px dashed rgba(157, 209, 255, 0.22);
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
  box-shadow: 0 0 0 2px rgba(231, 235, 210, 0.8), 0 0 0 6px rgba(24, 116, 210, 0.3);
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
  background: rgba(3, 20, 46, 0.5);
  border: 1px solid rgba(157, 209, 255, 0.18);
  border-radius: 20px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08);
  color: #dfe6e1;
  font-size: 0.95em;
}

#outer #main dl.meta:not(.work) > dt {
  clear: left;
  color: #7fe3d4;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-size: 0.72em;
  padding-top: 0.45em;
}

#outer #main dl.meta:not(.work) > dd {
  color: #dfe6e1;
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
  color: rgba(184, 207, 224, 0.62);
  margin-right: 0.35em;
}

#outer #main dl.meta:not(.work) dl.stats dd {
  color: #f3f7dc;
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
  border-color: rgba(157, 209, 255, 0.16) !important;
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
  border-color: #f6c177 !important;
  box-shadow: inset 4px 0 0 #f6c177 !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main li.comment .unread,
#outer #main li.comment span.replied {
  display: inline-block;
  padding: 0.5em 1em;
  background: transparent;
  background-image: none;
  border: 1px solid rgba(157, 209, 255, 0.45);
  border-radius: 999px;
  box-shadow: none;
  color: #f6c177;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-size: 0.68em;
  vertical-align: middle;
}

#outer #main .comment .actions .replied,
#outer #main li.comment span.replied {
  color: #7fe3d4;
  border-color: #7fe3d4;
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
  background: linear-gradient(160deg, #1874d2, #0a3a70);
}

#outer #main li.comment p.edited.datetime {
  margin: 0.4em 0 0 70px;
  color: rgba(184, 207, 224, 0.62);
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
  background: rgba(3, 20, 46, 0.5) !important;
  background-image: none !important;
  border: 1px solid rgba(157, 209, 255, 0.18) !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08) !important;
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
  border-top: 1px solid rgba(157, 209, 255, 0.16) !important;
}

#outer #main .filters h4.heading,
#outer #main .filters dt.heading h4,
#outer #main #inbox-filters dt {
  display: inline;
  color: #f3f7dc !important;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-weight: normal;
  letter-spacing: 0.01em;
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
  color: #9fc9ea !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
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
  color: #dfe6e1 !important;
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
  color: #7fe3d4;
}

#outer #main .filters .expanded .expander:before {
  content: "▾";
}

#outer #main .filters .expander:hover {
  color: #f3f7dc !important;
}

#outer #main .filters ul li,
#outer #main #inbox-filters ul li {
  display: block;
  padding: 0.25em 0 0.25em 0.2em !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label {
  color: #dfe6e1 !important;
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
  background: #061a36 !important;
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
  background: rgba(3, 20, 46, 0.5) !important;
  border: 1px solid rgba(157, 209, 255, 0.18) !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08) !important;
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
  border-bottom: 1px solid rgba(157, 209, 255, 0.16) !important;
  color: rgba(184, 207, 224, 0.62) !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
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
  border-bottom: 1px solid rgba(157, 209, 255, 0.16) !important;
  color: #f3f7dc !important;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-weight: normal;
  font-size: 1.8em !important;
  line-height: 1 !important;
  text-align: right !important;
}

#outer #main.stats-index dl.statistics dt:last-of-type,
#outer #main.stats-index dl.statistics dd:last-of-type {
  border-bottom: none !important;
}

#outer #main.stats-index #stat_chart {
  display: block;
  box-sizing: border-box;
  width: 100%;
  height: 24em;
  margin: 1.4em 0 0;
  overflow-x: auto;
  overflow-y: hidden;
  background: rgba(3, 20, 46, 0.5);
  border: 1px solid rgba(157, 209, 255, 0.18);
  border-radius: 20px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08);
}

#outer #main.stats-index #stat_chart svg > rect {
  display: none;
}

#outer #main.stats-index #stat_chart svg text {
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  fill: rgba(184, 207, 224, 0.82);
}

#outer #main.stats-index #stat_chart svg > g:first-of-type text {
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-size: 17px;
  font-weight: normal;
  fill: #f3f7dc;
}

#outer #main.stats-index #stat_chart svg g[clip-path] rect,
#outer #main.stats-index #stat_chart svg rect[fill="#993333"] {
  fill: rgba(127, 227, 212, 0.18);
  stroke: #7fe3d4;
  stroke-width: 1.5px;
}

#outer #main.stats-index #stat_chart svg g[clip-path] rect[height="1"] {
  fill: rgba(157, 209, 255, 0.1);
  stroke: none;
}

#outer #main.stats-index #stat_chart svg g[clip-path] rect[fill="#333333"] {
  fill: rgba(157, 209, 255, 0.45);
  stroke: none;
}

#outer #main.stats-index #stat_chart svg > g:last-child path {
  fill: #061a36;
  stroke: rgba(157, 209, 255, 0.5);
}

#outer #main.stats-index #stat_chart svg > g:last-child text {
  fill: #f3f7dc;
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
  background: rgba(3, 20, 46, 0.5) !important;
  border: 1px solid rgba(157, 209, 255, 0.18) !important;
  border-radius: 20px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08) !important;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  margin: 0;
  padding: 0.4em 0 0;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index:before,
#outer #main.stats-index .statistics.index > li.listbox > ul.index:after {
  display: none;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li {
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  flex: 0 0 auto;
  width: 12.667em;
  height: auto;
  aspect-ratio: 1;
  margin: 0.4em 0.267em;
  padding: 0.667em 0.8em;
  font-size: 0.9em;
  background: repeating-radial-gradient(circle at 50% 50%, rgba(127, 227, 212, 0) 0, rgba(127, 227, 212, 0) 1.55em, rgba(127, 227, 212, 0.07) 1.6em, rgba(127, 227, 212, 0) 1.7em),
    radial-gradient(circle at 50% 50%, rgba(24, 116, 210, 0.34), rgba(24, 116, 210, 0) 68%),
    linear-gradient(180deg, rgba(8, 36, 74, 0.84), rgba(3, 14, 34, 0.88));
  border: 1px solid rgba(127, 227, 212, 0.34);
  border-radius: 50%;
  box-shadow: 0 24px 40px -24px rgba(0, 0, 0, 0.75);
  color: #dfe6e1;
  text-align: center;
  transition: border-color 0.35s ease;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(5n+1) {
  margin-top: 0.133em;
  margin-bottom: 1em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(5n+2) {
  margin-top: 0.933em;
  margin-bottom: 0.133em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(5n+3) {
  margin-top: 0.667em;
  margin-bottom: 0.133em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(5n+4) {
  margin-top: 0.133em;
  margin-bottom: 0.867em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(5n+5) {
  margin-top: 0.4em;
  margin-bottom: 0.4em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(7n+1) {
  margin-left: 0.1em;
  margin-right: 0.867em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(7n+2) {
  margin-left: 0.8em;
  margin-right: 0.1em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(7n+3) {
  margin-left: 0.133em;
  margin-right: 0.3em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(7n+4) {
  margin-left: 0.3em;
  margin-right: 0.133em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(7n+5) {
  margin-left: 0.133em;
  margin-right: 0.367em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(7n+6) {
  margin-left: 0.933em;
  margin-right: 0.1em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(7n+7) {
  margin-left: 0.1em;
  margin-right: 0.733em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(1) {
  font-size: 0.972em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(2) {
  font-size: 0.954em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(3) {
  font-size: 0.936em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(4) {
  font-size: 0.918em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:nth-child(5) {
  font-size: 0.909em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:before,
#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:after {
  content: "";
  position: absolute;
  z-index: -1;
  top: -1px;
  right: -1px;
  bottom: -1px;
  left: -1px;
  border: 1px solid rgba(127, 227, 212, 0.45);
  border-radius: 50%;
  transform: scale(1.055);
  opacity: 0.5;
  transition: transform 0.9s ease, opacity 0.9s ease;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:after {
  transform: scale(1.11);
  opacity: 0.22;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:hover,
#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:focus-within {
  border-color: rgba(127, 227, 212, 0.6);
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:hover:before,
#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:focus-within:before {
  transform: scale(1.35);
  opacity: 0;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:hover:after,
#outer #main.stats-index .statistics.index > li.listbox > ul.index > li:focus-within:after {
  transform: scale(1.6);
  opacity: 0;
  transition-delay: 0.12s;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li > dl {
  width: 100%;
  margin: 0;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li > dl > dt {
  float: none;
  margin: 0;
  padding: 0 0.9em;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif;
  font-size: 0.92em;
  line-height: 1.2;
  text-wrap: balance;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li > dl > dt a {
  display: block;
  padding-bottom: 0.15em;
  color: #f3f7dc;
  border: none;
  overflow-wrap: break-word;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li > dl > dt .words,
#outer #main.stats-index .statistics.index > li.listbox > ul.index > li > dl > dt .fandom {
  display: block;
  margin: 0.2em 0 0;
  color: rgba(184, 207, 224, 0.62);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.6em;
  letter-spacing: 0.16em;
  text-indent: 0.16em;
  text-transform: uppercase;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li > dl > dt .fandom {
  color: rgba(127, 227, 212, 0.8);
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li > dl > dt .words {
  display: none;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index > li > dl > dd {
  float: none;
  margin: 0.22em 0 0;
  padding: 0;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  width: auto;
  margin: 0;
  padding: 0;
  text-align: center;
  white-space: normal;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dt {
  display: none;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd {
  display: block;
  box-sizing: border-box;
  width: 46%;
  margin: 0.32em 0 0;
  padding: 0;
  color: #f3f7dc;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.86em;
  font-weight: 600;
  line-height: 1;
  font-variant-numeric: tabular-nums;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd:after {
  display: block;
  margin-top: 0.12em;
  color: rgba(184, 207, 224, 0.72);
  font-size: 9px;
  font-weight: 500;
  line-height: 1;
  letter-spacing: 0.02em;
  text-indent: 0.02em;
  text-transform: none;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd.hits {
  order: 1;
  width: 100%;
  margin: 0 0 0.086em;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-size: 1.85em;
  font-weight: normal;
  line-height: 1;
  letter-spacing: 0.01em;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd.hits:after {
  content: "hits";
  margin-top: 0.2em;
  color: #7fe3d4;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.35em;
  text-indent: 0.35em;
  text-transform: uppercase;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd.comments {
  order: 2;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd.bookmarks {
  order: 3;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd.kudos {
  order: 4;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd.subscriptions {
  order: 5;
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd.kudos:after {
  content: "kudos";
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd.comments:after {
  content: "comments";
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd.bookmarks:after {
  content: "bookmarks";
}

#outer #main.stats-index .statistics.index > li.listbox > ul.index dl.stats dd.subscriptions:after {
  content: "subs";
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
  background: rgba(3, 20, 46, 0.5) !important;
  background-image: none !important;
  border: 1px solid rgba(157, 209, 255, 0.18) !important;
  border-radius: 20px !important;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08) !important;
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
  border-bottom: 1px solid rgba(157, 209, 255, 0.28);
  color: #f3f7dc;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-weight: normal;
  letter-spacing: 0.01em;
  font-size: 1.4em;
}

#outer #main .splash > .module > .heading .link {
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-size: 0.5em;
}

#outer #main .splash > .module > .heading .link a {
  color: #9dd1ff;
  font-size: 1em;
}

#outer #main .splash > .module > p.note {
  margin: 0 0 1em;
  color: rgba(184, 207, 224, 0.62);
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
  background: rgba(24, 116, 210, 0.3);
  background-image: none;
  border: 1px solid rgba(157, 209, 255, 0.35);
  border-radius: 999px;
  box-shadow: none;
  color: #f3f7dc;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.92em;
  font-weight: 600;
}

#outer #main .splash .favorite li a:hover,
#outer #main .splash .favorite li a:focus {
  background: rgba(24, 116, 210, 0.45);
  border-color: rgba(24, 116, 210, 0.45);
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
  border-top: 1px solid rgba(157, 209, 255, 0.28);
}

#outer #main .splash .browse li {
  display: block;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  background: transparent;
  border: none;
  border-bottom: 1px solid rgba(157, 209, 255, 0.16);
  page-break-inside: avoid;
}

#outer #main .splash .browse li a {
  display: block;
  position: relative;
  padding: 0.7em 0 0.7em 0;
  background: none;
  color: #f3f7dc;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-weight: normal;
  letter-spacing: 0.01em;
  font-size: 1.1em;
  line-height: 1.3;
}

#outer #main .splash .browse li a:before {
  color: #7fe3d4;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-size: 0.55em;
  line-height: 1.4;
  white-space: nowrap;
  display: block;
  margin: 0 0 0.35em;
}

#outer #main .splash .browse li:nth-child(1) a:before {
  content: "0 m";
}

#outer #main .splash .browse li:nth-child(2) a:before {
  content: "10 m";
}

#outer #main .splash .browse li:nth-child(3) a:before {
  content: "40 m";
}

#outer #main .splash .browse li:nth-child(4) a:before {
  content: "90 m";
}

#outer #main .splash .browse li:nth-child(5) a:before {
  content: "200 m";
}

#outer #main .splash .browse li:nth-child(6) a:before {
  content: "500 m";
}

#outer #main .splash .browse li:nth-child(7) a:before {
  content: "1 km";
}

#outer #main .splash .browse li:nth-child(8) a:before {
  content: "2 km";
}

#outer #main .splash .browse li:nth-child(9) a:before {
  content: "4 km";
}

#outer #main .splash .browse li:nth-child(10) a:before {
  content: "6 km";
}

#outer #main .splash .browse li:nth-child(11) a:before {
  content: "8 km";
}

#outer #main .splash .browse li:nth-child(12) a:before {
  content: "11 km";
}

#outer #main .splash .browse li:nth-child(n+13) a:before {
  content: "deep";
}

#outer #main .splash .browse li a:hover,
#outer #main .splash .browse li a:focus {
  color: #f3f7dc;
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
  background: rgba(3, 20, 46, 0.5);
  border: 1px solid rgba(157, 209, 255, 0.18);
  border-radius: 20px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08);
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
  border-bottom: 1px solid rgba(157, 209, 255, 0.16);
  color: rgba(184, 207, 224, 0.62);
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
  border-bottom: 1px solid rgba(157, 209, 255, 0.16);
}

#outer #main.subscriptions-index dl.subscription.index dt:last-of-type,
#outer #main.subscriptions-index dl.subscription.index dd:last-of-type {
  border-bottom: none;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #f3f7dc;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif;
  font-size: 1.15em;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #9dd1ff;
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
  background: rgba(3, 20, 46, 0.5);
  border: 1px solid rgba(157, 209, 255, 0.18);
  border-radius: 20px;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08);
}

#outer #main.works-navigate ol.chapter.index li {
  display: block;
  margin: 0;
  padding: 0.9em 0;
  background: transparent;
  border-bottom: 1px solid rgba(157, 209, 255, 0.16);
}

#outer #main.works-navigate ol.chapter.index li:last-child {
  border-bottom: none;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #f3f7dc;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, "Book Antiqua", Georgia, serif;
  font-size: 1.1em;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #f3f7dc;
}

#outer #main.works-navigate .datetime {
  margin-left: 0.8em;
  color: rgba(184, 207, 224, 0.62);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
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
  color: #f3f7dc;
  font-family: Didot, "Bodoni 72", "Bodoni MT", "Playfair Display", Georgia, serif;
  font-weight: normal;
  letter-spacing: 0.01em;
  font-size: 1.2em;
  text-align: left;
}

th,
thead td {
  background: transparent;
  color: #7fe3d4;
  border-bottom: 1px solid rgba(157, 209, 255, 0.28);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-weight: 600;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-size: 0.72em;
  text-align: left;
  padding: 0.6em 0.8em;
}

td {
  background: transparent;
  border-bottom: 1px solid rgba(157, 209, 255, 0.16);
  color: #dfe6e1;
  padding: 0.6em 0.8em;
}

#workskin .userstuff table,
#workskin .userstuff td,
#workskin .userstuff th {
  background: transparent;
  color: #dfe6e1;
  border-color: rgba(157, 209, 255, 0.16);
}

#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp {
  background: rgba(2, 10, 24, 0.6);
  color: #9dd1ff;
  border: 1px solid rgba(157, 209, 255, 0.16);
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
  background: rgba(24, 116, 210, 0.25) !important;
  background-image: none !important;
  border: none !important;
  border-left: 4px solid #9dd1ff !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  color: #e8f1f7 !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  text-shadow: none !important;
}

#outer #main .notice p,
#outer #main .notice li {
  background: transparent !important;
  color: #e8f1f7 !important;
}

#outer #main .notice a {
  color: #e8f1f7 !important;
  text-decoration: underline;
}

#outer .caution,
#outer #main .caution,
#outer #main .flash.caution,
#outer #main .caution.notice {
  background: rgba(246, 193, 119, 0.14) !important;
  background-image: none !important;
  border: none !important;
  border-left: 4px solid #f6c177 !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  color: #fbe6c6 !important;
}

#outer #main .caution p {
  color: #fbe6c6 !important;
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
  background: rgba(255, 138, 122, 0.14) !important;
  background-image: none !important;
  border: none !important;
  border-left: 4px solid #ff8a7a !important;
  border-radius: 12px !important;
  box-shadow: none !important;
  color: #ffd6cf !important;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
}

#outer #main .error h4,
#outer #main .error li,
#outer #main .error p {
  color: #ffd6cf !important;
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
  background: #061a36 !important;
  color: #dfe6e1 !important;
  border: 1px solid rgba(157, 209, 255, 0.18) !important;
  border-radius: 20px !important;
  box-shadow: 0 24px 70px rgba(0, 0, 0, 0.55) !important;
}

#modal .content,
#modal .userstuff {
  color: #dfe6e1;
}

#outer #tos_prompt a,
#modal a {
  color: #9dd1ff !important;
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
  border: 1px solid rgba(157, 209, 255, 0.45);
  border-radius: 50%;
  color: #7fe3d4;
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
#outer span.question img,
img[src*="lockblue"],
img[src*="lockred"] {
  filter: brightness(0) invert(88%);
}

#outer #main .skins .icon,
#outer #main li.skin .icon,
#outer #main .skins p.icon {
  display: none !important;
}

#outer #main .skins .css pre {
  white-space: pre-wrap;
  overflow-wrap: break-word;
}

#outer #main .skins .css blockquote pre {
  overflow-wrap: anywhere;
}

#outer #main .skins .css blockquote {
  max-width: 100%;
  overflow-x: auto;
}

#outer #main .skins .primary.header h2.heading,
#outer #main .skins .primary.header ul.navigation.actions,
#outer #main .skins.home .header .userstuff,
#outer #main .skins.home .header dl.stats {
  margin-left: 0;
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
  box-shadow: 0 0 0 2px rgba(231, 235, 210, 0.8), 0 0 0 6px rgba(24, 116, 210, 0.3);
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar {
  background: #061a36 !important;
  background-image: none !important;
  border-color: rgba(157, 209, 255, 0.16) !important;
  box-shadow: none !important;
}

#outer .mce-btn button,
#outer .mce-menubtn button {
  color: #dfe6e1 !important;
  background: transparent !important;
  border: none !important;
}

#outer .mce-ico {
  filter: brightness(0) invert(88%) !important;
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
  font-size: 0.85em;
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
  color: #dfe6e1;
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  line-height: 1.4;
}

#outer #main form p.note {
  padding-left: 0;
  color: rgba(184, 207, 224, 0.62);
  font-family: "Avenir Next", Avenir, "Segoe UI", "Helvetica Neue", Arial, sans-serif;
  font-size: 0.9em;
}

#header .heading a {
  background: linear-gradient(180deg, #f3f7dc 0%, #f3f7dc 55%, #9dd1ff 55%, #5aa6ec 100%);
  background-size: 100% 1.15em;
  background-repeat: repeat-y;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  text-shadow: none;
  filter: drop-shadow(0 2px 14px rgba(3, 26, 64, 0.5));
}

#header .heading a:hover {
  text-shadow: none;
  filter: drop-shadow(0 0 16px rgba(243, 247, 220, 0.5));
}

#header .heading a:after {
  -webkit-text-fill-color: rgba(231, 235, 210, 0.78);
}

#main h2.heading {
  background: linear-gradient(180deg, #f3f7dc 0%, #f3f7dc 68%, #9dd1ff 68%, #6fb2f0 100%);
  background-size: 100% 1.25em;
  background-repeat: repeat-y;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

#main h2.heading a {
  -webkit-text-fill-color: #9dd1ff;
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
  padding-bottom: 104px;
  background-image: linear-gradient(#e7ebd2, #e7ebd2),
    linear-gradient(90deg, rgba(231, 235, 210, 0), rgba(231, 235, 210, 0.6) 30%, rgba(231, 235, 210, 0.6) 70%, rgba(231, 235, 210, 0)),
    radial-gradient(closest-side, rgba(157, 209, 255, 0) 62%, rgba(157, 209, 255, 0.35) 72%, rgba(157, 209, 255, 0) 84%);
  background-repeat: no-repeat;
  background-size: 8px 22px, 240px 1px, 120px 16px;
  background-position: center bottom 33px, center bottom 32px, center bottom 20px;
}

#outer #chapters .userstuff.module:before,
#outer #chapters .userstuff.module:after,
#outer #chapters > .userstuff:before,
#outer #chapters > .userstuff:after {
  content: "";
  position: absolute;
  bottom: 54px;
  left: 50%;
  width: 42px;
  height: 13px;
  background: #e7ebd2;
  filter: drop-shadow(0 0 6px rgba(157, 209, 255, 0.35));
}

#outer #chapters .userstuff.module:before,
#outer #chapters > .userstuff:before {
  margin-left: -42px;
  border-bottom-left-radius: 100% 100%;
  transform-origin: 100% 100%;
  transform: rotate(20deg);
}

#outer #chapters .userstuff.module:after,
#outer #chapters > .userstuff:after {
  margin-left: 0;
  border-bottom-right-radius: 100% 100%;
  transform-origin: 0 100%;
  transform: rotate(-20deg);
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
  left: 1.6em;
  width: 124px;
  height: 124px;
  margin: -36px 0 0 -36px;
  background: radial-gradient(circle closest-side, rgba(246, 193, 119, 0) 33px, rgba(246, 193, 119, 0.6) 34px, rgba(246, 193, 119, 0.6) 35px, rgba(246, 193, 119, 0) 36px),
    radial-gradient(circle closest-side, rgba(246, 193, 119, 0) 41px, rgba(246, 193, 119, 0.35) 42px, rgba(246, 193, 119, 0.35) 43px, rgba(246, 193, 119, 0) 44px),
    radial-gradient(circle closest-side, rgba(246, 193, 119, 0) 49px, rgba(246, 193, 119, 0.18) 50px, rgba(246, 193, 119, 0.18) 51px, rgba(246, 193, 119, 0) 52px);
  transition: transform 0.8s ease, opacity 0.8s ease;
}

#outer #main li.comment.unread:hover:before {
  transform: scale(1.4);
  opacity: 0;
}

#footer {
  padding-top: 304px;
  z-index: 0;
}

#footer ul.navigation:before {
  content: "";
  position: absolute;
  z-index: -1;
  top: 96px;
  left: 50%;
  box-sizing: border-box;
  width: 150px;
  height: 150px;
  margin: 0 0 0 -75px;
  border-radius: 50%;
  background-color: #1874d2;
  background-image: radial-gradient(circle closest-side at 50% 50%, rgba(24, 116, 210, 0) 70%, rgba(24, 116, 210, 0.55) 88%, #1874d2 100%),
    radial-gradient(ellipse 80% 55% at 50% 0%, rgba(214, 236, 255, 0.5), rgba(214, 236, 255, 0) 100%),
    repeating-linear-gradient(103deg, rgba(255, 255, 255, 0) 0px, rgba(255, 255, 255, 0.07) 7px, rgba(255, 255, 255, 0) 14px, rgba(255, 255, 255, 0) 26px),

    url(https://i.pinimg.com/originals/5d/b6/8c/5db68cc680114bab1b25ca621db26dca.gif);
  background-repeat: no-repeat;
  background-size: 100% 100%, 100% 100%, 100% 100%, 100% 100%;
  background-position: 0 0, 0 0, 0 0, 50% 50%;
  box-shadow: 0 0 6px 3px #1874d2, 0 0 24px 10px rgba(24, 116, 210, 0.6);
}

#footer ul.navigation:after {
  content: "";
  position: absolute;
  z-index: -1;
  top: -149px;
  left: 0;
  width: 100%;
  height: 640px;
  background-image: radial-gradient(circle 320px at 50% 50%, rgba(24, 116, 210, 0) 74px, rgba(24, 116, 210, 0.7) 75px, rgba(24, 116, 210, 0.42) 89px, rgba(24, 116, 210, 0.24) 115px, rgba(24, 116, 210, 0.13) 155px, rgba(24, 116, 210, 0.06) 215px, rgba(24, 116, 210, 0.02) 275px, rgba(24, 116, 210, 0) 320px);
  background-repeat: no-repeat;
  background-size: 100% 100%;
  background-position: 0 0;
}

#outer #main li.blurb,
#outer #main dl.work.meta,
#outer #main .notes,
#outer #main .summary.module,
#outer #main #workskin .summary,
#outer #main .end.notes,
#outer #main #kudos p.kudos,
#outer #main li.comment,
#outer #main dl.meta:not(.work),
#outer #main.subscriptions-index dl.subscription.index,
#outer #main.works-navigate ol.chapter.index,
#outer #main.stats-index #stat_chart {
  background: radial-gradient(ellipse 80% 55% at 50% 0%, rgba(157, 209, 255, 0.16), rgba(157, 209, 255, 0) 72%),
    linear-gradient(180deg, rgba(16, 84, 168, 0.5) 0%, rgba(7, 43, 85, 0.62) 55%, rgba(3, 19, 42, 0.76) 100%);
  border-color: rgba(157, 209, 255, 0.22);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.12), 0 22px 44px -26px rgba(0, 8, 24, 0.8);
}

#outer #dashboard,
#outer #dashboard.region.own,
#outer #inner #dashboard,
#dashboard,
#dashboard.region.own,
#outer #main .media .listbox,
#outer #main form fieldset,
#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters,
#outer #main.stats-index dl.statistics,
#outer #main.stats-index .statistics.index > li.listbox,
#outer #main .splash > .module,
#outer #main .splash > div.module {
  background: radial-gradient(ellipse 80% 55% at 50% 0%, rgba(157, 209, 255, 0.16), rgba(157, 209, 255, 0) 72%),
    linear-gradient(180deg, rgba(16, 84, 168, 0.5) 0%, rgba(7, 43, 85, 0.62) 55%, rgba(3, 19, 42, 0.76) 100%) !important;
  border-color: rgba(157, 209, 255, 0.22) !important;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.12), 0 22px 44px -26px rgba(0, 8, 24, 0.8) !important;
}

#outer #main form fieldset {
  background-origin: border-box !important;
  background-repeat: no-repeat !important;
}

#outer.filtering #main form.filters,
#outer.filtering #main #work-filters,
#outer.filtering #main #bookmark-filters {
  background: radial-gradient(ellipse 80% 55% at 50% 0%, rgba(157, 209, 255, 0.14), rgba(157, 209, 255, 0) 72%),
    linear-gradient(180deg, #0f4a8c 0%, #082f5c 55%, #041a36 100%) !important;
}