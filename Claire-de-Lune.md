```css

body {
  overflow-x: hidden;
}

#outer,
#inner {
  font-size: 100%;
}

blockquote,
address {
  font-family: inherit;
}

#outer #skiplinks a:focus {
  background: #fdfbff;
  color: #463b78;
}

#header .primary {
  background-image: none;
}

#header #login,
#header .dropdown,
#header #login .user {
  background: transparent;
}

#header>nav:last-of-type {
  max-width: 100%;
}

#header .primary {
  max-width: 100%;
  box-sizing: border-box;
}

#header form#search {
  float: none;
}

#header .menu {
  min-width: 13em;
  width: auto;
  margin: 8px 0 0;
  padding: 8px 6px;
  box-sizing: border-box;
  border: 1px solid rgba(159,153,194,.42);
  border-radius: 14px;
  background: #fdfbff;
  box-shadow: 0 16px 30px -18px rgba(70,59,120,.5),0 2px 5px rgba(70,59,120,.08);
  text-align: left;
  z-index: 60;
}

#header #small_login {
  min-width: 13em;
  margin: 8px 0 0;
  box-sizing: border-box;
  border: 1px solid rgba(159,153,194,.42);
  border-radius: 14px;
  background: #fdfbff;
  box-shadow: 0 16px 30px -18px rgba(70,59,120,.5),0 2px 5px rgba(70,59,120,.08);
  text-align: left;
  z-index: 60;
}

#header .primary .menu {
  left: 50%;
  transform: translate(-50%,0);
}

#header #greeting .menu {
  left: auto;
  right: 0;
  transform: none;
}

#header .menu li {
  display: block;
  float: none;
  margin: 0;
  padding: 0;
  border-bottom: 0;
  white-space: nowrap;
}

#header .dropdown .menu li a,
#header .dropdown:hover .menu li a,
#header .open .menu li a,
#header .primary .dropdown .menu li a,
#header #greeting .dropdown .menu li a {
  display: block;
  margin: 0;
  padding: 7px 16px 7px 30px;
  border: 0;
  border-radius: 10px;
  background-color: #0000;
  background-image: linear-gradient(#0000,#0000),linear-gradient(#0000,#0000),linear-gradient(#0000,#0000),linear-gradient(#0000,#0000);
  background-size: 4px 4px,1.6px 10px,10px 1.6px,14px 14px;
  background-position: 14px 50%,15.2px 50%,11px 50%,9px 50%;
  background-repeat: no-repeat;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: normal;
  font-size: 15px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.4;
  text-align: left;
  text-transform: none;
  text-shadow: none;
  white-space: nowrap;
  color: #463b78;
  transition: background-color .3s ease,color .3s ease;
}

#header .dropdown .menu li a:hover,
#header .dropdown .menu li a:focus,
#header .dropdown:hover .menu li a:hover,
#header .open .menu li a:hover,
#header .open .menu li a:focus,
#header #greeting .dropdown .menu li a:hover,
#header #greeting .dropdown .menu li a:focus {
  background-color: #f1ecfb;
  background-image: radial-gradient(circle closest-side,#fffaf0,#e9c46a 45%,#0000),radial-gradient(rgba(208,168,69,.95),#0000 70.7%),radial-gradient(rgba(208,168,69,.95),#0000 70.7%),radial-gradient(circle closest-side,rgba(233,196,106,.45),#0000);
  color: #b35488;
}

#header .dropdown a:focus,
#header .open a,
#header .open a:focus,
#header .dropdown:hover a,
#header .user .open a:focus,
#header .primary .open a:focus {
  background-color: transparent;
}

#header .search [role="tooltip"],
#header .search input:focus+[role="tooltip"] {
  z-index: 70;
  max-width: 300px;
  margin: 0 auto;
  padding: 8px 12px;
  border: 1px solid rgba(159,153,194,.42);
  border-radius: 14px;
  background: #fdfbff;
  box-shadow: 0 16px 30px -18px rgba(70,59,120,.5),0 2px 5px rgba(70,59,120,.08);
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  line-height: 1.45;
  white-space: normal;
  text-align: center;
  color: #3b3360;
}

#header #search [role="tooltip"] {
  left: -999em;
}

#header #search input:focus+[role="tooltip"] {
  left: 0;
  right: 0;
  top: 40px;
}

#header #greeting p.icon {
  display: inline-block;
  float: none;
  height: auto;
  margin: 0 0 0 10px;
  padding: 0;
  vertical-align: middle;
}

#header #greeting p.icon a {
  display: block;
  width: 26px;
  height: 26px;
  padding: 2px;
  border: 0;
  border-radius: 50%;
  background: linear-gradient(135deg,#d9d3f0,#fff 50%,#e9d3a6);
}

#header #greeting img.icon {
  display: block;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  background: #fdfbff;
}

#header #greeting .user {
  float: none;
  padding: 0;
  vertical-align: middle;
}

#header #login .user {
  margin: 0;
  padding: 0;
}

#header #small_login {
  right: 0;
  width: 290px;
  max-width: 92vw;
  margin-top: 10px;
  padding: 16px 18px 12px;
  color: #3b3360;
}

#header #small_login form {
  margin: 0;
}

#header #small_login dl,
#header #small_login dt,
#header #small_login dd {
  float: none;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
}

#header #small_login dt {
  margin: 8px 0 4px;
}

#header #small_login dt label {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

#header #small_login dd input {
  width: 100%;
  box-sizing: border-box;
}

#header #small_login .submit {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 12px 0 0;
  padding: 0;
  float: none;
}

#header #small_login .submit label.action {
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  letter-spacing: 0;
  text-transform: none;
  color: #857ca6;
}

#header #small_login .footnote {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  float: none;
  margin: 12px 0 0;
  padding: 10px 0 0;
  border-top: 1px solid rgba(159,153,194,.22);
  font-size: 13px;
}

#header #small_login .footnote li {
  float: none;
  padding: 0;
}

#header #small_login .footnote a,
.dropdown #small_login .footnote a,
#header #small_login .footnote a:hover {
  padding: 0;
  border: 0;
  background: transparent;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  letter-spacing: 0;
  text-transform: none;
  color: #7a3d86;
}

#header h2.collections {
  order: 3;
  width: 100%;
  margin: 18px 0 0;
  padding: 8px 0 0;
  border-top: 1px solid rgba(159,153,194,.4);
  background-color: transparent;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 26px;
  text-shadow: none;
  color: #463b78;
}

.announcement,
#admin-banner {
  position: relative;
  max-width: 1060px;
  margin: 0 auto 18px;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
}

.announcement .userstuff,
#admin-banner .userstuff {
  margin: 0 3%;
  padding: 14px 52px 14px 24px;
  border: 1px solid rgba(159,153,194,.42);
  border-radius: 14px;
  background: #fdfbff;
  box-shadow: 0 16px 30px -18px rgba(70,59,120,.5),0 2px 5px rgba(70,59,120,.08);
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 15px;
  line-height: 1.55;
  color: #3b3360;
}

.announcement .userstuff p {
  margin: 0;
}

.announcement .userstuff a {
  color: #7a3d86;
}

.announcement p.submit {
  position: absolute;
  top: 8px;
  right: 4%;
  margin: 0;
  padding: 0;
}

#main {
  max-width: 1180px;
  margin: 0 auto;
  padding: 0 3% 50px;
  box-sizing: border-box;
  background: transparent;
  color: #3b3360;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
}

#main h2.heading:not(.landmark),
#main>h2:not(.landmark) {
  display: block;
  margin: 26px 0 28px;
  padding: 0;
  border: 0;
  text-align: center;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 44px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.2;
  overflow-wrap: break-word;
  color: #463b78;
}

#main.works-index>h2.heading,
#main.bookmarks-index>h2.heading,
#main.works-search>h2.heading,
#main.bookmarks-search>h2.heading,
#main.series-index>h2.heading,
#main.readings-index>h2.heading {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 11px;
  letter-spacing: .18em;
  text-transform: uppercase;
  color: #857ca6;
}

#main.works-index>h2.heading a,
#main.bookmarks-index>h2.heading a,
#main.works-search>h2.heading a,
#main.bookmarks-search>h2.heading a,
#main.series-index>h2.heading a,
#main.readings-index>h2.heading a {
  display: block;
  margin-top: 6px;
  border: 0;
  background: transparent;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 56px;
  letter-spacing: 0;
  text-transform: none;
  line-height: 1.25;
  color: #463b78;
}

#main h3.heading:not(.landmark),
#main h4.heading:not(.landmark) {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-weight: 400;
  color: #463b78;
}

#main h3.heading:not(.landmark) {
  font-size: 27px;
}

#main>p,
#main .wrapper>p {
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 15px;
  line-height: 1.6;
}

#main div.navigation.actions.module,
#main ul.navigation.actions {
  text-align: center;
}

#main ul.navigation.actions {
  float: none;
  margin: 0 0 14px;
  padding: 0;
}

.actions a,
.actions a:link,
.actions a:visited,
.action,
.action:link,
.action:visited,
.actions button,
.actions input,
input[type="submit"],
button,
.actions label,
label.action {
  display: inline-block;
  height: auto;
  margin: 3px 4px;
  padding: 8px 16px 7px;
  box-sizing: border-box;
  border: 1px solid rgba(159,153,194,.6);
  border-radius: 999px;
  background: linear-gradient(#fff,#f6f1fc);
  box-shadow: inset 0 1px 0 #fff,0 4px 10px -6px rgba(70,59,120,.5);
  color: #463b78;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 10px;
  font-weight: 400;
  line-height: 1.3;
  letter-spacing: .2em;
  text-transform: uppercase;
  text-decoration: none;
  text-shadow: none;
  white-space: normal;
  cursor: pointer;
  transition: background .4s ease,color .4s ease,border-color .4s ease,box-shadow .4s ease;
}

.actions a:hover,
.actions a:focus,
.actions button:hover,
.actions button:focus,
.actions input:hover,
.actions input:focus,
input[type="submit"]:hover,
button:hover,
.action:hover,
.action:focus,
label.action:hover {
  border-color: #8f84c6;
  background: linear-gradient(#efe9fd,#dcd2f6);
  box-shadow: inset 0 1px 0 #fff,0 4px 10px -6px rgba(70,59,120,.5);
  color: #2f2858;
}

.actions a:active,
.current,
a.current,
a:link.current,
.current a:visited,
.actions span.current,
.actions li .current,
#main ul.navigation span.current {
  display: inline-block;
  margin: 3px 4px;
  padding: 8px 16px 7px;
  border: 1px solid #3e3a74;
  border-radius: 999px;
  background: linear-gradient(#6f68b0,#46418a 60%,#33306c);
  box-shadow: none;
  color: #fff7e6;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 10px;
  letter-spacing: .2em;
  text-transform: uppercase;
  text-shadow: none;
  cursor: default;
}

.actions input[type="checkbox"],
.actions input[type="radio"] {
  margin: 0 6px 0 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}

.delete a,
span.delete {
  border: 0;
  border-radius: 50%;
  box-shadow: none;
  color: #7a3d86;
}

a.rss span {
  padding-left: 0;
  background: none;
}

a.rss:before {
  content: "";
  display: inline-block;
  width: 10px;
  height: 10px;
  margin: 0 6px 1px 0;
  vertical-align: middle;
  border-radius: 50% 50% 50% 0;
  background: #b35488;
}

span.question,
.question a,
a.help span.symbol {
  display: inline-block;
  min-width: 14px;
  height: 14px;
  margin: 0 2px;
  padding: 0;
  border: 1px solid #b35488;
  border-radius: 50%;
  background: transparent;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: normal;
  font-size: 10px;
  font-weight: 700;
  line-height: 14px;
  text-align: center;
  color: #b35488;
}

a.help,
a.help:visited,
.actions a.help {
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}

.question a:hover,
a.help:hover span.symbol {
  background: #b35488;
  color: #fff;
}

img[src*="lockblue"],
img[src*="lockred"],
img[src*="lockblack"] {
  box-sizing: content-box;
  width: 0;
  height: 0;
  margin: 0 1px 0 7px;
  padding: 10px 8px;
  border: 0;
  border-radius: 0;
  vertical-align: -4px;
  background-color: transparent;
  background-image: linear-gradient(#fff5d8,#efd9a0),radial-gradient(#fffaea 41%,#f2dfac 55.2%,#0000 70.7%),radial-gradient(rgba(52,36,112,.42) 31.8%,#0000 70.7%),linear-gradient(rgba(255,255,255,.55),#0000),linear-gradient(#f0d384,#f0d384),linear-gradient(#aa9cdd,#7e6fbd),linear-gradient(#c4b7f0,#6454aa),radial-gradient(#aa9cdd 65.1%,#0000 70.7%),radial-gradient(#aa9cdd 65.1%,#0000 70.7%),radial-gradient(#7e6fbd 65.1%,#0000 70.7%),radial-gradient(#7e6fbd 65.1%,#0000 70.7%),radial-gradient(circle at 6px 7px,#0000 2.9px,#9c7a33 3.1px,#f6e1a0 4px,#a88437 4.9px,#0000 5.1px),linear-gradient(90deg,#9c7a33,#f6e1a0 50%,#a88437),linear-gradient(90deg,#9c7a33,#f6e1a0 50%,#a88437);
  background-size: 2px 4px,4px 4px,6px 8px,8px 2px,12px 1px,14px 5px,8px 11px,6px 6px,6px 6px,6px 6px,6px 6px,12px 7px,2px 3px,2px 3px;
  background-position: 7px 13px,6px 11px,5px 10px,4px 10px,2px 18px,1px 12px,4px 9px,1px 9px,9px 9px,1px 14px,9px 14px,2px 0,3px 7px,11px 7px;
  background-repeat: no-repeat;
  box-shadow: none;
}

li.blurb,
.blurb .blurb,
.listbox li.blurb {
  position: relative;
  z-index: 0;
  clear: none;
  overflow: hidden;
  margin: 0 0 30px;
  padding: 34px 36px 26px;
  border: 0;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
  color: #3b3360;
}

li.blurb .module,
li.blurb .header,
li.blurb .header.module {
  width: auto;
}

li.blurb .header,
li.blurb .header.module {
  position: static;
  clear: none;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  min-height: 0;
  margin: 0 0 4px;
  padding: 0;
  float: none;
}

li.blurb .header .heading,
li.blurb .header ul {
  margin: 0;
}

li.blurb .header h4.heading {
  order: 2;
  flex: 0 0 100%;
  margin: 0;
  padding: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 0;
  font-weight: 400;
  line-height: 1.6;
  color: #857ca6;
}

li.blurb .header h4.heading a,
li.blurb .header h4.heading a:visited {
  border: 0;
}

li.blurb .header h4.heading a:first-child,
li.blurb .header h4.heading a:first-child:visited {
  display: block;
  margin: 0 0 3px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  letter-spacing: 0;
  line-height: 1.25;
  overflow-wrap: break-word;
  color: #463b78;
  transition: color .5s ease;
}

li.blurb .header h4.heading a:first-child:hover {
  color: #b35488;
}

li.blurb .header h4.heading a[rel="author"],
li.blurb .header h4.heading a[rel="author"]:visited {
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 15px;
  color: #7a3d86;
}

li.blurb .header h4.heading a[rel="author"]:before {
  content: "dreamt by\00a0";
  font-family: "Snell Roundhand","Savoye LET","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-size: 19px;
  color: #857ca6;
  letter-spacing: 0;
  text-transform: none;
}

li.blurb .header h4.heading a[rel="author"]~a[rel="author"]:before {
  content: "\00a0&\00a0";
}

li.blurb .header h4.heading img {
  vertical-align: -4px;
}

li.blurb .header h5.fandoms {
  order: 3;
  flex: 0 0 100%;
  margin: 3px 0 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 15px;
  font-weight: 400;
  color: #857ca6;
}

li.blurb .header h5.fandoms a.tag,
li.blurb .header h5.fandoms a.tag:visited {
  border: 0;
  background: transparent;
  color: #6a4c9a;
}

li.blurb .header ul.required-tags {
  order: 1;
  flex: 0 1 auto;
  position: static;
  display: flex;
  flex-wrap: wrap;
  column-gap: 14px;
  width: auto;
  margin: 0 0 10px;
  padding: 0;
}

li.blurb .header ul.required-tags li,
li.blurb .header ul.required-tags li+li+li,
li.blurb .header ul.required-tags li+li+li+li {
  position: static;
  display: block;
  width: auto;
  height: auto;
  margin: 0 0 5px;
  padding: 0;
}

li.blurb .header ul.required-tags li a,
li.blurb .header ul.required-tags li a:hover {
  display: block;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
}

li.blurb .header ul.required-tags li span.rating,
li.blurb .header ul.required-tags li span.warnings,
li.blurb .header ul.required-tags li span.category,
li.blurb .header ul.required-tags li span.iswip,
li.blurb .header ul.required-tags li span.external-work {
  display: inline-flex;
  align-items: center;
  width: auto;
  height: auto;
  background: none;
  font-size: 0;
  line-height: 1;
}

li.blurb .header ul.required-tags li span.text {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  font-size: 0;
}

.required-tags span.rating:before,
.required-tags span.warnings:before,
.required-tags span.category:before,
.required-tags span.iswip:before,
.required-tags span.external-work:before {
  content: "";
  display: flex;
  align-items: center;
  justify-content: center;
  flex: none;
  width: 22px;
  height: 22px;
  margin-right: 7px;
  border-radius: 6px;
  box-shadow: inset 0 0 0 1px rgba(201,168,94,.75),inset 0 0 0 2px rgba(255,255,255,.45),0 1px 2px rgba(60,40,90,.25);
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-weight: 400;
  font-size: 13px;
  line-height: 1;
  letter-spacing: 0;
  text-transform: none;
  color: #fff;
}

.required-tags span.rating-general-audience:before {
  content: "G";
  background: linear-gradient(160deg,#a9d6b6,#6aa682);
}

.required-tags span.rating-teen:before {
  content: "T";
  background: linear-gradient(160deg,#acb9ec,#6f80c9);
}

.required-tags span.rating-mature:before {
  content: "M";
  background: linear-gradient(160deg,#f2c58c,#cf8c45);
}

.required-tags span.rating-explicit:before {
  content: "E";
  background: linear-gradient(160deg,#e48ea3,#a63a58);
}

.required-tags span.rating-notrated:before {
  content: "?";
  background: linear-gradient(160deg,#d5d0e4,#9d96b8);
}

.required-tags span.warning-no:before {
  content: "\2713";
  background: linear-gradient(160deg,#fff,#ece6f6);
  font-size: 12px;
  color: #8a7fc0;
}

.required-tags span.warning-choosenotto:before {
  content: "?";
  background: linear-gradient(160deg,#f6d79a,#d9a24f);
}

.required-tags span.warning-yes:before {
  content: "!";
  background: linear-gradient(160deg,#ef9fb3,#b8476f);
}

.required-tags span.category-femslash:before {
  content: "F/F";
  background: linear-gradient(160deg,#f2b8cb,#d27596);
  font-size: 8px;
}

.required-tags span.category-het:before {
  content: "F/M";
  background: linear-gradient(160deg,#cdb9ef,#9a7fd1);
  font-size: 8px;
}

.required-tags span.category-gen:before {
  content: "Gen";
  background: linear-gradient(160deg,#b9e0c5,#79b48f);
  font-size: 8px;
}

.required-tags span.category-slash:before {
  content: "M/M";
  background: linear-gradient(160deg,#b4c9f1,#7393d6);
  font-size: 8px;
}

.required-tags span.category-multi:before {
  content: "\2726";
  background: conic-gradient(from 200deg at 50% 50%,#f2b8cb 0,#cdb9ef 25%,#b4c9f1 50%,#b9e0c5 75%,#f2b8cb 100%),linear-gradient(160deg,#fff,#fff);
  font-size: 11px;
}

.required-tags span.category-other:before {
  content: "\2026";
  background: linear-gradient(160deg,#d5d0e4,#9d96b8);
  font-size: 11px;
}

.required-tags span.category-none:before {
  content: "\2013";
  background: linear-gradient(160deg,#fff,#ece6f6);
  font-size: 11px;
  color: #9d96b8;
}

.required-tags span.complete-yes:before {
  content: "\2726";
  background: linear-gradient(160deg,#f6dfa0,#c99a42);
  font-size: 12px;
}

.required-tags span.complete-no:before {
  content: "\2026";
  background: linear-gradient(135deg,#0000,#0000 50%,#e9c97f 50%),linear-gradient(160deg,#fff,#fff);
  font-size: 12px;
  color: #8a6a2e;
}

.required-tags span.external-work:before {
  content: "\2197";
  background: linear-gradient(160deg,#d8d2ea,#a59dc4);
  font-size: 12px;
}

.required-tags span.rating:after,
.required-tags span.warnings:after,
.required-tags span.category:after,
.required-tags span.iswip:after,
.required-tags span.external-work:after {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
  white-space: nowrap;
  color: #857ca6;
}

.required-tags .rating-general-audience:after {
  content: "General";
}

.required-tags .rating-teen:after {
  content: "Teen";
}

.required-tags .rating-mature:after {
  content: "Mature";
}

.required-tags .rating-explicit:after {
  content: "Explicit";
}

.required-tags .rating-notrated:after {
  content: "Not rated";
}

.required-tags .warning-no:after {
  content: "No warnings";
}

.required-tags .warning-choosenotto:after {
  content: "Chose not to warn";
}

.required-tags .warning-yes:after {
  content: "Warnings";
}

.required-tags .external-work:after {
  content: "External";
}

.required-tags .category-femslash:after {
  content: "F/F";
}

.required-tags .category-slash:after {
  content: "M/M";
}

.required-tags .category-het:after {
  content: "F/M";
}

.required-tags .category-gen:after {
  content: "Gen";
}

.required-tags .category-multi:after {
  content: "Multi";
}

.required-tags .category-other:after {
  content: "Other";
}

.required-tags .category-none:after {
  content: "No category";
}

.required-tags .complete-yes:after {
  content: "Complete";
}

.required-tags .complete-no:after {
  content: "In progress";
}

li.blurb .header .datetime {
  order: 1;
  position: static;
  width: auto;
  margin: 0 0 19px auto;
  padding: 0 0 0 14px;
  float: none;
  text-align: right;
}

li.blurb .header .datetime,
li.blurb p.datetime {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  letter-spacing: 0;
  text-transform: none;
  line-height: 1.4;
  color: #857ca6;
}

li.blurb ul.tags {
  margin: 12px 0 0;
  padding: 0;
  line-height: 1.9;
}

li.blurb ul.tags li,
dl.work.meta dd ul li,
.blurb ul.tags li {
  display: inline;
  padding: 0;
}

li.blurb ul.tags li:after,
dl.work.meta dd ul li:after,
.commas li:after {
  content: none;
}

li.blurb ul.tags a.tag,
dl.work.meta dd a.tag,
li.blurb ul.tags a.tag:visited,
dl.work.meta dd a.tag:visited,
.bookmark .user ul.tags a.tag {
  display: inline-block;
  margin: 0 12px 0 0;
  padding: 0 2px;
  border: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: normal;
  font-size: 15px;
  line-height: 1.9;
  color: #6d6590;
  background-color: transparent;
  background-image: linear-gradient(90deg,rgba(200,190,240,.6),rgba(200,190,240,.6));
  background-size: 0 8px;
  background-position: 0 78%;
  background-repeat: no-repeat;
  transition: background-size .6s ease,color .6s ease;
}

li.blurb ul.tags a.tag:hover,
dl.work.meta dd a.tag:hover {
  color: #3b3360;
  background-size: 100% 8px;
}

li.blurb ul.tags li.warnings a.tag,
dl.work.meta dd.warning a.tag {
  color: #7a3d86;
  font-weight: 600;
}

li.blurb ul.tags li.relationships a.tag,
dl.work.meta dd.relationship a.tag {
  color: #463b78;
  font-weight: 600;
}

li.blurb ul.tags li.characters a.tag,
dl.work.meta dd.character a.tag {
  color: #6a4c9a;
}

li.blurb ul.tags li.warnings a.tag[href*="No%20Archive%20Warnings"],
dl.work.meta dd.warning a.tag[href*="No%20Archive%20Warnings"] {
  color: #6d6590;
  font-weight: normal;
}

li.blurb ul.tags li a.showme {
  border: 0;
  background: transparent;
  color: #b35488;
}

li.blurb blockquote.userstuff.summary,
li.blurb blockquote.userstuff {
  clear: none;
  margin: 12px 0 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 16px;
  line-height: 1.7;
  color: #3b3360;
}

li.blurb blockquote.userstuff p {
  clear: none;
  margin: 0 0 .5em;
}

li.blurb ul.series {
  margin: 10px 0 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  color: #857ca6;
}

li.blurb ul.series li {
  display: block;
}

li.blurb dl.stats {
  clear: both;
  float: none;
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  margin: 16px 0 0;
  padding: 12px 0 0;
  border-top: 1px solid rgba(159,153,194,.35);
  text-align: left;
  line-height: 1.8;
}

li.blurb dl.stats dt,
dl.work.meta dl.stats dt,
dl.stats dt {
  float: none;
  margin: 0 6px 0 0;
  padding: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  font-weight: 400;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
  white-space: nowrap;
}

li.blurb dl.stats dd,
dl.work.meta dl.stats dd,
dl.stats dd {
  float: none;
  margin: 0 18px 0 0;
  padding: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 14px;
  color: #3b3360;
  white-space: nowrap;
}

li.blurb dl.stats dd a,
li.blurb dl.stats dd a:visited {
  border: 0;
  color: #7a3d86;
}

li.blurb>ul.actions,
li.blurb .actions {
  float: none;
  clear: both;
  margin: 12px 0 0;
  padding: 0;
  text-align: right;
}

li.blurb.draft {
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08),inset 0 0 0 2px #b35488;
}

li.blurb p.message {
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  color: #857ca6;
}

li.blurb .header p.icon,
li.blurb .header div.icon,
li.blurb div.icon {
  float: left;
  width: 58px;
  height: 58px;
  margin: 0 14px 6px 0;
  padding: 0;
  border-radius: 50%;
  background: linear-gradient(135deg,#d9d3f0,#fff 50%,#e9d3a6);
  box-shadow: none;
}

li.blurb .header .icon img {
  display: block;
  width: 52px;
  height: 52px;
  margin: 3px;
  border-radius: 50%;
}

li.bookmark.blurb p.status {
  position: static;
  display: inline-flex;
  align-items: center;
  float: none;
  margin: 0 0 8px;
  padding: 3px 10px 3px 4px;
  border-radius: 999px;
  background: #f1ecfb;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  letter-spacing: .2em;
  color: #857ca6;
}

li.bookmark p.status span.public,
li.bookmark p.status span.rec,
li.bookmark p.status span.private,
li.bookmark p.status span.hidden,
.bookmark p.status .public,
.bookmark p.status .rec,
.bookmark p.status .private,
.bookmark p.status .hidden {
  display: inline-block;
  width: 18px;
  height: 18px;
  margin: 0 6px 0 0;
  padding: 0;
  border: 0;
  vertical-align: middle;
  background-size: 18px 18px;
  background-position: 0 0;
  background-repeat: no-repeat;
}

li.bookmark p.status span.public,
.bookmark p.status .public {
  background-image: radial-gradient(circle at 50%,#6a5fb0,#6a5fb0 3px,#0000 3.6px),radial-gradient(circle at 50%,#0000 5.6px,#6a5fb0 6.1px,#6a5fb0 7.3px,#0000 7.8px);
}

li.bookmark p.status span.rec,
.bookmark p.status .rec {
  background-image: radial-gradient(circle at 50%,#fff,#fff 2.4px,#b35488 2.9px,#b35488 7.6px,#0000 8.1px);
}

li.bookmark p.status span.private,
.bookmark p.status .private,
li.bookmark p.status span.hidden,
.bookmark p.status .hidden {
  background-image: radial-gradient(circle at 50%,#0000 3.6px,#857ca6 4.1px,#857ca6 5.4px,#0000 5.9px);
}

.bookmark p.status span.count,
.bookmark p.status .count a {
  position: static;
  display: inline;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0;
  background: none;
  line-height: inherit;
}

.bookmark p.status .text,
.bookmark p.status .private .text {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  font-size: 0;
  background: none;
}

.bookmark p.status .count a,
.bookmark .count a {
  border: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 13px;
  color: #7a3d86;
}

.bookmark div.user,
.bookmark .user.module {
  clear: both;
  position: relative;
  margin: 16px 0 0;
  padding: 14px 18px 12px;
  border: 0;
  border-radius: 14px;
  background: #f6f2fd;
  box-shadow: none;
}

.bookmark .user h5.byline {
  margin: 0;
  padding: 0;
  border: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  font-weight: 400;
  color: #857ca6;
}

.bookmark .user h5.byline a {
  border: 0;
  color: #7a3d86;
}

.bookmark .user p.datetime {
  position: absolute;
  top: 14px;
  right: 18px;
  width: auto;
  margin: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

.bookmark .user h6.meta.heading {
  display: inline;
  margin: 0 8px 0 0;
  padding: 0;
  border: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  font-weight: 400;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

.bookmark .user ul.meta {
  display: inline;
  margin: 0;
  padding: 0;
}

.bookmark .user ul.meta li {
  display: inline;
}

.bookmark .user blockquote.userstuff {
  margin: 8px 0 0;
  padding: 0;
  border: 0;
  background: transparent;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 15px;
  line-height: 1.6;
  color: #3b3360;
}

.bookmark .user .actions {
  margin: 8px 0 0;
  text-align: right;
}

li.bookmark.blurb>p.status {
  display: block;
  position: static;
  float: none;
  margin: 0;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: none;
}

li.bookmark.blurb>p.status a {
  position: static;
  display: inline;
  border: 0;
}

li.bookmark.blurb>p.status span.count,
li.bookmark.blurb>p.status span.public,
li.bookmark.blurb>p.status span.hidden {
  display: none;
}

li.bookmark.blurb .header p.datetime {
  margin-right: 34px;
}

li.bookmark.blurb>p.status span.rec,
li.bookmark.blurb>p.status span.private {
  position: absolute;
  top: 23px;
  right: -40px;
  z-index: 2;
  display: block;
  width: 150px;
  height: 24px;
  margin: 0;
  padding: 0;
  transform: rotate(45deg);
  background-size: auto,auto;
  background-position: 0 0,0 0;
  background-repeat: no-repeat,no-repeat;
  box-shadow: 0 2px 4px -1px rgba(50,30,80,.35),0 0 1px rgba(50,30,80,.3);
}

li.bookmark.blurb>p.status span.rec {
  background-image: linear-gradient(90deg,rgba(40,20,10,.38),rgba(40,20,10,.38) 17.0%,#0000 31.0%,#0000 69.0%,rgba(40,20,10,.38) 83.0%,rgba(40,20,10,.38)),linear-gradient(#a77d2c,#d6ae5a 18%,#f7e5a8 42%,#e6c679 58%,#c19845 82%,#97712c);
}

li.bookmark.blurb>p.status span.private {
  background-image: linear-gradient(90deg,rgba(30,15,60,.38),rgba(30,15,60,.38) 17.0%,#0000 31.0%,#0000 69.0%,rgba(30,15,60,.38) 83.0%,rgba(30,15,60,.38)),linear-gradient(#6c58a6,#9a87cf 18%,#e4dbf7 42%,#bdaee5 58%,#8d79c4 82%,#67539e);
}

li.bookmark.blurb>p.status span.rec:before,
li.bookmark.blurb>p.status span.private:before {
  display: block;
  padding: 0 0 0 .3em;
  text-align: center;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9px;
  line-height: 24px;
  letter-spacing: .3em;
  text-transform: uppercase;
}

li.bookmark.blurb>p.status span.rec:before {
  content: "\2726\00a0Rec\00a0\2726";
  color: #fffbea;
  text-shadow: 0 1px 1px rgba(90,60,10,.6);
}

li.bookmark.blurb>p.status span.private:before {
  content: "Private";
  color: #fdfbff;
  text-shadow: 0 1px 1px rgba(45,25,85,.6);
}

ol.bookmark.index li.short.blurb {
  margin: 0;
  padding: 18px 46px 16px;
  border-radius: 0;
  background-image: none;
  background-color: #fcf9fe;
  box-shadow: inset 1px 0 0 rgba(255,255,255,.9),inset -1px 0 0 rgba(255,255,255,.9),inset 5px 0 0 #fbf8ff,inset -5px 0 0 #fbf8ff,inset 6px 0 0 rgba(159,153,194,.42),inset -6px 0 0 rgba(159,153,194,.42);
}

ol.bookmark.index li.blurb:not(.short)+li.short.blurb {
  padding-top: 30px;
  border-radius: 14px 14px 0 0;
  box-shadow: inset 1px 0 0 rgba(255,255,255,.9),inset -1px 0 0 rgba(255,255,255,.9),inset 5px 0 0 #fbf8ff,inset -5px 0 0 #fbf8ff,inset 6px 0 0 rgba(159,153,194,.42),inset -6px 0 0 rgba(159,153,194,.42),inset 0 1px 0 rgba(255,255,255,.9),inset 0 5px 0 #fbf8ff,inset 0 6px 0 rgba(159,153,194,.42);
}

ol.bookmark.index li.short.blurb:last-child {
  margin-bottom: 30px;
  padding-bottom: 26px;
  border-radius: 0 0 14px 14px;
  box-shadow: inset 1px 0 0 rgba(255,255,255,.9),inset -1px 0 0 rgba(255,255,255,.9),inset 5px 0 0 #fbf8ff,inset -5px 0 0 #fbf8ff,inset 6px 0 0 rgba(159,153,194,.42),inset -6px 0 0 rgba(159,153,194,.42),inset 0 -1px 0 rgba(255,255,255,.9),inset 0 -5px 0 #fbf8ff,inset 0 -6px 0 rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5);
}

ol.bookmark.index li.blurb:not(.short)+li.short.blurb:last-child {
  border-radius: 14px;
  box-shadow: inset 1px 0 0 rgba(255,255,255,.9),inset -1px 0 0 rgba(255,255,255,.9),inset 5px 0 0 #fbf8ff,inset -5px 0 0 #fbf8ff,inset 6px 0 0 rgba(159,153,194,.42),inset -6px 0 0 rgba(159,153,194,.42),inset 0 1px 0 rgba(255,255,255,.9),inset 0 5px 0 #fbf8ff,inset 0 6px 0 rgba(159,153,194,.42),inset 0 -1px 0 rgba(255,255,255,.9),inset 0 -5px 0 #fbf8ff,inset 0 -6px 0 rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5);
}

ol.bookmark.index li.short.blurb+li.short.blurb {
  padding-top: 26px;
  background-image: linear-gradient(90deg,#0000,rgba(159,153,194,.45) 22%,rgba(159,153,194,.45) 78%,#0000);
  background-size: auto 1px;
  background-position: 0 8px;
  background-repeat: no-repeat;
}

ol.bookmark.index li.short.blurb+li.short.blurb:before {
  content: "\2726";
  position: absolute;
  top: 1px;
  left: 50%;
  width: 22px;
  margin: 0 0 0 -11px;
  background: #fcf9fe;
  text-align: center;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 10px;
  line-height: 14px;
  color: #c9a85e;
}

ol.bookmark.index li.short.blurb .header {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  margin: 0;
  padding: 0;
}

ol.bookmark.index li.short.blurb h5.byline {
  order: 1;
  margin: 0;
  padding: 0;
  border: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-weight: 400;
  font-size: 9px;
  line-height: 1.2;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

ol.bookmark.index li.short.blurb h5.byline a {
  margin: 0 0 0 10px;
  border: 0;
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-size: 30px;
  line-height: 1.1;
  letter-spacing: 0;
  text-transform: none;
  color: #7a3d86;
}

ol.bookmark.index li.short.blurb .header p.datetime {
  position: static;
  order: 3;
  margin: 0 18px 0 auto;
  padding: 0 0 0 14px;
}

ol.bookmark.index li.short.blurb .header p.status {
  display: block;
  order: 2;
  float: none;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
}

ol.bookmark.index li.short.blurb .header p.status a {
  display: inline;
  border: 0;
}

ol.bookmark.index li.short.blurb .header p.status span.public,
ol.bookmark.index li.short.blurb .header p.status span.hidden {
  display: none;
}

ol.bookmark.index li.short.blurb .header p.status span.rec,
ol.bookmark.index li.short.blurb .header p.status span.private {
  position: absolute;
  top: 18.5px;
  right: -35px;
  z-index: 2;
  display: block;
  width: 128px;
  height: 21px;
  margin: 0;
  padding: 0;
  transform: rotate(45deg);
  background-size: auto,auto;
  background-position: 0 0,0 0;
  background-repeat: no-repeat,no-repeat;
  box-shadow: 0 2px 4px -1px rgba(50,30,80,.35),0 0 1px rgba(50,30,80,.3);
}

ol.bookmark.index li.short.blurb .header p.status span.rec {
  background-image: linear-gradient(90deg,rgba(40,20,10,.38),rgba(40,20,10,.38) 18.0%,#0000 28.0%,#0000 72.0%,rgba(40,20,10,.38) 82.0%,rgba(40,20,10,.38)),linear-gradient(#a77d2c,#d6ae5a 18%,#f7e5a8 42%,#e6c679 58%,#c19845 82%,#97712c);
}

ol.bookmark.index li.short.blurb .header p.status span.private {
  background-image: linear-gradient(90deg,rgba(30,15,60,.38),rgba(30,15,60,.38) 18.0%,#0000 28.0%,#0000 72.0%,rgba(30,15,60,.38) 82.0%,rgba(30,15,60,.38)),linear-gradient(#6c58a6,#9a87cf 18%,#e4dbf7 42%,#bdaee5 58%,#8d79c4 82%,#67539e);
}

ol.bookmark.index li.short.blurb .header p.status span.rec:before,
ol.bookmark.index li.short.blurb .header p.status span.private:before {
  display: block;
  padding: 0 0 0 .26em;
  text-align: center;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 8px;
  line-height: 21px;
  letter-spacing: .26em;
  text-transform: uppercase;
}

ol.bookmark.index li.short.blurb .header p.status span.rec:before {
  content: "Rec";
  color: #fffbea;
  text-shadow: 0 1px 1px rgba(90,60,10,.6);
}

ol.bookmark.index li.short.blurb .header p.status span.private:before {
  content: "Private";
  color: #fdfbff;
  text-shadow: 0 1px 1px rgba(45,25,85,.6);
}

ol.bookmark.index li.short.blurb h6.meta.heading {
  display: none;
}

ol.bookmark.index li.short.blurb ul.meta {
  display: flex;
  flex-wrap: wrap;
  margin: 10px 0 0;
  padding: 0;
}

ol.bookmark.index li.short.blurb ul.meta li {
  display: block;
  margin: 0 6px 6px 0;
  padding: 0;
}

ol.bookmark.index li.short.blurb ul.meta li:after {
  content: none;
}

ol.bookmark.index li.short.blurb ul.meta a,
ol.bookmark.index li.short.blurb ul.meta a.tag {
  display: block;
  padding: 2px 11px 1px;
  border: 0;
  border-radius: 999px;
  background: #f1ecfb;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  line-height: 1.5;
  color: #7a3d86;
}

ol.bookmark.index li.short.blurb ul.meta a:hover,
ol.bookmark.index li.short.blurb ul.meta a:focus {
  background: #e9e1f8;
  color: #b35488;
}

ol.bookmark.index li.short.blurb blockquote.userstuff {
  margin: 12px 0 2px;
  padding: 0 0 0 16px;
  border: 0;
  background: none;
  box-shadow: inset 2px 0 0 #e1d6f2;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 15.5px;
  line-height: 1.6;
  color: #3b3360;
}

ol.bookmark.index li.short.blurb ul.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  float: none;
  margin: 10px 0 0;
  padding: 0;
}

ol.bookmark.index li.short.blurb ul.actions li {
  display: block;
  float: none;
  margin: 4px 0 0 8px;
  padding: 0;
}

li.bookmark.blurb div.user,
li.bookmark.blurb div.user.module {
  position: relative;
  clear: both;
  margin: 18px -30px -20px;
  padding: 16px 30px 16px 74px;
  border: 0;
  border-radius: 0 0 9px 9px;
  background: linear-gradient(#f3eefb,#efe8fa);
  box-shadow: inset 0 1px 0 rgba(159,153,194,.35);
}

li.bookmark.blurb div.user:before {
  content: "\201C";
  position: absolute;
  left: 26px;
  top: 4px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 62px;
  line-height: 1;
  color: #d39ab6;
}

li.bookmark.blurb div.user h5.byline {
  display: inline;
  margin: 0;
  padding: 0;
  border: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 9px;
  font-weight: 400;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

li.bookmark.blurb div.user h5.byline a {
  border: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 15px;
  letter-spacing: 0;
  text-transform: none;
  color: #7a3d86;
}

li.bookmark.blurb div.user p.datetime {
  position: static;
  display: inline;
  width: auto;
  margin: 0 0 0 10px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 12px;
  letter-spacing: 0;
  text-transform: none;
  color: #857ca6;
}

li.bookmark.blurb div.user h6.meta.heading {
  display: block;
  margin: 6px 0 0;
}

li.bookmark.blurb div.user ul.meta {
  display: inline;
  margin: 0;
  padding: 0;
}

li.bookmark.blurb div.user ul.meta li {
  display: inline;
  margin: 0;
}

li.bookmark.blurb div.user ul.meta a,
li.bookmark.blurb div.user ul.meta a.tag {
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  color: #7a3d86;
}

li.bookmark.blurb div.user blockquote.userstuff,
li.bookmark.blurb div.user blockquote.notes {
  margin: 6px 0 4px;
  padding: 0;
  border: 0;
  background: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 16px;
  line-height: 1.6;
  color: #3b3360;
}

li.bookmark.blurb div.user .actions {
  margin: 8px 0 0;
}

.reading h4.viewed,
.reading .user h4.viewed {
  clear: both;
  margin: 14px 0 0;
  padding: 8px 14px;
  border: 0;
  border-radius: 14px;
  background: #f6f2fd;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  font-weight: 400;
  line-height: 1.5;
  color: #857ca6;
}

.reading h4.viewed span {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #7a3d86;
}

.reading .user.module {
  clear: both;
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
}

form.filters {
  margin: 0;
  background: transparent;
}

form.filters fieldset,
#work-filters fieldset,
#bookmark-filters fieldset {
  position: relative;
  margin: 0;
  padding: 28px 22px 22px;
  border: 0;
  border-radius: 14px;
  box-sizing: border-box;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

form.filters legend {
  display: block;
  float: left;
  width: 100%;
  height: auto;
  margin: 0 0 6px;
  padding: 0;
  opacity: 1;
  font-size: 34px;
  line-height: 1.3;
  text-align: center;
  color: #463b78;
}

form.filters fieldset>dl {
  clear: both;
}

form.filters dl,
form.filters dl dl,
form.filters dd,
form.filters dt {
  float: none;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
}

form.filters dt.landmark {
  height: 0;
  margin: 0;
  padding: 0;
  font-size: 0;
  border: 0;
}

form.filters dt,
form.filters dt label,
form.filters h4.heading {
  display: block;
  margin: 12px 0 6px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 9.5px;
  font-weight: 400;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

form.filters dt.heading {
  display: flex;
  align-items: center;
  margin: 18px 0 2px;
  padding: 12px 0 0;
  border-top: 1px solid rgba(159,153,194,.35);
}

form.filters dt.heading h4.heading {
  display: inline;
  margin: 0 6px 0 0;
  color: #463b78;
}

form.filters dt.filter-toggle {
  margin: 0;
}

#outer form.filters .expander {
  display: block;
  width: 100%;
  min-height: 0;
  height: auto;
  margin: 0;
  padding: 7px 0 5px;
  border: 0;
  border-radius: 0;
  background: transparent;
  box-shadow: none;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
  text-align: left;
  color: #463b78;
  cursor: pointer;
}

#outer form.filters .expander:after {
  content: "\2726";
  float: right;
  font-size: 12px;
  color: #b35488;
}

#outer form.filters .expander:hover,
#outer form.filters .expander:focus {
  background: transparent;
  color: #b35488;
}

#outer form.filters .expander span.landmark {
  position: absolute;
  font-size: 0;
}

form.filters .expandable ul,
form.filters dd.expandable ul {
  margin: 2px 0 6px;
  padding: 0;
}

form.filters dd.expandable li {
  margin: 6px 0;
  padding: 0;
  list-style: none;
}

form.filters label {
  display: flex;
  align-items: center;
  margin: 0;
  padding: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 14px;
  line-height: 1.35;
  color: #3b3360;
  cursor: pointer;
}

form.filters dt label {
  display: block;
}

form.filters input:checked+.indicator+span {
  color: #7a3d86;
  font-weight: 600;
}

#outer form.filters [type="checkbox"]+.indicator:before,
#outer form.filters [type="radio"]+.indicator:before {
  content: "";
  display: inline-block;
  flex: none;
  width: 14px;
  height: 14px;
  margin: 0 10px 0 0;
  padding: 0;
  vertical-align: -1px;
  border: 0;
  border-radius: 50%;
  background: radial-gradient(circle closest-side,#0000,#0000 74%,rgba(159,153,194,.7) 80%,rgba(159,153,194,.7) 96%,#0000);
  box-shadow: none;
}

#outer form.filters [type="checkbox"]:checked+.indicator:before,
#outer form.filters [type="radio"]:checked+.indicator:before {
  background-image: radial-gradient(2.2px at 2.2px,rgba(255,255,255,.95),rgba(255,255,255,.5) 45%,#0000),radial-gradient(4px 2.6px at 4px,rgba(190,220,255,.5),#0000),radial-gradient(9px at 4.8px 4.4px,#fffefa,#fdeeee 32%,#f2d8dd 72%,#d9bcc9);
  background-size: 4.4px 4.4px,8px 5.2px,14px 14px;
  background-position: 2.4px 2px,4.6px 8.2px,0 0;
  background-repeat: no-repeat;
  background-color: transparent;
  box-shadow: 0 1px 2px rgba(70,59,120,.35),0 0 5px rgba(251,239,210,.8);
}

#outer form.filters .exclude [type="checkbox"]:checked+.indicator:before {
  background-image: radial-gradient(2.2px at 2.2px,rgba(255,255,255,.95),rgba(255,255,255,.5) 45%,#0000),radial-gradient(4px 2.6px at 4px,rgba(170,230,210,.4),#0000),radial-gradient(9px at 4.8px 4.4px,#9696b0,#5c5a80 30%,#343058 70%,#1e1b3a);
  background-size: 4.4px 4.4px,8px 5.2px,14px 14px;
  background-position: 2.4px 2px,4.6px 8.2px,0 0;
  background-repeat: no-repeat;
  background-color: transparent;
  box-shadow: 0 1px 2px rgba(0,0,0,.35);
}

form.filters input:focus+.indicator+span {
  outline: 1px dotted #b35488;
}

form.filters select,
form.filters input[type="text"] {
  width: 100%;
  box-sizing: border-box;
}

form.filters dd.submit {
  margin: 14px 0 4px;
  text-align: center;
}

form.filters dd.submit input {
  width: 100%;
  margin: 0;
}

form.filters p.footnote {
  display: block;
  float: none;
  margin: 10px 0 0;
  padding: 0;
  font-size: 13px;
  text-align: center;
}

form.filters p.footnote a {
  border: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  color: #7a3d86;
}

form.filters .range dt,
form.filters .range dd {
  margin: 4px 0;
}

input,
textarea,
select {
  border: 1px solid rgba(159,153,194,.55);
  border-radius: 10px;
  background: #fdfcff;
  box-shadow: none;
  color: #3b3360;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 15px;
}

input[type="text"],
input[type="password"],
input[type="email"],
input[type="url"],
input[type="search"],
input[type="number"],
textarea {
  box-sizing: border-box;
  padding: 6px 10px;
}

select {
  box-sizing: border-box;
  padding: 5px 8px;
}

textarea {
  line-height: 1.55;
}

input:focus,
select:focus,
textarea:focus {
  border-color: #b35488;
  background: #fdfcff;
  outline: none;
  box-shadow: 0 0 0 3px rgba(200,190,240,.55);
}

input[type="checkbox"],
input[type="radio"] {
  accent-color: #b35488;
  box-shadow: none;
}

input[type="submit"],
button {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
}

label {
  color: #3b3360;
}

#outer ol.pagination {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: flex-start;
  clear: none;
  margin: 26px auto 14px;
  padding: 8px 0 4px;
  border: 0;
  background: none;
  box-shadow: none;
}

#outer ol.pagination li {
  position: relative;
  display: block;
  float: none;
  margin: 0 0 8px;
  padding: 0;
  border: 0;
  background: none;
}

#outer ol.pagination li a,
#outer ol.pagination li a:visited,
#outer ol.pagination li span {
  display: flex;
  align-items: flex-end;
  justify-content: center;
  width: 36px;
  min-width: 0;
  height: 84px;
  margin: 0 1px;
  padding: 0 0 9px;
  box-sizing: border-box;
  border: 0;
  border-radius: 0 0 7px 7px;
  background: linear-gradient(#f4f0fa,#fff 22%,#fbf9ff 85%,#ebe5f5);
  box-shadow: inset 0 0 0 1px rgba(120,110,160,.35),inset 0 -5px 0 #e2dbef,0 4px 6px -3px rgba(40,30,80,.4);
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-weight: 400;
  font-size: 14px;
  line-height: 1;
  letter-spacing: 0;
  text-transform: none;
  text-shadow: none;
  color: #463b78;
  cursor: pointer;
  transition: transform .25s ease,box-shadow .25s ease;
}

#outer ol.pagination li a:hover,
#outer ol.pagination li a:focus {
  transform: translate(0,2px);
  border: 0;
  background: linear-gradient(#f4f0fa,#fff 22%,#fbf9ff 85%,#ebe5f5);
  box-shadow: inset 0 0 0 1px rgba(120,110,160,.35),inset 0 -3px 0 #e2dbef,0 2px 4px -2px rgba(40,30,80,.4);
  color: #463b78;
}

#outer ol.pagination li span.current,
#outer ol.pagination li .current {
  transform: translate(0,3px);
  background: linear-gradient(#e2daf3,#efe9fa 25%,#e4dbf4);
  box-shadow: inset 0 0 0 1px rgba(122,104,176,.38),inset 0 -2px 0 #d3c8ea,0 1px 2px rgba(40,30,80,.3);
  color: #6450a6;
  cursor: default;
}

#outer ol.pagination li:nth-of-type(7n+3):before,
#outer ol.pagination li:nth-of-type(7n+4):before,
#outer ol.pagination li:nth-of-type(7n+6):before,
#outer ol.pagination li:nth-of-type(7n+7):before,
#outer ol.pagination li:nth-of-type(7n+8):before {
  content: "";
  position: absolute;
  top: 0;
  left: -11px;
  z-index: 1;
  width: 22px;
  height: 52px;
  border-radius: 0 0 4px 4px;
  background: linear-gradient(#2a2550,#3b3470 80%,#4d4588);
  box-shadow: inset 0 -4px 0 rgba(255,255,255,.12),0 3px 4px -2px rgba(20,10,50,.6);
}

#outer ol.pagination li.previous:before,
#outer ol.pagination li.next:before,
#outer ol.pagination li.gap:before,
#outer ol.pagination li.previous+li:before,
#outer ol.pagination li.gap+li:before {
  content: none;
}

#outer ol.pagination li.gap,
#outer ol.pagination li span.gap {
  display: flex;
  align-items: flex-end;
  width: auto;
  height: 84px;
  margin: 0;
  padding: 0 6px 9px;
  box-sizing: border-box;
  border: 0;
  background: none;
  box-shadow: none;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  color: #857ca6;
  cursor: default;
}

#outer ol.pagination li.previous a,
#outer ol.pagination li.previous span,
#outer ol.pagination li.next a,
#outer ol.pagination li.next span {
  width: auto;
  height: 84px;
  padding: 0 14px 9px;
  border-radius: 0 0 7px 7px;
  background: linear-gradient(#e9e3f3,#f7f4fc);
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-size: 21px;
  line-height: 1;
  letter-spacing: 0;
  text-transform: none;
  color: #7a3d86;
}

#outer ol.pagination li.previous a:hover,
#outer ol.pagination li.next a:hover,
#outer ol.pagination li.previous a:focus,
#outer ol.pagination li.next a:focus {
  background: linear-gradient(#e9e3f3,#f7f4fc);
  color: #b35488;
}

#outer ol.pagination li span.disabled {
  opacity: 1;
  color: #b8afd6;
  cursor: default;
}

body,
body.javascript {
  background-color: #ede7f6;
  background-image: radial-gradient(1.9px at 40px 30px,rgba(169,159,212,.5),rgba(169,159,212,.3) .65px,#0000 1.9px),radial-gradient(1.6px at 150px 120px,rgba(169,159,212,.4),rgba(169,159,212,.24) .5px,#0000 1.6px),radial-gradient(1.7px at 110px 150px,rgba(217,167,199,.45),rgba(217,167,199,.27) .55px,#0000 1.7px),linear-gradient(#ede7f6,#f7e9f1);
  background-size: 211px 157px,211px 157px,157px 199px,auto;
  background-position: 0 0;
  background-repeat: repeat,repeat,repeat,no-repeat;
  color: #3b3360;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  scrollbar-color: #b9b0dc #ede7f6;
}

::selection {
  background: #e8ddfa;
  color: #463b78;
}

a,
a:link,
a:visited:hover {
  color: #b35488;
  border-bottom-color: rgba(179,84,136,.3);
}

a:visited {
  color: #6a4c9a;
}

a:hover {
  color: #7a3d86;
}

.heading,
h1,
h2,
h3,
h4,
h5,
h6 {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-weight: 400;
}

#outer {
  position: relative;
  z-index: 0;
  background: transparent;
}

#header {
  position: relative;
  z-index: 2;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin: 0;
  padding: 40px 3% 128px;
  background-color: #6d68ad;
  background-image: radial-gradient(170px 5.5px at 140px 24px,rgba(255,226,238,.1),rgba(255,226,238,.05) 45%,#0000),radial-gradient(110px 3.6px at 360px 40px,rgba(255,226,238,.085),rgba(255,226,238,.043) 45%,#0000),radial-gradient(190px 6.5px at 430px 18px,rgba(255,226,238,.07),rgba(255,226,238,.035) 45%,#0000),radial-gradient(120px 3px at 90px 44px,rgba(255,226,238,.07),rgba(255,226,238,.035) 45%,#0000),radial-gradient(1.5px at 40px 22px,rgba(255,255,255,.95),rgba(255,255,255,.57) 32%,#0000),radial-gradient(1.2px at 120px 64px,rgba(236,240,255,.8),rgba(236,240,255,.48) 32%,#0000),radial-gradient(1.4px at 22px 108px,rgba(255,246,226,.85),rgba(255,246,226,.51) 32%,#0000),radial-gradient(1px at 150px 36px,rgba(255,255,255,.7),rgba(255,255,255,.42) 32%,#0000),radial-gradient(1.1px at 80px 132px,rgba(232,238,255,.7),rgba(232,238,255,.42) 32%,#0000),radial-gradient(1.7px at 200px 88px,rgba(255,250,236,.9),rgba(255,250,236,.54) 32%,#0000),radial-gradient(.9px at 60px 52px,#fff9,rgba(255,255,255,.36) 32%,#0000),radial-gradient(1px at 240px 118px,rgba(255,244,230,.65),rgba(255,244,230,.39) 32%,#0000),radial-gradient(1px at 90px 170px,rgba(255,255,255,.55),rgba(255,255,255,.33) 32%,#0000),radial-gradient(1.1px at 30px 210px,rgba(240,242,255,.5),rgba(240,242,255,.3) 32%,#0000),radial-gradient(.9px at 160px 196px,rgba(255,248,236,.45),rgba(255,248,236,.27) 32%,#0000),radial-gradient(1px at 70px 240px,rgba(255,255,255,.42),rgba(255,255,255,.252) 32%,#0000),radial-gradient(1.2px at 200px 156px,rgba(236,240,255,.55),rgba(236,240,255,.33) 32%,#0000),radial-gradient(.9px at 100px 300px,rgba(255,255,255,.32),rgba(255,255,255,.192) 32%,#0000),radial-gradient(.9px at 40px 330px,rgba(255,246,236,.28),rgba(255,246,236,.168) 32%,#0000),radial-gradient(1px at 210px 280px,rgba(255,255,255,.34),rgba(255,255,255,.204) 32%,#0000),radial-gradient(6.08px at 250px 40px,#fffcf0,rgba(255,252,240,.85) 12%,rgba(255,252,240,.22) 30%,#0000),radial-gradient(5.76px at 90px 92px,rgba(236,242,255,.95),rgba(236,242,255,.807) 12%,rgba(236,242,255,.209) 30%,#0000),radial-gradient(150px at 150px,rgba(255,241,214,.3),rgba(255,241,214,.12) 45%,#0000),linear-gradient(#2b2c69,#44478f 26%,#7470b2 52%,#ad97cb 72%,#e2bdd6 88%,#efd2e2);
  background-size: 523px 190px,523px 190px,607px 200px,467px 195px,157px 150px,173px 150px,191px 150px,211px 150px,229px 150px,251px 150px,269px 150px,283px 150px,167px 270px,197px 270px,223px 270px,241px 270px,263px 270px,181px 360px,233px 360px,307px 360px,331px 150px,419px 150px,300px 300px,auto;
  background-position: 0 100%,0 100%,0 100%,0 100%,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,50% 0,0 0;
  background-repeat: repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,no-repeat,no-repeat;
  text-align: center;
}

#header:after {
  content: "";
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  z-index: -1;
  height: 170px;
  margin-top: -170px;
  font-size: 16px;
  transform: rotateY(0deg);
  background-image: linear-gradient(#0000,#ede7f6 24px),radial-gradient(76px 9px,rgba(244,239,250,.374),rgba(244,239,250,.299) 35%,rgba(244,239,250,.112) 70%,#0000),radial-gradient(90.4px 13px,rgba(244,239,250,.343),rgba(244,239,250,.274) 35%,rgba(244,239,250,.103) 70%,#0000),radial-gradient(87.4px 9.4px,rgba(244,239,250,.305),rgba(244,239,250,.244) 35%,rgba(244,239,250,.091) 70%,#0000),radial-gradient(86.8px 10.7px,rgba(244,239,250,.489),rgba(244,239,250,.391) 35%,rgba(244,239,250,.147) 70%,#0000),radial-gradient(22px 13px,#fff5,#0000),radial-gradient(14px 9px,#fff4,#0000),radial-gradient(10px 6px,#fff6,#0000),radial-gradient(8.5px 5px,#fff5,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(6.6px 3.8px,#fff5,#0000),radial-gradient(4.7px 2.7px,#fff3,#0000),radial-gradient(9.5px 3.3px,rgba(206,195,230,.21),#0000),radial-gradient(7.9px 2.8px,rgba(206,195,230,.25),#0000),radial-gradient(8.7px 3px,rgba(206,195,230,.18),#0000),radial-gradient(29px 14px,rgba(206,195,230,.36),#0000),radial-gradient(30px 29px,#ebe6f6 82%,#0000),radial-gradient(12px,#ebe6f6 80%,#0000),radial-gradient(10px,#ebe6f6 76%,#0000),radial-gradient(11px,#ebe6f6 78%,#0000),radial-gradient(9px,#ebe6f6 48%,#0000),radial-gradient(22px 21px,#ebe6f6 75%,#0000),radial-gradient(8px,#ebe6f6 69%,#0000),radial-gradient(8px,#ebe6f6 69%,#0000),radial-gradient(5px,#ebe6f6 56%,#0000),radial-gradient(6px,#ebe6f6 32%,#0000),radial-gradient(12px 7px,#fff5,#0000),radial-gradient(15px 9px,#fff4,#0000),radial-gradient(5.5px 3.2px,#fff4,#0000),radial-gradient(4.7px 2.7px,#fff5,#0000),radial-gradient(15px,#ede8f6 51%,#0000),radial-gradient(6px,#ede8f6 45%,#0000),radial-gradient(4.7px,#ede8f6 20%,#0000),radial-gradient(21px 20px,#ede8f6 63%,#0000),radial-gradient(5px,#ede8f6 39%,#0000),radial-gradient(6px,#ede8f6 48%,#0000),radial-gradient(14px,#ede8f6 49%,#0000),radial-gradient(17px 15px,#ede8f6 52%,#0000),radial-gradient(34px 21px,#fff5,#0000),radial-gradient(27px 11px,#fff3,#0000),radial-gradient(27px 13px,#fff3,#0000),radial-gradient(17px 10px,#fff4,#0000),radial-gradient(16px 9px,#fff5,#0000),radial-gradient(13px 7px,#fff4,#0000),radial-gradient(15px 9px,#fff3,#0000),radial-gradient(13px 7px,#fff3,#0000),radial-gradient(16px 5px,rgba(210,200,232,.22),#0000),radial-gradient(15px 5px,rgba(210,200,232,.18),#0000),radial-gradient(11.7px 4.1px,rgba(210,200,232,.26),#0000),radial-gradient(33px 22px,rgba(210,200,232,.18),#0000),radial-gradient(89px 21px,rgba(210,200,232,.36),#0000),radial-gradient(52px 48px,#eee9f7 91%,#0000),radial-gradient(20px,#eee9f7 90%,#0000),radial-gradient(19px,#eee9f7 89%,#0000),radial-gradient(19px,#eee9f7 90%,#0000),radial-gradient(15px,#eee9f7 86%,#0000),radial-gradient(15px,#eee9f7 76%,#0000),radial-gradient(10px,#eee9f7 81%,#0000),radial-gradient(17px,#eee9f7 88%,#0000),radial-gradient(33px 26px,#eee9f7 83%,#0000),radial-gradient(15px,#eee9f7 87%,#0000),radial-gradient(12px,#eee9f7 84%,#0000),radial-gradient(20px 14px,#eee9f7 68%,#0000),radial-gradient(9px,#eee9f7 69%,#0000),radial-gradient(32px 20px,#fff6,#0000),radial-gradient(21px 13px,#fff4,#0000),radial-gradient(24px 10px,#fff4,#0000),radial-gradient(17px 10px,#fff6,#0000),radial-gradient(15px 8px,#fff6,#0000),radial-gradient(13px 8px,#fff5,#0000),radial-gradient(10px 6px,#fff4,#0000),radial-gradient(10px 6px,#fff3,#0000),radial-gradient(15px 5px,rgba(208,198,231,.2),#0000),radial-gradient(13.5px 4.7px,rgba(208,198,231,.26),#0000),radial-gradient(12.1px 4.2px,rgba(208,198,231,.19),#0000),radial-gradient(31px 20px,rgba(208,198,231,.18),#0000),radial-gradient(20px 13px,rgba(208,198,231,.18),#0000),radial-gradient(62px 22px,rgba(208,198,231,.36),#0000),radial-gradient(45px 42px,#eee9f7 84%,#0000),radial-gradient(15px,#eee9f7 77%,#0000),radial-gradient(17px,#eee9f7 82%,#0000),radial-gradient(19px,#eee9f7 84%,#0000),radial-gradient(17px,#eee9f7 71%,#0000),radial-gradient(13px,#eee9f7 55%,#0000),radial-gradient(15px,#eee9f7 80%,#0000),radial-gradient(29px 27px,#eee9f7 75%,#0000),radial-gradient(12px,#eee9f7 74%,#0000),radial-gradient(11px,#eee9f7 71%,#0000),radial-gradient(6px,#eee9f7 20%,#0000),radial-gradient(29px 21px,#eee9f7 68%,#0000),radial-gradient(12px,#eee9f7 65%,#0000),radial-gradient(6px,#eee9f7 52%,#0000),radial-gradient(42px 18px,#fff3,#0000),radial-gradient(30px 11px,#fff2,#0000),radial-gradient(16px 9px,#fff2,#0000),radial-gradient(11px 7px,#fff3,#0000),radial-gradient(12px 7px,#fff3,#0000),radial-gradient(76px 19px,rgba(206,197,231,.36),#0000),radial-gradient(52px 35px,#eae5f6 65%,#0000),radial-gradient(13px,#eae5f6 58%,#0000),radial-gradient(13px,#eae5f6 57%,#0000),radial-gradient(19px,#eae5f6 71%,#0000),radial-gradient(13px,#eae5f6 58%,#0000),radial-gradient(36px 21px,#eae5f6 42%,#0000),radial-gradient(34.8px 3.2px,rgba(234,229,246,.58),rgba(234,229,246,.46) 35%,rgba(234,229,246,.17) 70%,#0000),radial-gradient(11px 7px,#fff4,#0000),radial-gradient(5.6px 3.2px,#fff4,#0000),radial-gradient(16px 10px,#eee9f7 30%,#0000),radial-gradient(6px,#eee9f7 44%,#0000),radial-gradient(16px,#eee9f7 54%,#0000),radial-gradient(6px,#eee9f7 50%,#0000),radial-gradient(3.6px,#eee9f7 20%,#0000),radial-gradient(3.6px,#eee9f7 20%,#0000),radial-gradient(4.1px,#eee9f7 21%,#0000),radial-gradient(4.3px,#eee9f7 20%,#0000),radial-gradient(7.9px 3.4px,#fff5,#0000),radial-gradient(10px 6px,#fff6,#0000),radial-gradient(12px 6px,#ece7f6 20%,#0000),radial-gradient(14px 13px,#ece7f6 43%,#0000),radial-gradient(3.2px,#ece7f6 20%,#0000),radial-gradient(3.9px,#ece7f6 20%,#0000),radial-gradient(26px 16px,#fff6,#0000),radial-gradient(17px 11px,#fff4,#0000),radial-gradient(16px 10px,#fff4,#0000),radial-gradient(12px 7px,#fff5,#0000),radial-gradient(13px 7px,#fff4,#0000),radial-gradient(13px 8px,#fff6,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(8.3px 4.8px,#fff2,#0000),radial-gradient(11.4px 4px,rgba(208,196,229,.18),#0000),radial-gradient(11.7px 4.1px,rgba(208,196,229,.22),#0000),radial-gradient(12.5px 4.4px,rgba(208,196,229,.19),#0000),radial-gradient(25px 16px,rgba(208,196,229,.18),#0000),radial-gradient(17px 11px,rgba(208,196,229,.18),#0000),radial-gradient(16px 10px,rgba(208,196,229,.18),#0000),radial-gradient(51px 19px,rgba(208,196,229,.36),#0000),radial-gradient(38px 35px,#efe7f5 84%,#0000),radial-gradient(16px,#efe7f5 81%,#0000),radial-gradient(14px,#efe7f5 82%,#0000),radial-gradient(15px,#efe7f5 82%,#0000),radial-gradient(12px,#efe7f5 64%,#0000),radial-gradient(9px,#efe7f5 44%,#0000),radial-gradient(10px,#efe7f5 73%,#0000),radial-gradient(25px 24px,#efe7f5 76%,#0000),radial-gradient(11px,#efe7f5 76%,#0000),radial-gradient(19px,#efe7f5 71%,#0000),radial-gradient(22px,#efe7f5 73%,#0000),radial-gradient(10px,#efe7f5 69%,#0000),radial-gradient(6px,#efe7f5 20%,#0000),radial-gradient(13px 12px,#efe7f5 54%,#0000),radial-gradient(4.9px,#efe7f5 47%,#0000),radial-gradient(3.6px,#efe7f5 20%,#0000),radial-gradient(23px 14px,#fff5,#0000),radial-gradient(16px 10px,#fff4,#0000),radial-gradient(9px 5px,#fff5,#0000),radial-gradient(11px 6px,#fff6,#0000),radial-gradient(11px 6px,#fff4,#0000),radial-gradient(8.3px 4.8px,#fff5,#0000),radial-gradient(5.8px 3.4px,#fff4,#0000),radial-gradient(8.8px 3.1px,rgba(212,201,232,.25),#0000),radial-gradient(10.3px 3.6px,rgba(212,201,232,.22),#0000),radial-gradient(9.9px 3.4px,rgba(212,201,232,.21),#0000),radial-gradient(46px 14px,rgba(212,201,232,.36),#0000),radial-gradient(32px 31px,#ede6f5 84%,#0000),radial-gradient(12px,#ede6f5 81%,#0000),radial-gradient(11px,#ede6f5 79%,#0000),radial-gradient(13px,#ede6f5 82%,#0000),radial-gradient(12px,#ede6f5 78%,#0000),radial-gradient(11px,#ede6f5 79%,#0000),radial-gradient(22px,#ede6f5 77%,#0000),radial-gradient(8px,#ede6f5 63%,#0000),radial-gradient(10px,#ede6f5 76%,#0000),radial-gradient(5px,#ede6f5 20%,#0000),radial-gradient(5.9px 3.6px,#fff5,#0000),radial-gradient(1.9px at 483px,#ece7f6 20%,#0000),radial-gradient(28px 6px,#fff4,#0000),radial-gradient(48px 10px,#fff5,#0000),radial-gradient(25px 6px,#fff4,#0000),radial-gradient(10px 6px,#fff3,#0000),radial-gradient(15px 9px,#fff5,#0000),radial-gradient(10px 6px,#fff5,#0000),radial-gradient(15px 9px,#fff4,#0000),radial-gradient(141px 10px,rgba(205,195,230,.36),#0000),radial-gradient(139px 6px,#ebe6f6 20%,#0000),radial-gradient(34px 10px,#ebe6f6 41%,#0000),radial-gradient(6px,#ebe6f6 57%,#0000),radial-gradient(34px 13px,#ebe6f6 54%,#0000),radial-gradient(11px,#ebe6f6 76%,#0000),radial-gradient(58px 20px,#ebe6f6 71%,#0000),radial-gradient(14px,#ebe6f6 81%,#0000),radial-gradient(18px,#ebe6f6 85%,#0000),radial-gradient(12px,#ebe6f6 78%,#0000),radial-gradient(18px,#ebe6f6 85%,#0000),radial-gradient(15px,#ebe6f6 82%,#0000),radial-gradient(31px 11px,#ebe6f6 47%,#0000),radial-gradient(6px,#ebe6f6 53%,#0000),radial-gradient(25px 15px,#fff6,#0000),radial-gradient(17px 10px,#fff4,#0000),radial-gradient(15px 9px,#fff4,#0000),radial-gradient(11px 6px,#fff5,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(13.8px 4.8px,rgba(210,197,230,.2),#0000),radial-gradient(37px 15px,rgba(210,197,230,.36),#0000),radial-gradient(36px 35px,#ede4f3 81%,#0000),radial-gradient(15px,#ede4f3 77%,#0000),radial-gradient(17px,#ede4f3 83%,#0000),radial-gradient(12px,#ede4f3 76%,#0000),radial-gradient(25px 23px,#ede4f3 71%,#0000),radial-gradient(8px,#ede4f3 57%,#0000),radial-gradient(11px,#ede4f3 72%,#0000),radial-gradient(5px,#ede4f3 20%,#0000),radial-gradient(7px,#ede4f3 20%,#0000),radial-gradient(8px,#ede4f3 64%,#0000),radial-gradient(25px 15px,#fff5,#0000),radial-gradient(14px 8px,#fff3,#0000),radial-gradient(17px 10px,#fff3,#0000),radial-gradient(12px 7px,#fff4,#0000),radial-gradient(12px 7px,#fff4,#0000),radial-gradient(6.5px 3.8px,#fff3,#0000),radial-gradient(5.2px 3px,#fff2,#0000),radial-gradient(5.7px 3.3px,#fff3,#0000),radial-gradient(11.3px 3.9px,rgba(207,197,231,.15),#0000),radial-gradient(11.3px 3.9px,rgba(207,197,231,.12),#0000),radial-gradient(24px 16px,rgba(207,197,231,.18),#0000),radial-gradient(13px 9px,rgba(207,197,231,.18),#0000),radial-gradient(51px 16px,rgba(207,197,231,.36),#0000),radial-gradient(30px,#eae5f6 74%,#0000),radial-gradient(34px 31px,#eae5f6 75%,#0000),radial-gradient(9px,#eae5f6 42%,#0000),radial-gradient(14px,#eae5f6 75%,#0000),radial-gradient(14px,#eae5f6 75%,#0000),radial-gradient(9px,#eae5f6 49%,#0000),radial-gradient(11px,#eae5f6 67%,#0000),radial-gradient(8px,#eae5f6 53%,#0000),radial-gradient(17px,#eae5f6 53%,#0000),radial-gradient(6px,#eae5f6 41%,#0000),radial-gradient(4.8px,#eae5f6 26%,#0000),radial-gradient(6px,#eae5f6 20%,#0000),radial-gradient(23px 21px,#eae5f6 62%,#0000),radial-gradient(7px,#eae5f6 47%,#0000),radial-gradient(7px 3.7px,rgba(234,229,246,.71),rgba(234,229,246,.57) 35%,rgba(234,229,246,.21) 70%,#0000),radial-gradient(10px 5px,rgba(234,229,246,.86),rgba(234,229,246,.69) 35%,rgba(234,229,246,.26) 70%,#0000),radial-gradient(6.9px 4.9px,rgba(234,229,246,.88),rgba(234,229,246,.71) 35%,rgba(234,229,246,.27) 70%,#0000),radial-gradient(11px 6px,rgba(234,229,246,.77),rgba(234,229,246,.62) 35%,rgba(234,229,246,.23) 70%,#0000),radial-gradient(29px 6px,#fff3,#0000),radial-gradient(25px 4.4px,#fff3,#0000),radial-gradient(26px 9px,#fff4,#0000),radial-gradient(27px 6px,#fff3,#0000),radial-gradient(7.7px 4.5px,#fff4,#0000),radial-gradient(10px 6px,#fff3,#0000),radial-gradient(11px 6px,#fff3,#0000),radial-gradient(11px 7px,#fff5,#0000),radial-gradient(10px 6px,#fff3,#0000),radial-gradient(9.1px 3.2px,rgba(205,194,229,.1),#0000),radial-gradient(125px 8px,rgba(205,194,229,.36),#0000),radial-gradient(123px 5px,#ece7f6 20%,#0000),radial-gradient(36px 11px,#ece7f6 49%,#0000),radial-gradient(9px,#ece7f6 70%,#0000),radial-gradient(9px,#ece7f6 71%,#0000),radial-gradient(9px,#ece7f6 71%,#0000),radial-gradient(31px 9px,#ece7f6 35%,#0000),radial-gradient(4.6px,#ece7f6 44%,#0000),radial-gradient(8px,#ece7f6 66%,#0000),radial-gradient(32px 18px,#ece7f6 69%,#0000),radial-gradient(13px,#ece7f6 81%,#0000),radial-gradient(11px,#ece7f6 77%,#0000),radial-gradient(13px,#ece7f6 80%,#0000),radial-gradient(13px,#ece7f6 81%,#0000),radial-gradient(33px 13px,#ece7f6 55%,#0000),radial-gradient(8px,#ece7f6 67%,#0000),radial-gradient(11px,#ece7f6 77%,#0000),radial-gradient(10px,#ece7f6 75%,#0000),radial-gradient(19px 12px,#fff7,#0000),radial-gradient(11px 7px,#fff4,#0000),radial-gradient(7.5px 4.4px,#fff7,#0000),radial-gradient(9px 5px,#fff7,#0000),radial-gradient(9px,#eee6f4 67%,#0000),radial-gradient(11px,#eee6f4 73%,#0000),radial-gradient(14px,#eee6f4 54%,#0000),radial-gradient(4.6px,#eee6f4 38%,#0000),radial-gradient(4.4px,#eee6f4 20%,#0000),radial-gradient(18px 11px,#fff5,#0000),radial-gradient(14px 8px,#fff4,#0000),radial-gradient(8.2px 4.8px,#fff4,#0000),radial-gradient(7.8px 4.5px,#fff3,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(7.8px 4.5px,#fff5,#0000),radial-gradient(5.4px 3.1px,#fff3,#0000),radial-gradient(7.6px 2.7px,rgba(207,195,229,.18),#0000),radial-gradient(7.2px 2.5px,rgba(207,195,229,.23),#0000),radial-gradient(18px 12px,rgba(207,195,229,.18),#0000),radial-gradient(13px 9px,rgba(207,195,229,.18),#0000),radial-gradient(41px 13px,rgba(207,195,229,.36),#0000),radial-gradient(22px,#ede5f4 71%,#0000),radial-gradient(10px,#ede5f4 69%,#0000),radial-gradient(10px,#ede5f4 69%,#0000),radial-gradient(9px,#ede5f4 67%,#0000),radial-gradient(17px,#ede5f4 61%,#0000),radial-gradient(20px 18px,#ede5f4 64%,#0000),radial-gradient(9px,#ede5f4 67%,#0000),radial-gradient(6px,#ede5f4 53%,#0000),radial-gradient(6px,#ede5f4 20%,#0000),radial-gradient(10px 9px,#ede5f4 29%,#0000),radial-gradient(3.4px,#ede5f4 20%,#0000),radial-gradient(2.3px,#ede5f4 20%,#0000),radial-gradient(3.1px,#ede5f4 20%,#0000),radial-gradient(20px 12px,#fff6,#0000),radial-gradient(17px 10px,#fff5,#0000),radial-gradient(10px 6px,#fff5,#0000),radial-gradient(8.5px 4.9px,#fff5,#0000),radial-gradient(7.6px 4.4px,#fff6,#0000),radial-gradient(10px 6px,#fff7,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(8.9px 3.1px,rgba(210,197,230,.26),#0000),radial-gradient(7.9px 2.8px,rgba(210,197,230,.21),#0000),radial-gradient(7.1px 2.5px,rgba(210,197,230,.22),#0000),radial-gradient(19px 12px,rgba(210,197,230,.18),#0000),radial-gradient(16px 10px,rgba(210,197,230,.18),#0000),radial-gradient(33px 17px,rgba(210,197,230,.36),#0000),radial-gradient(24px,#efe6f4 73%,#0000),radial-gradient(29px,#efe6f4 78%,#0000),radial-gradient(10px,#efe6f4 52%,#0000),radial-gradient(9px,#efe6f4 67%,#0000),radial-gradient(11px,#efe6f4 74%,#0000),radial-gradient(10px,#efe6f4 71%,#0000),radial-gradient(8px,#efe6f4 20%,#0000),radial-gradient(8px,#efe6f4 27%,#0000),radial-gradient(11px,#efe6f4 74%,#0000),radial-gradient(20px,#efe6f4 68%,#0000),radial-gradient(22px 21px,#efe6f4 70%,#0000),radial-gradient(11px,#efe6f4 74%,#0000),radial-gradient(10px,#efe6f4 72%,#0000),radial-gradient(5px,#efe6f4 20%,#0000),radial-gradient(24.3px 4.3px,rgba(239,230,244,.6),rgba(239,230,244,.48) 35%,rgba(239,230,244,.18) 70%,#0000),radial-gradient(14px 8px,#fff6,#0000),radial-gradient(12px 7px,#fff5,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(6.4px 3.7px,#fff5,#0000),radial-gradient(5.9px 2.1px,rgba(212,199,230,.26),#0000),radial-gradient(27px 14px,rgba(212,199,230,.36),#0000),radial-gradient(17px,#efe5f4 74%,#0000),radial-gradient(19px 17px,#efe5f4 75%,#0000),radial-gradient(6px,#efe5f4 52%,#0000),radial-gradient(7px,#efe5f4 73%,#0000),radial-gradient(7px,#efe5f4 69%,#0000),radial-gradient(4.5px,#efe5f4 24%,#0000),radial-gradient(5px,#efe5f4 63%,#0000),radial-gradient(4.3px,#efe5f4 22%,#0000),radial-gradient(14px,#efe5f4 69%,#0000),radial-gradient(7px,#efe5f4 60%,#0000),radial-gradient(4.3px,#efe5f4 20%,#0000),radial-gradient(4.8px,#efe5f4 59%,#0000),radial-gradient(11px,#efe5f4 59%,#0000),radial-gradient(3.6px,#efe5f4 44%,#0000),radial-gradient(3.2px,#efe5f4 20%,#0000),radial-gradient(11.6px 3.6px,rgba(239,229,244,.59),rgba(239,229,244,.47) 35%,rgba(239,229,244,.18) 70%,#0000),radial-gradient(15px 9px,#fff5,#0000),radial-gradient(16px 8px,#fff4,#0000),radial-gradient(17px 10px,#fff5,#0000),radial-gradient(22.1px 4.3px,#fff3,#0000),radial-gradient(4.6px 2.7px,#fff5,#0000),radial-gradient(8.3px 4.8px,#fff3,#0000),radial-gradient(5.6px 3.2px,#fff4,#0000),radial-gradient(5.7px 3.3px,#fff5,#0000),radial-gradient(5.9px 3.4px,#fff5,#0000),radial-gradient(5.2px 1.8px at 426.8px,rgba(209,197,230,.15),#0000),radial-gradient(5.3px 1.9px at 438.8px,rgba(209,197,230,.12),#0000),radial-gradient(61px 10px,rgba(209,197,230,.36),#0000),radial-gradient(22px 21px,#efe6f4 72%,#0000),radial-gradient(6px,#efe6f4 20%,#0000),radial-gradient(5px,#efe6f4 49%,#0000),radial-gradient(5px,#efe6f4 20%,#0000),radial-gradient(5px,#efe6f4 20%,#0000),radial-gradient(19px 15px,#efe6f4 61%,#0000),radial-gradient(10px,#efe6f4 72%,#0000),radial-gradient(20px,#efe6f4 70%,#0000),radial-gradient(23px 22px,#efe6f4 73%,#0000),radial-gradient(7px,#efe6f4 59%,#0000),radial-gradient(6px,#efe6f4 58%,#0000),radial-gradient(7px,#efe6f4 50%,#0000),radial-gradient(7px,#efe6f4 32%,#0000),radial-gradient(7px,#efe6f4 60%,#0000),radial-gradient(27px 9px,#efe6f4 31%,#0000),radial-gradient(7px,#efe6f4 63%,#0000),radial-gradient(14px 9px,#fff6,#0000),radial-gradient(11px 7px,#fff5,#0000),radial-gradient(8px 5px,#fff4,#0000),radial-gradient(8px 4.7px,#fff6,#0000),radial-gradient(7.8px 4.5px,#fff6,#0000),radial-gradient(5.1px 3px,#fff7,#0000),radial-gradient(6px 3.5px,#fff4,#0000),radial-gradient(7.5px 2.6px,rgba(211,201,232,.25),#0000),radial-gradient(7.3px 2.5px,rgba(211,201,232,.23),#0000),radial-gradient(4.8px 1.7px at 484px,rgba(211,201,232,.21),#0000),radial-gradient(14px 9px,rgba(211,201,232,.18),#0000),radial-gradient(11px 7px,rgba(211,201,232,.18),#0000),radial-gradient(30px 12px,rgba(211,201,232,.36),#0000),radial-gradient(18px,#ede7f6 72%,#0000),radial-gradient(20px 19px,#ede7f6 74%,#0000),radial-gradient(6px,#ede7f6 48%,#0000),radial-gradient(9px,#ede7f6 76%,#0000),radial-gradient(9px,#ede7f6 75%,#0000),radial-gradient(6px,#ede7f6 61%,#0000),radial-gradient(6px,#ede7f6 26%,#0000),radial-gradient(13px,#ede7f6 63%,#0000),radial-gradient(15px,#ede7f6 67%,#0000),radial-gradient(7px,#ede7f6 68%,#0000),radial-gradient(3.5px,#ede7f6 20%,#0000),radial-gradient(4.5px,#ede7f6 50%,#0000),radial-gradient(10px,#ede7f6 51%,#0000),radial-gradient(12px 11px,#ede7f6 53%,#0000),radial-gradient(4.3px,#ede7f6 48%,#0000),radial-gradient(3.4px,#ede7f6 20%,#0000),radial-gradient(8px 7px,#ede7f6 30%,#0000),radial-gradient(1.6px at 508.9px,#ede7f6 20%,#0000),radial-gradient(2.4px,#ede7f6 20%,#0000),radial-gradient(12.7px 2.8px,rgba(237,231,246,.49),rgba(237,231,246,.39) 35%,rgba(237,231,246,.15) 70%,#0000),radial-gradient(11px 6px,#fff6,#0000),radial-gradient(8px 5px,#fff5,#0000),radial-gradient(6.5px 3.9px,#fff4,#0000),radial-gradient(6.3px 3.7px,#fff5,#0000),radial-gradient(5.9px 2px,rgba(208,197,231,.24),#0000),radial-gradient(21px 7px,rgba(208,197,231,.36),#0000),radial-gradient(15px,#eae4f5 63%,#0000),radial-gradient(7px,#eae4f5 66%,#0000),radial-gradient(3.9px,#eae4f5 37%,#0000),radial-gradient(5px,#eae4f5 53%,#0000),radial-gradient(13px,#eae4f5 57%,#0000),radial-gradient(4.5px,#eae4f5 46%,#0000),radial-gradient(2.5px,#eae4f5 20%,#0000),radial-gradient(3.7px,#eae4f5 20%,#0000),radial-gradient(4.2px,#eae4f5 42%,#0000),radial-gradient(9px,#eae4f5 42%,#0000),radial-gradient(3.1px,#eae4f5 22%,#0000),radial-gradient(18px 7px,#fff2,#0000),radial-gradient(26px 10px,rgba(208,196,230,.36),#0000),radial-gradient(21px 15px,#ebe3f4 20%,#0000),linear-gradient(#0000,rgba(241,220,236,.4) 60%),radial-gradient(156.5px 8.3px,rgba(242,222,236,.356),rgba(242,222,236,.285) 35%,rgba(242,222,236,.107) 70%,#0000),radial-gradient(123.4px 10.7px,rgba(242,222,236,.413),rgba(242,222,236,.33) 35%,rgba(242,222,236,.124) 70%,#0000),radial-gradient(91.6px 8.1px,rgba(242,222,236,.414),rgba(242,222,236,.331) 35%,rgba(242,222,236,.124) 70%,#0000),radial-gradient(77.7px 13px,rgba(242,222,236,.384),rgba(242,222,236,.307) 35%,rgba(242,222,236,.115) 70%,#0000),radial-gradient(10px 6px,#fff4,#0000),radial-gradient(8.5px 3.7px,#fff3,#0000),radial-gradient(6.9px 4.2px,#fff3,#0000),radial-gradient(3.7px 1.3px at 344.8px,rgba(213,182,212,.11),#0000),radial-gradient(25px 6px,rgba(213,182,212,.34),#0000),radial-gradient(24.2px 4px,#f3dae6 20%,#0000),radial-gradient(15px 14px,#f3dae6 43%,#0000),radial-gradient(3.7px,#f3dae6 20%,#0000),radial-gradient(4.6px,#f3dae6 23%,#0000),radial-gradient(3.5px,#f3dae6 20%,#0000),radial-gradient(10px 7px,#f3dae6 20%,#0000),radial-gradient(8px,#f3dae6 20%,#0000),radial-gradient(10px 9px,#f3dae6 20%,#0000),radial-gradient(2.5px,#f3dae6 20%,#0000),radial-gradient(2.2px,#f3dae6 20%,#0000),radial-gradient(2.6px,#f3dae6 20%,#0000),radial-gradient(9px 7px,#f1d9e7 20%,#0000),radial-gradient(9.2px 3.4px,#fff3,#0000),radial-gradient(11px 7px,#fff4,#0000),radial-gradient(3.6px 1.3px at 452.2px,rgba(206,175,210,.1),#0000),radial-gradient(32px 6px,rgba(206,175,210,.34),#0000),radial-gradient(31.2px 4px,#efd8e7 20%,#0000),radial-gradient(11px 7px,#efd8e7 20%,#0000),radial-gradient(13px,#efd8e7 34%,#0000),radial-gradient(16px 15px,#efd8e7 43%,#0000),radial-gradient(4px,#efd8e7 20%,#0000),radial-gradient(5px,#efd8e7 26%,#0000),radial-gradient(4.5px,#efd8e7 20%,#0000),radial-gradient(10px 5px,#efd8e7 20%,#0000),radial-gradient(11px 5px,#efd8e7 20%,#0000),radial-gradient(21px 13px,#fff5,#0000),radial-gradient(12px 7px,#fff4,#0000),radial-gradient(11px 7px,#fff4,#0000),radial-gradient(10.5px 3.7px,rgba(209,179,213,.2),#0000),radial-gradient(9.7px 3.4px,rgba(209,179,213,.2),#0000),radial-gradient(20px 13px,rgba(209,179,213,.17),#0000),radial-gradient(55px 20px,rgba(209,179,213,.34),#0000),radial-gradient(28px,#ecd5e8 71%,#0000),radial-gradient(29px,#ecd5e8 72%,#0000),radial-gradient(12px,#ecd5e8 46%,#0000),radial-gradient(13px,#ecd5e8 72%,#0000),radial-gradient(12px,#ecd5e8 70%,#0000),radial-gradient(10px,#ecd5e8 64%,#0000),radial-gradient(15px,#ecd5e8 45%,#0000),radial-gradient(22px 13px,#ecd5e8 37%,#0000),radial-gradient(13px 8px,#fff6,#0000),radial-gradient(9px 5px,#fff5,#0000),radial-gradient(7px 4.1px,#fff7,#0000),radial-gradient(6.5px 2.3px,rgba(210,179,211,.21),#0000),radial-gradient(30px 9px,rgba(210,179,211,.34),#0000),radial-gradient(29.2px 4.3px,#f1d9e6 20%,#0000),radial-gradient(16px,#f1d9e6 40%,#0000),radial-gradient(19px 18px,#f1d9e6 44%,#0000),radial-gradient(8px,#f1d9e6 45%,#0000),radial-gradient(4.7px,#f1d9e6 20%,#0000),radial-gradient(6px,#f1d9e6 21%,#0000),radial-gradient(11px,#f1d9e6 20%,#0000),radial-gradient(13px 11px,#f1d9e6 20%,#0000),radial-gradient(3.6px,#f1d9e6 20%,#0000),radial-gradient(11px 7px,#f1d9e6 20%,#0000),radial-gradient(22px 13px,#fff5,#0000),radial-gradient(17px 10px,#fff4,#0000),radial-gradient(12px 7px,#fff5,#0000),radial-gradient(7.7px 4.5px,#fff3,#0000),radial-gradient(11.4px 4px,rgba(206,176,210,.18),#0000),radial-gradient(9px 3.2px,rgba(206,176,210,.16),#0000),radial-gradient(21px 14px,rgba(206,176,210,.17),#0000),radial-gradient(34px 15px,rgba(206,176,210,.34),#0000),radial-gradient(27px,#efd8e7 69%,#0000),radial-gradient(31px 28px,#efd8e7 71%,#0000),radial-gradient(14px,#efd8e7 74%,#0000),radial-gradient(11px,#efd8e7 67%,#0000),radial-gradient(9px,#efd8e7 56%,#0000),radial-gradient(21px,#efd8e7 61%,#0000),radial-gradient(24px 23px,#efd8e7 65%,#0000),radial-gradient(9px,#efd8e7 58%,#0000),radial-gradient(8px,#efd8e7 54%,#0000),radial-gradient(9px,#efd8e7 20%,#0000),radial-gradient(3.3px,#efd8e7 20%,#0000),radial-gradient(23.8px 4.1px,rgba(239,216,231,.6),rgba(239,216,231,.48) 35%,rgba(239,216,231,.18) 70%,#0000),radial-gradient(20px 12px,#fff5,#0000),radial-gradient(10px 6px,#fff5,#0000),radial-gradient(9.5px 3.3px,rgba(212,182,213,.25),#0000),radial-gradient(7.6px 2.7px,rgba(212,182,213,.17),#0000),radial-gradient(20px 13px,rgba(212,182,213,.17),#0000),radial-gradient(44px 14px,rgba(212,182,213,.34),#0000),radial-gradient(25px,#f1d9e7 68%,#0000),radial-gradient(29px 28px,#f1d9e7 72%,#0000),radial-gradient(11px,#f1d9e7 56%,#0000),radial-gradient(12px,#f1d9e7 70%,#0000),radial-gradient(9px,#f1d9e7 62%,#0000),radial-gradient(9px,#f1d9e7 61%,#0000),radial-gradient(19px 14px,#f1d9e7 44%,#0000),radial-gradient(6px,#f1d9e7 44%,#0000),radial-gradient(18px 13px,#f1d9e7 39%,#0000),radial-gradient(30px 12px,#fff3,#0000),radial-gradient(44px 13px,rgba(210,180,212,.34),#0000),radial-gradient(44px 8px,#f0d9e7 20%,#0000),radial-gradient(37px 24px,#f0d9e7 20%,#0000),radial-gradient(27px 13px,#f0d9e7 20%,#0000),radial-gradient(22.6px 3.4px,rgba(240,217,231,.48),rgba(240,217,231,.38) 35%,rgba(240,217,231,.14) 70%,#0000),radial-gradient(14px 9px,#fff6,#0000),radial-gradient(9px 6px,#fff4,#0000),radial-gradient(6.4px 3.7px,#fff4,#0000),radial-gradient(6px 2.1px,rgba(209,179,214,.25),#0000),radial-gradient(6px 2.1px,rgba(209,179,214,.21),#0000),radial-gradient(14px 9px,rgba(209,179,214,.17),#0000),radial-gradient(28px 9px,rgba(209,179,214,.34),#0000),radial-gradient(17px,#ecd5e8 46%,#0000),radial-gradient(20px 18px,#ecd5e8 49%,#0000),radial-gradient(7px,#ecd5e8 44%,#0000),radial-gradient(4.8px,#ecd5e8 20%,#0000),radial-gradient(7px,#ecd5e8 44%,#0000),radial-gradient(11px,#ecd5e8 20%,#0000),radial-gradient(14px 12px,#ecd5e8 24%,#0000),radial-gradient(3.5px,#ecd5e8 20%,#0000),radial-gradient(4.1px,#ecd5e8 20%,#0000),radial-gradient(11px 6px,#ecd5e8 20%,#0000),radial-gradient(16.7px 4.3px,rgba(236,213,232,.43),rgba(236,213,232,.35) 35%,rgba(236,213,232,.13) 70%,#0000),radial-gradient(12px 8px,#fff5,#0000),radial-gradient(4px 1.4px at 365.1px,rgba(211,182,213,.21),#0000),radial-gradient(21px 10px,rgba(211,182,213,.34),#0000),radial-gradient(15px,#efd8e7 34%,#0000),radial-gradient(17px,#efd8e7 39%,#0000),radial-gradient(5px,#efd8e7 20%,#0000),radial-gradient(3.4px,#efd8e7 20%,#0000),radial-gradient(13px 10px,#efd8e7 20%,#0000),radial-gradient(13px 8px,#fff5,#0000),radial-gradient(10px 6px,#fff4,#0000),radial-gradient(6.6px 3.9px,#fff4,#0000),radial-gradient(6.2px 2.2px,rgba(208,179,212,.24),#0000),radial-gradient(24px 11px,rgba(208,179,212,.34),#0000),radial-gradient(16px,#ecd6e7 46%,#0000),radial-gradient(19px,#ecd6e7 53%,#0000),radial-gradient(8px,#ecd6e7 48%,#0000),radial-gradient(6px,#ecd6e7 36%,#0000),radial-gradient(12px,#ecd6e7 26%,#0000),radial-gradient(14px 13px,#ecd6e7 32%,#0000),radial-gradient(3.5px,#ecd6e7 20%,#0000),radial-gradient(4.6px,#ecd6e7 20%,#0000),radial-gradient(9px 5px,#ecd6e7 20%,#0000),radial-gradient(5.1px 3.1px,#fff5,#0000),radial-gradient(7.1px 3.7px,rgba(210,180,214,.34),#0000),radial-gradient(6px,#ebd5e9 20%,#0000),radial-gradient(7px 6px,#ebd5e9 20%,#0000),radial-gradient(1.4px at 385.4px,#ebd5e9 20%,#0000),radial-gradient(1.8px at 376.2px,#ebd5e9 20%,#0000),radial-gradient(3.3px,#ebd5e9 20%,#0000),radial-gradient(3.9px,#ebd5e9 20%,#0000),radial-gradient(1.1px at 372.3px,#ebd5e9 19%,#0000),radial-gradient(.8px at 371.9px,#ebd5e9 -15%,#0000),radial-gradient(17px 10px,#fff4,#0000),radial-gradient(13px 8px,#fff3,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(8.1px 2.8px,rgba(205,174,209,.16),#0000),radial-gradient(16px 11px,rgba(205,174,209,.17),#0000),radial-gradient(33px 11px,rgba(205,174,209,.34),#0000),radial-gradient(21px,#efd8e7 50%,#0000),radial-gradient(23px 21px,#efd8e7 51%,#0000),radial-gradient(10px,#efd8e7 54%,#0000),radial-gradient(7px,#efd8e7 33%,#0000),radial-gradient(15px,#efd8e7 33%,#0000),radial-gradient(18px,#efd8e7 42%,#0000),radial-gradient(4.6px,#efd8e7 20%,#0000),radial-gradient(15px 8px,#efd8e7 20%,#0000),radial-gradient(6.5px 3.7px,rgba(239,216,231,.88),rgba(239,216,231,.71) 35%,rgba(239,216,231,.26) 70%,#0000),radial-gradient(4.6px 2.7px,rgba(239,216,231,.73),rgba(239,216,231,.59) 35%,rgba(239,216,231,.22) 70%,#0000),radial-gradient(4.5px 3px,rgba(239,216,231,.92),rgba(239,216,231,.73) 35%,rgba(239,216,231,.27) 70%,#0000),radial-gradient(5.9px 4.1px,rgba(239,216,231,.8),rgba(239,216,231,.64) 35%,rgba(239,216,231,.24) 70%,#0000),radial-gradient(19.1px 4.8px,rgba(239,216,231,.51),rgba(239,216,231,.41) 35%,rgba(239,216,231,.15) 70%,#0000),radial-gradient(33px 13px,#fff3,#0000),radial-gradient(22px 8px,#fff2,#0000),radial-gradient(32px 13px,rgba(209,179,213,.17),#0000),radial-gradient(62px 12px,rgba(209,179,213,.34),#0000),radial-gradient(61px 7px,#ecd5e8 20%,#0000),radial-gradient(40px 25px,#ecd5e8 20%,#0000),radial-gradient(27px 17px,#ecd5e8 20%,#0000),radial-gradient(16px 10px,#fff5,#0000),radial-gradient(11px 7px,#fff5,#0000),radial-gradient(9px 5px,#fff6,#0000),radial-gradient(6.1px 3.5px,#fff4,#0000),radial-gradient(8.3px 2.9px,rgba(207,176,210,.24),#0000),radial-gradient(5.3px 1.9px at 395.9px,rgba(207,176,210,.25),#0000),radial-gradient(15px 10px,rgba(207,176,210,.17),#0000),radial-gradient(28px 11px,rgba(207,176,210,.34),#0000),radial-gradient(19px,#efd8e7 52%,#0000),radial-gradient(24px 23px,#efd8e7 60%,#0000),radial-gradient(10px,#efd8e7 59%,#0000),radial-gradient(7px,#efd8e7 36%,#0000),radial-gradient(13px,#efd8e7 29%,#0000),radial-gradient(15px,#efd8e7 37%,#0000),radial-gradient(7px,#efd8e7 40%,#0000),radial-gradient(3.9px,#efd8e7 20%,#0000),radial-gradient(6px,#efd8e7 26%,#0000),radial-gradient(13px,#efd8e7 30%,#0000),radial-gradient(16px 14px,#efd8e7 34%,#0000),radial-gradient(4.3px,#efd8e7 20%,#0000),radial-gradient(3.1px,#efd8e7 20%,#0000),radial-gradient(18px 4.9px,#fff4,#0000),radial-gradient(13px 5px,#fff5,#0000),radial-gradient(16px 7px,#fff5,#0000),radial-gradient(14.4px 4.4px,#fff4,#0000),radial-gradient(7.7px 4.5px,#fff6,#0000),radial-gradient(6.2px 3.6px,#fff5,#0000),radial-gradient(5.7px 2px,rgba(207,176,210,.1),#0000),radial-gradient(15px 8px,rgba(207,176,210,.17),#0000),radial-gradient(48px 7px,rgba(207,176,210,.34),#0000),radial-gradient(47px 4px,#f0d8e7 20%,#0000),radial-gradient(22px 10px,#f0d8e7 20%,#0000),radial-gradient(9px,#f0d8e7 59%,#0000),radial-gradient(16px 11px,#f0d8e7 25%,#0000),radial-gradient(19px 15px,#f0d8e7 45%,#0000),radial-gradient(7px,#f0d8e7 43%,#0000),radial-gradient(7px,#f0d8e7 49%,#0000),radial-gradient(18px 9px,#f0d8e7 20%,#0000),radial-gradient(23px 3.3px,rgba(240,216,231,.42),rgba(240,216,231,.33) 35%,rgba(240,216,231,.12) 70%,#0000),radial-gradient(21.5px 4.2px,#fff4,#0000),radial-gradient(18px 7px,#fff5,#0000),radial-gradient(16.8px 4.8px,#fff4,#0000),radial-gradient(7.8px 4.5px,#fff3,#0000),radial-gradient(7.3px 2.5px,rgba(210,179,211,.1),#0000),radial-gradient(18px 7px,rgba(210,179,211,.17),#0000),radial-gradient(91px 6px,rgba(210,179,211,.34),#0000),radial-gradient(89.4px 4px,#f1d9e6 20%,#0000),radial-gradient(26px 8px,#f1d9e6 20%,#0000),radial-gradient(25px 5px,#f1d9e6 20%,#0000),radial-gradient(22px 13px,#f1d9e6 20%,#0000),radial-gradient(9px,#f1d9e6 46%,#0000),radial-gradient(20px 10px,#f1d9e6 20%,#0000),radial-gradient(11px 7px,#fff5,#0000),radial-gradient(7.2px 4.4px,#fff4,#0000),radial-gradient(6.1px 3.5px,#fff4,#0000),radial-gradient(5.6px 2px,rgba(209,179,211,.23),#0000),radial-gradient(22px 9px,rgba(209,179,211,.34),#0000),radial-gradient(14px,#eed7e7 37%,#0000),radial-gradient(16px 15px,#eed7e7 43%,#0000),radial-gradient(7px,#eed7e7 43%,#0000),radial-gradient(6px,#eed7e7 37%,#0000),radial-gradient(11px,#eed7e7 20%,#0000),radial-gradient(13px 12px,#eed7e7 25%,#0000),radial-gradient(3.3px,#eed7e7 20%,#0000),radial-gradient(20.3px 4.6px,#fff3,#0000),radial-gradient(27px 7px,#fff4,#0000),radial-gradient(7.6px 4.4px,#fff4,#0000),radial-gradient(9px 5px,#fff5,#0000),radial-gradient(26px 7px,rgba(213,183,214,.17),#0000),radial-gradient(99px 7px,rgba(213,183,214,.34),#0000),radial-gradient(97.4px 4.3px,#f1d9e7 20%,#0000),radial-gradient(34px 6px,#f1d9e7 20%,#0000),radial-gradient(25px 9px,#f1d9e7 20%,#0000),radial-gradient(9px,#f1d9e7 55%,#0000),radial-gradient(33px 13px,#f1d9e7 34%,#0000),radial-gradient(10px,#f1d9e7 62%,#0000),radial-gradient(11px,#f1d9e7 63%,#0000),radial-gradient(26px 7px,#f1d9e7 20%,#0000),radial-gradient(22px 6px,#f1d9e7 20%,#0000),radial-gradient(48.7px 3.7px,rgba(241,217,231,.58),rgba(241,217,231,.47) 35%,rgba(241,217,231,.17) 70%,#0000),radial-gradient(11px 6px,#fff6,#0000),radial-gradient(9px 5px,#fff5,#0000),radial-gradient(22px 11px,rgba(212,183,214,.34),#0000),radial-gradient(13px,#f0d8e7 21%,#0000),radial-gradient(14px 13px,#f0d8e7 20%,#0000),radial-gradient(15px 14px,#f0d8e7 26%,#0000),radial-gradient(11px,#f0d8e7 20%,#0000),radial-gradient(12px,#f0d8e7 20%,#0000),radial-gradient(12px 11px,#f0d8e7 20%,#0000),radial-gradient(3.4px,#f0d8e7 20%,#0000),radial-gradient(10px,#f0d8e7 20%,#0000),radial-gradient(3.2px,#f0d8e7 20%,#0000),radial-gradient(4.4px,#f0d8e7 20%,#0000),radial-gradient(5.1px 4.8px,#f0d8e7 20%,#0000),radial-gradient(1.3px at 366.9px,#f0d8e7 20%,#0000),radial-gradient(1.5px at 366.9px,#f0d8e7 20%,#0000),radial-gradient(13px 8px,#fff5,#0000),radial-gradient(9px 6px,#fff4,#0000),radial-gradient(4.3px 1.5px at 355.9px,rgba(209,179,213,.23),#0000),radial-gradient(25px 11px,rgba(209,179,213,.34),#0000),radial-gradient(16px,#ecd5e8 46%,#0000),radial-gradient(19px 17px,#ecd5e8 48%,#0000),radial-gradient(5px,#ecd5e8 24%,#0000),radial-gradient(11px,#ecd5e8 21%,#0000),radial-gradient(12px,#ecd5e8 27%,#0000),radial-gradient(3.4px,#ecd5e8 20%,#0000),radial-gradient(13px 3.7px,rgba(236,213,232,.43),rgba(236,213,232,.34) 35%,rgba(236,213,232,.13) 70%,#0000),radial-gradient(18px 8px,rgba(210,182,215,.34),#0000),radial-gradient(17.4px 4.8px,#ead4e8 20%,#0000),radial-gradient(13px 8px,#ead4e8 20%,#0000),radial-gradient(10px 6px,#ead4e8 20%,#0000),radial-gradient(8px 5px,#ead4e8 20%,#0000),radial-gradient(9px 3px,#fff4,#0000),radial-gradient(12.3px 3.2px,rgba(211,183,215,.34),#0000),radial-gradient(11px 6px,#ead4e8 20%,#0000),radial-gradient(6.9px 4.5px,#ead4e8 20%,#0000),linear-gradient(#0000,rgba(238,216,234,.45) 60%),radial-gradient(28px 9px,rgba(200,185,223,.26),#0000),radial-gradient(23px 15px,#d9ccea 36%,#0000),radial-gradient(9px,#d9ccea 50%,#0000),radial-gradient(10px,#d9ccea 58%,#0000),radial-gradient(22px 15px,#ddceea 33%,#0000),radial-gradient(11px,#ddceea 58%,#0000),radial-gradient(30px 12px,#fff1,#0000),radial-gradient(65px 12px,rgba(199,183,222,.26),#0000),radial-gradient(36px 24px,#dbceea 20%,#0000),radial-gradient(28px 18px,#dbceea 20%,#0000),radial-gradient(30px 14px,#dbceea 20%,#0000),radial-gradient(25.7px 3.7px,rgba(199,183,221,.26),#0000),radial-gradient(29px 5px,rgba(204,189,225,.26),#0000),radial-gradient(28.7px 4px,#ddd0ec 20%,#0000),radial-gradient(11px 7px,#ddd0ec 20%,#0000),radial-gradient(10px 7px,#ddd0ec 20%,#0000),radial-gradient(10px 6px,#ddd0ec 20%,#0000),radial-gradient(35px 13px,#fff1,#0000),radial-gradient(68px 14px,rgba(200,185,223,.26),#0000),radial-gradient(43px 25px,#d8cbea 20%,#0000),radial-gradient(35px 17px,#d8cbea 20%,#0000),radial-gradient(32px 19px,#d8cbea 20%,#0000),radial-gradient(47px 13px,rgba(202,185,223,.26),#0000),radial-gradient(30px 19px,#deceea 25%,#0000),radial-gradient(14px,#deceea 40%,#0000),radial-gradient(11px,#deceea 42%,#0000),radial-gradient(22px 12px,#deceea 20%,#0000),radial-gradient(20px 10px,#deceea 20%,#0000),radial-gradient(23.2px 3.9px,rgba(222,206,234,.5),rgba(222,206,234,.4) 35%,rgba(222,206,234,.15) 70%,#0000),radial-gradient(28px 10px,#fff1,#0000),radial-gradient(54px 10px,rgba(200,185,223,.26),#0000),radial-gradient(34px 20px,#d8ccea 20%,#0000),radial-gradient(19px 11px,#d8ccea 20%,#0000),radial-gradient(20px 9px,#d8ccea 20%,#0000),radial-gradient(40px 11px,rgba(200,184,223,.26),#0000),radial-gradient(22px 15px,#d9ccea 38%,#0000),radial-gradient(11px,#d9ccea 62%,#0000),radial-gradient(9px,#d9ccea 52%,#0000),radial-gradient(15px 9px,#d9ccea 20%,#0000),radial-gradient(16px 10px,#d9ccea 20%,#0000),radial-gradient(14px 8px,#d9ccea 20%,#0000),radial-gradient(32px 8px,#fff2,#0000),radial-gradient(119px 7px,rgba(198,183,221,.26),#0000),radial-gradient(39px 7px,#dbcdea 20%,#0000),radial-gradient(39px 6px,#dbcdea 20%,#0000),radial-gradient(39px 15px,#dbcdea 20%,#0000),radial-gradient(13px,#dbcdea 54%,#0000),radial-gradient(39px 6px,#dbcdea 20%,#0000),radial-gradient(51px 14px,rgba(198,182,221,.26),#0000),radial-gradient(30px 20px,#dbcdea 37%,#0000),radial-gradient(12px,#dbcdea 43%,#0000),radial-gradient(14px,#dbcdea 60%,#0000),radial-gradient(25px 14px,#dbcdea 20%,#0000),radial-gradient(23px 16px,#dbcdea 20%,#0000),radial-gradient(28.5px 3.7px,rgba(219,205,234,.51),rgba(219,205,234,.41) 35%,rgba(219,205,234,.15) 70%,#0000),radial-gradient(22px 7px,#dbcdea 20%,#0000),radial-gradient(22px 11px,rgba(203,188,225,.26),#0000),radial-gradient(16px 11px,#dccfeb 20%,#0000),radial-gradient(13px 8px,#dccfeb 20%,#0000),radial-gradient(27px 6px,#fff2,#0000),radial-gradient(118px 6px,rgba(199,183,222,.26),#0000),radial-gradient(115.2px 4px,#dcceea 20%,#0000),radial-gradient(33px 9px,#dcceea 20%,#0000),radial-gradient(33px 8px,#dcceea 20%,#0000),radial-gradient(33px 11px,#dcceea 20%,#0000),radial-gradient(33px 6px,#dcceea 20%,#0000),radial-gradient(30px 7px,rgba(200,184,222,.26),#0000),radial-gradient(29.2px 4px,#daccea 20%,#0000),radial-gradient(16px 10px,#daccea 20%,#0000),radial-gradient(13px 6px,#daccea 20%,#0000),radial-gradient(34px 10px,rgba(202,186,224,.26),#0000),radial-gradient(18px 11px,#d9cbe9 20%,#0000),radial-gradient(6.9px 3.7px,rgba(203,188,224,.26),#0000),radial-gradient(6.7px 4px,#dccfeb 20%,#0000),radial-gradient(7.4px 4.6px,#dccfeb 20%,#0000),radial-gradient(18px 12px,#dbcdea 20%,#0000),radial-gradient(10.7px 3.3px,#fff2,#0000),radial-gradient(13px 7px,#dbcdea 20%,#0000),radial-gradient(26px 11px,rgba(201,185,223,.26),#0000),radial-gradient(21px 13px,#daccea 26%,#0000),radial-gradient(8px,#daccea 48%,#0000),radial-gradient(8px,#daccea 43%,#0000),radial-gradient(17px 11px,#daccea 20%,#0000),linear-gradient(#0000,rgba(226,210,236,.3) 60%),radial-gradient(18px 8px,#fff2,#0000),radial-gradient(13.5px 4.3px,#fff3,#0000),radial-gradient(112px 9px,rgba(222,206,234,.68),rgba(222,206,234,.54) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(87px 12px,rgba(222,206,234,.71),rgba(222,206,234,.57) 35%,rgba(222,206,234,.21) 70%,#0000),radial-gradient(113px 8px,rgba(222,206,234,.66),rgba(222,206,234,.53) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(25px 17px,rgba(222,206,234,.83),rgba(222,206,234,.66) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(19px 9px,rgba(222,206,234,.83),rgba(222,206,234,.67) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(43px 18px,rgba(222,206,234,.9),rgba(222,206,234,.72) 35%,rgba(222,206,234,.27) 70%,#0000),radial-gradient(43px 18px,rgba(222,206,234,.87),rgba(222,206,234,.69) 35%,rgba(222,206,234,.26) 70%,#0000),radial-gradient(24px 6px,#fff3,#0000),radial-gradient(11px 7px,#fff2,#0000),radial-gradient(96px 8px,rgba(217,204,234,.74),rgba(217,204,234,.59) 35%,rgba(217,204,234,.22) 70%,#0000),radial-gradient(95px 5px,rgba(217,204,234,.76),rgba(217,204,234,.61) 35%,rgba(217,204,234,.23) 70%,#0000),radial-gradient(90px 4.5px,rgba(217,204,234,.71),rgba(217,204,234,.57) 35%,rgba(217,204,234,.21) 70%,#0000),radial-gradient(34px 11px,rgba(217,204,234,.81),rgba(217,204,234,.65) 35%,rgba(217,204,234,.24) 70%,#0000),radial-gradient(15px 13px,rgba(217,204,234,.84),rgba(217,204,234,.67) 35%,rgba(217,204,234,.25) 70%,#0000),radial-gradient(38px 12px,rgba(217,204,234,.79),rgba(217,204,234,.63) 35%,rgba(217,204,234,.24) 70%,#0000),radial-gradient(28px 3.8px,#fff3,#0000),radial-gradient(22.9px 4.5px,#fff2,#0000),radial-gradient(67px 7px,rgba(218,204,234,.71),rgba(218,204,234,.57) 35%,rgba(218,204,234,.21) 70%,#0000),radial-gradient(59px 7px,rgba(218,204,234,.73),rgba(218,204,234,.58) 35%,rgba(218,204,234,.22) 70%,#0000),radial-gradient(60px 5px,rgba(218,204,234,.73),rgba(218,204,234,.58) 35%,rgba(218,204,234,.22) 70%,#0000),radial-gradient(55px 9px,rgba(218,204,234,.66),rgba(218,204,234,.53) 35%,rgba(218,204,234,.2) 70%,#0000),radial-gradient(40px 8px,rgba(218,204,234,.91),rgba(218,204,234,.73) 35%,rgba(218,204,234,.27) 70%,#0000),radial-gradient(33px 9px,rgba(218,204,234,.81),rgba(218,204,234,.65) 35%,rgba(218,204,234,.24) 70%,#0000),radial-gradient(22px 7px,rgba(218,204,234,.93),rgba(218,204,234,.74) 35%,rgba(218,204,234,.28) 70%,#0000),radial-gradient(41px 11px,rgba(218,204,234,.89),rgba(218,204,234,.71) 35%,rgba(218,204,234,.27) 70%,#0000),radial-gradient(13px 7px,#fff2,#0000),radial-gradient(15.8px 3.9px,#fff2,#0000),radial-gradient(74px 9px,rgba(220,205,234,.7),rgba(220,205,234,.56) 35%,rgba(220,205,234,.21) 70%,#0000),radial-gradient(73px 10px,rgba(220,205,234,.7),rgba(220,205,234,.56) 35%,rgba(220,205,234,.21) 70%,#0000),radial-gradient(69px 10px,rgba(220,205,234,.8),rgba(220,205,234,.64) 35%,rgba(220,205,234,.24) 70%,#0000),radial-gradient(18px 14px,rgba(220,205,234,.84),rgba(220,205,234,.67) 35%,rgba(220,205,234,.25) 70%,#0000),radial-gradient(23px 8px,rgba(220,205,234,.79),rgba(220,205,234,.63) 35%,rgba(220,205,234,.24) 70%,#0000),radial-gradient(18px 12px,rgba(220,205,234,.84),rgba(220,205,234,.67) 35%,rgba(220,205,234,.25) 70%,#0000),radial-gradient(29.8px 4.9px,#fff3,#0000),radial-gradient(22.5px 4.9px,#fff2,#0000),radial-gradient(99px 8px,rgba(224,207,235,.74),rgba(224,207,235,.59) 35%,rgba(224,207,235,.22) 70%,#0000),radial-gradient(122px 7px,rgba(224,207,235,.82),rgba(224,207,235,.65) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(119.1px 4.3px,rgba(224,207,235,.82),rgba(224,207,235,.66) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(43px 10px,rgba(224,207,235,.84),rgba(224,207,235,.67) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(32px 10px,rgba(224,207,235,.81),rgba(224,207,235,.64) 35%,rgba(224,207,235,.24) 70%,#0000),radial-gradient(24px 6px,#fff2,#0000),radial-gradient(12.2px 3.9px,#fff3,#0000),radial-gradient(85px 6px,rgba(222,206,234,.7),rgba(222,206,234,.56) 35%,rgba(222,206,234,.21) 70%,#0000),radial-gradient(70px 7px,rgba(222,206,234,.81),rgba(222,206,234,.65) 35%,rgba(222,206,234,.24) 70%,#0000),radial-gradient(97px 7px,rgba(222,206,234,.68),rgba(222,206,234,.54) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(35px 11px,rgba(222,206,234,.8),rgba(222,206,234,.64) 35%,rgba(222,206,234,.24) 70%,#0000),radial-gradient(17px 8px,rgba(222,206,234,.84),rgba(222,206,234,.67) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(26.9px 4.6px,#fff3,#0000),radial-gradient(18.3px 4.2px,#fff3,#0000),radial-gradient(62px 7px,rgba(219,205,234,.67),rgba(219,205,234,.53) 35%,rgba(219,205,234,.2) 70%,#0000),radial-gradient(59px 5px,rgba(219,205,234,.86),rgba(219,205,234,.69) 35%,rgba(219,205,234,.26) 70%,#0000),radial-gradient(70px 8px,rgba(219,205,234,.74),rgba(219,205,234,.59) 35%,rgba(219,205,234,.22) 70%,#0000),radial-gradient(59px 4.9px,rgba(219,205,234,.67),rgba(219,205,234,.54) 35%,rgba(219,205,234,.2) 70%,#0000),radial-gradient(38px 9px,rgba(219,205,234,.84),rgba(219,205,234,.67) 35%,rgba(219,205,234,.25) 70%,#0000),radial-gradient(26px 8px,rgba(219,205,234,.92),rgba(219,205,234,.74) 35%,rgba(219,205,234,.28) 70%,#0000),radial-gradient(24px 13px,rgba(219,205,234,.79),rgba(219,205,234,.63) 35%,rgba(219,205,234,.24) 70%,#0000),linear-gradient(#0000,#d4c5e6 36px);
  background-size: 100% 42px,99.4em 19.1px,151.2em 26.9px,107.9em 19.8px,101.1em 22.3px,160em 26px,160em 18px,160em 12px,160em 10px,160em 10px,160em 7.6px,160em 5.4px,160em 6.6px,160em 5.6px,160em 6px,160em 28px,160em 58px,160em 24px,160em 20px,160em 22px,160em 18px,160em 42px,160em 16px,160em 16px,160em 10px,160em 12px,137.4em 14px,137.4em 18px,137.4em 6.4px,137.4em 5.4px,137.4em 30px,137.4em 12px,137.4em 9.4px,137.4em 40px,137.4em 10px,137.4em 12px,137.4em 28px,137.4em 30px,166em 42px,166em 22px,166em 26px,166em 20px,166em 18px,166em 14px,166em 18px,166em 14px,166em 10px,166em 10px,166em 8.2px,166em 44px,166em 42px,166em 96px,166em 40px,166em 38px,166em 38px,166em 30px,166em 30px,166em 20px,166em 34px,166em 52px,166em 30px,166em 24px,166em 28px,166em 18px,137.4em 40px,137.4em 26px,137.4em 20px,137.4em 20px,137.4em 16px,137.4em 16px,137.4em 12px,137.4em 12px,137.4em 10px,137.4em 9.4px,137.4em 8.4px,137.4em 40px,137.4em 26px,137.4em 44px,137.4em 84px,137.4em 30px,137.4em 34px,137.4em 38px,137.4em 34px,137.4em 26px,137.4em 30px,137.4em 54px,137.4em 24px,137.4em 22px,137.4em 12px,137.4em 42px,137.4em 24px,137.4em 12px,160em 36px,160em 22px,160em 18px,160em 14px,160em 14px,160em 38px,160em 70px,160em 26px,160em 26px,160em 38px,160em 26px,160em 42px,160em 6.4px,85.3em 14px,85.3em 6.4px,85.3em 20px,85.3em 12px,85.3em 32px,85.3em 12px,85.3em 7.2px,85.3em 7.2px,85.3em 8.2px,85.3em 8.6px,82.3em 6.8px,82.3em 12px,82.3em 12px,82.3em 26px,82.3em 6.4px,82.3em 7.8px,85.3em 32px,85.3em 22px,85.3em 20px,85.3em 14px,85.3em 14px,85.3em 16px,85.3em 10px,85.3em 9.6px,85.3em 8px,85.3em 8.2px,85.3em 8.8px,85.3em 32px,85.3em 22px,85.3em 20px,85.3em 38px,85.3em 70px,85.3em 32px,85.3em 28px,85.3em 30px,85.3em 24px,85.3em 18px,85.3em 20px,85.3em 48px,85.3em 22px,85.3em 38px,85.3em 44px,85.3em 20px,85.3em 12px,85.3em 24px,85.3em 9.8px,85.3em 7.2px,166em 28px,166em 20px,166em 10px,166em 12px,166em 12px,166em 9.6px,166em 6.8px,166em 6.2px,166em 7.2px,166em 6.8px,166em 28px,166em 62px,166em 24px,166em 22px,166em 26px,166em 24px,166em 22px,166em 44px,166em 16px,166em 20px,166em 10px,156.6em 7.2px,156.6em 3.8px,85.9em 12px,85.9em 20px,85.9em 12px,85.9em 12px,85.9em 18px,85.9em 12px,85.9em 18px,85.9em 20px,85.9em 12px,85.9em 20px,85.9em 12px,85.9em 26px,85.9em 22px,85.9em 40px,85.9em 28px,85.9em 36px,85.9em 24px,85.9em 36px,85.9em 30px,85.9em 22px,85.9em 12px,137.4em 30px,137.4em 20px,137.4em 18px,137.4em 12px,137.4em 10px,137.4em 9.6px,137.4em 30px,137.4em 70px,137.4em 30px,137.4em 34px,137.4em 24px,137.4em 46px,137.4em 16px,137.4em 22px,137.4em 10px,137.4em 14px,137.4em 16px,156.6em 30px,156.6em 16px,156.6em 20px,156.6em 14px,156.6em 14px,156.6em 7.6px,156.6em 6px,156.6em 6.6px,156.6em 7.8px,156.6em 7.8px,156.6em 32px,156.6em 18px,156.6em 32px,156.6em 60px,156.6em 62px,156.6em 18px,156.6em 28px,156.6em 28px,156.6em 18px,156.6em 22px,156.6em 16px,156.6em 34px,156.6em 12px,156.6em 9.6px,156.6em 12px,156.6em 42px,156.6em 14px,156.6em 7.4px,156.6em 10px,156.6em 9.8px,156.6em 12px,127.8em 12px,127.8em 8.8px,127.8em 18px,127.8em 12px,127.8em 9px,127.8em 12px,127.8em 12px,127.8em 14px,127.8em 12px,127.8em 6.4px,127.8em 16px,127.8em 10px,127.8em 22px,127.8em 18px,127.8em 18px,127.8em 18px,127.8em 18px,127.8em 9.2px,127.8em 16px,127.8em 36px,127.8em 26px,127.8em 22px,127.8em 26px,127.8em 26px,127.8em 26px,127.8em 16px,127.8em 22px,127.8em 20px,85.9em 24px,85.9em 14px,85.9em 8.8px,85.9em 10px,85.9em 18px,85.9em 22px,85.9em 28px,85.9em 9.2px,85.9em 8.8px,85.3em 22px,85.3em 16px,85.3em 9.6px,85.3em 9px,85.3em 10px,85.3em 9px,85.3em 6.2px,85.3em 5.4px,85.3em 5px,85.3em 24px,85.3em 18px,85.3em 26px,85.3em 44px,85.3em 20px,85.3em 20px,85.3em 18px,85.3em 34px,85.3em 36px,85.3em 18px,85.3em 12px,85.3em 12px,85.3em 18px,85.3em 6.8px,85.3em 4.6px,85.3em 6.2px,82.3em 24px,82.3em 20px,82.3em 12px,82.3em 9.8px,82.3em 8.8px,82.3em 12px,82.3em 10px,82.3em 6.2px,82.3em 5.6px,82.3em 5px,82.3em 24px,82.3em 20px,82.3em 34px,82.3em 48px,82.3em 58px,82.3em 20px,82.3em 18px,82.3em 22px,82.3em 20px,82.3em 16px,82.3em 16px,82.3em 22px,82.3em 40px,82.3em 42px,82.3em 22px,82.3em 20px,82.3em 10px,82.3em 8.6px,127.8em 16px,127.8em 14px,127.8em 10px,127.8em 7.4px,127.8em 4.2px,127.8em 28px,127.8em 34px,127.8em 34px,127.8em 12px,127.8em 14px,127.8em 14px,127.8em 9px,127.8em 10px,127.8em 8.6px,127.8em 28px,127.8em 14px,127.8em 8.6px,127.8em 9.6px,127.8em 22px,127.8em 7.2px,127.8em 6.4px,127.8em 7.2px,82.1em 18px,82.1em 16px,82.1em 20px,82.1em 8.6px,82.1em 5.4px,82.1em 9.6px,82.1em 6.4px,82.1em 6.6px,82.1em 6.8px,82.1em 3.6px,82.1em 3.8px,82.1em 20px,82.1em 42px,82.1em 12px,82.1em 10px,82.1em 10px,82.1em 10px,82.1em 30px,82.1em 20px,82.1em 40px,82.1em 44px,82.1em 14px,82.1em 12px,82.1em 14px,82.1em 14px,82.1em 14px,82.1em 18px,82.1em 14px,82.3em 18px,82.3em 14px,82.3em 10px,82.3em 9.4px,82.3em 9px,82.3em 6px,82.3em 7px,82.3em 5.2px,82.3em 5px,82.3em 3.4px,82.3em 18px,82.3em 14px,82.3em 24px,82.3em 36px,82.3em 38px,82.3em 12px,82.3em 18px,82.3em 18px,82.3em 12px,82.3em 12px,82.3em 26px,82.3em 30px,82.3em 14px,82.3em 7px,82.3em 9px,82.3em 20px,82.3em 22px,82.3em 8.6px,82.3em 6.8px,82.3em 14px,82.3em 3.2px,82.3em 4.8px,82.3em 5.6px,82.1em 12px,82.1em 10px,82.1em 7.8px,82.1em 7.4px,82.1em 4px,82.1em 14px,82.1em 30px,82.1em 14px,82.1em 7.8px,82.1em 10px,82.1em 26px,82.1em 9px,82.1em 5px,82.1em 7.4px,82.1em 8.4px,82.1em 18px,82.1em 6.2px,156.6em 14px,156.6em 20px,156.6em 30px,100% 64px,104.8em 17.7px,76.9em 22.4px,92.6em 17.3px,104.4em 27.1px,109.1em 12px,109.1em 7.4px,109.1em 8.4px,109.1em 2.6px,109.1em 12px,109.1em 8px,109.1em 28px,109.1em 7.4px,109.1em 9.2px,109.1em 7px,109.1em 14px,109.1em 16px,109.1em 18px,109.1em 5px,109.1em 4.4px,109.1em 5.2px,163em 14px,161.8em 6.8px,161.8em 14px,161.8em 2.6px,161.8em 12px,161.8em 8px,161.8em 14px,161.8em 26px,161.8em 30px,161.8em 8px,161.8em 10px,161.8em 9px,161.8em 10px,161.8em 10px,163em 26px,163em 14px,163em 14px,163em 7.4px,163em 6.8px,163em 26px,163em 40px,163em 56px,163em 58px,163em 24px,163em 26px,163em 24px,163em 20px,163em 30px,163em 26px,88.8em 16px,88.8em 10px,88.8em 8.2px,88.8em 4.6px,88.8em 18px,88.8em 8.6px,88.8em 32px,88.8em 36px,88.8em 16px,88.8em 9.4px,88.8em 12px,88.8em 22px,88.8em 22px,88.8em 7.2px,88.8em 14px,109.1em 26px,109.1em 20px,109.1em 14px,109.1em 9px,109.1em 8px,109.1em 6.4px,109.1em 28px,109.1em 30px,109.1em 54px,109.1em 56px,109.1em 28px,109.1em 22px,109.1em 18px,109.1em 42px,109.1em 46px,109.1em 18px,109.1em 16px,109.1em 18px,109.1em 6.6px,109.1em 8.2px,161.8em 24px,161.8em 12px,161.8em 6.6px,161.8em 5.4px,161.8em 26px,161.8em 28px,161.8em 50px,161.8em 56px,161.8em 22px,161.8em 24px,161.8em 18px,161.8em 18px,161.8em 28px,161.8em 12px,161.8em 26px,88.8em 24px,88.8em 26px,88.8em 16px,88.8em 48px,88.8em 26px,88.8em 6.8px,98.7em 18px,98.7em 12px,98.7em 7.4px,98.7em 4.2px,98.7em 4.2px,98.7em 18px,98.7em 18px,98.7em 34px,98.7em 36px,98.7em 14px,98.7em 9.6px,98.7em 14px,98.7em 22px,98.7em 24px,98.7em 7px,98.7em 8.2px,98.7em 12px,98.7em 8.6px,161.8em 16px,161.8em 2.8px,161.8em 20px,161.8em 30px,161.8em 34px,161.8em 10px,161.8em 6.8px,161.8em 20px,109.1em 16px,109.1em 12px,109.1em 7.8px,109.1em 4.4px,109.1em 22px,109.1em 32px,109.1em 38px,109.1em 16px,109.1em 12px,109.1em 24px,109.1em 26px,109.1em 7px,109.1em 9.2px,109.1em 10px,81.2em 6.2px,81.2em 7.4px,81.2em 12px,81.2em 12px,81.2em 2.8px,81.2em 3.6px,81.2em 6.6px,81.2em 7.8px,81.2em 2.2px,81.2em 1.6px,81.2em 20px,81.2em 16px,81.2em 10px,81.2em 5.6px,81.2em 22px,81.2em 22px,81.2em 42px,81.2em 42px,81.2em 20px,81.2em 14px,81.2em 30px,81.2em 36px,81.2em 9.2px,81.2em 16px,81.2em 7.4px,81.2em 5.4px,81.2em 6px,81.2em 8.2px,81.2em 9.6px,98.7em 26px,98.7em 16px,98.7em 26px,98.7em 24px,98.7em 14px,98.7em 50px,98.7em 34px,117.1em 20px,117.1em 14px,117.1em 10px,117.1em 7px,117.1em 5.8px,117.1em 3.8px,117.1em 20px,117.1em 22px,117.1em 38px,117.1em 46px,117.1em 20px,117.1em 14px,117.1em 26px,117.1em 30px,117.1em 14px,117.1em 7.8px,117.1em 12px,117.1em 26px,117.1em 28px,117.1em 8.6px,117.1em 6.2px,113.6em 9.8px,113.6em 10px,113.6em 14px,113.6em 8.8px,113.6em 9px,113.6em 7.2px,113.6em 4px,113.6em 16px,113.6em 14px,113.6em 8px,113.6em 20px,113.6em 18px,113.6em 22px,113.6em 30px,113.6em 14px,113.6em 14px,113.6em 18px,113.6em 6.6px,112em 8.4px,112em 14px,112em 9.6px,112em 9px,112em 5px,112em 14px,112em 12px,112em 8px,112em 16px,112em 10px,112em 26px,112em 18px,112em 20px,117.1em 14px,117.1em 8.8px,117.1em 7px,117.1em 4px,117.1em 18px,117.1em 28px,117.1em 30px,117.1em 14px,117.1em 12px,117.1em 22px,117.1em 24px,117.1em 6.6px,83.6em 9.2px,83.6em 14px,83.6em 8.8px,83.6em 10px,83.6em 14px,83.6em 14px,83.6em 8.6px,83.6em 12px,83.6em 18px,83.6em 18px,83.6em 26px,83.6em 20px,83.6em 22px,83.6em 14px,83.6em 12px,83.6em 7.4px,112em 12px,112em 10px,112em 22px,112em 26px,112em 26px,112em 28px,112em 22px,112em 24px,112em 22px,112em 6.8px,112em 20px,112em 6.4px,112em 8.8px,112em 9.6px,112em 2.6px,112em 3px,83.6em 16px,83.6em 12px,83.6em 3px,83.6em 22px,83.6em 32px,83.6em 34px,83.6em 10px,83.6em 22px,83.6em 24px,83.6em 6.8px,83.6em 7.4px,81.2em 16px,81.2em 9.6px,81.2em 16px,81.2em 12px,81.2em 10px,113.6em 6px,113.6em 6.4px,113.6em 12px,113.6em 9px,100% 100px,127.4em 18px,127.4em 30px,127.4em 18px,127.4em 20px,91.5em 30px,91.5em 22px,127.4em 24px,127.4em 24px,127.4em 48px,127.4em 36px,127.4em 28px,103.5em 7.4px,101.8em 10px,101.8em 8px,101.8em 14px,101.8em 14px,101.8em 12px,91.5em 26px,91.5em 28px,91.5em 50px,91.5em 34px,91.5em 38px,101.8em 26px,101.8em 38px,101.8em 28px,101.8em 22px,101.8em 24px,101.8em 20px,101.8em 7.8px,86.5em 20px,86.5em 20px,86.5em 40px,86.5em 22px,86.5em 18px,103.5em 22px,103.5em 30px,103.5em 22px,103.5em 18px,103.5em 18px,103.5em 20px,103.5em 16px,93.9em 16px,93.9em 14px,93.9em 14px,93.9em 12px,93.9em 30px,93.9em 26px,93.9em 12px,91.8em 28px,91.8em 40px,91.8em 24px,91.8em 28px,91.8em 28px,91.8em 32px,91.8em 7.4px,159.3em 14px,93.9em 22px,93.9em 22px,93.9em 16px,148.2em 12px,148.2em 12px,148.2em 8px,148.2em 18px,148.2em 16px,148.2em 22px,148.2em 12px,103.5em 14px,103.5em 8px,103.5em 20px,103.5em 12px,101.8em 20px,101.8em 22px,148.2em 7.4px,148.2em 8px,148.2em 9.2px,148.2em 24px,159.3em 6.6px,159.3em 14px,91.8em 22px,91.8em 26px,91.8em 16px,91.8em 16px,91.8em 22px,100% 60px,97.1em 16px,97.1em 8.6px,97.1em 18px,97.1em 24px,97.1em 16px,97.1em 34px,97.1em 18px,97.1em 36px,97.1em 36px,140.1em 12px,140.1em 14px,140.1em 16px,140.1em 10px,140.1em 9px,140.1em 22px,140.1em 26px,140.1em 24px,111.4em 7.6px,111.4em 9px,111.4em 14px,111.4em 14px,111.4em 10px,111.4em 18px,111.4em 16px,111.4em 18px,111.4em 14px,111.4em 22px,101.6em 14px,101.6em 7.8px,101.6em 18px,101.6em 20px,101.6em 20px,101.6em 28px,101.6em 16px,101.6em 24px,84.1em 9.8px,84.1em 9.8px,84.1em 16px,84.1em 14px,84.1em 8.6px,84.1em 20px,84.1em 20px,86.4em 12px,86.4em 7.8px,86.4em 12px,86.4em 14px,86.4em 14px,86.4em 22px,86.4em 16px,82.8em 9.2px,82.8em 8.4px,82.8em 14px,82.8em 10px,82.8em 16px,82.8em 9.8px,82.8em 18px,82.8em 16px,82.8em 26px,100% 92px;
  background-position: 0 128px,-134.9px 127px,758.6px 124.6px,-20.8px 124.7px,-290.8px 136.1px,171px 113px,150px 124px,184px 109px,169.4px 109.2px,160px 116px,145.5px 124.4px,139.4px 131.1px,186.6px 126.3px,171.6px 123.5px,162.1px 131.5px,174px 135px,176px 115px,186px 108px,171px 108px,161px 115px,199px 129px,153px 128px,157px 120px,147px 123px,140px 131px,136px 137px,-322.2px 130px,-297.2px 134px,-305.1px 131.3px,-281.5px 131.5px,-319.2px 130px,-328.2px 135px,-333.1px 145.4px,-293.2px 129px,-280.2px 132px,-304.2px 131px,-273.2px 137px,-273.2px 136px,-1041px 88px,-997px 120px,-1093px 117px,-1029px 79px,-1054px 88px,-1064px 90px,-986px 115px,-1084px 111px,-1025px 108px,-1050px 114px,-1060.9px 111.1px,-1025px 117px,-1018px 121px,-1033px 84px,-1026px 77px,-1051px 85px,-1001px 90px,-1062px 88px,-1074px 105px,-967px 126px,-984px 114px,-1086px 117px,-1082px 109px,-1107px 117px,-952px 136px,-939px 139px,-203.2px 83px,-240.2px 109px,-164.2px 121px,-212.2px 77px,-189.2px 81px,-173.2px 92px,-244.2px 105px,-140.2px 127px,-208.2px 105px,-185.9px 105px,-169.5px 114.2px,-188.2px 111px,-231.2px 127px,-193.2px 118px,-193.2px 91px,-170.2px 91px,-187.2px 79px,-209.2px 76px,-223.2px 95px,-157.2px 112px,-170.2px 94px,-236.2px 115px,-242.2px 104px,-252.2px 116px,-260.2px 136px,-158.2px 120px,-138.2px 126px,-266.2px 140px,219px 103px,263px 120px,219px 95px,240px 99px,257px 105px,247px 124px,229px 104px,259px 104px,242px 99px,222px 93px,198px 108px,270px 121px,295.5px 136.2px,533.6px 135px,533.8px 133.6px,485.6px 141px,497.6px 142px,536.6px 133px,534.6px 134px,549.5px 142.1px,546.6px 136.7px,527.4px 135.4px,524px 141.6px,-330.6px 142.2px,-318.4px 137px,-361.4px 144px,-316.4px 134px,-304.9px 141.2px,-307.9px 136.1px,438.6px 90px,409.6px 114px,472.6px 119px,447.6px 84px,431.6px 86px,461.6px 95px,411.6px 111px,485.7px 122.8px,451.1px 104.7px,435px 106.9px,464.9px 117.3px,450.6px 112px,417.6px 129px,479.6px 133px,445.6px 120px,445.6px 99px,463.6px 93px,450.6px 83px,434.6px 84px,421.6px 100px,476.6px 119px,469.6px 106px,414.6px 117px,413.6px 109px,476.6px 120px,476.6px 120px,487.6px 122px,494.6px 132px,395.6px 135px,388.7px 135.6px,385.7px 142.2px,-958px 108px,-925px 120px,-952px 104px,-964px 105px,-942px 109px,-917.9px 116.9px,-909.5px 124.4px,-950px 119.6px,-960.8px 123px,-939px 126.8px,-946px 129px,-952px 106px,-940px 108px,-951px 103px,-962px 103px,-931px 113px,-967px 109px,-921px 120px,-907px 125px,-916px 116px,-903px 132px,-641.1px 138.1px,8.5em 142.5px,509.8px 134px,583.8px 121px,629.8px 134px,505.8px 129px,565.8px 115px,587.8px 118px,614.8px 119px,528.8px 136px,514.8px 144px,457.8px 136px,486.8px 139px,516.8px 134px,507.8px 129px,595.8px 121px,640.8px 125px,617.8px 117px,589.8px 117px,568.8px 114px,547.8px 125px,635.8px 135px,662.8px 139px,-146.2px 103px,-112.2px 118px,-138.2px 96px,-154.2px 102px,-108.2px 115px,-134.8px 121.4px,-124.2px 126px,-141.2px 99px,-121.2px 106px,-136.2px 95px,-152.2px 101px,-108.2px 117px,-95.2px 122px,-107.2px 113px,-88.3px 138px,-89.2px 129px,-96.2px 119px,-693.8px 100px,-724.8px 119px,-666.8px 123px,-694.8px 95px,-676.8px 100px,-711px 108.8px,-719.7px 117px,-647.7px 124.9px,-691.5px 115.3px,-673.8px 120.3px,-682.8px 121px,-718.8px 130px,-690.8px 124px,-687.8px 100px,-688.8px 103px,-665.8px 110px,-674.8px 99px,-692.8px 94px,-709.8px 109px,-669.8px 107px,-709.8px 108px,-721.8px 119px,-718.8px 116px,-733.8px 127.2px,-736.8px 132px,-662.8px 119px,-646.8px 124px,-632.5px 127.1px,-633.8px 142px,-638.7px 140.2px,-643.8px 133px,-985.4px 134px,-923.6px 137.9px,-855.4px 124px,-783.4px 132px,-989px 130.4px,-844.4px 119px,-858.4px 121px,-872.4px 125px,-775.4px 127px,-841.9px 136.1px,-869.4px 137px,-879.4px 144px,-978.4px 134px,-950.4px 135px,-987.4px 130px,-1006.4px 135px,-917.4px 138px,-890.6px 140.9px,-935.4px 135px,-849.4px 124px,-826.4px 125px,-842.4px 119px,-856.4px 119px,-870.4px 124px,-777.4px 131px,-749.4px 135px,-773.4px 126px,-799.4px 131px,414.8px 97px,385.8px 124px,414.3px 94px,406.8px 97px,415.8px 93px,408.8px 96px,388.8px 124px,381.2px 129.4px,377.5px 135px,387.6px 107px,366.6px 120px,392.8px 102.7px,377.8px 108.9px,404.6px 110px,368.6px 115.5px,359.3px 124px,394.9px 116.4px,379.8px 122px,396.6px 122px,372.6px 131px,395.6px 127px,392.6px 107px,406.6px 110px,394.6px 102px,379.6px 108px,369.6px 119px,370.6px 122px,369.6px 115px,360.6px 124px,355.6px 131px,355.6px 136px,349.9px 136.9px,347.1px 142.1px,347.9px 144.4px,-299.4px 95px,-324.4px 105px,-296.4px 89px,-309px 95.5px,-285.2px 95.4px,-318.4px 100px,-332.4px 107px,-293.7px 105.5px,-306.8px 109.6px,-283.3px 108.2px,-290.4px 112px,-317.4px 120px,-301.4px 120px,-294.4px 95px,-296.4px 107px,-278.4px 101px,-283.4px 95px,-294.4px 89px,-307.4px 94px,-274.4px 135px,-273.4px 122px,-280.4px 109px,-320.4px 105px,-320.4px 117px,-316.4px 100px,-331.4px 107px,-338.4px 133px,-334.6px 137.5px,-939.4px 105px,-918.4px 122px,-954.4px 124px,-931.5px 103.3px,-929.8px 113.9px,-929.4px 125px,-936.4px 105px,-936.4px 114px,-924.4px 110px,-930.4px 103px,-943.4px 104px,-922.1px 121.6px,-947.4px 115px,-951.4px 121.5px,-915.4px 122px,-907.4px 124px,-902.4px 135px,-905.9px 128.8px,-952.4px 123px,-958.5px 133.7px,-961.3px 137.6px,-901.2px 134.1px,-120.8px 121px,-88.8px 125px,-62.8px 115px,-27.9px 134.5px,-129.8px 118.5px,-90.4px 120.9px,-63.4px 113.5px,-51.4px 114.2px,-72.1px 118.1px,10.5em 122.8px,10.5em 123.7px,-59.8px 131px,-116.8px 116px,-98.8px 126px,-128.8px 118px,-133.8px 126px,-134.5px 136px,-84.8px 125px,-88.8px 120px,-58.8px 115px,-58.8px 115px,-50.8px 113px,-62.8px 113px,-72.8px 120px,-41.8px 123px,-70.8px 117px,-22.8px 134px,-.8px 136px,-238.4px 108px,-218.4px 119px,-257.4px 128px,-231.7px 104.3px,-243.9px 108.4px,-223.7px 113.7px,-218.6px 117.2px,-229.7px 117.9px,-241.9px 121.5px,-3em 122.2px,-232.4px 121px,-213.4px 129px,-228.4px 126px,-235.4px 108px,-235.4px 117px,-222.4px 113px,-230.4px 104px,-242.4px 108px,-246.4px 119px,-250.4px 127px,-215.4px 120px,-216.4px 124px,-217.4px 117px,-203.3px 132.7px,-206.9px 126.8px,-255.4px 128px,-255.4px 130px,-261.5px 130.6px,-264.8px 136.9px,-204.4px 136px,-3em 142.8px,-199.2px 137.3px,-270px 137.4px,-178.8px 126px,-163.8px 131px,-192.7px 135.7px,-174.5px 122.5px,-172.9px 133.1px,-172.8px 135px,-175.8px 124px,-173.8px 122px,-166.9px 126.6px,-183.8px 125px,-162.8px 128px,-159.9px 128.7px,-151.9px 140.2px,-152.5px 135.4px,-155.6px 129.5px,-190.8px 133px,-196px 134.5px,-747.8px 124px,-748.8px 128px,-743.8px 123px,0 96px,175.8px 107.8px,-472.7px 104.9px,453px 115.4px,-756.5px 99.6px,-298.8px 110px,-280.4px 117.6px,-263.4px 116px,14em 115.6px,-277.8px 119px,-280.9px 123px,-296.8px 108px,-288.2px 109.8px,-304.3px 108.6px,-308.2px 121px,-278.8px 118px,-261.8px 116px,-261.8px 115px,-253.8px 123.4px,-255.5px 115.9px,-267px 115.9px,-307px 116px,757.1px 115.7px,772.6px 108px,100.5em 112.8px,785.6px 117px,782.6px 120.8px,759.6px 115px,775.6px 108px,775.6px 104px,787.6px 117.6px,784.6px 106px,765.6px 106px,787.6px 119px,805.6px 119px,-249px 60px,-224px 86px,-239px 55px,-236.3px 73.9px,-251.9px 76px,-239px 78px,-232px 90px,-244px 69px,-243px 81px,-227px 67px,-237px 54px,-253px 58px,-260px 71px,-221px 85px,-273px 103px,581.6px 96px,601.6px 102px,583.3px 92.2px,585.1px 104px,586.6px 110px,583.2px 119.2px,584.6px 96px,584.6px 98px,584.6px 92px,597.2px 102.3px,574.6px 100px,603.6px 102px,603.6px 108px,613.5px 117.3px,563.6px 115px,-222.8px 76px,-246.8px 85px,-211.8px 70px,-244.4px 81.3px,-208.8px 90.6px,-229px 91.8px,-212.8px 94px,-224.8px 98px,-217.8px 75px,-215.8px 81px,-209.8px 69px,-229.8px 75px,-198.8px 83px,-242.8px 85px,-243.8px 89px,-242.8px 81px,-257.8px 91px,-258.8px 109px,-264.2px 111.3px,-180.5px 110.7px,729.6px 79px,736.6px 74px,738.9px 91.4px,720.3px 96.5px,739.6px 96px,739.6px 99px,734.6px 78px,734.6px 81px,750.6px 84px,738.6px 73px,719.6px 83px,718.6px 84px,708.6px 100px,694.6px 103px,763.6px 104px,543.6px 83px,543.6px 98px,537.6px 110px,551.6px 83px,515.6px 99px,485px 109px,-430.6px 91px,-447.6px 103px,-426px 88.9px,-424.3px 99.6px,-435.8px 104.7px,-423.6px 104px,-422.6px 106px,-426.6px 92px,-426.6px 93px,-424.6px 89px,-412.1px 98px,-436.6px 94px,-445.6px 103px,-445.6px 103px,-453.7px 104.6px,-455.9px 113.2px,-405.6px 111px,-472.8px 112.3px,685.6px 87px,100.5em 105.5px,700.6px 103px,688.6px 88px,688.6px 95px,678.6px 98px,674px 112.9px,704.6px 105px,-184.8px 82px,-163.8px 91px,-182.1px 79.4px,-180.4px 90.5px,-167.8px 99px,-180.8px 82px,-181.8px 90px,-180.8px 78px,-191.8px 92px,-160.8px 91px,-161.8px 99px,-150.4px 111.6px,-152.3px 102px,-153.8px 112px,-238.6px 106.4px,-237.9px 111.9px,-237.6px 107px,-237.6px 109px,2em 114.4px,2em 109.3px,-243.1px 109.6px,-243.5px 112.6px,2em 111.9px,2em 113.1px,-203.6px 82px,-182.6px 96px,-200.6px 79px,-198.6px 93.5px,-195.6px 96px,-196.6px 99px,-199.6px 82px,-197.6px 84px,-199.6px 78px,-210.6px 86px,-179.6px 97px,-180.6px 90px,-166.2px 107.2px,-221.6px 106px,-238.6px 100.3px,-235.8px 100.5px,-242.2px 102.8px,-231.2px 105.4px,-224.7px 108.8px,-400.6px 78px,-354.6px 90px,-385.6px 96px,-383.6px 97px,-390.6px 107px,-392.6px 79px,-348.6px 90px,-626.8px 80px,-606.8px 87px,-628.8px 77px,-608.9px 86.1px,-626.3px 91.6px,-6em 95.8px,-619.8px 93px,-620.8px 98px,-622.8px 80px,-623.8px 83px,-626.8px 76px,-636.8px 85px,-604.8px 88px,-604.8px 95px,-607.8px 86px,-592.4px 108.1px,-596.8px 95px,-642.8px 97px,-643.8px 95px,-652.1px 96.7px,-657px 108.6px,92.4px 98.5px,120.2px 98px,141.2px 92px,162.7px 100.9px,91.3px 95.4px,136px 90.6px,137.6px 101px,148.2px 102px,134.2px 103px,129.3px 109.6px,97.2px 98px,93.2px 95px,123.2px 97px,144.2px 92px,158.2px 95px,137.2px 90px,166.2px 101px,85.5px 108.7px,-171.8px 101px,-108px 95px,-67.2px 101.1px,-120.6px 97.5px,-118.6px 110.6px,-100px 105px,-85px 105px,-92.9px 109.4px,-167px 101px,-130px 107px,-104px 96px,-119px 97px,-63px 101px,-653.8px 85px,-637.1px 91.1px,-656.7px 82.8px,-655.1px 92.9px,-648.8px 99px,-650.8px 85px,-650.8px 91px,-655.8px 82px,-659.8px 91px,-665.8px 99px,-665.8px 96px,-674.3px 98.1px,-538.4px 98.1px,-514.8px 92px,-544px 96.3px,-529.8px 93px,-501.8px 102px,-486.8px 102px,-496.2px 108px,-570.8px 105px,-533.8px 98px,-542.8px 95px,-507.8px 93px,-483.8px 94px,-527.8px 91px,-441.8px 104px,-408.8px 105px,-592.4px 107px,-122px 78px,-134px 87px,-119px 94px,-119px 78px,-120px 85px,-121px 91px,-132px 86px,-132px 90px,-132px 96px,-139.4px 92.1px,-105px 93px,-99.1px 100.6px,-142.1px 102.4px,-142.2px 106px,24em 104.9px,24em 106.6px,-553.8px 76px,-537.8px 89px,-15.5em 96.2px,-547.8px 93px,-549.8px 77px,-549.8px 86px,-560.8px 88px,-534.8px 90px,-565.8px 95px,-572.9px 95.7px,-579.4px 102.7px,-152.6px 99px,-154.3px 105.1px,-153.6px 99px,-164.6px 102px,-142.6px 104px,60.7px 96.8px,66.8px 101.6px,63.2px 97px,71.7px 100px,0 60px,-322.2px 94px,-333.2px 86px,-316.2px 88px,-342.2px 83px,191px 85px,190px 80px,-329.2px 70px,-320.2px 86px,-322.2px 70px,-366.2px 78px,-288.2px 84px,652px 98.5px,-282.4px 95px,-285.2px 98.4px,-307.4px 93px,-283.4px 94px,-262.4px 96px,154px 59px,174px 79px,162px 59px,208px 74px,122px 74px,-337.4px 80px,-343.4px 72px,-322.4px 75px,-353.4px 68px,-371.4px 83px,-311.4px 88px,-287.6px 94.4px,436px 69px,441px 85px,442px 69px,410px 83px,475px 88px,690px 82px,693px 78px,707px 78px,680px 78px,669px 86px,714px 85px,657px 89px,-534.2px 77px,-543.2px 89px,-652.2px 89px,-583.2px 91px,-527.2px 78px,-553.2px 76px,-455.2px 91px,-307.4px 76px,-311.4px 70px,-291.4px 75px,-319.4px 66px,-342.4px 76px,-280.4px 77px,-365.9px 83.4px,-670.4px 90px,-605.2px 80px,-599.2px 82px,-619.2px 85px,163.4px 79px,149.4px 88px,140.9px 92.7px,51.4px 84px,104.4px 85px,170.4px 79px,230.4px 89px,733px 85px,730.1px 91.5px,731px 81px,752px 88px,-390.4px 79px,-392.4px 78px,29.3px 90.2px,28.1px 90.7px,28.1px 89px,186.4px 77px,-557px 83.8px,-554.4px 83px,-257.4px 75px,-252.4px 73px,-237.4px 75px,-257.4px 68px,-272.4px 77px,0 70px,315.2px 63px,267.9px 76.6px,208.2px 76px,348.2px 71px,447.2px 79px,319.2px 61px,271.2px 76px,299.2px 59px,272.2px 59px,960.2px 75px,894.2px 71px,873.2px 80px,1000.2px 87px,1047.7px 88.3px,965.2px 75px,897.2px 71px,1068.2px 73px,-203.1px 74.9px,-198.9px 72.5px,-311.2px 77px,-270.2px 76px,-181.2px 79px,-132.2px 74px,-197.2px 74px,-194.2px 72px,-254.2px 75px,-322.2px 68px,-766.8px 75px,-706.9px 85.9px,-805.8px 85px,-684.8px 84px,-570.8px 84px,-763.8px 74px,-703.8px 85px,-741.8px 78px,-240.7px 80.5px,-268.4px 80.5px,-308.8px 86px,-174.8px 84px,-40.9px 90.2px,-233.8px 80px,-263.8px 80px,294.8px 70px,273.3px 76.8px,91.8px 80px,188.8px 78px,306.8px 80px,300.8px 70px,275.8px 76px,-484.6px 73.4px,-593px 74.7px,654.4px 76px,-581.4px 82px,-525.4px 77px,-466.7px 81px,-478.4px 73px,-589.4px 75px,-446.4px 66px,0 68px;
  background-repeat: repeat-x;
}

#header h1.heading {
  order: 0;
  position: relative;
  z-index: 2;
  float: none;
  height: auto;
  min-height: 0;
  margin: 0;
  padding: 168px 0 0;
  text-align: center;
}

#header h1.heading:before {
  content: "";
  position: absolute;
  top: 0;
  left: 50%;
  z-index: 3;
  width: 360px;
  height: 200px;
  margin-left: -180px;
  background-image: radial-gradient(1.44px at 1.44px,rgba(255,255,255,.95),rgba(255,255,255,.855) 35%,rgba(255,246,220,.475) 70%,#0000),radial-gradient(9px .67px at 9px,rgba(255,246,220,.902),rgba(255,246,220,.427) 22%,rgba(255,246,220,.114) 55%,#0000),radial-gradient(.67px 10.35px at .67px,rgba(255,246,220,.902),rgba(255,246,220,.427) 22%,rgba(255,246,220,.114) 55%,#0000),radial-gradient(4.95px at 4.95px,rgba(255,246,220,.361),rgba(255,246,220,.133) 40%,#0000),radial-gradient(1.68px at 1.68px,rgba(255,255,255,.95),rgba(255,255,255,.855) 35%,rgba(236,238,255,.475) 70%,#0000),radial-gradient(10.5px .79px at 10.5px,rgba(236,238,255,.902),rgba(236,238,255,.427) 22%,rgba(236,238,255,.114) 55%,#0000),radial-gradient(.79px 12.07px at .79px,rgba(236,238,255,.902),rgba(236,238,255,.427) 22%,rgba(236,238,255,.114) 55%,#0000),radial-gradient(5.78px at 5.78px,rgba(236,238,255,.361),rgba(236,238,255,.133) 40%,#0000),radial-gradient(1.04px at 1.04px,rgba(255,255,255,.95),rgba(255,255,255,.855) 35%,rgba(255,244,226,.475) 70%,#0000),radial-gradient(6.5px .55px at 6.5px,rgba(255,244,226,.902),rgba(255,244,226,.427) 22%,rgba(255,244,226,.114) 55%,#0000),radial-gradient(.55px 7.47px at .55px,rgba(255,244,226,.902),rgba(255,244,226,.427) 22%,rgba(255,244,226,.114) 55%,#0000),radial-gradient(3.58px at 3.58px,rgba(255,244,226,.361),rgba(255,244,226,.133) 40%,#0000),radial-gradient(1.2px at 1.2px,rgba(255,255,255,.95),rgba(255,255,255,.855) 35%,rgba(255,248,232,.475) 70%,#0000),radial-gradient(7.5px .56px at 7.5px,rgba(255,248,232,.902),rgba(255,248,232,.427) 22%,rgba(255,248,232,.114) 55%,#0000),radial-gradient(.56px 8.62px at .56px,rgba(255,248,232,.902),rgba(255,248,232,.427) 22%,rgba(255,248,232,.114) 55%,#0000),radial-gradient(4.12px at 4.12px,rgba(255,248,232,.361),rgba(255,248,232,.133) 40%,#0000),radial-gradient(.88px at .88px,rgba(255,255,255,.95),rgba(255,255,255,.855) 35%,rgba(232,236,255,.475) 70%,#0000),radial-gradient(5.5px .55px at 5.5px,rgba(232,236,255,.902),rgba(232,236,255,.427) 22%,rgba(232,236,255,.114) 55%,#0000),radial-gradient(.55px 6.32px at .55px,rgba(232,236,255,.902),rgba(232,236,255,.427) 22%,rgba(232,236,255,.114) 55%,#0000),radial-gradient(3.03px at 3.03px,rgba(232,236,255,.361),rgba(232,236,255,.133) 40%,#0000),radial-gradient(.88px at .88px,rgba(255,255,255,.95),rgba(255,255,255,.855) 35%,rgba(255,246,226,.475) 70%,#0000),radial-gradient(5.5px .55px at 5.5px,rgba(255,246,226,.902),rgba(255,246,226,.427) 22%,rgba(255,246,226,.114) 55%,#0000),radial-gradient(.55px 6.32px at .55px,rgba(255,246,226,.902),rgba(255,246,226,.427) 22%,rgba(255,246,226,.114) 55%,#0000),radial-gradient(3.03px at 3.03px,rgba(255,246,226,.361),rgba(255,246,226,.133) 40%,#0000);
  background-size: 2.88px 2.88px,18px 1.35px,1.35px 20.7px,9.9px 9.9px,3.36px 3.36px,21px 1.57px,1.57px 24.15px,11.55px 11.55px,2.08px 2.08px,13px 1.1px,1.1px 14.95px,7.15px 7.15px,2.4px 2.4px,15px 1.12px,1.12px 17.25px,8.25px 8.25px,1.76px 1.76px,11px 1.1px,1.1px 12.65px,6.05px 6.05px,1.76px 1.76px,11px 1.1px,1.1px 12.65px,6.05px 6.05px;
  background-position: 28.56px 32.56px,21px 33.33px,29.32px 23.65px,25.05px 29.05px,336.32px 110.32px,327.5px 111.21px,337.21px 99.92px,332.23px 106.22px,66.96px 150.96px,61.5px 151.45px,67.45px 144.53px,64.42px 148.43px,302.8px 20.8px,296.5px 21.44px,303.44px 13.38px,299.88px 17.88px,9.12px 99.12px,4.5px 99.45px,9.45px 93.67px,6.97px 96.97px,349.12px 59.12px,344.5px 59.45px,349.45px 53.67px,346.98px 56.98px;
  background-repeat: no-repeat;
}

#header h1.heading:after {
  content: "";
  position: absolute;
  top: 18px;
  left: 50%;
  z-index: 2;
  width: 128px;
  height: 128px;
  margin-left: -64px;
  border-radius: 50%;
  background-color: #f7ecd3;
  background-image: radial-gradient(rgba(189,179,175,.85) 24.7%,#0000 70.7%),radial-gradient(rgba(88,87,138,.61) 49.5%,#0000 70.7%),radial-gradient(rgba(229,216,193,.86) 49.5%,#0000 70.7%),radial-gradient(rgba(91,90,139,.57) 49.5%,#0000 70.7%),radial-gradient(rgba(233,219,194,.84) 49.5%,#0000 70.7%),radial-gradient(rgba(92,91,139,.69) 49.5%,#0000 70.7%),radial-gradient(rgba(228,215,192,.82) 49.5%,#0000 70.7%),radial-gradient(rgba(107,105,146,.34) 35.4%,#0000 70.7%),radial-gradient(rgba(222,208,183,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(235,222,197,.67) 49.5%,#0000 70.7%),radial-gradient(rgba(102,100,144,.45) 35.4%,#0000 70.7%),radial-gradient(rgba(219,205,180,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(235,222,196,.73) 49.5%,#0000 70.7%),radial-gradient(rgba(80,81,137,.81) 49.5%,#0000 70.7%),radial-gradient(rgba(213,204,195,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(98,96,141,.63) 35.4%,#0000 70.7%),radial-gradient(rgba(209,194,168,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(231,217,191,.75) 49.5%,#0000 70.7%),radial-gradient(rgba(114,111,149,.28) 35.4%,#0000 70.7%),radial-gradient(rgba(226,213,187,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(235,223,197,.61) 49.5%,#0000 70.7%),radial-gradient(rgba(116,113,148,.29) 35.4%,#0000 70.7%),radial-gradient(rgba(219,205,179,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(228,214,189,.56) 49.5%,#0000 70.7%),radial-gradient(rgba(97,96,142,.6) 35.4%,#0000 70.7%),radial-gradient(rgba(215,200,175,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(235,222,195,.78) 49.5%,#0000 70.7%),radial-gradient(rgba(94,93,140,.81) 35.4%,#0000 70.7%),radial-gradient(rgba(207,191,165,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(230,217,192,.8) 49.5%,#0000 70.7%),radial-gradient(rgba(118,115,151,.23) 35.4%,#0000 70.7%),radial-gradient(rgba(229,216,191,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(237,225,199,.57) 49.5%,#0000 70.7%),radial-gradient(rgba(103,101,143,.51) 35.4%,#0000 70.7%),radial-gradient(rgba(214,199,173,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(231,217,191,.71) 49.5%,#0000 70.7%),radial-gradient(rgba(115,112,149,.29) 35.4%,#0000 70.7%),radial-gradient(rgba(224,210,185,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(233,220,195,.59) 49.5%,#0000 70.7%),radial-gradient(rgba(90,89,139,.95) 49.5%,#0000 70.7%),radial-gradient(rgba(229,216,193,.84) 49.5%,#0000 70.7%),radial-gradient(rgba(95,93,140,.78) 35.4%,#0000 70.7%),radial-gradient(rgba(210,194,169,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(234,220,194,.8) 49.5%,#0000 70.7%),radial-gradient(rgba(91,90,139,.89) 35.4%,#0000 70.7%),radial-gradient(rgba(192,176,159,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(224,211,190,.81) 49.5%,#0000 70.7%),radial-gradient(rgba(88,88,138,.95) 49.5%,#0000 70.7%),radial-gradient(rgba(222,210,191,.84) 49.5%,#0000 70.7%),radial-gradient(rgba(78,79,136,.95) 49.5%,#0000 70.7%),radial-gradient(rgba(209,200,193,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(94,93,140,.88) 35.4%,#0000 70.7%),radial-gradient(rgba(206,190,165,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(229,216,192,.8) 49.5%,#0000 70.7%),radial-gradient(rgba(93,92,140,.53) 35.4%,#0000 70.7%),radial-gradient(rgba(209,194,168,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(233,220,194,.81) 49.5%,#0000 70.7%),radial-gradient(rgba(109,107,146,.38) 35.4%,#0000 70.7%),radial-gradient(rgba(223,208,183,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(234,221,196,.66) 49.5%,#0000 70.7%),radial-gradient(rgba(84,84,137,.95) 49.5%,#0000 70.7%),radial-gradient(rgba(223,211,195,.9) 49.5%,#0000 70.7%),radial-gradient(rgba(91,90,138,.45) 21.2%,#0000 70.7%),radial-gradient(rgba(117,114,150,.29) 35.4%,#0000 70.7%),radial-gradient(rgba(225,211,186,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(232,219,194,.56) 49.5%,#0000 70.7%),radial-gradient(rgba(92,91,139,.88) 35.4%,#0000 70.7%),radial-gradient(rgba(191,176,159,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(222,209,188,.79) 49.5%,#0000 70.7%),radial-gradient(rgba(95,94,141,.77) 35.4%,#0000 70.7%),radial-gradient(rgba(212,196,171,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(234,220,194,.79) 49.5%,#0000 70.7%),radial-gradient(rgba(82,82,137,.95) 49.5%,#0000 70.7%),radial-gradient(rgba(216,206,195,.9) 49.5%,#0000 70.7%),radial-gradient(rgba(113,111,148,.23) 35.4%,#0000 70.7%),radial-gradient(rgba(226,212,187,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(235,222,197,.61) 49.5%,#0000 70.7%),radial-gradient(rgba(113,110,148,.34) 35.4%,#0000 70.7%),radial-gradient(rgba(225,211,186,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(234,221,196,.62) 49.5%,#0000 70.7%),radial-gradient(rgba(85,85,137,.95) 49.5%,#0000 70.7%),radial-gradient(rgba(219,207,192,.87) 49.5%,#0000 70.7%),radial-gradient(rgba(85,85,137,.95) 49.5%,#0000 70.7%),radial-gradient(rgba(220,208,193,.88) 49.5%,#0000 70.7%),radial-gradient(rgba(91,90,138,.45) 21.2%,#0000 70.7%),radial-gradient(rgba(78,78,136,.95) 49.5%,#0000 70.7%),radial-gradient(rgba(209,200,193,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(108,105,144,.47) 35.4%,#0000 70.7%),radial-gradient(rgba(211,196,170,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(226,211,186,.64) 49.5%,#0000 70.7%),radial-gradient(rgba(189,179,175,.85) 24.7%,#0000 70.7%),radial-gradient(rgba(82,82,137,.95) 49.5%,#0000 70.7%),radial-gradient(rgba(211,201,194,.9) 49.5%,#0000 70.7%),radial-gradient(rgba(189,179,175,.85) 24.7%,#0000 70.7%),radial-gradient(rgba(91,88,133,.69) 35.4%,#0000 70.7%),radial-gradient(rgba(151,134,121,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(205,191,171,.71) 49.5%,#0000 70.7%),radial-gradient(rgba(115,112,149,.23) 35.4%,#0000 70.7%),radial-gradient(rgba(227,214,189,.92) 56.6%,#0000 70.7%),radial-gradient(rgba(235,222,197,.6) 56.6%,#0000 70.7%),radial-gradient(rgba(240,227,200,.4) 24.7%,#0000 70.7%),radial-gradient(rgba(117,114,150,.23) 35.4%,#0000 70.7%),radial-gradient(rgba(226,213,188,.92) 56.6%,#0000 70.7%),radial-gradient(rgba(233,220,195,.57) 56.6%,#0000 70.7%),radial-gradient(rgba(239,227,200,.38) 24.7%,#0000 70.7%),radial-gradient(rgba(189,179,175,.85) 24.7%,#0000 70.7%),radial-gradient(rgba(132,129,158,.2) 35.4%,#0000 70.7%),radial-gradient(rgba(237,225,200,.92) 56.6%,#0000 70.7%),radial-gradient(rgba(240,228,204,.44) 56.6%,#0000 70.7%),radial-gradient(rgba(91,90,139,.75) 35.4%,#0000 70.7%),radial-gradient(rgba(184,169,156,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(214,202,187,.8) 49.5%,#0000 70.7%),radial-gradient(rgba(120,117,151,.22) 35.4%,#0000 70.7%),radial-gradient(rgba(229,216,190,.92) 56.6%,#0000 70.7%),radial-gradient(rgba(234,221,196,.55) 56.6%,#0000 70.7%),radial-gradient(rgba(196,184,170,.92) 56.6%,#0000 70.7%),radial-gradient(rgba(211,201,185,.22) 56.6%,#0000 70.7%),radial-gradient(rgba(237,224,199,.92) 56.6%,#0000 70.7%),radial-gradient(rgba(239,228,203,.45) 56.6%,#0000 70.7%),radial-gradient(rgba(77,78,136,.95) 49.5%,#0000 70.7%),radial-gradient(rgba(209,200,193,.92) 49.5%,#0000 70.7%),radial-gradient(rgba(125,122,154,.25) 35.4%,#0000 70.7%),radial-gradient(rgba(233,220,195,.92) 56.6%,#0000 70.7%),radial-gradient(rgba(237,224,199,.5) 56.6%,#0000 70.7%),radial-gradient(rgba(242,230,203,.33) 24.7%,#0000 70.7%),radial-gradient(rgba(240,228,203,.92) 56.6%,#0000 70.7%),radial-gradient(rgba(80,80,137,.95) 56.6%,#0000 70.7%),radial-gradient(rgba(209,200,193,.92) 56.6%,#0000 70.7%),radial-gradient(rgba(192,183,182,.6) 24.7%,#0000 70.7%),radial-gradient(rgba(84,84,138,.45) 21.2%,#0000 70.7%),radial-gradient(rgba(245,234,209,.92) 56.6%,#0000 70.7%),radial-gradient(rgba(162,155,167,.76) 28.3%,#0000 70.7%),radial-gradient(rgba(161,154,167,.59) 28.3%,#0000 70.7%),radial-gradient(rgba(183,174,175,.64) 28.3%,#0000 70.7%),radial-gradient(rgba(188,178,176,.59) 28.3%,#0000 70.7%),radial-gradient(rgba(144,139,160,.7) 28.3%,#0000 70.7%),radial-gradient(rgba(162,155,167,.67) 28.3%,#0000 70.7%),radial-gradient(rgba(184,175,175,.59) 28.3%,#0000 70.7%),radial-gradient(rgba(150,144,163,.81) 28.3%,#0000 70.7%),radial-gradient(rgba(152,146,163,.59) 28.3%,#0000 70.7%),radial-gradient(rgba(149,143,162,.52) 28.3%,#0000 70.7%),radial-gradient(rgba(170,162,170,.82) 28.3%,#0000 70.7%),radial-gradient(rgba(158,151,166,.84) 28.3%,#0000 70.7%),radial-gradient(rgba(174,166,171,.51) 28.3%,#0000 70.7%),radial-gradient(rgba(144,139,161,.76) 28.3%,#0000 70.7%),radial-gradient(rgba(178,170,173,.62) 28.3%,#0000 70.7%),radial-gradient(rgba(160,154,166,.8) 28.3%,#0000 70.7%),radial-gradient(rgba(144,139,161,.85) 28.3%,#0000 70.7%),radial-gradient(rgba(79,80,137,.68) 31.8%,#0000 70.7%),radial-gradient(rgba(78,78,136,.69) 31.8%,#0000 70.7%),radial-gradient(rgba(81,82,138,.63) 31.8%,#0000 70.7%),radial-gradient(rgba(78,78,136,.82) 31.8%,#0000 70.7%),radial-gradient(rgba(78,79,136,.79) 31.8%,#0000 70.7%),radial-gradient(rgba(79,80,137,.59) 31.8%,#0000 70.7%),radial-gradient(rgba(80,80,137,.69) 31.8%,#0000 70.7%),radial-gradient(rgba(79,79,136,.64) 31.8%,#0000 70.7%),radial-gradient(rgba(81,81,137,.81) 31.8%,#0000 70.7%),radial-gradient(rgba(172,176,222,.3),rgba(172,176,222,.1) 35.4%,#0000 70.7%),radial-gradient(#9d9fc6 24.7%,#0000 70.7%),radial-gradient(rgba(172,176,222,.18),rgba(172,176,222,.06) 35.4%,#0000 70.7%),radial-gradient(#7e7fad 24.7%,#0000 70.7%),radial-gradient(rgba(172,176,222,.18),rgba(172,176,222,.06) 35.4%,#0000 70.7%),radial-gradient(#7e7fad 24.7%,#0000 70.7%),linear-gradient(6.6deg,#0000 23.5%,rgba(176,180,224,.04),#0000 76.5%),linear-gradient(7.6deg,#0000 25%,rgba(176,180,224,.03),#0000 75%),linear-gradient(8.4deg,#0000 25.4%,rgba(176,180,224,.02),#0000 74.6%),linear-gradient(303.5deg,#0000 34%,rgba(176,180,224,.04),#0000 66%),linear-gradient(308.8deg,#0000 33.3%,rgba(176,180,224,.03),#0000 66.7%),linear-gradient(313.9deg,#0000 32.3%,rgba(176,180,224,.02),#0000 67.7%),linear-gradient(271.6deg,#0000 8.1%,rgba(176,180,224,.04),#0000 91.9%),linear-gradient(87.4deg,#0000 9%,rgba(176,180,224,.03),#0000 91%),linear-gradient(83.3deg,#0000 13.8%,rgba(176,180,224,.02),#0000 86.2%),radial-gradient(rgba(172,176,222,.24),rgba(172,176,222,.08) 35.4%,#0000 70.7%),radial-gradient(#8e90ba 24.7%,#0000 70.7%),radial-gradient(rgba(172,176,222,.17),rgba(172,176,222,.06) 35.4%,#0000 70.7%),radial-gradient(#7a7baa 24.7%,#0000 70.7%),radial-gradient(rgba(172,176,222,.14),rgba(172,176,222,.05) 35.4%,#0000 70.7%),radial-gradient(#7173a4 24.7%,#0000 70.7%),radial-gradient(rgba(172,176,222,.12),rgba(172,176,222,.04) 35.4%,#0000 70.7%),radial-gradient(#6d6fa1 24.7%,#0000 70.7%),radial-gradient(rgba(172,176,222,.12),rgba(172,176,222,.04) 35.4%,#0000 70.7%),radial-gradient(#6d6fa1 24.7%,#0000 70.7%),radial-gradient(rgba(172,176,222,.15),rgba(172,176,222,.05) 35.4%,#0000 70.7%),radial-gradient(#7677a7 24.7%,#0000 70.7%),radial-gradient(rgba(172,176,222,.17),rgba(172,176,222,.06) 35.4%,#0000 70.7%),radial-gradient(#7476a5 24.7%,#0000 70.7%),radial-gradient(rgba(172,176,222,.14),rgba(172,176,222,.05) 35.4%,#0000 70.7%),radial-gradient(#6d6fa0 24.7%,#0000 70.7%),radial-gradient(rgba(172,176,222,.1),rgba(172,176,222,.03) 35.4%,#0000 70.7%),radial-gradient(#696b9e 24.7%,#0000 70.7%),radial-gradient(#41427a 39.6%,rgba(65,66,122,.5) 55.2%,#0000 70.7%),radial-gradient(#43447b 39.6%,rgba(67,68,123,.5) 55.2%,#0000 70.7%),radial-gradient(#404179 49.5%,rgba(64,65,121,.5) 60.1%,#0000 70.7%),radial-gradient(#42437a 42.4%,rgba(66,67,122,.5) 56.6%,#0000 70.7%),radial-gradient(#43447b 22.6%,rgba(67,68,123,.5) 46.7%,#0000 70.7%),radial-gradient(#43447c 36.8%,rgba(67,68,124,.5) 53.7%,#0000 70.7%),radial-gradient(#43447b 24.7%,rgba(67,68,123,.5) 48.1%,#0000 70.7%),radial-gradient(#44457c 55.2%,rgba(68,69,124,.5) 62.9%,#0000 70.7%),radial-gradient(#44457c 38.2%,rgba(68,69,124,.5) 54.4%,#0000 70.7%),radial-gradient(#44457c 32.5%,rgba(68,69,124,.5) 51.6%,#0000 70.7%),radial-gradient(#4a4b84 50.9%,rgba(74,75,132,.5) 60.8%,#0000 70.7%),radial-gradient(#494a83 43.8%,rgba(73,74,131,.5) 57.3%,#0000 70.7%),radial-gradient(#494a83 19.8%,rgba(73,74,131,.5) 45.3%,#0000 70.7%),radial-gradient(#46477f 25.5%,rgba(70,71,127,.5) 48.1%,#0000 70.7%),radial-gradient(#484981 7.1%,rgba(72,73,129,.5) 38.9%,#0000 70.7%),radial-gradient(#494a83 17%,rgba(73,74,131,.5) 43.8%,#0000 70.7%),radial-gradient(#494a83 7.1%,rgba(73,74,131,.5) 38.9%,#0000 70.7%),radial-gradient(#44457c 48.8%,rgba(68,69,124,.5) 60.1%,#0000 70.7%),radial-gradient(#44457c 31.8%,rgba(68,69,124,.5) 51.6%,#0000 70.7%),radial-gradient(#44457c 18.4%,rgba(68,69,124,.5) 44.5%,#0000 70.7%),radial-gradient(#44457c 31.8%,rgba(68,69,124,.5) 51.6%,#0000 70.7%),radial-gradient(#44457c 28.3%,rgba(68,69,124,.5) 49.5%,#0000 70.7%),radial-gradient(#44457c 37.5%,rgba(68,69,124,.5) 54.4%,#0000 70.7%),radial-gradient(#44457c 12%,rgba(68,69,124,.5) 41.7%,#0000 70.7%),radial-gradient(#44457c 17%,rgba(68,69,124,.5) 43.8%,#0000 70.7%),radial-gradient(#44457c 13.4%,rgba(68,69,124,.5) 42.4%,#0000 70.7%),radial-gradient(#44457c 17%,rgba(68,69,124,.5) 43.8%,#0000 70.7%),radial-gradient(#4a4b84 9.9%,rgba(74,75,132,.5) 40.3%,#0000 70.7%),radial-gradient(#4a4b84 7.1%,rgba(74,75,132,.5) 38.9%,#0000 70.7%),radial-gradient(#484983 31.8%,rgba(72,73,131,.5) 50.9%,#0000 70.7%),radial-gradient(#4b4c86 36.8%,rgba(75,76,134,.5) 53.7%,#0000 70.7%),radial-gradient(#3a3b70 7.1%,rgba(58,59,112,.5) 38.9%,#0000 70.7%),radial-gradient(#404174 7.1%,rgba(64,65,116,.5) 38.9%,#0000 70.7%),radial-gradient(#46477f 7.1%,rgba(70,71,127,.5) 38.9%,#0000 70.7%),radial-gradient(#44457c 29.7%,rgba(68,69,124,.5) 50.2%,#0000 70.7%),radial-gradient(#44457c 27.6%,rgba(68,69,124,.5) 49.5%,#0000 70.7%),radial-gradient(#44457c 22.6%,rgba(68,69,124,.5) 46.7%,#0000 70.7%),radial-gradient(#43447c 17%,rgba(67,68,124,.5) 43.8%,#0000 70.7%),radial-gradient(#44457c 21.2%,rgba(68,69,124,.5) 46%,#0000 70.7%),radial-gradient(#44457c 13.4%,rgba(68,69,124,.5) 41.7%,#0000 70.7%),radial-gradient(#44457c 7.1%,rgba(68,69,124,.5) 38.9%,#0000 70.7%),radial-gradient(#44457c 7.8%,rgba(68,69,124,.5) 38.9%,#0000 70.7%),radial-gradient(#474880 14.8%,rgba(71,72,128,.5) 42.4%,#0000 70.7%),radial-gradient(#494a83 10.6%,rgba(73,74,131,.5) 41%,#0000 70.7%),radial-gradient(#44457c 14.1%,rgba(68,69,124,.5) 42.4%,#0000 70.7%),radial-gradient(#44457c 22.6%,rgba(68,69,124,.5) 46.7%,#0000 70.7%),radial-gradient(64px 39.7px at 64px 64px,#4d4e88 100%,#444580 161%),radial-gradient(64px 39.7px at 64px 0,#4d4e88 96.5%,#0000),radial-gradient(#0000 62.2%,rgba(255,246,220,.15) 67.2%,rgba(255,248,226,.38) 70%,rgba(255,244,216,.3) 70.7%),radial-gradient(64px 39.7px at 64px 0,rgba(48,49,121,.84) 100%,rgba(48,49,121,.72) 101.2%,rgba(72,62,102,.58) 103.5%,rgba(92,72,80,.44) 107%,rgba(112,84,58,.3) 112%,rgba(112,84,58,.21) 119%,rgba(112,84,58,.14) 128%,rgba(112,84,58,.09) 138%,rgba(112,84,58,.05) 148%,rgba(112,84,58,.02) 157%,#0000 166%),radial-gradient(rgba(136,129,135,.45) 10.6%,rgba(136,129,135,.2) 42.4%,#0000 70.7%),radial-gradient(rgba(138,131,136,.35) 10.6%,rgba(138,131,136,.16) 42.4%,#0000 70.7%),radial-gradient(rgba(154,146,146,.4) 10.6%,rgba(154,146,146,.18) 42.4%,#0000 70.7%),radial-gradient(rgba(178,170,166,.35) 10.6%,rgba(178,170,166,.16) 42.4%,#0000 70.7%),radial-gradient(rgba(138,131,136,.5) 10.6%,rgba(138,131,136,.23) 42.4%,#0000 70.7%),linear-gradient(34.1deg,#0000 34.6%,rgba(255,247,226,.17),#0000 65.4%),linear-gradient(31.9deg,#0000 32%,rgba(255,247,226,.1),#0000 68%),linear-gradient(273.8deg,#0000 19.5%,rgba(255,247,226,.17),#0000 80.5%),linear-gradient(276.1deg,#0000 20.2%,rgba(255,247,226,.1),#0000 79.8%),linear-gradient(278.8deg,#0000 20.7%,rgba(255,247,226,.03),#0000 79.3%),linear-gradient(314.9deg,#0000 38.6%,rgba(255,247,226,.17),#0000 61.4%),linear-gradient(318.1deg,#0000 36.9%,rgba(255,247,226,.1),#0000 63.1%),linear-gradient(9.9deg,#0000 23.3%,rgba(255,247,226,.1),#0000 76.7%),radial-gradient(rgba(255,250,232,.95) 24.7%,#0000 70.7%),linear-gradient(33.3deg,#0000 34.4%,rgba(255,247,226,.14),#0000 65.6%),radial-gradient(rgba(255,247,226,.24),rgba(255,247,226,.08) 38.9%,#0000 70.7%),radial-gradient(rgba(255,250,232,.76) 24.7%,#0000 70.7%),radial-gradient(rgba(255,247,226,.22),rgba(255,247,226,.08) 38.9%,#0000 70.7%),radial-gradient(rgba(255,250,232,.71) 24.7%,#0000 70.7%),linear-gradient(357.2deg,#0000 16%,rgba(255,247,226,.12),#0000 84%),linear-gradient(355deg,#0000 17%,rgba(255,247,226,.07),#0000 83%),radial-gradient(rgba(255,247,226,.21),rgba(255,247,226,.07) 38.9%,#0000 70.7%),radial-gradient(rgba(255,250,232,.66) 24.7%,#0000 70.7%),linear-gradient(290.4deg,#0000 24.1%,rgba(255,247,226,.08),#0000 75.9%),linear-gradient(289.8deg,#0000 22.3%,rgba(255,247,226,.04),#0000 77.7%),radial-gradient(rgba(255,250,232,.66) 24.7%,#0000 70.7%),linear-gradient(87.2deg,#0000 14.5%,rgba(255,247,226,.13),#0000 85.5%),linear-gradient(87.3deg,#0000 12.9%,rgba(255,247,226,.07),#0000 87.1%),linear-gradient(278.7deg,#0000 19.9%,rgba(255,247,226,.13),#0000 80.1%),linear-gradient(278.5deg,#0000 18%,rgba(255,247,226,.07),#0000 82%),radial-gradient(rgba(255,247,226,.22),rgba(255,247,226,.08) 38.9%,#0000 70.7%),radial-gradient(rgba(255,250,232,.71) 24.7%,#0000 70.7%),radial-gradient(rgba(255,250,232,.57) 24.7%,#0000 70.7%),radial-gradient(rgba(255,247,226,.12),rgba(255,247,226,.04) 38.9%,#0000 70.7%),radial-gradient(rgba(255,250,232,.38) 24.7%,#0000 70.7%),radial-gradient(rgba(255,250,232,.43) 24.7%,#0000 70.7%),radial-gradient(rgba(255,249,230,.35) 21.2%,#0000 70.7%),radial-gradient(rgba(255,249,230,.25) 21.2%,#0000 70.7%),radial-gradient(rgba(255,249,230,.3) 21.2%,#0000 70.7%),radial-gradient(rgba(255,249,230,.42) 21.2%,#0000 70.7%),radial-gradient(rgba(255,249,230,.38) 21.2%,#0000 70.7%),radial-gradient(rgba(255,249,230,.45) 21.2%,#0000 70.7%),radial-gradient(rgba(255,249,230,.42) 21.2%,#0000 70.7%),radial-gradient(#9d9089 48.8%,rgba(157,144,137,.5) 59.4%,#0000 70.7%),radial-gradient(#aea094 52.3%,rgba(174,160,148,.5) 61.5%,#0000 70.7%),radial-gradient(#aea094 34.6%,rgba(174,160,148,.5) 52.3%,#0000 70.7%),radial-gradient(#aea094 33.9%,rgba(174,160,148,.5) 52.3%,#0000 70.7%),radial-gradient(#a89c95 33.9%,rgba(168,156,149,.5) 52.3%,#0000 70.7%),radial-gradient(#a89c95 25.5%,rgba(168,156,149,.5) 48.1%,#0000 70.7%),radial-gradient(#a89c95 12.7%,rgba(168,156,149,.5) 41.7%,#0000 70.7%),radial-gradient(#aa9d94 21.9%,rgba(170,157,148,.5) 46.7%,#0000 70.7%),radial-gradient(#a0938c 12.7%,rgba(160,147,140,.5) 41.7%,#0000 70.7%),radial-gradient(#a69991 12.7%,rgba(166,153,145,.5) 41.7%,#0000 70.7%),radial-gradient(#a69991 12.7%,rgba(166,153,145,.5) 41.7%,#0000 70.7%),radial-gradient(#a69991 12.7%,rgba(166,153,145,.5) 41.7%,#0000 70.7%),radial-gradient(#a89a91 12.7%,rgba(168,154,145,.5) 41.7%,#0000 70.7%),radial-gradient(#a89a91 12.7%,rgba(168,154,145,.5) 41.7%,#0000 70.7%),radial-gradient(#aa9c92 12.7%,rgba(170,156,146,.5) 41.7%,#0000 70.7%),radial-gradient(#ac9e94 12.7%,rgba(172,158,148,.5) 41.7%,#0000 70.7%),radial-gradient(#ac9e94 12.7%,rgba(172,158,148,.5) 41.7%,#0000 70.7%),radial-gradient(#ac9e94 12.7%,rgba(172,158,148,.5) 41.7%,#0000 70.7%),radial-gradient(#a4978f 12.7%,rgba(164,151,143,.5) 41.7%,#0000 70.7%),radial-gradient(#a4978f 12.7%,rgba(164,151,143,.5) 41.7%,#0000 70.7%),radial-gradient(#a4978f 12.7%,rgba(164,151,143,.5) 41.7%,#0000 70.7%),radial-gradient(#a69991 12.7%,rgba(166,153,145,.5) 41.7%,#0000 70.7%),radial-gradient(#a69991 12.7%,rgba(166,153,145,.5) 41.7%,#0000 70.7%),radial-gradient(#b0a297 12.7%,rgba(176,162,151,.5) 41.7%,#0000 70.7%),radial-gradient(#b0a297 12.7%,rgba(176,162,151,.5) 41.7%,#0000 70.7%),radial-gradient(#b0a297 12.7%,rgba(176,162,151,.5) 41.7%,#0000 70.7%),radial-gradient(#b0a297 12.7%,rgba(176,162,151,.5) 41.7%,#0000 70.7%),radial-gradient(#b0a297 12.7%,rgba(176,162,151,.5) 41.7%,#0000 70.7%),radial-gradient(#b0a297 12.7%,rgba(176,162,151,.5) 41.7%,#0000 70.7%),radial-gradient(#b0a297 12.7%,rgba(176,162,151,.5) 41.7%,#0000 70.7%),radial-gradient(#b0a297 12.7%,rgba(176,162,151,.5) 41.7%,#0000 70.7%),radial-gradient(#b0a297 12.7%,rgba(176,162,151,.5) 41.7%,#0000 70.7%),radial-gradient(#d0c2b2 12.7%,rgba(208,194,178,.5) 41.7%,#0000 70.7%),radial-gradient(#d0c2b2 12.7%,rgba(208,194,178,.5) 41.7%,#0000 70.7%),radial-gradient(#d0c2b2 12.7%,rgba(208,194,178,.5) 41.7%,#0000 70.7%),radial-gradient(#b6a89c 12.7%,rgba(182,168,156,.5) 41.7%,#0000 70.7%),radial-gradient(#b6a89c 12.7%,rgba(182,168,156,.5) 41.7%,#0000 70.7%),radial-gradient(rgba(254,246,226,.5) 10.6%,rgba(254,246,226,.23) 42.4%,#0000 70.7%),radial-gradient(rgba(254,246,226,.5) 10.6%,rgba(254,246,226,.23) 42.4%,#0000 70.7%),radial-gradient(rgba(254,246,226,.5) 10.6%,rgba(254,246,226,.23) 42.4%,#0000 70.7%),radial-gradient(rgba(253,245,224,.45) 10.6%,rgba(253,245,224,.2) 42.4%,#0000 70.7%),radial-gradient(rgba(253,245,224,.45) 10.6%,rgba(253,245,224,.2) 42.4%,#0000 70.7%),radial-gradient(rgba(232,220,200,.35) 10.6%,rgba(232,220,200,.16) 42.4%,#0000 70.7%),radial-gradient(rgba(232,220,200,.35) 10.6%,rgba(232,220,200,.16) 42.4%,#0000 70.7%),radial-gradient(rgba(232,220,200,.35) 10.6%,rgba(232,220,200,.16) 42.4%,#0000 70.7%),radial-gradient(rgba(234,222,202,.3) 10.6%,rgba(234,222,202,.14) 42.4%,#0000 70.7%),radial-gradient(rgba(234,222,202,.3) 10.6%,rgba(234,222,202,.14) 42.4%,#0000 70.7%),radial-gradient(rgba(234,222,202,.3) 10.6%,rgba(234,222,202,.14) 42.4%,#0000 70.7%),radial-gradient(rgba(236,224,204,.3) 10.6%,rgba(236,224,204,.14) 42.4%,#0000 70.7%),radial-gradient(rgba(238,226,206,.35) 10.6%,rgba(238,226,206,.16) 42.4%,#0000 70.7%);
  background-size: 1px .6px,1.2px 1px,1.5px 1.5px,1.4px .9px,1.7px 1.4px,1.1px 1.1px,1.4px 1.7px,1.2px .6px,1.4px .9px,1.6px 1.5px,1.5px .6px,1.6px 1px,1.9px 1.5px,1.5px 1.3px,1.8px 1.9px,1.2px .7px,1.3px 1.3px,1.6px 2px,1.4px .6px,1.7px 1.2px,1.9px 1.8px,.9px .6px,1.1px 1.5px,1.4px 2.1px,1.8px .6px,2px 1.2px,2.3px 1.8px,1.4px .8px,1.6px 1.4px,1.8px 2px,1.5px .6px,1.9px 1.1px,2.2px 1.7px,1.3px .6px,1.5px 1.5px,1.7px 2.1px,1.3px .6px,1.6px 1.4px,1.9px 2.1px,2.1px 1.5px,2.4px 2.2px,2px .8px,2.1px 1.5px,2.4px 2.1px,1.4px 1px,1.5px 1.8px,1.8px 2.5px,1.6px 1.8px,1.9px 2.5px,1.7px 1.9px,2px 2.7px,1.9px .9px,2px 1.8px,2.3px 2.5px,2.2px .6px,2.5px 1.6px,2.9px 2.3px,1.8px .6px,2.2px 1.7px,2.5px 2.3px,2.6px 1.7px,2.9px 2.4px,1.3px .6px,1.4px .6px,1.9px 1.8px,2.2px 2.5px,1.4px 1px,1.6px 2.1px,1.8px 2.5px,2.4px .8px,2.6px 1.7px,2.9px 2.4px,2px 2.1px,2.3px 2.5px,1.6px .6px,2.6px 1.8px,2.9px 2.5px,1.9px .6px,2.5px 1.9px,2.9px 2.7px,2.1px 2.4px,2.4px 2.8px,2.4px 2.3px,2.7px 2.8px,1.2px .6px,1.9px 2.6px,2.2px 3px,1.3px .6px,1.7px 2.5px,2px 3px,1px .7px,1.9px 2.7px,2.2px 3.2px,1.2px .7px,2px .7px,2.6px 3.3px,2.9px 3.9px,2.1px .6px,4px 2.6px,4.1px 3.1px,2.5px .5px,1.7px .6px,3.5px 2.9px,3.6px 3.4px,2.2px .5px,1.7px .9px,2.5px .6px,4.7px 2.1px,4.8px 2.4px,1.8px .8px,2.5px 3.8px,2.8px 4.5px,1.9px .6px,3.9px 3px,4px 3.5px,4.8px .8px,5px 1.3px,5px 2.4px,5.2px 2.9px,2.4px 4.7px,2.8px 5.6px,3px .6px,5.7px 3.4px,5.9px 4px,3.7px .6px,5.1px 3.3px,4.8px 5.2px,4.9px 6.2px,3px .9px,2.5px 1.2px,6.6px 3px,.9px .8px,.7px .6px,.8px .7px,.7px .6px,.7px .7px,1.2px .7px,1px .6px,1.6px 1px,1.5px 1px,1px .7px,1.1px .9px,1px .6px,1.6px 1px,1.4px 1px,1.4px .9px,1.5px .9px,1.2px .8px,1.4px .8px,1.2px 1px,1.5px .9px,1.3px .8px,1.3px .9px,1.3px .7px,1.5px .9px,1.4px .8px,1px .7px,5.3px 4.3px,1.4px 1.2px,9.2px 8.8px,2px 1.9px,7.5px 6px,1.2px 1px,14.5px 5.9px,16.8px 7.1px,18px 8px,8.5px 9.8px,9.5px 10.2px,10.3px 10.4px,4.6px 7.2px,5.3px 7.3px,6.3px 7.6px,5.8px 8px,1.5px 2px,2.5px 2.1px,1px .9px,2.4px 2.4px,1px .9px,2.2px 2.2px,1px .9px,2px 1.9px,1px .9px,1px 3.6px,1px .9px,4px 1px,1px .9px,2.8px 1.8px,1px .9px,1.8px 1.8px,1px .9px,16.7px 15.7px,16.7px 15.7px,32.7px 17.6px,18.1px 17.7px,6.6px 16.7px,19.3px 11.4px,11.9px 10.5px,31.1px 38.5px,12.2px 20px,12.6px 13.9px,24.4px 27.1px,18.9px 19px,15.5px 6.5px,11.1px 11.5px,8.3px 7.4px,13.6px 6.6px,7px 5.1px,20.9px 26.7px,13.5px 12.8px,8.7px 10.9px,13.9px 12.4px,12.1px 11.8px,13.8px 17px,8.3px 9.1px,8.2px 11px,8.4px 9.5px,8.1px 11.1px,8.1px 8.7px,4.6px 6.1px,6px 28.6px,6.5px 34.5px,7.1px 2.7px,2.8px 4.4px,5.1px 7.5px,13.9px 11.3px,13.9px 10.1px,10.8px 10.5px,10.7px 8.4px,8.8px 12.1px,8.3px 9.4px,8.3px 7.2px,7.8px 8.4px,9px 9.2px,9.9px 7.3px,7.4px 11px,10px 11.1px,128px 64px,128px 64px,176px 176px,128px 64px,5.5px 4.1px,4.4px 2.9px,8.1px 3.7px,5.6px 3.7px,5.1px .4px,3.3px 3px,3.3px 3px,1.9px 3.7px,2.3px 3.5px,2.6px 3.3px,4.1px 4.2px,4.3px 4.1px,3.3px 2.4px,1.1px .7px,3.3px 2.9px,2.2px 2px,.8px .7px,2.2px 2px,.8px .7px,2.6px 1.8px,2.7px 2.1px,2.3px 2px,.8px .7px,2px 1.9px,2.3px 2px,.8px .7px,1.8px 1.8px,2px 1.8px,1.9px 2px,2.2px 2.1px,2.2px 2px,.8px .7px,.8px .7px,2.2px 2px,.8px .7px,.8px .7px,.6px .4px,.6px .4px,.6px .5px,.8px .4px,.8px .4px,1px .6px,1px .5px,16.1px 12.2px,26.4px 11.3px,11.3px 6.5px,10.5px 6.8px,10.1px 7.1px,7.7px 6.2px,6.5px 4.4px,9.8px 4.2px,13.3px .7px,4px 1.1px,4px 1.1px,4px 1.1px,7.4px 2.5px,3.6px 1.6px,4.9px 2.2px,1.5px 1.2px,1.5px 1.2px,1.5px 1.2px,1.5px 2.3px,1.5px 2.3px,1.5px 2.3px,1.6px 1.7px,1.6px 1.7px,1.7px 1.4px,1.7px 1.4px,1.7px 1.4px,.7px .8px,.7px .8px,.7px .8px,.7px .5px,.7px .5px,.7px .5px,2px 1.7px,2px 1.7px,2px 1.7px,1.1px 1.2px,1.3px 1.8px,5.5px 5.4px,5.5px 5.4px,5.5px 5.4px,5px 5.4px,5px 5.4px,4.2px 3.2px,4.2px 3.2px,4.2px 3.2px,4px 4.2px,4px 4.2px,4px 4.2px,8.2px 2.2px,5.9px 4.7px;
  background-position: 91px 98.5px,95.3px 102.2px,95.2px 101.5px,50.1px 107.4px,50px 106.7px,107.2px 98px,107px 97.3px,93.8px 108.8px,93.8px 108.7px,93.6px 107.9px,44px 110px,44px 109.8px,43.8px 109px,30px 98.7px,29.8px 97.9px,108.6px 99.5px,108.5px 99px,108.4px 98.2px,96.4px 109.8px,96.2px 109.4px,96.1px 108.6px,10.3px 97.9px,10.2px 97.2px,10.1px 96.4px,69.2px 110.3px,69.1px 109.9px,69px 109.1px,103.4px 100.9px,103.3px 100.5px,103.2px 99.7px,37.3px 113.1px,37.1px 112.7px,37px 111.9px,17.8px 100.7px,17.7px 100px,17.6px 99.2px,106.5px 105.5px,106.4px 104.8px,106.2px 104px,40.1px 105.1px,39.9px 104.3px,86.3px 107px,86.2px 106.5px,86px 105.7px,14.6px 95.2px,14.6px 94.6px,14.4px 93.8px,15.2px 94.1px,15.1px 93.3px,109.7px 91px,109.6px 90.2px,24.5px 101.6px,24.4px 100.9px,24.2px 100px,51.8px 108.9px,51.6px 108.1px,51.5px 107.3px,28.7px 108.2px,28.5px 107.2px,28.3px 106.4px,53.1px 105.1px,53px 104.3px,53.8px 104.3px,17.8px 104.7px,17.5px 103.6px,17.3px 102.7px,10.9px 93px,10.9px 92px,10.7px 91.5px,46.1px 108.7px,46px 107.9px,45.9px 107.1px,19.4px 94.6px,19.3px 94.1px,31.9px 110.6px,31.4px 109.5px,31.2px 108.7px,99.3px 108.6px,99px 107.4px,98.8px 106.6px,109.5px 93.8px,109.4px 93.3px,21.4px 96.6px,21.2px 96.1px,22px 95.7px,11.7px 87px,11.6px 86.4px,8.7px 95.3px,8.5px 93.4px,8.3px 92.9px,122.3px 79.8px,10.4px 87.8px,10.2px 87.2px,118.3px 83.7px,114.7px 96.8px,114.4px 94.4px,114.3px 93.7px,92.7px 111.9px,91.8px 110px,91.7px 109.4px,92.5px 112.3px,103.6px 108.3px,102.7px 106.1px,102.7px 105.5px,103.3px 108.6px,11px 85.9px,52.8px 119.9px,51.8px 118.6px,51.7px 118.1px,118px 91.5px,117.7px 88.6px,117.5px 87.8px,25.4px 110.3px,24.4px 108px,24.4px 107.3px,71.4px 126.9px,71.3px 126.2px,43.5px 117.1px,43.4px 116.6px,120.5px 78.5px,120.3px 77.4px,35.4px 115.8px,34px 113.1px,33.9px 112.4px,35px 116.2px,98.8px 113.8px,16px 91.1px,16px 89.9px,16.9px 95.8px,17.2px 89.1px,31.7px 119.1px,108px 91.8px,11.5px 85.9px,123.6px 76.9px,114.4px 87.1px,105.1px 93.4px,24px 93.9px,75.8px 102.2px,17.2px 90.1px,8.6px 84.1px,111px 89.5px,22.1px 93px,42.2px 100px,3.5px 77.8px,99.2px 95.8px,118.3px 83.1px,92.7px 97.2px,44.2px 100.3px,116.5px 86.1px,112.5px 89px,22.2px 94.5px,2.4px 75.7px,117.6px 84.8px,119.5px 83.1px,113.4px 88.6px,28.2px 97px,112.6px 89.7px,87.1px 18.7px,89px 20.3px,70.1px 37.9px,73.7px 41.4px,69.3px 22px,72.4px 24.5px,19.7px 52.8px,33.2px 54px,48.9px 55.9px,18.2px 46.5px,22.9px 39.2px,28.3px 32.4px,17.7px 54.7px,17.4px 61.3px,17.4px 67.8px,17.2px 51px,19.4px 54px,62.3px 97.5px,63.1px 98.1px,80.8px 79.7px,81.5px 80.5px,78.9px 72.7px,79.5px 73.3px,66.1px 82px,66.6px 82.6px,124.8px 59px,124.8px 60.3px,71.4px 1.6px,72.8px 1.7px,35.9px 10.9px,36.9px 11.4px,65.1px 74.4px,65.5px 74.9px,89.7px 12.6px,98.8px 20.3px,64.9px 4.7px,51.7px 8.2px,110.9px 26px,59.9px 15.9px,87px 19.3px,82.3px 29.6px,100.4px 31.9px,84.6px 53px,81.4px 67.2px,63.4px 82.6px,68.4px 94.8px,59.5px 83.2px,56.5px 89.3px,40.7px 94px,37.6px 93.9px,31.9px 34.3px,41.8px 32.5px,30.7px 46.7px,31.2px 21.2px,46.9px 33.5px,64.9px 24.9px,63.2px 36.6px,72.6px 49.2px,62.1px 60.9px,75.4px 62.8px,98.8px 84.5px,106.9px 81.5px,114px 32.2px,113.1px 44.9px,54.6px 3.4px,112.8px 55.3px,27.5px 34.8px,62.6px 21px,54.8px 32px,43.2px 37.6px,43.2px 18.4px,70.7px 40.6px,66.5px 54.8px,68.8px 63.7px,83px 59.8px,78.2px 84.2px,50.2px 92px,105.4px 28.4px,84.9px 22.6px,0 0,0 64px,-24px -48px,0 64px,78.3px 113.3px,82.6px 115.9px,56.6px 113.8px,47.9px 110.7px,62.9px 127.7px,81.2px 108.1px,83.3px 109.4px,80.7px 108.6px,80.2px 111.8px,79.7px 114.6px,78.3px 108.2px,75.4px 110.9px,76.2px 107px,81.2px 108.5px,29.7px 105.9px,29.2px 105.6px,29.9px 106.3px,27.6px 108.8px,28.3px 109.4px,42px 113.6px,44.1px 113.3px,41.1px 113.5px,41.8px 114.2px,53.3px 117.8px,53.6px 116.7px,120px 86.9px,60.8px 109.2px,60.7px 107.8px,60.9px 109px,61px 107.5px,60.6px 109.7px,61.4px 110.4px,39px 109.6px,79px 113.6px,79.7px 114.2px,62.6px 119.1px,64.9px 123.6px,87.2px 119.9px,68.1px 109px,5.3px 87.3px,66.6px 124.4px,56.8px 115.9px,111.5px 100.4px,74.5px 109.8px,44.2px 107.7px,60px 108.2px,41.2px 108.9px,71.7px 101.2px,64.6px 102.7px,79.4px 100.2px,42.2px 100.1px,58.8px 127.3px,73px 126.3px,76.8px 125.3px,80.7px 124.4px,68.1px 121.8px,66.9px 121.7px,62.8px 120.9px,86.8px 118.5px,87.8px 118.1px,88.8px 117.7px,115.1px 99.7px,116.6px 97.4px,118.1px 95.1px,114.3px 95.8px,115.5px 93.7px,20.3px 110.4px,22.1px 112px,23.9px 113.5px,16.6px 106.9px,17.6px 108px,18.7px 109.1px,25.7px 115.3px,27px 116.1px,28.2px 117px,39.5px 118.9px,40.8px 119.4px,42.1px 119.9px,107.1px 105.8px,109.3px 101px,16.9px 103.6px,20.4px 106.9px,24px 110.2px,8.6px 90px,12.8px 97.4px,34.8px 117.6px,38px 118.9px,41.2px 120.2px,107.3px 101.6px,109.4px 98.8px,111.5px 96.1px,68.8px 124.5px,87.1px 105px;
  background-repeat: no-repeat;
  box-shadow: 0 12px 30px -8px rgba(255,234,196,.5),0 5px 12px -4px rgba(255,240,214,.45);
}

#header h1.heading a {
  position: relative;
  display: block;
  margin: -168px 0 0;
  padding: 168px 0 0;
  border: 0;
  font-size: 0;
  line-height: 0;
  background: transparent;
}

#header h1.heading a span {
  display: inline-block;
  padding: 0 .12em;
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-size: 68px;
  font-weight: 400;
  line-height: 1.05;
  color: #fffaff;
  text-shadow: 0 1px 0 rgba(40,30,90,.35);
  font-style: normal;
  letter-spacing: 0;
  text-transform: none;
}

#header h1.heading a span:after {
  content: "by the light of the moon";
  display: block;
  margin-top: 8px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 10.5px;
  line-height: 1.4;
  letter-spacing: .42em;
  text-transform: uppercase;
  color: #e4def6;
  text-shadow: none;
}

#header h1.heading img.logo {
  display: none;
}

#header h1.heading a:before {
  content: "";
  position: absolute;
  top: 0;
  left: 50%;
  width: 150px;
  height: 8px;
  background-image: radial-gradient(2px at 2px,#fff,rgba(255,255,255,.9) 40%,#0000),radial-gradient(6px 4px at 6px,rgba(255,248,230,.75),rgba(255,248,230,.3) 40%,#0000),radial-gradient(150px 1.5px at 0,rgba(255,255,255,.95),rgba(255,242,214,.6) 10%,rgba(246,222,255,.22) 45%,#0000),radial-gradient(120px 3.5px at 0,rgba(255,230,240,.26),rgba(255,230,240,.08) 50%,#0000);
  background-size: 4px 4px,12px 8px,150px 3px,120px 7px;
  background-position: 4px 2px,0 0,6px 2.5px,6px .5px;
  background-repeat: no-repeat;
  transform-origin: 6px 4px;
  transform: translate(164px,10px) rotate(-20deg) scale(.15,1);
  opacity: 0;
  filter: opacity(1);
  transition: transform .01s linear .4s,opacity .3s ease,filter .01s linear .36s;
}

#header h1.heading:hover a:before,
#header h1.heading a:focus-visible:before {
  transform: translate(-246px,159px) rotate(-20deg) scale(1,1);
  opacity: 1;
  filter: opacity(0);
  transition: transform 1.3s ease-out,opacity .25s ease-out .05s,filter .7s ease-in .65s;
}

#header h1.heading a:after {
  content: "";
  position: absolute;
  top: 0;
  left: 50%;
  width: 360px;
  height: 200px;
  margin-left: -180px;
  background-image: radial-gradient(3.02px at 3.02px,#fff,rgba(255,255,255,.9) 35%,rgba(255,246,220,.5) 70%,#0000),radial-gradient(18.9px 1.42px at 18.9px,rgba(255,246,220,.95),rgba(255,246,220,.45) 22%,rgba(255,246,220,.12) 55%,#0000),radial-gradient(1.42px 21.73px at 1.42px,rgba(255,246,220,.95),rgba(255,246,220,.45) 22%,rgba(255,246,220,.12) 55%,#0000),radial-gradient(10.4px at 10.4px,rgba(255,246,220,.38),rgba(255,246,220,.14) 40%,#0000),radial-gradient(3.53px at 3.53px,#fff,rgba(255,255,255,.9) 35%,rgba(236,238,255,.5) 70%,#0000),radial-gradient(22.05px 1.65px at 22.05px,rgba(236,238,255,.95),rgba(236,238,255,.45) 22%,rgba(236,238,255,.12) 55%,#0000),radial-gradient(1.65px 25.36px at 1.65px,rgba(236,238,255,.95),rgba(236,238,255,.45) 22%,rgba(236,238,255,.12) 55%,#0000),radial-gradient(12.13px at 12.13px,rgba(236,238,255,.38),rgba(236,238,255,.14) 40%,#0000),radial-gradient(2.18px at 2.18px,#fff,rgba(255,255,255,.9) 35%,rgba(255,244,226,.5) 70%,#0000),radial-gradient(13.65px 1.02px at 13.65px,rgba(255,244,226,.95),rgba(255,244,226,.45) 22%,rgba(255,244,226,.12) 55%,#0000),radial-gradient(1.02px 15.7px at 1.02px,rgba(255,244,226,.95),rgba(255,244,226,.45) 22%,rgba(255,244,226,.12) 55%,#0000),radial-gradient(7.51px at 7.51px,rgba(255,244,226,.38),rgba(255,244,226,.14) 40%,#0000),radial-gradient(2.52px at 2.52px,#fff,rgba(255,255,255,.9) 35%,rgba(255,248,232,.5) 70%,#0000),radial-gradient(15.75px 1.18px at 15.75px,rgba(255,248,232,.95),rgba(255,248,232,.45) 22%,rgba(255,248,232,.12) 55%,#0000),radial-gradient(1.18px 18.11px at 1.18px,rgba(255,248,232,.95),rgba(255,248,232,.45) 22%,rgba(255,248,232,.12) 55%,#0000),radial-gradient(8.66px at 8.66px,rgba(255,248,232,.38),rgba(255,248,232,.14) 40%,#0000),radial-gradient(1.85px at 1.85px,#fff,rgba(255,255,255,.9) 35%,rgba(232,236,255,.5) 70%,#0000),radial-gradient(11.55px .87px at 11.55px,rgba(232,236,255,.95),rgba(232,236,255,.45) 22%,rgba(232,236,255,.12) 55%,#0000),radial-gradient(.87px 13.28px at .87px,rgba(232,236,255,.95),rgba(232,236,255,.45) 22%,rgba(232,236,255,.12) 55%,#0000),radial-gradient(6.35px at 6.35px,rgba(232,236,255,.38),rgba(232,236,255,.14) 40%,#0000),radial-gradient(1.85px at 1.85px,#fff,rgba(255,255,255,.9) 35%,rgba(255,246,226,.5) 70%,#0000),radial-gradient(11.55px .87px at 11.55px,rgba(255,246,226,.95),rgba(255,246,226,.45) 22%,rgba(255,246,226,.12) 55%,#0000),radial-gradient(.87px 13.28px at .87px,rgba(255,246,226,.95),rgba(255,246,226,.45) 22%,rgba(255,246,226,.12) 55%,#0000),radial-gradient(6.35px at 6.35px,rgba(255,246,226,.38),rgba(255,246,226,.14) 40%,#0000);
  background-size: 6.05px 6.05px,37.8px 2.84px,2.84px 43.47px,20.79px 20.79px,7.06px 7.06px,44.1px 3.31px,3.31px 50.71px,24.26px 24.26px,4.37px 4.37px,27.3px 2.05px,2.05px 31.39px,15.02px 15.02px,5.04px 5.04px,31.5px 2.36px,2.36px 36.22px,17.33px 17.33px,3.7px 3.7px,23.1px 1.73px,1.73px 26.57px,12.71px 12.71px,3.7px 3.7px,23.1px 1.73px,1.73px 26.57px,12.71px 12.71px;
  background-position: 26.98px 30.98px,11.1px 32.58px,28.58px 12.27px,19.6px 23.6px,334.47px 108.47px,315.95px 110.35px,336.35px 86.64px,325.87px 99.87px,65.82px 149.82px,54.35px 150.98px,66.98px 136.3px,60.49px 144.49px,301.48px 19.48px,288.25px 20.82px,302.82px 3.89px,295.34px 13.34px,8.15px 98.15px,-1.55px 99.13px,9.13px 86.72px,3.65px 93.65px,348.15px 58.15px,338.45px 59.13px,349.13px 46.72px,343.65px 53.65px;
  background-repeat: no-repeat;
  opacity: 0;
  filter: opacity(1);
  transition: opacity .3s ease,filter .01s linear .32s;
}

#header h1.heading:hover a:after,
#header h1.heading a:focus-visible:after {
  opacity: 1;
  filter: opacity(0);
  transition: opacity .4s ease-out .55s,filter .9s ease-in-out 1s;
}

#header div.clear {
  display: none;
}

#header h1.heading a:focus-visible {
  outline: none;
}

#header h1.heading a:focus-visible span {
  outline: 2px solid #fff3cf;
  outline-offset: 6px;
}

#header>nav:last-of-type {
  order: 1;
  position: static;
  display: block;
  margin: 22px 0 0;
}

#header .primary {
  position: relative;
  z-index: 2;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  float: none;
  width: auto;
  padding: 0;
  background-color: transparent;
  box-shadow: none;
}

#header .primary>li {
  display: block;
  float: none;
  margin: 0;
  white-space: nowrap;
}

#header .primary>li+li:before {
  content: "\2726";
  display: inline-block;
  vertical-align: middle;
  margin: 0 9px 2px;
  font-size: 9px;
  color: #ffe9b8;
}

#header .primary>li.search:before {
  display: none;
}

#header .primary>li.search {
  flex-basis: 100%;
  margin: 14px 0 0;
}

#header .primary>li>a,
#header .primary>li>a:visited {
  display: inline-block;
  vertical-align: middle;
  margin: 0;
  padding: 6px 2px 7px;
  border: 0;
  border-radius: 0;
  box-shadow: none;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 12px;
  line-height: 16px;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #efeafc;
  background-color: transparent;
  background-image: linear-gradient(90deg,#0000,#fff3cf 50%,#0000);
  background-size: 0 1px;
  background-position: 50% 100%;
  background-repeat: no-repeat;
  transition: background-size .6s ease,color .6s ease;
}

#header .primary>li>a:hover,
#header .primary>li>a:focus,
#header .primary li.dropdown:hover>a,
#header .primary li.dropdown.open>a,
#header .primary li.dropdown>a:focus {
  color: #fff;
  background-color: transparent;
  background-size: 100% 1px;
}

#header #search,
#header #search fieldset {
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
}

#header #search p {
  display: flex;
  align-items: center;
  width: 300px;
  max-width: 100%;
  margin: 0 auto;
}

#header #search input.text {
  flex: 1 1 auto;
  width: 100%;
  max-width: 100%;
  height: 32px;
  margin: 0;
  padding: 0 70px 0 16px;
  box-sizing: border-box;
  border: 1px solid rgba(255,255,255,.45);
  border-radius: 999px;
  box-shadow: inset 0 1px 6px rgba(30,24,80,.18);
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 15px;
  color: #fff;
  background: rgba(255,255,255,.16);
  outline: none;
}

#header #search input.text:focus {
  border-color: #fff3cf;
  background: rgba(255,255,255,.24);
}

#header #search .submit {
  position: absolute;
  top: 50%;
  right: 4px;
  margin: 0;
  padding: 0;
  transform: translate(0,-50%);
}

#header #search input.button {
  height: auto;
  margin: 0;
  padding: 7px 12px 6px;
  font-size: 9.5px;
  opacity: 0;
  transition: opacity .5s ease;
}

#header #search:hover input.button,
#header #search:focus-within input.button {
  opacity: 1;
}

#header #greeting,
#header #login {
  position: absolute;
  top: 16px;
  right: 3%;
  left: auto;
  z-index: 3;
  float: none;
  margin: 0;
  padding: 0;
  text-align: right;
}

#header #greeting .user {
  display: inline;
}

#header #greeting .user>li {
  display: inline-block;
  float: none;
  margin: 0;
}

#header #greeting .user>li+li:before {
  content: "\00b7";
  margin: 0 8px;
  color: #ffe9b8;
}

#header #greeting .user>li>a,
#header #greeting .user>li>a:visited,
#header #login .user a {
  display: inline;
  margin: 0;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: transparent;
  box-shadow: none;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 10px;
  letter-spacing: .18em;
  text-transform: uppercase;
  color: #e4def6;
}

#header #greeting .user>li>a:hover {
  color: #fff;
}

#main.works-show,
#main.chapters-show,
#main.works-navigate,
#main.works-preview {
  max-width: 1040px;
}

#main ul.work.navigation {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  float: none;
  margin: 24px 0 0;
  padding: 0;
}

#main ul.work.navigation>li {
  position: relative;
  padding: 0;
}

.secondary,
.work.navigation .download .secondary,
.javascript .work.navigation .download .secondary,
.javascript .work.navigation .secondary,
#dashboard .secondary {
  margin: 4px 0 0;
  padding: 6px;
  border: 1px solid rgba(159,153,194,.42);
  border-radius: 14px;
  background: #fdfbff;
  box-shadow: 0 16px 30px -18px rgba(70,59,120,.5),0 2px 5px rgba(70,59,120,.08);
  color: #3b3360;
}

.work.navigation .download,
.javascript .work.navigation .download {
  border: 0;
  background: transparent;
  box-shadow: none;
}

.secondary a,
.secondary a:visited {
  color: #7a3d86;
}

.javascript .work.navigation .secondary li {
  margin: 0;
}

.javascript .work.navigation .secondary li a,
.javascript .work.navigation .secondary li a:visited {
  margin: 2px;
}

#main div.wrapper {
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
}

dl.work.meta {
  position: relative;
  display: flex;
  flex-wrap: wrap;
  max-width: 820px;
  margin: 24px auto 0;
  padding: 30px 34px 22px;
  box-sizing: border-box;
  border: 0;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
  color: #3b3360;
}

dl.work.meta>dt {
  flex: 1 0 150px;
  box-sizing: border-box;
  float: none;
  clear: none;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 11px 12px 2px 0;
  border: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  font-weight: 400;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

dl.work.meta>dt a,
dl.work.meta>dt a:visited {
  border: 0;
  color: #857ca6;
}

dl.work.meta>dd {
  flex: 1000 1 70%;
  float: none;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 5px 0 4px;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 15px;
  line-height: 1.9;
}

dl.work.meta dd ul {
  margin: 0;
  padding: 0;
}

dl.work.meta dd.fandom a.tag {
  font-style: italic;
  color: #6a4c9a;
}

dl.work.meta dl.stats {
  display: flex;
  flex-wrap: wrap;
  float: none;
  margin: 0;
  padding: 0;
  border: 0;
  text-align: left;
  line-height: 1.9;
}

dl.work.meta,
dl.work.meta dl.stats {
  align-items: baseline;
}

dl.work.meta>dt {
  padding-top: 5px;
}

dl.work.meta dd.series span.series {
  display: block;
  margin: 0 0 4px;
}

dl.work.meta dd.series span.position {
  font-style: italic;
}

dl.work.meta dd.series a {
  color: #7a3d86;
}

#workskin {
  position: relative;
  z-index: 0;
  overflow: hidden;
  max-width: 760px;
  margin: 40px auto 0;
  padding: 70px 8% 56px;
  box-sizing: border-box;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 7px #fbf8ff,inset 0 0 0 8px rgba(159,153,194,.42),0 30px 50px -30px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.1);
  color: #3b3360;
}

#workskin div.preface {
  margin: 0;
  padding: 0;
  border: 0;
  text-align: center;
}

#workskin .preface h2.title {
  margin: 0 0 6px;
  padding: 0;
  border: 0;
  font-size: 58px;
  font-weight: 400;
  line-height: 1.2;
  overflow-wrap: break-word;
  color: #463b78;
}

#workskin .preface h2.title:after {
  content: none;
}

#workskin .preface h3.byline {
  margin: 0;
  padding: 0;
  border: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 16px;
  font-weight: 400;
  color: #7a3d86;
}

#workskin .preface h3.byline:before {
  content: "dreamt by\00a0";
  font-family: "Snell Roundhand","Savoye LET","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-size: 21px;
  color: #857ca6;
  letter-spacing: 0;
  text-transform: none;
}

#workskin .preface h3.byline a {
  border: 0;
  color: #7a3d86;
}

#workskin .preface .summary,
#workskin .preface .notes,
#workskin .preface .series,
#workskin .preface .children,
#workskin .end.notes {
  min-height: 0;
  margin: 28px 0 0;
  padding: 0;
  border: 0;
  text-align: left;
}

#workskin .preface .module h3.heading,
#workskin .preface h3.heading:not(.byline),
#workskin .end.notes h3.heading {
  margin: 0 0 6px;
  padding: 0;
  border: 0;
  background: transparent;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 9.5px;
  font-weight: 400;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #b35488;
}

#workskin .preface blockquote.userstuff,
#workskin .preface .userstuff {
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 16.5px;
  line-height: 1.7;
  color: #3b3360;
}

#workskin .preface blockquote.userstuff p,
#workskin .preface p {
  margin: 0 0 .6em;
}

#workskin .preface p.jump {
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 13px;
  color: #857ca6;
}

#workskin .chapter .preface,
.chapter .preface {
  border-top: 0;
}

#chapters .chapter .preface h3.title {
  margin: 52px 0 28px;
  padding: 0;
  border: 0;
  text-align: center;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 25px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.5;
  color: #463b78;
}

#chapters .chapter .preface h3.title a,
#chapters .chapter .preface h3.title a:visited {
  display: inline;
  margin-right: .1em;
  border: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 12px;
  letter-spacing: .2em;
  text-transform: uppercase;
  vertical-align: .2em;
  color: #b35488;
}

#chapters .userstuff {
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 18px;
  line-height: 1.75;
  color: #3b3360;
}

#chapters .userstuff p {
  margin: 0 0 1.05em;
}

#workskin .userstuff a,
#workskin .userstuff a:visited {
  border: 0;
  color: #7a3d86;
  background-image: linear-gradient(#d9b25f,#d9b25f);
  background-size: 100% 1px;
  background-position: 0 92%;
  background-repeat: no-repeat;
  transition: background-size .4s ease,color .4s ease;
}

#workskin .userstuff a:hover,
#workskin .userstuff a:focus {
  color: #a24a76;
  background-size: 100% 3px;
}

#chapters div.userstuff>p:first-of-type:first-letter {
  float: left;
  margin: .02em .08em 0 0;
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-size: 4.4em;
  font-weight: 400;
  line-height: .9;
  color: #7a3d86;
}

#chapters .userstuff blockquote p {
  margin: 0;
}

#outer #main.works-navigate h2.heading {
  max-width: 560px;
  margin: 0 auto;
  padding: 26px 34px 6px;
  border: 0;
  border-radius: 3px 3px 0 0;
  background: #fff8ee;
  box-shadow: none;
  box-sizing: border-box;
  text-align: center;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-weight: 400;
  font-size: 10px;
  line-height: 1.6;
  letter-spacing: .24em;
  text-transform: uppercase;
  color: #857ca6;
}

#outer #main.works-navigate h2.heading:before,
#outer #main.works-navigate h2.heading:after {
  content: none;
}

#outer #main.works-navigate h2.heading a:first-child {
  display: block;
  margin: 6px 0 2px;
  border: 0;
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-size: 40px;
  line-height: 1.2;
  letter-spacing: 0;
  text-transform: none;
  color: #a24a76;
}

#outer #main.works-navigate h2.heading a[rel="author"] {
  border: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 15px;
  letter-spacing: 0;
  text-transform: none;
  color: #7a3d86;
}

#outer #main.works-navigate ol.chapter.index {
  max-width: 560px;
  margin: 0 auto;
  padding: 10px 34px 26px;
  box-sizing: border-box;
  border: 0;
  border-radius: 0 0 3px 3px;
  background: #fff8ee;
  box-shadow: 0 22px 34px -26px rgba(70,59,120,.55);
}

#outer #main.works-navigate ol.chapter.index:after {
  content: "\2726\00a0\00a0\00a0\2726\00a0\00a0\00a0\2726";
  display: block;
  height: auto;
  padding: 14px 0 0;
  visibility: visible;
  text-align: center;
  font-size: 10px;
  color: #c9a85e;
}

#outer #main.works-navigate ol.chapter.index li {
  display: flex;
  align-items: baseline;
  float: none;
  margin: 0;
  padding: 5px 0;
  list-style: none;
}

#outer #main.works-navigate ol.chapter.index li a {
  flex: 0 1 auto;
  border: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 18px;
  color: #463b78;
  transition: color .4s ease;
}

#outer #main.works-navigate ol.chapter.index li a:hover,
#outer #main.works-navigate ol.chapter.index li a:focus {
  color: #a24a76;
}

#outer #main.works-navigate ol.chapter.index span.datetime {
  display: flex;
  flex: 1 1 auto;
  align-items: baseline;
  white-space: nowrap;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 10px;
  letter-spacing: .16em;
  color: #857ca6;
}

#outer #main.works-navigate ol.chapter.index span.datetime:before {
  content: "";
  flex: 1 1 auto;
  min-width: 20px;
  margin: 0 8px;
  border-bottom: 1px dotted rgba(122,61,134,.45);
}

.userstuff h1,
.userstuff h2,
.userstuff h3,
.userstuff h4,
.userstuff h5,
.userstuff h6 {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-weight: 400;
  color: #463b78;
}

.userstuff h3,
.userstuff h6 {
  border-bottom-color: rgba(159,153,194,.4);
}

.userstuff blockquote,
.userstuff address,
.comment .userstuff blockquote,
.bookmark .user .userstuff blockquote {
  border-left-color: rgba(159,153,194,.4);
}

.userstuff table,
.userstuff td,
.userstuff th {
  border-color: rgba(159,153,194,.4);
  color: #3b3360;
}

#workskin .userstuff hr {
  display: block;
  width: 236px;
  max-width: 92%;
  height: 22px;
  margin: 2em auto;
  padding: 0;
  border: 0;
  background-color: #0000;
  background-image: radial-gradient(circle closest-side,#d0c8e7,#d0c8e7 77.14%,#bdb4da 91.43%,#0000),radial-gradient(#d0c8e7,#d0c8e7 62.6%,#0000 70.7%),radial-gradient(8px at 0,#f4e2b2,#f4e2b2 82.5%,#e2c98a 93.75%,#0000),radial-gradient(circle closest-side,#d0c8e7,#d0c8e7 80%,#bdb4da 92.5%,#0000),radial-gradient(8px at 0,#f4e2b2,#f4e2b2 82.5%,#e2c98a 93.75%,#0000),radial-gradient(circle closest-side,#d0c8e7,#d0c8e7 80%,#bdb4da 92.5%,#0000),radial-gradient(#f4e2b2,#f4e2b2 62.6%,#0000 70.7%),radial-gradient(8px at 0,#f4e2b2,#f4e2b2 82.5%,#e2c98a 93.75%,#0000),radial-gradient(circle closest-side,#d0c8e7,#d0c8e7 80%,#bdb4da 92.5%,#0000),radial-gradient(circle closest-side,#fbf0d2,#f4e2b2 62%,#e2c98a 90%,#0000),radial-gradient(circle closest-side,rgba(244,226,178,.5),#0000),radial-gradient(#f4e2b2,#f4e2b2 62.6%,#0000 70.7%),radial-gradient(8px at 100%,#f4e2b2,#f4e2b2 82.5%,#e2c98a 93.75%,#0000),radial-gradient(circle closest-side,#d0c8e7,#d0c8e7 80%,#bdb4da 92.5%,#0000),radial-gradient(8px at 100%,#f4e2b2,#f4e2b2 82.5%,#e2c98a 93.75%,#0000),radial-gradient(circle closest-side,#d0c8e7,#d0c8e7 80%,#bdb4da 92.5%,#0000),radial-gradient(#d0c8e7,#d0c8e7 62.6%,#0000 70.7%),radial-gradient(8px at 100%,#f4e2b2,#f4e2b2 82.5%,#e2c98a 93.75%,#0000),radial-gradient(circle closest-side,#d0c8e7,#d0c8e7 80%,#bdb4da 92.5%,#0000),radial-gradient(circle closest-side,#d0c8e7,#d0c8e7 77.14%,#bdb4da 91.43%,#0000);
  background-size: 14px 14px,9.6px 16px,8px 16px,16px 16px,8px 16px,16px 16px,9.6px 16px,8px 16px,16px 16px,16px 16px,24px 24px,9.6px 16px,8px 16px,16px 16px,8px 16px,16px 16px,9.6px 16px,8px 16px,16px 16px,14px 14px;
  background-position: 7px 4px,35.2px 3px,40px 3px,32px 3px,66px 3px,58px 3px,87.2px 3px,92px 3px,84px 3px,110px 3px,106px -1px,139.2px 3px,136px 3px,136px 3px,162px 3px,162px 3px,191.2px 3px,188px 3px,188px 3px,215px 4px;
  background-repeat: no-repeat;
}

div.afterword {
  margin-bottom: 0;
}

#feedback {
  max-width: 760px;
  margin: 34px auto 0;
}

#feedback>ul.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  float: none;
  padding: 0;
}

#feedback>ul.actions>li {
  padding: 0;
}

#main #kudo_submit,
#new_kudo input[type="submit"] {
  height: auto;
  margin: 3px 4px;
  padding: 12px 26px 11px 44px;
  border: 0;
  border-radius: 999px;
  background-image: radial-gradient(circle closest-side,#fff,#fff6d8 35%,#0000),radial-gradient(rgba(255,240,200,.95),#0000 70.7%),radial-gradient(rgba(255,240,200,.95),#0000 70.7%),radial-gradient(circle closest-side,rgba(255,246,216,.9),rgba(240,213,140,.55) 35%,#0000),linear-gradient(#26215e,#352d78 45%,#55489a);
  background-size: 5.75px 5.75px,2.3px 17px,17px 2.3px,22px 22px,100% 100%;
  background-position: 21.12px 50%,22.85px 50%,15.5px 50%,13px 50%,0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(240,213,140,.5),0 8px 16px -8px rgba(38,33,94,.9);
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 11px;
  line-height: 1.3;
  letter-spacing: .24em;
  text-transform: uppercase;
  text-shadow: none;
  color: #f6efff;
  cursor: pointer;
  transition: box-shadow .4s ease,color .4s ease;
}

#main #kudo_submit:hover,
#main #kudo_submit:focus,
#new_kudo input[type="submit"]:hover,
#new_kudo input[type="submit"]:focus {
  border: 0;
  box-shadow: inset 0 0 0 1px rgba(240,213,140,.9),0 0 22px rgba(240,213,140,.55),0 8px 16px -8px rgba(38,33,94,.9);
  color: #fff6dc;
}

#feedback>ul.actions {
  align-items: center;
}

#kudos p.kudos {
  position: relative;
  margin: 22px 0 0;
  padding: 46px 30px 24px;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
  text-align: center;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 15px;
  line-height: 1.8;
  color: #3b3360;
}

#kudos p.kudos:before {
  content: "Wished upon a star by";
  display: block;
  margin-bottom: 4px;
  font-family: "Snell Roundhand","Savoye LET","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-size: 27px;
  line-height: 1.3;
  color: #7a3d86;
  font-style: normal;
  letter-spacing: 0;
  text-transform: none;
}

#kudos p.kudos a,
#kudos p.kudos a:visited {
  border: 0;
  color: #7a3d86;
}

#comments_placeholder h3.heading:not(.landmark),
#add_comment>h4.heading,
#add_comment_placeholder h4.heading {
  margin: 44px 0 18px;
  padding: 0;
  border: 0;
  text-align: center;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 46px;
  font-weight: 400;
  letter-spacing: 0;
  text-shadow: none;
  color: #463b78;
}

#add_comment>h4.heading {
  margin-top: 36px;
  font-size: 28px;
}

#comments_placeholder ol.thread,
ol.thread {
  margin: 0;
  padding: 0;
}

#comments_placeholder ol.thread ol.thread,
.thread .thread {
  margin: 0 0 0 18px;
  padding: 0 0 0 14px;
  border-left: 2px solid rgba(159,153,194,.4);
}

li.comment,
div.comment,
.thread li.comment,
.thread .even {
  position: relative;
  margin: 0 0 14px;
  padding: 18px 22px 12px 92px;
  border: 0;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
  color: #3b3360;
}

.thread .even,
.thread li.comment.even {
  margin: 0 0 14px;
}

li.comment h4.heading.byline,
.comment h4.byline {
  margin: 0 0 4px;
  padding: 0;
  border: 0;
  background: transparent;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  font-weight: 400;
  letter-spacing: .2em;
  text-align: left;
  text-transform: uppercase;
  color: #857ca6;
}

.comment h4.byline a,
.comment h4.byline a:visited {
  border: 0;
  color: #7a3d86;
}

.comment h4.byline .parent {
  color: #857ca6;
}

.comment .posted,
.comment .posted.datetime {
  display: block;
  float: none;
  margin: 3px 0 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 10px;
  letter-spacing: .2em;
  color: #857ca6;
}

li.comment div.icon,
.comment div.icon {
  position: absolute;
  left: 20px;
  top: 18px;
  float: none;
  width: 56px;
  height: 56px;
  margin: 0;
  padding: 0;
  border: 0;
  border-radius: 50%;
  box-sizing: border-box;
  background-image: radial-gradient(.81px at .81px,rgba(255,255,255,.9),rgba(255,252,236,.45) 45%,#0000),conic-gradient(from 154.44deg at 1.35px 0,#0000 1.5deg,#d6ac56 4.5deg 25.26deg,#fff4ce 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 244.44deg at 3.75px 1.35px,#0000 1.5deg,#805a26 4.5deg 25.26deg,#f0d384 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 334.44deg at 1.35px 3.75px,#0000 1.5deg,#f0d384 4.5deg 25.26deg,#a67a34 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 64.44deg at 0 1.35px,#0000 1.5deg,#fff4ce 4.5deg 25.26deg,#d6ac56 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 0deg at 1.35px 1.35px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(27.4px at 27.4px,#0000 24.4px,rgba(159,153,194,.7) 25px,rgba(159,153,194,.7) 25.7px,#0000 26.4px),radial-gradient(24px at 24px,#0000 21.8px,rgba(159,153,194,.45) 22.4px,rgba(159,153,194,.45) 22.3px,#0000 23px),radial-gradient(22px 22px at 23px,#fff,#f6f1fc 96.36%,#0000);
  background-size: 1.62px 1.62px,2.7px 3.75px,3.75px 2.7px,2.7px 3.75px,3.75px 2.7px,2.7px 2.7px,54.8px 54.8px,48px 48px,46px 46px;
  background-position: 48.92px 6.32px,48.85px 3px,51.05px 6.25px,48.85px 8.45px,45.6px 6.25px,48.85px 6.25px,.6px .6px,4px 4px,5px 5px;
  background-repeat: no-repeat;
}

li.comment div.icon a {
  display: block;
  width: 100%;
  height: 100%;
  border: 0;
}

li.comment div.icon img.icon,
li.comment div.icon span.icon,
.comment .icon .visitor,
.comment .icon .anonymous {
  display: block;
  width: 40px;
  height: 40px;
  margin: 8px;
  border-radius: 50%;
}

.comment .icon .visitor,
.comment .icon .anonymous,
.abbreviated .icon .visitor,
.abbreviated .icon .anonymous {
  background: radial-gradient(circle at 50% 40%,#c8c3df,#c8c3df 7px,#0000 7.6px),radial-gradient(13px 10px at 50% 100%,#c8c3df,#c8c3df 96%,#0000),#f6f1fc;
}

li.comment blockquote.userstuff,
.comment .userstuff {
  min-height: 0;
  margin: 8px 0 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 16px;
  line-height: 1.7;
  color: #3b3360;
}

.comment ul.actions,
li.comment .actions {
  float: none;
  margin: 8px 0 0;
  padding: 0;
  text-align: right;
}

.comment ul.actions li {
  display: inline;
  padding: 0;
}

#main li.comment ul.actions a {
  padding: 5px 11px 4px;
  font-size: 10px;
}

#main.inbox-show li.comment {
  overflow: hidden;
  margin: 0 0 12px;
  padding: 16px 22px 12px 92px;
  border-radius: 16px;
  background: linear-gradient(#fdfbff,#f7f2fd);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

#main.inbox-show li.comment div.icon {
  left: 22px;
  top: 16px;
}

#main.inbox-show li.unread {
  box-shadow: inset 4px 0 0 #9d8fd6,inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

#main.inbox-show li.unread h4.byline a:first-child:before {
  content: "\2726\00a0";
  font-style: normal;
  color: #e2b84f;
  text-shadow: 0 0 8px rgba(240,200,110,.9);
}

#main.inbox-show li.read {
  background: #f3eff9;
  box-shadow: inset 0 0 0 1px rgba(159,153,194,.3);
}

#main.inbox-show li.read blockquote,
#main.inbox-show li.read h4.byline,
#main.inbox-show li.read div.icon {
  opacity: .7;
}

#main.inbox-show li.comment h4.heading.byline {
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  letter-spacing: 0;
  text-transform: none;
  color: #857ca6;
}

#main.inbox-show li.comment h4.byline a {
  border: 0;
  color: #7a3d86;
}

#main.inbox-show li.comment h4.byline .datetime {
  display: block;
  margin: 2px 0 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

#main.inbox-show li.comment blockquote.userstuff {
  margin: 6px 0 8px;
  font-size: 15px;
}

#main.inbox-show li.comment ul.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  margin: 6px 0 0;
}

#main.inbox-show li.comment ul.actions li {
  margin: 0;
  padding: 0;
}

#main.inbox-show li.comment ul.actions a,
#main.inbox-show li.comment ul.actions input {
  margin: 0 0 0 16px;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: none;
  box-shadow: none;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #7a3d86;
}

#main.inbox-show li.comment ul.actions a:hover,
#main.inbox-show li.comment ul.actions a:focus,
#main.inbox-show li.comment ul.actions input:hover {
  border: 0;
  background: none;
  box-shadow: none;
  color: #b35488;
}

.comment .edited {
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  color: #857ca6;
}

#add_comment fieldset,
.comment fieldset,
form.new_comment fieldset,
form.edit_comment fieldset {
  position: relative;
  margin: 0;
  padding: 20px 22px 16px;
  border: 0;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

#add_comment p.icon,
form.new_comment p.icon {
  float: left;
  width: 56px;
  height: 56px;
  margin: 0 14px 8px 0;
  padding: 0;
  border-radius: 50%;
  background-image: radial-gradient(.81px at .81px,rgba(255,255,255,.9),rgba(255,252,236,.45) 45%,#0000),conic-gradient(from 154.44deg at 1.35px 0,#0000 1.5deg,#d6ac56 4.5deg 25.26deg,#fff4ce 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 244.44deg at 3.75px 1.35px,#0000 1.5deg,#805a26 4.5deg 25.26deg,#f0d384 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 334.44deg at 1.35px 3.75px,#0000 1.5deg,#f0d384 4.5deg 25.26deg,#a67a34 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 64.44deg at 0 1.35px,#0000 1.5deg,#fff4ce 4.5deg 25.26deg,#d6ac56 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 0deg at 1.35px 1.35px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(27.4px at 27.4px,#0000 24.4px,rgba(159,153,194,.7) 25px,rgba(159,153,194,.7) 25.7px,#0000 26.4px),radial-gradient(24px at 24px,#0000 21.8px,rgba(159,153,194,.45) 22.4px,rgba(159,153,194,.45) 22.3px,#0000 23px),radial-gradient(22px 22px at 23px,#fff,#f6f1fc 96.36%,#0000);
  background-size: 1.62px 1.62px,2.7px 3.75px,3.75px 2.7px,2.7px 3.75px,3.75px 2.7px,2.7px 2.7px,54.8px 54.8px,48px 48px,46px 46px;
  background-position: 48.92px 6.32px,48.85px 3px,51.05px 6.25px,48.85px 8.45px,45.6px 6.25px,48.85px 6.25px,.6px .6px,4px 4px,5px 5px;
  background-repeat: no-repeat;
}

#add_comment p.icon img.icon,
form.new_comment p.icon img.icon {
  display: block;
  width: 40px;
  height: 40px;
  margin: 8px;
  border-radius: 50%;
}

#add_comment h5.heading,
form.new_comment h5.heading {
  margin: 8px 0 2px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  font-weight: 400;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

#add_comment h5.heading .byline {
  color: #7a3d86;
}

#add_comment p.footnote,
form.new_comment p.footnote {
  float: none;
  margin: 0 0 10px;
  padding: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  color: #857ca6;
}

#add_comment textarea,
form.new_comment textarea {
  clear: both;
  width: 100%;
  min-height: 9em;
  margin: 4px 0 0;
}

p.character_counter {
  margin: 4px 0 0;
  padding: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 10px;
  letter-spacing: .2em;
  color: #857ca6;
}

#add_comment p.submit,
form.new_comment p.submit {
  margin: 8px 0 0;
  padding: 0;
  text-align: right;
}

#add_comment div.post.comment {
  margin: 26px 0 0;
  padding: 28px 34px 24px;
}

#main div.post.comment fieldset {
  margin: 0;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: none;
  box-shadow: none;
}

#main div.post.comment legend {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  margin: 0;
  padding: 0;
  font-size: 0;
}

#main div.post.comment h4.heading {
  margin: 0 0 8px;
  padding: 0;
  border: 0;
  background: none;
  text-align: center;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-weight: 400;
  font-size: 9.5px;
  line-height: 1.4;
  letter-spacing: .22em;
  text-transform: uppercase;
  color: #857ca6;
}

#main div.post.comment h4.heading .byline {
  display: block;
  margin: 4px 0 0;
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-size: 30px;
  line-height: 1.2;
  letter-spacing: 0;
  text-transform: none;
  color: #7a3d86;
}

#main div.post.comment h4.heading select {
  display: block;
  margin: 8px auto 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 15px;
  letter-spacing: 0;
  text-transform: none;
}

#main div.post.comment p.footnote {
  float: none;
  margin: 0 0 14px;
  padding: 0;
  text-align: center;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  color: #857ca6;
}

#main div.post.comment textarea {
  display: block;
  width: 100%;
  min-height: 9em;
  margin: 0;
  box-sizing: border-box;
}

#main div.post.comment p.character_counter {
  float: left;
  margin: 16px 0 0;
}

#main div.post.comment p.submit {
  margin: 10px 0 0;
  padding: 0;
  text-align: right;
}

#main li.comment div.post.comment,
#comments_placeholder div.post.comment {
  margin: 14px 0 0;
  padding: 0;
  border-radius: 0;
  background: none;
  box-shadow: none;
}

#main li.comment div.post.comment h4.heading,
#comments_placeholder div.post.comment h4.heading,
#main li.comment div.post.comment p.footnote,
#comments_placeholder div.post.comment p.footnote {
  text-align: left;
}

#footer {
  clear: both;
  float: none;
  width: auto;
  box-sizing: border-box;
  font-size: 100%;
}

#footer ul.navigation {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  float: none;
  width: auto;
  max-width: 1000px;
  margin: 18px auto 0;
  padding: 0;
  border: 0;
}

#footer li.module {
  flex: 1 1 0;
  min-width: 170px;
  max-width: none;
  margin: 0;
  padding: 0 16px 14px;
  float: none;
}

#footer h4.heading {
  margin: 0 0 8px;
  padding: 0;
  border: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  font-weight: 400;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #f3eefe;
}

#footer ul.menu {
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
}

#footer ul.menu li {
  display: block;
  margin: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  line-height: 2;
  color: #ddd6f4;
}

#footer a,
#footer a:visited,
#footer button,
#footer input[type="submit"] {
  display: inline;
  margin: 0;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: transparent;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  font-weight: 400;
  line-height: 2;
  letter-spacing: 0;
  text-transform: none;
  text-decoration: none;
  color: #ddd6f4;
  cursor: pointer;
}

#footer a:hover,
#footer button:hover,
#footer input[type="submit"]:hover {
  border: 0;
  background: transparent;
  box-shadow: none;
  color: #fff;
}

#footer form {
  display: inline;
  margin: 0;
}

#footer abbr {
  border: 0;
  text-decoration: none;
}

fieldset,
form dl,
fieldset dl dl,
fieldset fieldset fieldset,
fieldset fieldset dl dl,
dd.hideme,
form blockquote.userstuff {
  margin: 12px 0;
  padding: 16px 20px;
  border: 1px solid rgba(159,153,194,.42);
  border-radius: 14px;
  background: #fdfbff;
  box-shadow: none;
  color: #3b3360;
}

fieldset dl,
fieldset.actions,
fieldset dl fieldset dl,
fieldset fieldset,
fieldset dl dl,
form blockquote.userstuff {
  margin: 8px 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
}

form.verbose legend,
.verbose form legend {
  border: 0;
  background: transparent;
  box-shadow: none;
  color: #463b78;
}

form dt {
  border-bottom: 1px solid rgba(159,153,194,.22);
  color: #857ca6;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
}

form dt label {
  color: #857ca6;
}

form dd {
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  color: #3b3360;
}

form dd.required,
.required .autocomplete,
.autocomplete .notice,
.post .required .warnings,
dd.required,
.required {
  color: #7a3d86;
}

form ul li {
  list-style: none;
}

.autocomplete div.dropdown ul,
.autocomplete .dropdown ul {
  margin: 4px 0 0;
  padding: 4px;
  border: 1px solid rgba(159,153,194,.42);
  border-radius: 14px;
  background: #fdfbff;
  box-shadow: 0 16px 30px -18px rgba(70,59,120,.5),0 2px 5px rgba(70,59,120,.08);
  color: #3b3360;
}

.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown li.selected {
  border-radius: 8px;
  background: #f1ecfb;
  color: #b35488;
}

.autocomplete li.added,
.post .meta dd ul li.added {
  margin: 2px 6px 2px 0;
  padding: 3px 4px 3px 11px;
  border: 1px solid rgba(159,153,194,.42);
  border-radius: 999px;
  background: #f1ecfb;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 14px;
  color: #3b3360;
}

.autocomplete li.added .delete a,
.autocomplete li.added span.delete a {
  display: inline-block;
  width: 18px;
  height: 18px;
  margin: 0 0 0 4px;
  padding: 0;
  border: 0;
  border-radius: 50%;
  background: #b35488;
  font-size: 12px;
  line-height: 18px;
  text-align: center;
  color: #fff;
}

ul.autocomplete {
  border-radius: 10px;
}

.LV_invalid {
  margin: 4px 0 0;
  padding: 3px 10px;
  border: 1px solid #dd8fb3;
  border-radius: 14px;
  background: #fbe9f1;
  box-shadow: none;
  color: #7d2453;
}

.LV_invalid:before {
  border-color: #dd8fb3;
}

.LV_invalid_field,
input.LV_invalid_field:hover,
input.LV_invalid_field:active,
textarea.LV_invalid_field:hover,
textarea.LV_invalid_field:active {
  border-color: #dd8fb3;
}

.ui-sortable li {
  border: 1px solid rgba(159,153,194,.42);
  background: #fdfbff;
}

.ui-sortable li:hover {
  border-color: #b35488;
  background: #f6f2fd;
  box-shadow: none;
}

#bookmark-form {
  position: relative;
  overflow: hidden;
  margin: 24px 0;
  padding: 0;
  border: 0;
  border-radius: 18px;
  background: linear-gradient(#fdfbff,#f7f2fd);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

#bookmark-form form,
#bookmark-form fieldset {
  margin: 0;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: none;
  box-shadow: none;
}

#bookmark-form legend {
  display: block;
  float: left;
  width: 100%;
  height: auto;
  margin: 0 0 10px;
  padding: 20px 26px 0;
  box-sizing: border-box;
  opacity: 1;
  border: 0;
  background: none;
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-weight: 400;
  font-size: 36px;
  line-height: 1.2;
  letter-spacing: 0;
  text-align: left;
  text-transform: none;
  color: #a24a76;
  text-shadow: none;
}

#bookmark-form h3.heading,
#bookmark-form h4.heading {
  clear: both;
  margin: 0 26px 12px;
  padding: 0;
  border: 0;
  background: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-weight: 400;
  font-size: 15px;
  letter-spacing: 0;
  text-transform: none;
  color: #857ca6;
}

#bookmark-form dl,
#bookmark-form fieldset dl {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  clear: both;
  margin: 0 26px;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}

#bookmark-form dt {
  flex: 0 0 30%;
  float: none;
  clear: none;
  width: auto;
  min-width: 0;
  margin: 0 0 14px;
  padding: 0 12px 0 0;
  box-sizing: border-box;
  border: 0;
  text-align: left;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  font-weight: 400;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

#bookmark-form dt label {
  color: #857ca6;
}

#bookmark-form dd {
  flex: 1 1 60%;
  float: none;
  clear: none;
  width: auto;
  min-width: 0;
  margin: 0 0 14px;
  padding: 0;
  border: 0;
}

#bookmark-form dd ul {
  margin: 0;
  padding: 0;
}

#bookmark-form dd ul li {
  display: inline-flex;
  align-items: center;
  margin: 0 18px 4px 0;
}

#bookmark-form dd label {
  margin: 0 0 0 6px;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 15px;
  letter-spacing: 0;
  text-transform: none;
  color: #3b3360;
}

#bookmark-form textarea,
#bookmark-form input[type="text"] {
  display: block;
  width: 100%;
  box-sizing: border-box;
  padding: 9px 14px;
  border: 0;
  border-radius: 16px;
  background: linear-gradient(#f4effb,#fff);
  box-shadow: inset 0 0 0 1px rgba(159,153,194,.45),inset 0 2px 4px rgba(70,59,120,.08);
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 15px;
  color: #3b3360;
}

#bookmark-form input[type="text"] {
  border-radius: 999px;
}

#bookmark-form textarea {
  min-height: 90px;
  line-height: 1.55;
}

#bookmark-form textarea:focus,
#bookmark-form input[type="text"]:focus {
  background: linear-gradient(#f4effb,#fff);
  box-shadow: inset 0 0 0 1px #b35488,0 0 0 3px rgba(200,190,240,.55);
}

#bookmark-form ul.autocomplete {
  margin: 0;
  padding: 4px 10px;
  border: 0;
  border-radius: 16px;
  background: linear-gradient(#f4effb,#fff);
  box-shadow: inset 0 0 0 1px rgba(159,153,194,.45),inset 0 2px 4px rgba(70,59,120,.08);
}

#bookmark-form ul.autocomplete input[type="text"],
#bookmark-form ul.autocomplete input[type="text"]:focus {
  display: inline-block;
  width: auto;
  padding: 5px 4px;
  border: 0;
  border-radius: 0;
  background: none;
  box-shadow: none;
}

#bookmark-form input[type="checkbox"] {
  accent-color: #c9a85e;
}

#bookmark-form p.footnote {
  float: none;
  margin: 4px 0 0;
  padding: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  color: #857ca6;
}

#bookmark-form p.submit,
#bookmark-form .submit {
  clear: both;
  float: none;
  margin: 6px 26px 22px;
  padding: 0;
  text-align: right;
}

#bookmark-form input[type="submit"] {
  margin: 0;
  padding: 10px 22px 9px 34px;
  border: 0;
  border-radius: 999px;
  background: radial-gradient(9px at 20px,#fff6d8,#f0d58c 30%,#0000),linear-gradient(#3b3484,#2b2766);
  box-shadow: inset 0 0 0 1px rgba(240,213,140,.5),0 6px 12px -6px rgba(38,33,94,.8);
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 11px;
  letter-spacing: .24em;
  text-transform: uppercase;
  color: #f0d58c;
  cursor: pointer;
  transition: box-shadow .4s ease;
}

#bookmark-form input[type="submit"]:hover,
#bookmark-form input[type="submit"]:focus {
  border: 0;
  background: radial-gradient(9px at 20px,#fff6d8,#f0d58c 30%,#0000),linear-gradient(#3b3484,#2b2766);
  box-shadow: inset 0 0 0 1px rgba(240,213,140,.9),0 0 14px rgba(240,213,140,.5);
  color: #fff1c2;
}

#bookmark-form p.close {
  position: absolute;
  top: 14px;
  right: 16px;
  z-index: 1;
  margin: 0;
  padding: 0;
}

#bookmark-form p.close a {
  margin: 0;
  padding: 0 6px;
  border: 0;
  border-radius: 0;
  background: none;
  box-shadow: none;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 22px;
  line-height: 1;
  letter-spacing: 0;
  color: #857ca6;
}

#bookmark-form p.close a:hover,
#bookmark-form p.close a:focus {
  border: 0;
  background: none;
  box-shadow: none;
  color: #b35488;
}

.notice,
ul.notes {
  margin: 12px auto;
  padding: 10px 16px;
  border: 1px solid #b9b3e0;
  border-radius: 14px;
  background: #eef0fb;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 15px;
  line-height: 1.5;
  color: #3b3360;
}

.notice a,
ul.notes a {
  color: #7a3d86;
}

div.flash,
div.notice,
p.notice,
div.caution,
p.caution,
div.error,
p.error,
.alert.flash,
.comment_notice,
.kudos_notice,
.comment_error,
.kudos_error {
  position: relative;
  overflow: hidden;
  margin: 12px auto;
  padding: 12px 20px 12px 46px;
  border: 0;
  border-radius: 12px;
  background: linear-gradient(#fdfbff,#f7f2fd);
  box-shadow: inset 0 0 0 1px rgba(159,153,194,.45),0 10px 20px -14px rgba(70,59,120,.45);
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 15px;
  line-height: 1.5;
  text-align: left;
  text-shadow: none;
  color: #3b3360;
}

div.flash:before,
div.notice:before,
p.notice:before,
div.caution:before,
p.caution:before,
div.error:before,
p.error:before,
.alert.flash:before,
.comment_notice:before,
.kudos_notice:before,
.comment_error:before,
.kudos_error:before {
  content: "\2726";
  position: absolute;
  left: 18px;
  top: 12px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 14px;
  line-height: 22px;
  color: #d0a845;
  text-shadow: 0 0 6px rgba(233,196,106,.6);
}

div.flash a,
div.notice a,
p.notice a,
div.caution a,
p.caution a,
div.error a,
p.error a,
.alert.flash a,
.comment_notice a,
.kudos_notice a,
.comment_error a,
.kudos_error a {
  border: 0;
  border-bottom: 1px solid rgba(122,61,134,.35);
  color: #7a3d86;
}

div.caution,
p.caution,
div.flash.caution,
.caution.notice {
  background: linear-gradient(#fffdf6,#fdf6e6);
  box-shadow: inset 4px 0 0 #e2b84f,inset 0 0 0 1px rgba(201,168,94,.5),0 10px 20px -14px rgba(70,59,120,.45);
  color: #3b3360;
}

div.error,
p.error,
div.flash.error,
.alert.flash,
.comment_error,
.kudos_error {
  background: linear-gradient(#fffbfc,#fcf0f4);
  box-shadow: inset 4px 0 0 #e17ba0,inset 0 0 0 1px rgba(201,100,140,.4),0 10px 20px -14px rgba(70,59,120,.45);
  color: #3b3360;
}

div.error:before,
p.error:before,
div.flash.error:before,
.alert.flash:before,
.comment_error:before,
.kudos_error:before {
  color: #c9577f;
  text-shadow: 0 0 6px rgba(225,123,160,.45);
}

div.flash>:first-child,
div.notice>:first-child,
div.caution>:first-child,
div.error>:first-child {
  margin-top: 0;
}

div.error h4,
div.error h3,
div.error p,
div.caution p,
div.notice p {
  color: #3b3360;
}

div.error ul {
  margin: 6px 0 0;
  padding: 0;
}

.flash:empty,
div.flash:empty {
  display: none;
}

form .notice,
form ul.notes {
  box-shadow: none;
}

.annotation {
  border: 0;
  background: #f6f2fd;
}

.datetime {
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
}

.footnote {
  color: #857ca6;
}

#dashboard,
#dashboard.own {
  margin: 0 0 18px;
  padding: 14px 8px;
  border: 0;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
  opacity: 1;
}

#dashboard ul {
  padding: 10px 0;
  border-top: 1px solid rgba(159,153,194,.35);
  text-align: right;
}

#dashboard ul:first-of-type {
  border-top: 0;
  padding-top: 0;
}

#dashboard li {
  padding: 0;
}

#dashboard a,
#dashboard a:visited,
#dashboard span {
  margin: 1px 0;
  padding: 3px 12px;
  border: 0;
  border-radius: 8px;
  background: transparent;
  box-shadow: none;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 10.5px;
  font-style: normal;
  letter-spacing: .2em;
  line-height: 1.9;
  text-transform: uppercase;
  color: #463b78;
}

#dashboard a:hover {
  background: #f1ecfb;
  color: #b35488;
}

#dashboard .current,
#dashboard span.current {
  display: block;
  margin: 1px 0;
  border: 0;
  border-radius: 8px;
  background: linear-gradient(#6f68b0,#46418a 60%,#33306c);
  box-shadow: none;
  color: #fff7e6;
}

#main .primary.header.module {
  position: relative;
  float: none;
  width: auto;
  box-sizing: border-box;
  overflow: hidden;
  margin: 0 0 22px;
  padding: 22px 24px 18px 112px;
  min-height: 86px;
  border: 0;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

#main .primary.header.module h2.heading,
#main .home .header h2 {
  display: block;
  margin: 0 0 4px;
  padding: 0;
  border: 0;
  background: transparent;
  text-align: left;
  font-size: 27px;
  overflow-wrap: anywhere;
}

#main .primary.header.module h2.heading:after {
  content: none;
}

#main .primary.header p.icon,
#main .primary.header div.icon {
  position: absolute;
  left: 22px;
  top: 20px;
  float: none;
  width: 72px;
  height: 72px;
  margin: 0;
  padding: 0;
  border: 0;
  border-radius: 50%;
  background: linear-gradient(135deg,#d9d3f0,#fff 50%,#e9d3a6);
  box-shadow: none;
}

#main .primary.header .icon a {
  display: block;
  padding: 0;
  border: 0;
}

#main .primary.header .icon img,
#main .primary.header img.icon {
  display: block;
  width: 64px;
  height: 64px;
  margin: 4px;
  border: 0;
  border-radius: 50%;
}

#main .primary.header ul.navigation.actions {
  float: none;
  margin: 6px 0 0;
  text-align: left;
}

.listbox,
fieldset fieldset.listbox {
  margin: 0 0 22px;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
}

.listbox>.heading,
.listbox .heading a:visited {
  display: block;
  margin: 0 0 12px;
  padding: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 27px;
  letter-spacing: 0;
  color: #463b78;
}

.listbox .index {
  margin: 0;
  padding: 0;
  border: 0;
  background: transparent;
  box-shadow: none;
}

#user-fandoms .index {
  display: flex;
  flex-wrap: wrap;
  padding: 0;
}

#user-fandoms .index li {
  margin: 0 8px 8px 0;
  padding: 5px 14px;
  border-radius: 999px;
  background: #f1ecfb;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 14px;
  color: #857ca6;
}

#user-fandoms .index li a {
  border: 0;
  color: #7a3d86;
}

dl.index dd {
  border-radius: 14px;
  background: transparent;
}

.alphabet .listbox,
.media .listbox,
.media-index .listbox {
  padding: 16px 18px;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

dl.meta,
.series.meta.group {
  padding: 18px 22px;
  border: 0;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

dl.meta dt {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

dl.meta .wrapper {
  border-bottom-color: rgba(159,153,194,.4);
}

.own,
.draft,
.unread,
.child,
.unwrangled,
.unreviewed {
  background: #f6f2fd;
}

li.own.blurb {
  opacity: 1;
}

.dashboard li.own.blurb {
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
}

.draft {
  border-color: #b35488;
}

span.unread,
.replied,
span.claimed,
.actions span.defaulted {
  border-color: #b35488;
  background: #f1ecfb;
  color: #7a3d86;
}

.splash {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: flex-start;
  max-width: 1120px;
  margin: 0 auto;
  padding: 0;
}

.splash>.module,
.splash>div.module,
.logged-in .splash>.module,
.logged-in .splash>div.module,
.splash .intro,
.splash .social,
.splash .browse,
.splash div.news {
  float: none;
  clear: none;
  flex: 1 1 380px;
  width: auto;
  max-width: 100%;
  margin: 0 11px 22px;
  padding: 20px 24px 18px;
  box-sizing: border-box;
  border: 0;
  border-radius: 14px;
  background-image: linear-gradient(#fdfbff,#f6f1fc);
  background-size: auto;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

.splash>.module>h3,
.splash>.module>h3.heading,
.splash .module h3 {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: baseline;
  margin: 0 0 12px;
  padding: 0 0 8px;
  border: 0;
  border-bottom: 1px solid rgba(159,153,194,.35);
  background: transparent;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 27px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.3;
  color: #463b78;
}

.splash span.link {
  float: none;
}

.splash .link a,
.splash span.link a {
  border: 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #7a3d86;
}

.splash p.note {
  margin: 0 0 12px;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  color: #857ca6;
}

.splash .browse ul {
  display: flex;
  flex-wrap: wrap;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
}

.splash .browse li,
.splash .browse li:nth-of-type(odd) {
  float: none;
  width: auto;
  margin: 0 8px 8px 0;
  padding: 0;
}

.splash .browse li a {
  display: block;
  padding: 6px 14px;
  border: 0;
  border-radius: 999px;
  background: #f1ecfb;
  box-shadow: none;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 14px;
  color: #7a3d86;
  transition: background-color .4s ease,color .4s ease;
}

.splash .browse li a:hover,
.splash .browse li a:focus {
  background: #f1ecfb;
  color: #b35488;
}

.splash .browse li a:before {
  content: none;
}

#outer .splash .favorite ul {
  display: flex;
  flex-wrap: wrap;
  float: none;
  width: auto;
  margin: 0;
  padding: 4px 0 0;
}

#outer .splash .favorite li,
#outer .splash .favorite li:nth-of-type(odd) {
  float: none;
  width: auto;
  margin: 0 12px 13px 0;
  padding: 0;
  background: none;
}

#outer .splash .favorite li a,
#outer .splash .favorite li:nth-of-type(odd) a {
  position: relative;
  z-index: 0;
  display: block;
  margin: 0;
  padding: 6px 20px 5px;
  border: 5px solid #0000;
  border-radius: 0;
  background: none;
  box-shadow: none;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 15px;
  line-height: 1.3;
  overflow-wrap: anywhere;
  color: #7a3d86;
  transition: transform .4s ease,color .4s ease;
}

#outer .splash .favorite li a:before,
#outer .splash .favorite li a:after {
  content: "";
  position: absolute;
  z-index: -1;
  box-sizing: content-box;
}

#outer .splash .favorite li a:before {
  top: -5px;
  left: -5px;
  right: -5px;
  height: 100%;
  padding: 0 0 10px;
  background-image: radial-gradient(circle at 0 0,#0000,#0000 6.6px,#fffcf4 7.3px),radial-gradient(circle at 100% 0,#0000,#0000 6.6px,#fffcf4 7.3px),radial-gradient(circle at 0 100%,#0000,#0000 6.6px,#fffcf4 7.3px),radial-gradient(circle at 100% 100%,#0000,#0000 6.6px,#fffcf4 7.3px);
  background-size: 51% 51%;
  background-position: 0 0,100% 0,0 100%,100% 100%;
  background-repeat: no-repeat;
  filter: drop-shadow(0 1px 1.5px rgba(70,59,120,.24));
  transition: filter .4s ease;
}

#outer .splash .favorite li a:after {
  top: 0;
  left: 0;
  right: 0;
  height: 100%;
  background-image: radial-gradient(circle at -5px -5px,#fffcf4,#fffcf4 11.9px,rgba(201,168,94,.8) 12.1px,rgba(201,168,94,.8) 13px,#0000 13.4px),radial-gradient(circle at 14px -5px,#fffcf4,#fffcf4 11.9px,rgba(201,168,94,.8) 12.1px,rgba(201,168,94,.8) 13px,#0000 13.4px),radial-gradient(circle at -5px 14px,#fffcf4,#fffcf4 11.9px,rgba(201,168,94,.8) 12.1px,rgba(201,168,94,.8) 13px,#0000 13.4px),radial-gradient(circle at 14px 14px,#fffcf4,#fffcf4 11.9px,rgba(201,168,94,.8) 12.1px,rgba(201,168,94,.8) 13px,#0000 13.4px),linear-gradient(rgba(201,168,94,.8),rgba(201,168,94,.8)),linear-gradient(rgba(201,168,94,.8),rgba(201,168,94,.8)),linear-gradient(rgba(201,168,94,.8),rgba(201,168,94,.8)),linear-gradient(rgba(201,168,94,.8),rgba(201,168,94,.8));
  background-size: 9px 9px,9px 9px,9px 9px,9px 9px,100% 1px,100% 1px,1px 100%,1px 100%;
  background-position: 0 0,100% 0,0 100%,100% 100%,0 0,0 100%,0 0,100% 0;
  background-repeat: no-repeat;
}

#outer .splash .favorite li a:hover,
#outer .splash .favorite li a:focus,
#outer .splash .favorite li:nth-of-type(odd) a:hover,
#outer .splash .favorite li:nth-of-type(odd) a:focus {
  transform: translate(0,-2px);
  color: #b35488;
}

#outer .splash .favorite li a:hover:before,
#outer .splash .favorite li a:focus:before {
  filter: drop-shadow(0 4px 4px rgba(70,59,120,.22));
}

.splash .news li,
.splash .news li.post {
  margin: 0 0 14px;
  padding: 0 0 14px;
  border-bottom: 1px solid rgba(159,153,194,.35);
}

.splash .news li:last-of-type {
  margin-bottom: 0;
  padding-bottom: 0;
  border-bottom: 0;
}

.splash .news .header.module {
  margin: 0;
  padding: 0;
}

.splash .news h4.heading {
  margin: 0 0 2px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 20px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.3;
}

.splash .news h4.heading a {
  border: 0;
  color: #463b78;
}

.splash .news .meta,
.splash .news .meta .datetime {
  margin: 0 0 6px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 10px;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #857ca6;
}

.splash .news .meta a {
  border: 0;
  color: #7a3d86;
}

.splash .news blockquote {
  float: none;
  margin: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-size: 15px;
  line-height: 1.6;
  color: #3b3360;
}

.splash .jump {
  margin: 6px 0 0;
}

.splash .jump a {
  border: 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  color: #7a3d86;
}

.splash .readings .index li.blurb,
.splash .messages li.comment {
  box-shadow: none;
}

.splash .messages ul.abbreviated {
  margin: 0;
  padding: 0;
}

.splash .messages li.comment {
  position: relative;
  min-height: 56px;
  padding: 14px 16px 12px 86px;
  background: #f6f2fd;
}

.splash .messages li.comment div.icon {
  left: 16px;
  top: 14px;
}

.splash .messages li.comment ul.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  align-items: center;
  float: none;
  margin: 10px 0 0;
  padding: 0;
}

.splash .messages li.comment ul.actions li {
  display: block;
  float: none;
  margin: 4px 0 0 8px;
  padding: 0;
}

.splash .messages li.comment ul.actions input {
  margin: 0;
  padding: 5px 11px 4px;
}

.comment ul.actions form {
  display: inline;
  margin: 0;
  padding: 0;
}

#outer .splash .readings {
  position: relative;
  padding: 22px 24px 18px;
  border: 0;
  border-radius: 20px;
  background-image: radial-gradient(circle,rgba(255,255,255,.77),rgba(255,255,255,.35) 35%,#0000 70%),radial-gradient(circle,#fffc,rgba(255,255,255,.36) 35%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.55),rgba(255,255,255,.25) 35%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.9),#fff6 35%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.66),rgba(255,255,255,.3) 35%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.88),#fff6 35%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.72),rgba(255,255,255,.32) 35%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.58),rgba(255,255,255,.26) 35%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.79),rgba(255,255,255,.36) 35%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.63),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.65),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.54),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.57),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.67),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.7),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.54),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.63),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.68),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.52),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.63),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.59),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.66),#fff6 50%,#0000 70%),radial-gradient(circle,rgba(255,255,255,.52),#fff6 50%,#0000 70%),radial-gradient(50% 60% at 0 100%,rgba(255,214,200,.55),#0000),linear-gradient(#0000,rgba(255,255,255,.55)),linear-gradient(#a996dc,#c7b0e2 35%,#e9cfe4 75%,#f6e3ec);
  background-size: 1.59px 1.59px,1.43px 1.43px,1.86px 1.86px,1.61px 1.61px,2.14px 2.14px,1.56px 1.56px,1.78px 1.78px,1.56px 1.56px,1.23px 1.23px,86.21px 86.21px,83.05px 83.05px,76.2px 76.2px,62.78px 62.78px,76.46px 76.46px,90.96px 90.96px,61.48px 61.48px,72.02px 72.02px,56.48px 56.48px,78.6px 78.6px,88.04px 88.04px,56.66px 56.66px,67.57px 67.57px,53.19px 53.19px,100% 100%,100% 60px,100% 100%;
  background-position: 40.69% 7.6%,47.77% 7.6%,48.25% 27.7%,70% 18.33%,45.21% 4.65%,51.12% 14.57%,51.78% 10.94%,93.41% 30.84%,86.84% 35.65%,-4% 100%,2.87% 100%,9.65% 100%,15.81% 100%,23.4% 100%,33.24% 100%,42.4% 100%,50.9% 100%,57.27% 100%,65.68% 100%,73.28% 100%,83.24% 100%,92.44% 100%,100.69% 100%,0 0,0 100%,0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

#outer .splash .readings:before {
  content: "";
  position: absolute;
  top: 10px;
  right: 18px;
  width: 56px;
  height: 56px;
  background-image: radial-gradient(#c7b4e6,#c7b4e6 66.3%,#0000 70.7%),radial-gradient(13px at 0,#fffaf0,#fff3d6 88.46%,#f3dfae 96.15%,#0000),radial-gradient(circle closest-side,#c7b4e6,#c7b4e6 92.31%,#0000),radial-gradient(circle closest-side,rgba(255,246,220,.55),#0000);
  background-size: 16.12px 26px,13px 26px,26px 26px,52px 52px;
  background-position: 19.94px 15px,28px 15px,15px 15px,2px 2px;
  background-repeat: no-repeat;
}

#outer .splash .readings h3.heading {
  margin: 0 0 2px;
  padding: 0 56px 0 0;
  border: 0;
  background: none;
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-weight: 400;
  font-size: 38px;
  line-height: 1.2;
  letter-spacing: 0;
  color: #fff;
  text-shadow: 0 0 14px rgba(110,80,170,.45);
}

#outer .splash .readings span.link a {
  display: inline-block;
  padding: 5px 12px 4px;
  border-radius: 999px;
  background: rgba(255,255,255,.22);
  color: #fff;
}

#outer .splash .readings p.note {
  margin: 0 0 14px;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  color: #fbf5ff;
}

#outer .splash .readings ol,
#outer .splash .readings ul.index {
  margin: 0;
  padding: 0;
}

#outer .splash .readings li.blurb {
  margin: 0 0 14px;
  padding: 20px 22px 18px;
  border: 0;
  border-radius: 14px;
  background: rgba(255,255,255,.76);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),0 8px 16px -12px rgba(70,59,120,.6);
  transition: background-color .4s ease;
}

#outer .splash .readings li.blurb:last-child {
  margin-bottom: 0;
}

#outer .splash .readings li.blurb .user ul.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  margin-top: 4px;
}

#outer .splash .readings li.blurb .user ul.actions li,
#outer .splash .readings li.blurb .user ul.actions form {
  display: block;
  float: none;
  margin: 0;
  padding: 0;
}

#outer .splash .readings li.blurb .user ul.actions li {
  margin: 8px 0 0 8px;
}

#outer .splash .readings li.blurb:hover {
  background: rgba(255,255,255,.9);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),0 8px 16px -12px rgba(70,59,120,.6);
}

.splash .social ul {
  display: flex;
  flex-wrap: wrap;
  margin: 0;
  padding: 0;
}

.splash .social li {
  margin: 0 8px 8px 0;
  list-style: none;
}

.splash .intro h2,
.splash .intro .heading {
  margin: 0 0 12px;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 22px;
  font-weight: 400;
  line-height: 1.35;
  text-align: center;
  color: #463b78;
}

.splash .intro p.account {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  letter-spacing: .2em;
  text-transform: uppercase;
  text-align: center;
  color: #857ca6;
}

.splash .module div.account {
  margin: 14px 0 0;
  padding: 14px 18px;
  border: 0;
  border-radius: 14px;
  background: #f6f2fd;
  box-shadow: none;
}

.splash .account .heading {
  margin: 0 0 6px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 20px;
  color: #463b78;
}

.splash .account p {
  margin: 0 0 8px;
}

table {
  border-collapse: collapse;
  background: #fdfbff;
  color: #3b3360;
}

table caption {
  padding: 8px 0;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 20px;
  color: #463b78;
}

thead,
tfoot {
  border-bottom-color: rgba(159,153,194,.4);
}

thead td,
th,
col.name {
  border-color: rgba(159,153,194,.4);
  background: #f1ecfb;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  font-weight: 400;
  letter-spacing: .2em;
  text-transform: uppercase;
  color: #463b78;
}

th,
td {
  padding: 8px 12px;
  border-color: rgba(159,153,194,.4);
}

tbody tr {
  border-bottom: 1px solid rgba(159,153,194,.4);
}

tr:hover {
  background: #f6f2fd;
  border-color: rgba(159,153,194,.4);
}

tfoot td {
  border-top-color: rgba(159,153,194,.4);
}

#modal {
  border: 1px solid rgba(159,153,194,.42);
  border-radius: 14px;
  background: #fdfbff;
  box-shadow: 0 16px 30px -18px rgba(70,59,120,.5),0 2px 5px rgba(70,59,120,.08);
  color: #3b3360;
}

#modal .content {
  border-bottom-color: rgba(159,153,194,.4);
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
}

#modal .footer {
  color: #857ca6;
}

#modal-bg {
  background: rgba(40,34,90,.45);
}

#tos_prompt {
  border-radius: 14px;
  background: #fdfbff;
  color: #3b3360;
}

#tos_prompt .heading {
  background: transparent;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  color: #463b78;
}

.qtip-content {
  border: 1px solid rgba(159,153,194,.42);
  border-radius: 14px;
  background: #fdfbff;
  box-shadow: 0 16px 30px -18px rgba(70,59,120,.5),0 2px 5px rgba(70,59,120,.08);
  color: #3b3360;
}

#ui-datepicker-div {
  border-radius: 14px;
  background: #fdfbff;
  box-shadow: 0 16px 30px -18px rgba(70,59,120,.5),0 2px 5px rgba(70,59,120,.08);
  color: #3b3360;
}

.ui-datepicker table {
  background: transparent;
}

.ui-datepicker td {
  border-color: rgba(159,153,194,.4);
}

.ui-datepicker tr:hover,
.ui-datepicker td:hover {
  background: #f1ecfb;
}

#proxy-notice {
  border-bottom-color: rgba(159,153,194,.4);
  background: #fff6e0;
  color: #6b5418;
}

span.symbol {
  color: #b35488;
}

#symbols-key dl {
  border: 0;
}

a.tag,
a.tag:visited {
  border-bottom-color: rgba(159,153,194,.4);
  color: #7a3d86;
}

a.tag:hover,
a.tag:focus {
  border-bottom-color: #b35488;
  color: #b35488;
}

a.work {
  color: #7a3d86;
}

span.series .divider {
  color: #857ca6;
}

a.cloud1,
a.cloud2,
a.cloud3 {
  color: #857ca6;
}

a.cloud4,
a.cloud5 {
  color: #7a3d86;
}

a.cloud6,
a.cloud7,
a.cloud8 {
  color: #463b78;
  text-shadow: none;
}

.faq .categories h3,
.tos .userstuff nav.toc>details>summary {
  border-bottom-color: rgba(159,153,194,.4);
}

.faq .example,
.guideline .example {
  border-color: rgba(159,153,194,.4);
}

#main.stats-index dl.statistics {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  float: none;
  width: auto;
  margin: 0 0 22px;
  padding: 0;
  border: 0;
  border-radius: 0;
  background: none;
  box-shadow: none;
}

#main.stats-index dl.statistics dt {
  display: flex;
  align-items: flex-end;
  justify-content: center;
  flex: 0 0 146px;
  float: none;
  clear: none;
  width: auto;
  min-width: 0;
  height: 112px;
  margin: 0 12px 12px 0;
  padding: 0 14px 66px;
  box-sizing: border-box;
  border: 0;
  border-radius: 16px;
  background: radial-gradient(80% 60% at 50% 0,#fff,#0000),linear-gradient(#fdfbff,#f7f2fd);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
  text-align: center;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-weight: 400;
  font-size: 9px;
  line-height: 1.35;
  letter-spacing: .22em;
  text-transform: uppercase;
  color: #857ca6;
}

#main.stats-index dl.statistics dd {
  position: relative;
  flex: 0 0 146px;
  float: none;
  clear: none;
  width: auto;
  min-width: 0;
  height: 112px;
  margin: 0 12px 12px -158px;
  padding: 52px 8px 0;
  box-sizing: border-box;
  border: 0;
  background: none;
  text-align: center;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-weight: 400;
  font-size: 27px;
  line-height: 1.1;
  color: #463b78;
}

#main.stats-index dl.statistics dd:after {
  content: "\2726";
  display: block;
  margin: 6px 0 0;
  font-style: normal;
  font-size: 10px;
  color: #c9a85e;
}

#stat_chart {
  position: relative;
  overflow: hidden;
  margin: 0 0 22px;
  padding: 12px 12px 4px;
  border: 0;
  border-radius: 20px;
  background-image: radial-gradient(60% 50% at 50% 0,rgba(255,255,255,.55),#0000),linear-gradient(#b9a6e2,#d7bfe6 45%,#f1d9e8 80%,#f8eaf1);
  background-size: 100% 100%;
  background-position: 0 0;
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

#stat_chart:before {
  content: "";
  position: absolute;
  top: 100%;
  left: 6px;
  right: 6px;
  height: 84px;
  margin-top: -90px;
  border-radius: 0 0 14px 14px;
  font-size: 16px;
  background-image: linear-gradient(#0000,#faf5fb 10px),radial-gradient(15px 9px,#fff5,#0000),radial-gradient(13px 5px,#fff4,#0000),radial-gradient(5.5px 1.9px at 382.3px,rgba(209,200,232,.17),#0000),radial-gradient(4.7px 1.6px at 406.8px,rgba(209,200,232,.24),#0000),radial-gradient(15px 9px,rgba(209,200,232,.18),#0000),radial-gradient(23px 8px,rgba(209,200,232,.36),#0000),radial-gradient(18px,#eee9f7 69%,#0000),radial-gradient(21px 20px,#eee9f7 72%,#0000),radial-gradient(4.5px,#eee9f7 20%,#0000),radial-gradient(6px,#eee9f7 56%,#0000),radial-gradient(7px,#eee9f7 63%,#0000),radial-gradient(15px 10px,#eee9f7 45%,#0000),radial-gradient(14px 8px,#fff6,#0000),radial-gradient(8px 4.7px,#fff5,#0000),radial-gradient(7.4px 2.6px,rgba(203,193,228,.19),#0000),radial-gradient(24px 8px,rgba(203,193,228,.36),#0000),radial-gradient(17px,#ede8f6 65%,#0000),radial-gradient(20px 18px,#ede8f6 66%,#0000),radial-gradient(7px,#ede8f6 50%,#0000),radial-gradient(9px,#ede8f6 71%,#0000),radial-gradient(5px,#ede8f6 46%,#0000),radial-gradient(12px 9px,#ede8f6 32%,#0000),radial-gradient(7px,#ede8f6 20%,#0000),radial-gradient(10.9px 4.1px,rgba(237,232,246,.5),rgba(237,232,246,.4) 35%,rgba(237,232,246,.15) 70%,#0000),radial-gradient(33px 12px,#fff3,#0000),radial-gradient(25px 9px,#fff3,#0000),radial-gradient(20px 7px,#fff2,#0000),radial-gradient(13px 8px,#fff4,#0000),radial-gradient(32px 13px,rgba(208,198,232,.18),#0000),radial-gradient(59px 12px,rgba(208,198,232,.36),#0000),radial-gradient(58px 6px,#e9e5f6 20%,#0000),radial-gradient(40px 24px,#e9e5f6 40%,#0000),radial-gradient(14px,#e9e5f6 52%,#0000),radial-gradient(15px,#e9e5f6 57%,#0000),radial-gradient(31px 18px,#e9e5f6 22%,#0000),radial-gradient(24px 14px,#e9e5f6 20%,#0000),radial-gradient(12px 7px,#fff6,#0000),radial-gradient(15px 4.6px,#fff4,#0000),radial-gradient(4.9px 1.7px at 320.2px,rgba(206,195,229,.16),#0000),radial-gradient(12px 8px,rgba(206,195,229,.18),#0000),radial-gradient(42px 7px,rgba(206,195,229,.36),#0000),radial-gradient(15px,#eee7f5 51%,#0000),radial-gradient(17px 16px,#eee7f5 54%,#0000),radial-gradient(6px,#eee7f5 46%,#0000),radial-gradient(3px,#eee7f5 20%,#0000),radial-gradient(4.8px,#eee7f5 32%,#0000),radial-gradient(4.5px,#eee7f5 27%,#0000),radial-gradient(19px 8px,#eee7f5 20%,#0000),radial-gradient(7px,#eee7f5 52%,#0000),radial-gradient(18px 9px,#eee7f5 21%,#0000),radial-gradient(7px,#eee7f5 50%,#0000),radial-gradient(10.6px 5px,#fff5,#0000),radial-gradient(14px 6px,#fff6,#0000),radial-gradient(11.6px 3.3px,#fff4,#0000),radial-gradient(6.5px 3.8px,#fff5,#0000),radial-gradient(6px 2.1px,rgba(211,201,233,.18),#0000),radial-gradient(14px 6px,rgba(211,201,233,.18),#0000),radial-gradient(40px 6px,rgba(211,201,233,.36),#0000),radial-gradient(13px 10px,#eee9f7 49%,#0000),radial-gradient(4.9px,#eee9f7 43%,#0000),radial-gradient(6px,#eee9f7 59%,#0000),radial-gradient(17px 12px,#eee9f7 57%,#0000),radial-gradient(8px,#eee9f7 70%,#0000),radial-gradient(8px,#eee9f7 69%,#0000),radial-gradient(14px 7px,#eee9f7 24%,#0000),radial-gradient(5px,#eee9f7 57%,#0000),radial-gradient(28px 17px,#fff6,#0000),radial-gradient(14px 8px,#fff6,#0000),radial-gradient(13.4px 4.7px,rgba(206,195,230,.23),#0000),radial-gradient(13.1px 4.6px,rgba(206,195,230,.16),#0000),radial-gradient(27px 17px,rgba(206,195,230,.18),#0000),radial-gradient(48px 17px,rgba(206,195,230,.36),#0000),radial-gradient(34px,#ede8f6 84%,#0000),radial-gradient(38px 35px,#ede8f6 85%,#0000),radial-gradient(12px,#ede8f6 78%,#0000),radial-gradient(17px,#ede8f6 86%,#0000),radial-gradient(16px,#ede8f6 85%,#0000),radial-gradient(10px,#ede8f6 77%,#0000),radial-gradient(24px 17px,#ede8f6 69%,#0000),radial-gradient(17px,#ede8f6 69%,#0000),radial-gradient(20px 19px,#ede8f6 72%,#0000),radial-gradient(6px,#ede8f6 55%,#0000),radial-gradient(4.9px,#ede8f6 20%,#0000),radial-gradient(7px,#ede8f6 65%,#0000),radial-gradient(11px,#ede8f6 52%,#0000),radial-gradient(13px 11px,#ede8f6 53%,#0000),radial-gradient(4.7px,#ede8f6 49%,#0000),radial-gradient(26px 9px,#fff3,#0000),radial-gradient(25px 10px,rgba(207,197,230,.18),#0000),radial-gradient(47px 11px,rgba(207,197,230,.36),#0000),radial-gradient(46px 7px,#eee9f7 20%,#0000),radial-gradient(32px 19px,#eee9f7 30%,#0000),radial-gradient(23px 12px,#eee9f7 20%,#0000),radial-gradient(19px 8px,#fff5,#0000),radial-gradient(21.8px 5px,#fff4,#0000),radial-gradient(17px 5px,#fff4,#0000),radial-gradient(6.3px 3.7px,#fff4,#0000),radial-gradient(5.9px 2.1px,rgba(203,192,228,.11),#0000),radial-gradient(19px 8px,rgba(203,192,228,.18),#0000),radial-gradient(111px 7px,rgba(203,192,228,.36),#0000),radial-gradient(108.8px 4px,#ede8f6 20%,#0000),radial-gradient(28px 6px,#ede8f6 20%,#0000),radial-gradient(23px 16px,#ede8f6 42%,#0000),radial-gradient(7px,#ede8f6 45%,#0000),radial-gradient(27px 10px,#ede8f6 20%,#0000),radial-gradient(7px,#ede8f6 41%,#0000),radial-gradient(20px 11px,#ede8f6 20%,#0000),radial-gradient(28px 7px,#ede8f6 20%,#0000),radial-gradient(21px 13px,#fff6,#0000),radial-gradient(9px 5px,#fff7,#0000),radial-gradient(8.8px 3.1px,rgba(204,194,229,.19),#0000),radial-gradient(9.8px 3.4px,rgba(204,194,229,.16),#0000),radial-gradient(20px 13px,rgba(204,194,229,.18),#0000),radial-gradient(37px 14px,rgba(204,194,229,.36),#0000),radial-gradient(25px,#ece7f6 77%,#0000),radial-gradient(29px 26px,#ece7f6 78%,#0000),radial-gradient(8px,#ece7f6 65%,#0000),radial-gradient(11px,#ece7f6 76%,#0000),radial-gradient(12px,#ece7f6 79%,#0000),radial-gradient(8px,#ece7f6 66%,#0000),radial-gradient(17px,#ece7f6 67%,#0000),radial-gradient(21px 20px,#ece7f6 71%,#0000),radial-gradient(19px,#ece7f6 69%,#0000),radial-gradient(20px 19px,#ece7f6 70%,#0000),radial-gradient(6px,#ece7f6 59%,#0000),radial-gradient(22px 13px,#fff5,#0000),radial-gradient(16px 10px,#fff4,#0000),radial-gradient(11px 6px,#fff6,#0000),radial-gradient(9px 5px,#fff5,#0000),radial-gradient(10.1px 3.5px,rgba(210,197,230,.23),#0000),radial-gradient(7.1px 2.5px,rgba(210,197,230,.26),#0000),radial-gradient(21px 14px,rgba(210,197,230,.18),#0000),radial-gradient(33px 15px,rgba(210,197,230,.36),#0000),radial-gradient(32px 8px,#efe6f4 20%,#0000),radial-gradient(26px,#efe6f4 77%,#0000),radial-gradient(32px 28px,#efe6f4 79%,#0000),radial-gradient(9px,#efe6f4 49%,#0000),radial-gradient(9px,#efe6f4 69%,#0000),radial-gradient(13px,#efe6f4 78%,#0000),radial-gradient(11px,#efe6f4 75%,#0000),radial-gradient(7px,#efe6f4 20%,#0000),radial-gradient(9px,#efe6f4 70%,#0000),radial-gradient(20px,#efe6f4 69%,#0000),radial-gradient(23px 22px,#efe6f4 72%,#0000),radial-gradient(11px,#efe6f4 75%,#0000),radial-gradient(7px,#efe6f4 62%,#0000),radial-gradient(20px 8px,#fff4,#0000),radial-gradient(7px 4px,#fff5,#0000),radial-gradient(6.5px 2.3px,rgba(206,196,230,.13),#0000),radial-gradient(20px 9px,rgba(206,196,230,.18),#0000),radial-gradient(49px 8px,rgba(206,196,230,.36),#0000),radial-gradient(48.3px 4px,#ebe6f6 20%,#0000),radial-gradient(18px 10px,#ebe6f6 43%,#0000),radial-gradient(25px 17px,#ebe6f6 65%,#0000),radial-gradient(8px,#ebe6f6 66%,#0000),radial-gradient(8px,#ebe6f6 68%,#0000),radial-gradient(9px,#ebe6f6 71%,#0000),radial-gradient(10px,#ebe6f6 75%,#0000),radial-gradient(18px 9px,#ebe6f6 34%,#0000),radial-gradient(5px,#ebe6f6 46%,#0000),radial-gradient(12px 7px,#fff6,#0000),radial-gradient(8.1px 5px,#fff4,#0000),radial-gradient(6.7px 4.1px,#fff4,#0000),radial-gradient(6.1px 3.5px,#fff7,#0000),radial-gradient(5.7px 2px,rgba(211,199,230,.2),#0000),radial-gradient(23px 13px,rgba(211,199,230,.36),#0000),radial-gradient(22px 8px,#efe5f4 20%,#0000),radial-gradient(15px,#efe5f4 57%,#0000),radial-gradient(16px 15px,#efe5f4 59%,#0000),radial-gradient(17px 15px,#efe5f4 59%,#0000),radial-gradient(7px,#efe5f4 60%,#0000),radial-gradient(6px,#efe5f4 50%,#0000),radial-gradient(10px,#efe5f4 37%,#0000),radial-gradient(11px 10px,#efe5f4 40%,#0000),radial-gradient(12px 11px,#efe5f4 42%,#0000),radial-gradient(3.6px,#efe5f4 20%,#0000),radial-gradient(8px,#efe5f4 24%,#0000),radial-gradient(9px 8px,#efe5f4 20%,#0000),radial-gradient(10px 9px,#efe5f4 34%,#0000),radial-gradient(2.8px,#efe5f4 20%,#0000),radial-gradient(5px,#efe5f4 20%,#0000),radial-gradient(6px,#efe5f4 20%,#0000),radial-gradient(6px,#efe5f4 20%,#0000),radial-gradient(1.9px at 333.1px,#efe5f4 20%,#0000),radial-gradient(1.8px at 332.6px,#efe5f4 20%,#0000),radial-gradient(18px 11px,#fff7,#0000),radial-gradient(10px 6px,#fff6,#0000),radial-gradient(8.9px 3.1px,rgba(210,199,231,.26),#0000),radial-gradient(8.1px 2.9px,rgba(210,199,231,.17),#0000),radial-gradient(17px 11px,rgba(210,199,231,.18),#0000),radial-gradient(34px 13px,rgba(210,199,231,.36),#0000),radial-gradient(21px,#ede5f5 68%,#0000),radial-gradient(24px 22px,#ede5f5 69%,#0000),radial-gradient(8px,#ede5f5 49%,#0000),radial-gradient(11px,#ede5f5 72%,#0000),radial-gradient(10px,#ede5f5 69%,#0000),radial-gradient(7px,#ede5f5 34%,#0000),radial-gradient(15px,#ede5f5 54%,#0000),radial-gradient(17px 16px,#ede5f5 56%,#0000),radial-gradient(4.6px,#ede5f5 20%,#0000),radial-gradient(6px,#ede5f5 47%,#0000),radial-gradient(16px 15px,#ede5f5 53%,#0000),radial-gradient(6px 2.5px,#fff5,#0000),radial-gradient(9.2px 2.6px,rgba(209,196,230,.36),#0000),radial-gradient(9px 4px,#eee5f4 20%,#0000),radial-gradient(7px 5px,#eee5f4 20%,#0000),radial-gradient(4.8px 3.5px,#eee5f4 20%,#0000),radial-gradient(18px 11px,#fff6,#0000),radial-gradient(12px 8px,#fff5,#0000),radial-gradient(10px 6px,#fff6,#0000),radial-gradient(9px 3.2px,rgba(210,199,231,.2),#0000),radial-gradient(8px 2.8px,rgba(210,199,231,.27),#0000),radial-gradient(18px 12px,rgba(210,199,231,.18),#0000),radial-gradient(27px 10px,rgba(210,199,231,.36),#0000),radial-gradient(26px 5px,#eae2f4 20%,#0000),radial-gradient(22px,#eae2f4 79%,#0000),radial-gradient(26px 24px,#eae2f4 81%,#0000),radial-gradient(11px,#eae2f4 81%,#0000),radial-gradient(10px,#eae2f4 79%,#0000),radial-gradient(7px,#eae2f4 71%,#0000),radial-gradient(10px,#eae2f4 79%,#0000),radial-gradient(15px,#eae2f4 69%,#0000),radial-gradient(18px 17px,#eae2f4 74%,#0000),radial-gradient(4.2px,#eae2f4 20%,#0000),radial-gradient(7px,#eae2f4 69%,#0000),radial-gradient(16px 10px,#fff6,#0000),radial-gradient(8.5px 4.9px,#fff5,#0000),radial-gradient(7.9px 2.8px,rgba(210,198,230,.24),#0000),radial-gradient(15px 10px,rgba(210,198,230,.18),#0000),radial-gradient(29px 10px,rgba(210,198,230,.36),#0000),radial-gradient(29px 5px,#ede3f3 20%,#0000),radial-gradient(19px,#ede3f3 70%,#0000),radial-gradient(23px 21px,#ede3f3 73%,#0000),radial-gradient(8px,#ede3f3 61%,#0000),radial-gradient(10px,#ede3f3 74%,#0000),radial-gradient(6px,#ede3f3 55%,#0000),radial-gradient(13px,#ede3f3 56%,#0000),radial-gradient(15px 13px,#ede3f3 57%,#0000),radial-gradient(11px,#ede3f3 48%,#0000),radial-gradient(14px 12px,#ede3f3 53%,#0000),radial-gradient(3.7px,#ede3f3 29%,#0000),radial-gradient(12px 6px,#fff6,#0000),radial-gradient(6.8px 3.9px,#fff6,#0000),radial-gradient(6.3px 2.2px,rgba(208,196,230,.2),#0000),radial-gradient(19px 6px,rgba(208,196,230,.36),#0000),radial-gradient(18.5px 4px,#ece3f3 20%,#0000),radial-gradient(15px 12px,#ece3f3 52%,#0000),radial-gradient(6px,#ece3f3 56%,#0000),radial-gradient(8px,#ece3f3 67%,#0000),radial-gradient(11px 6px,#ece3f3 20%,#0000),radial-gradient(4.5px,#ece3f3 20%,#0000),radial-gradient(5.2px 4.9px,#ece3f3 20%,#0000),radial-gradient(1.5px at 493.7px,#ece3f3 20%,#0000),linear-gradient(#0000,rgba(241,220,236,.35) 60%),radial-gradient(20.8px 2.9px,rgba(206,176,210,.34),#0000),radial-gradient(20.4px 4px,#eed7e7 20%,#0000),radial-gradient(8px 5px,#eed7e7 20%,#0000),radial-gradient(8px 2.8px,#eed7e7 20%,#0000),radial-gradient(8.1px 4.2px,#eed7e7 20%,#0000),radial-gradient(19px 6px,rgba(207,176,211,.34),#0000),radial-gradient(18.4px 4px,#eed7e8 20%,#0000),radial-gradient(16px 10px,#eed7e8 20%,#0000),radial-gradient(10px 7px,#eed7e8 20%,#0000),radial-gradient(39px 11px,rgba(210,180,212,.34),#0000),radial-gradient(38px 7px,#f0d9e7 20%,#0000),radial-gradient(19px 13px,#f0d9e7 31%,#0000),radial-gradient(9px,#f0d9e7 54%,#0000),radial-gradient(16px 11px,#f0d9e7 20%,#0000),radial-gradient(16px 11px,#f0d9e7 20%,#0000),radial-gradient(13px 7px,#f0d9e7 20%,#0000),radial-gradient(25px 8px,#fff3,#0000),radial-gradient(37px 8px,rgba(212,182,212,.34),#0000),radial-gradient(36.3px 4.2px,#f2dae6 20%,#0000),radial-gradient(30px 17px,#f2dae6 20%,#0000),radial-gradient(18px 12px,#f2dae6 20%,#0000),radial-gradient(17px 8px,#f2dae6 20%,#0000),radial-gradient(30px 10px,rgba(208,178,212,.34),#0000),radial-gradient(29px 6px,#edd6e8 20%,#0000),radial-gradient(18px 12px,#edd6e8 20%,#0000),radial-gradient(9px,#edd6e8 49%,#0000),radial-gradient(12px 8px,#edd6e8 20%,#0000),radial-gradient(13px 9px,#edd6e8 20%,#0000),radial-gradient(25.8px 4.6px,#fff4,#0000),radial-gradient(88.1px 4.8px,rgba(214,183,212,.34),#0000),radial-gradient(86.4px 4px,#f3dae5 20%,#0000),radial-gradient(27px 3.2px,#f3dae5 20%,#0000),radial-gradient(27px 8px,#f3dae5 20%,#0000),radial-gradient(27px 7px,#f3dae5 20%,#0000),radial-gradient(32px 9px,#f3dae5 20%,#0000),radial-gradient(27px 5px,#f3dae5 20%,#0000),radial-gradient(23px 8px,rgba(210,181,215,.34),#0000),radial-gradient(22px 5px,#ebd4e8 20%,#0000),radial-gradient(18px 12px,#ebd4e8 21%,#0000),radial-gradient(8px,#ebd4e8 45%,#0000),radial-gradient(8px,#ebd4e8 48%,#0000),radial-gradient(12px 8px,#ebd4e8 20%,#0000),radial-gradient(10.2px 3.7px,#ebd4e8 20%,#0000),radial-gradient(20px 7px,rgba(210,182,215,.34),#0000),radial-gradient(19.9px 4.7px,#ebd4e8 20%,#0000),radial-gradient(15px 10px,#ebd4e8 20%,#0000),radial-gradient(10px 6px,#ebd4e8 20%,#0000),radial-gradient(8.9px 4.2px,#ebd4e8 20%,#0000),radial-gradient(11.6px 2.9px,rgba(235,212,232,.56),rgba(235,212,232,.45) 35%,rgba(235,212,232,.17) 70%,#0000),radial-gradient(20px 8px,rgba(208,178,212,.34),#0000),radial-gradient(20.1px 4.1px,#edd6e8 20%,#0000),radial-gradient(12px 8px,#edd6e8 20%,#0000),radial-gradient(8px 5px,#edd6e8 20%,#0000),radial-gradient(7.4px 4.8px,#edd6e8 20%,#0000),radial-gradient(7.4px 3.7px,#edd6e8 20%,#0000),radial-gradient(8.9px 3.3px,rgba(208,179,212,.34),#0000),radial-gradient(8.8px 4px,#ecd6e7 20%,#0000),radial-gradient(8.1px 4.8px,#ecd6e7 20%,#0000),radial-gradient(4.2px 2.8px,#ecd6e7 20%,#0000);
  background-size: 100% 12px,71.3em 18px,71.3em 10px,71.3em 3.8px,71.3em 3.2px,71.3em 18px,71.3em 16px,71.3em 36px,71.3em 40px,71.3em 9px,71.3em 12px,71.3em 14px,71.3em 20px,70.4em 16px,70.4em 9.4px,70.4em 5.2px,70.4em 16px,70.4em 34px,70.4em 36px,70.4em 14px,70.4em 18px,70.4em 10px,70.4em 18px,70.4em 14px,70.4em 8.2px,71.3em 24px,71.3em 18px,71.3em 14px,71.3em 16px,71.3em 26px,71.3em 24px,71.3em 12px,71.3em 48px,71.3em 28px,71.3em 30px,71.3em 36px,71.3em 28px,64.6em 14px,64.6em 9.2px,64.6em 3.4px,64.6em 16px,64.6em 14px,64.6em 30px,64.6em 32px,64.6em 12px,64.6em 6px,64.6em 9.6px,64.6em 9px,64.6em 16px,64.6em 14px,64.6em 18px,64.6em 14px,61.2em 10px,61.2em 12px,61.2em 6.6px,61.2em 7.6px,61.2em 4.2px,61.2em 12px,61.2em 12px,61.2em 20px,61.2em 9.8px,61.2em 12px,61.2em 24px,61.2em 16px,61.2em 16px,61.2em 14px,61.2em 10px,64.6em 34px,64.6em 16px,64.6em 9.4px,64.6em 9.2px,64.6em 34px,64.6em 34px,64.6em 68px,64.6em 70px,64.6em 24px,64.6em 34px,64.6em 32px,64.6em 20px,64.6em 34px,64.6em 34px,64.6em 38px,64.6em 12px,64.6em 9.8px,64.6em 14px,64.6em 22px,64.6em 22px,64.6em 9.4px,70.4em 18px,70.4em 20px,70.4em 22px,70.4em 14px,70.4em 38px,70.4em 24px,65.8em 16px,65.8em 10px,65.8em 10px,65.8em 7.4px,65.8em 4.2px,65.8em 16px,65.8em 14px,65.8em 8px,65.8em 12px,65.8em 32px,65.8em 14px,65.8em 20px,65.8em 14px,65.8em 22px,65.8em 14px,61.2em 26px,61.2em 10px,61.2em 6.2px,61.2em 6.8px,61.2em 26px,61.2em 28px,61.2em 50px,61.2em 52px,61.2em 16px,61.2em 22px,61.2em 24px,61.2em 16px,61.2em 34px,61.2em 40px,61.2em 38px,61.2em 38px,61.2em 12px,70.6em 26px,70.6em 20px,70.6em 12px,70.6em 10px,70.6em 7px,70.6em 5px,70.6em 28px,70.6em 30px,70.6em 16px,70.6em 52px,70.6em 56px,70.6em 18px,70.6em 18px,70.6em 26px,70.6em 22px,70.6em 14px,70.6em 18px,70.6em 40px,70.6em 44px,70.6em 22px,70.6em 14px,67.8em 16px,67.8em 8px,67.8em 4.6px,67.8em 18px,67.8em 16px,67.8em 8px,67.8em 20px,67.8em 34px,67.8em 16px,67.8em 16px,67.8em 18px,67.8em 20px,67.8em 18px,67.8em 10px,65.8em 14px,65.8em 10px,65.8em 8.2px,65.8em 7px,65.8em 4px,65.8em 26px,65.8em 16px,65.8em 30px,65.8em 30px,65.8em 30px,65.8em 14px,65.8em 12px,65.8em 20px,65.8em 20px,65.8em 22px,65.8em 7.2px,65.8em 16px,65.8em 16px,65.8em 18px,65.8em 5.6px,65.8em 10px,65.8em 12px,65.8em 12px,65.8em 3.8px,65.8em 3.6px,64.6em 22px,64.6em 12px,64.6em 6.2px,64.6em 5.8px,64.6em 22px,64.6em 26px,64.6em 42px,64.6em 44px,64.6em 16px,64.6em 22px,64.6em 20px,64.6em 14px,64.6em 30px,64.6em 32px,64.6em 9.2px,64.6em 12px,64.6em 30px,67.8em 5px,67.8em 5.2px,67.8em 8px,67.8em 10px,67.8em 7px,70.6em 22px,70.6em 16px,70.6em 12px,70.6em 6.4px,70.6em 5.6px,70.6em 24px,70.6em 20px,70.6em 10px,70.6em 44px,70.6em 48px,70.6em 22px,70.6em 20px,70.6em 14px,70.6em 20px,70.6em 30px,70.6em 34px,70.6em 8.4px,70.6em 14px,61.2em 20px,61.2em 9.8px,61.2em 5.6px,61.2em 20px,61.2em 20px,61.2em 10px,61.2em 38px,61.2em 42px,61.2em 16px,61.2em 20px,61.2em 12px,61.2em 26px,61.2em 26px,61.2em 22px,61.2em 24px,61.2em 7.4px,67.8em 12px,67.8em 7.8px,67.8em 4.4px,67.8em 12px,67.8em 8px,67.8em 24px,67.8em 12px,67.8em 16px,67.8em 12px,67.8em 9px,67.8em 9.8px,67.8em 3px,100% 50px,56.2em 5.8px,56.2em 8px,56.2em 10px,56.2em 5.6px,56.2em 8.4px,57.8em 12px,57.8em 8px,57.8em 20px,57.8em 14px,57.3em 22px,57.3em 14px,57.3em 26px,57.3em 18px,57.3em 22px,57.3em 22px,57.3em 14px,57.8em 16px,57.8em 16px,57.8em 8.4px,57.8em 34px,57.8em 24px,57.8em 16px,56.2em 20px,56.2em 12px,56.2em 24px,56.2em 18px,56.2em 16px,56.2em 18px,57.3em 9.2px,57.3em 9.6px,57.3em 8px,57.3em 6.4px,57.3em 16px,57.3em 14px,57.3em 18px,57.3em 10px,57.3em 16px,57.3em 10px,57.3em 24px,57.3em 16px,57.3em 16px,57.3em 16px,57.3em 7.4px,56.2em 14px,56.2em 9.4px,56.2em 20px,56.2em 12px,56.2em 8.4px,56.2em 5.8px,57.3em 16px,57.3em 8.2px,57.3em 16px,57.3em 10px,57.3em 9.6px,57.3em 7.4px,57.3em 6.6px,57.3em 8px,57.3em 9.6px,57.3em 5.6px;
  background-position: 0 72px,324.6px 58px,305.6px 68px,31.5em 65.2px,31.5em 66.4px,331.6px 71px,322.6px 70px,327.6px 58px,327.6px 53px,344.2px 72.7px,339.6px 57px,315.6px 55px,308.6px 68px,-17.2px 58px,-16.3px 54.1px,-14.2px 67.5px,-19.2px 69px,-13.2px 57px,-13.2px 55px,-2.2px 61px,-15.2px 54px,-26.2px 58px,-32.2px 68px,-42.2px 73px,13.3px 75.4px,344.6px 42px,308.6px 50px,384.6px 57px,328.6px 40px,360.6px 58px,354.6px 60px,348.6px 72px,352.6px 42px,381.6px 47px,331.6px 39px,314.6px 50px,389.6px 57px,-85.8px 59px,-25.9px 66.1px,7em 64.4px,-79.8px 68px,-46.8px 69px,-82.8px 58px,-82.8px 56px,-84.8px 55px,-68.5px 72px,-71.8px 59.9px,-92.5px 58.5px,-49.8px 68px,-34.8px 69px,-21.8px 66px,-8.8px 67px,-281.7px 64.9px,-253.6px 62px,-222.5px 69.2px,-259.7px 61.7px,-258px 72.6px,-246.6px 70px,-245.6px 70px,-279.6px 65px,-270.1px 67.2px,-284.6px 63px,-250.6px 62px,-239.6px 63px,-258.6px 61px,-219.6px 69px,-209.6px 70px,1.2px 23px,12.2px 18px,15.9px 41.5px,-5.2px 45.3px,13.2px 48px,8.2px 49px,7.2px 23px,6.2px 23px,30.2px 30px,15.2px 16px,-5.8px 21px,-13.8px 27px,-25.8px 52px,42.2px 47px,43.2px 49px,53.2px 51px,58.7px 68px,54.2px 52px,-41.8px 59px,-41.8px 62px,-48.8px 61.6px,13.8px 46px,25.8px 59px,26.8px 60px,20.8px 69px,19.8px 46px,51.8px 61px,-226.4px 55px,-181.9px 62.7px,-140.4px 63px,-225.1px 52.6px,-223.5px 63.2px,-217.4px 66px,-164.4px 66px,-174.4px 72.7px,-267.4px 69px,-221.4px 54px,-224.4px 52px,-176.4px 63px,-154.4px 65px,-136.4px 62px,-81.4px 68px,-304.6px 30px,-293.6px 27px,-291.4px 42.3px,-309.6px 47.1px,-294.6px 48px,-295.6px 53px,-299.6px 31px,-300.6px 37px,-282.6px 37px,-291.6px 26px,-310.6px 29px,-316.6px 39px,-275.6px 53px,-276.6px 48px,-323.6px 51px,-324.6px 48px,-335.6px 51px,-500.8px 28px,-528.8px 41px,-497.8px 24px,-526.8px 39px,-494.5px 41.9px,-483.7px 41.7px,-490.8px 47px,-501.8px 51px,-506.8px 66px,-495.8px 29px,-493.8px 34px,-475.8px 37px,-483.8px 28px,-495.8px 22px,-508.8px 30px,-466.8px 59px,-472.8px 40px,-524.8px 41px,-523.8px 44px,-524.8px 37px,-536.8px 47px,211.6px 52px,221.8px 48.7px,223.6px 60.3px,220.6px 63px,222.6px 63px,217.2px 71.3px,179.6px 62px,216.6px 51px,233.6px 55px,222.6px 48px,208.6px 49px,198.6px 54px,255.6px 64px,269.6px 67px,-252.4px 35px,-265.5px 49.3px,-235.5px 49.6px,-250.3px 31.6px,-248.7px 41.7px,-248.4px 54px,-250.4px 65px,-249.4px 35px,-249.4px 44px,-249.4px 53px,-249.4px 31px,-257.4px 45px,-263.4px 49px,-263.4px 55px,-263.4px 60px,-272.5px 69px,-233.4px 50px,-234.4px 57px,-234.4px 63px,-229.2px 57.9px,-270.4px 62px,-270.4px 64px,-270.4px 68px,-5em 65.1px,-5em 69px,62.2px 29px,70.2px 25px,72.8px 41.7px,56px 45.2px,71.2px 45px,71.2px 51px,67.2px 30px,66.2px 39px,81.2px 35px,72.2px 25px,55.2px 30px,83.2px 48px,89.2px 49px,88.2px 49px,101.3px 63.4px,99.2px 51px,45.2px 51px,117px 65.9px,117.1px 69.9px,116.2px 68.4px,118.6px 66px,111.2px 68.8px,-459.8px 39px,-438.8px 51px,-449.8px 36px,-447px 52.3px,-465.5px 51.5px,-451.8px 54px,-445.8px 55px,-448.8px 65px,-455.8px 39px,-455.8px 35px,-447.8px 35px,-465.8px 36px,-439.8px 38px,-468.8px 36px,-435.8px 51px,-435.8px 46px,-420.9px 62.1px,-425.8px 46px,-350.6px 37px,-350.3px 33.8px,-348.1px 47.9px,-343.6px 51px,-339.6px 54px,-342.6px 64px,-347.6px 38px,-347.6px 39px,-333.6px 41px,-348.6px 33px,-361.6px 42px,-326.6px 51px,-327.6px 51px,-365.6px 53px,-365.6px 53px,-374.1px 54.8px,316.6px 50px,317.4px 46.5px,319.1px 57.8px,316.6px 58px,314.3px 62.2px,319.6px 50px,330.6px 52px,318.6px 46px,304.6px 58px,298px 61.6px,298.2px 60.8px,21.5em 61.3px,0 34px,-413.7px 66.8px,-415.8px 65.8px,-431.6px 64px,-413.2px 67.6px,-400.3px 64.5px,-12.4px 61px,-14.6px 65.2px,-18.4px 55px,-5.4px 60px,-187.4px 49px,-191.4px 58px,-198.4px 48px,-204.4px 46px,-174.4px 51px,-217.4px 51px,-162.4px 57px,-12.4px 41px,-.4px 53px,-4.7px 61.7px,-6.4px 40px,19.6px 49px,-29.4px 55px,-372.6px 50px,-375.6px 59px,-377.6px 49px,-381.6px 46px,-397.6px 56px,-355.6px 54px,288.2px 49.2px,274.4px 56.6px,267.2px 59px,198px 59.6px,219.6px 53px,268.6px 54px,294.6px 49px,336.6px 57px,-226.4px 50px,-229.4px 57px,-238.4px 46px,-226.4px 47px,-245.4px 43px,-220.4px 52px,-212.9px 58.9px,-345.6px 51px,-347.6px 57px,-339.6px 49px,-354.6px 54px,-361.5px 57.7px,-374.1px 57.6px,216.6px 49px,214.8px 57.5px,216.6px 52px,204.6px 55px,231.1px 56.2px,198.6px 58.1px,354.4px 54.6px,353.4px 54.4px,352px 52.1px,358.6px 56.2px;
  background-repeat: repeat-x;
}

#stat_chart svg rect[fill="#ffffff"] {
  fill: #0000;
}

#stat_chart svg rect[fill="#cccccc"] {
  fill: #fff9;
}

#stat_chart svg rect[fill="#333333"] {
  fill: rgba(70,59,120,.45);
}

#stat_chart svg rect[fill="#993333"] {
  fill: #463b78;
  stroke: #fff6;
}

#stat_chart svg text {
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  fill: #463b78;
}

#main.stats-index ul.statistics {
  margin: 0;
  padding: 0;
}

#main.stats-index ul.statistics>li.fandom {
  margin: 0 0 18px;
  padding: 20px 24px 14px;
  border: 0;
  border-radius: 16px;
  background: linear-gradient(#fdfbff,#f7f2fd);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

#main.stats-index ul.statistics>li.fandom>.heading {
  margin: 0 0 12px;
  padding: 0;
  border: 0;
  background: none;
  text-align: center;
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-weight: 400;
  font-size: 32px;
  line-height: 1.2;
  letter-spacing: 0;
  text-transform: none;
  color: #a24a76;
}

#main.stats-index ul.statistics>li.fandom>.heading:before,
#main.stats-index ul.statistics>li.fandom>.heading:after {
  content: "\2726";
  margin: 0 14px;
  vertical-align: 6px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 11px;
  color: #c9a85e;
}

#main.stats-index ul.statistics ul.index {
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}

#main.stats-index ul.statistics ul.index>li {
  float: none;
  margin: 0;
  padding: 12px 14px 6px;
  border: 0;
  border-radius: 12px;
  background: none;
  box-shadow: none;
}

#main.stats-index ul.statistics ul.index>li:nth-of-type(even),
.statistics .index li:nth-of-type(even) {
  background: #f6f2fd;
}

#main.stats-index ul.statistics ul.index>li>dl {
  display: block;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  border: 0;
}

#main.stats-index ul.statistics ul.index>li>dl>dt {
  display: block;
  float: none;
  width: auto;
  margin: 0 0 8px;
  padding: 0;
  border: 0;
  background: none;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 19px;
  font-weight: 400;
  line-height: 1.35;
  letter-spacing: 0;
  text-transform: none;
  white-space: normal;
  color: #463b78;
}

#main.stats-index ul.statistics ul.index>li>dl>dt a {
  border: 0;
  color: #463b78;
}

#main.stats-index ul.statistics ul.index>li>dl>dt a:hover,
#main.stats-index ul.statistics ul.index>li>dl>dt a:focus {
  color: #b35488;
}

#main.stats-index ul.statistics ul.index>li>dl>dt .words,
#main.stats-index ul.statistics ul.index>li>dl>dt .fandom {
  margin: 0 0 0 4px;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 13px;
  color: #857ca6;
}

#main.stats-index ul.statistics ul.index>li>dl>dd {
  display: block;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
}

#main.stats-index ul.statistics dl.stats {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  border: 0;
  text-align: left;
  line-height: 1.5;
}

#main.stats-index ul.statistics dl.stats dt {
  display: block;
  float: none;
  width: auto;
  margin: 0 7px 7px 0;
  padding: 0;
  border: 0;
  background: none;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 9px;
  font-weight: 400;
  line-height: 1.5;
  letter-spacing: .17em;
  text-transform: uppercase;
  white-space: nowrap;
  color: #857ca6;
}

#main.stats-index ul.statistics dl.stats dd {
  display: block;
  float: none;
  width: auto;
  margin: 0 20px 7px 0;
  padding: 3px 11px 2px;
  border: 0;
  border-radius: 999px;
  background: #efe8fb;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: normal;
  font-size: 12px;
  line-height: 1.4;
  letter-spacing: .04em;
  text-transform: none;
  white-space: nowrap;
  color: #7a3d86;
}

#main>h2.heading:not(.landmark),
#main.works-index>h2.heading a.tag,
#main.bookmarks-index>h2.heading a.tag,
#main.works-search>h2.heading a.tag {
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
}

#main.works-index>h2.heading,
#main.bookmarks-index>h2.heading,
#main.works-search>h2.heading {
  margin-top: 6px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
}

#main>h2.heading:not(.landmark):after {
  content: "";
  display: block;
  width: 90px;
  height: 24px;
  margin: 6px auto 0;
  background-image: radial-gradient(1.32px at 1.32px,rgba(255,255,255,.9),rgba(255,252,236,.45) 45%,#0000),conic-gradient(from 154.83deg at 2.2px 0,#0000 1.5deg,#d6ac56 4.5deg 24.87deg,#fff4ce 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 244.83deg at 5.9px 2.2px,#0000 1.5deg,#805a26 4.5deg 24.87deg,#f0d384 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 334.83deg at 2.2px 5.9px,#0000 1.5deg,#f0d384 4.5deg 24.87deg,#a67a34 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 64.83deg at 0 2.2px,#0000 1.5deg,#fff4ce 4.5deg 24.87deg,#d6ac56 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 0deg at 2.2px 2.2px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(.87px at .87px,rgba(255,255,255,.9),rgba(255,252,236,.45) 45%,#0000),conic-gradient(from 154.78deg at 1.45px 0,#0000 1.5deg,#d6ac56 4.5deg 24.92deg,#fff4ce 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 244.78deg at 4.05px 1.45px,#0000 1.5deg,#805a26 4.5deg 24.92deg,#f0d384 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 334.78deg at 1.45px 4.05px,#0000 1.5deg,#f0d384 4.5deg 24.92deg,#a67a34 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 64.78deg at 0 1.45px,#0000 1.5deg,#fff4ce 4.5deg 24.92deg,#d6ac56 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 0deg at 1.45px 1.45px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(.87px at .87px,rgba(255,255,255,.9),rgba(255,252,236,.45) 45%,#0000),conic-gradient(from 154.78deg at 1.45px 0,#0000 1.5deg,#d6ac56 4.5deg 24.92deg,#fff4ce 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 244.78deg at 4.05px 1.45px,#0000 1.5deg,#805a26 4.5deg 24.92deg,#f0d384 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 334.78deg at 1.45px 4.05px,#0000 1.5deg,#f0d384 4.5deg 24.92deg,#a67a34 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 64.78deg at 0 1.45px,#0000 1.5deg,#fff4ce 4.5deg 24.92deg,#d6ac56 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 0deg at 1.45px 1.45px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg);
  background-size: 2.64px 2.64px,4.4px 5.9px,5.9px 4.4px,4.4px 5.9px,5.9px 4.4px,4.4px 4.4px,1.74px 1.74px,2.9px 4.05px,4.05px 2.9px,2.9px 4.05px,4.05px 2.9px,2.9px 2.9px,1.74px 1.74px,2.9px 4.05px,4.05px 2.9px,2.9px 4.05px,4.05px 2.9px,2.9px 2.9px;
  background-position: 42.91px 9.91px,42.8px 4.4px,46.7px 9.8px,42.8px 13.7px,37.4px 9.8px,42.8px 9.8px,13.62px 10.62px,13.55px 7px,15.95px 10.55px,13.55px 12.95px,10px 10.55px,13.55px 10.55px,73.62px 10.62px,73.55px 7px,75.95px 10.55px,73.55px 12.95px,70px 10.55px,73.55px 10.55px;
  background-repeat: no-repeat;
}

li.blurb {
  transition: box-shadow .7s ease;
}

li.blurb:hover {
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.62),0 24px 40px -22px rgba(70,59,120,.55),0 2px 6px rgba(70,59,120,.08);
}

li.blurb .header p.datetime:before {
  content: "\2726\00a0";
  font-style: normal;
  color: #c9b27a;
}

li.blurb .header h4.heading a:first-child,
li.blurb .header h4.heading a:first-child:visited {
  font-size: 26px;
}

#workskin .preface h2.title {
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  letter-spacing: 0;
  text-transform: none;
}

#workskin>div.preface:before {
  content: "";
  display: block;
  width: 120px;
  height: 60px;
  margin: 0 auto 8px;
  background-image: radial-gradient(.78px at .78px,rgba(255,255,255,.9),rgba(255,252,236,.45) 45%,#0000),conic-gradient(from 154.25deg at 1.3px 0,#0000 1.5deg,#d6ac56 4.5deg 25.45deg,#fff4ce 26.05deg 47deg,#0000 50deg),conic-gradient(from 244.25deg at 3.6px 1.3px,#0000 1.5deg,#805a26 4.5deg 25.45deg,#f0d384 26.05deg 47deg,#0000 50deg),conic-gradient(from 334.25deg at 1.3px 3.6px,#0000 1.5deg,#f0d384 4.5deg 25.45deg,#a67a34 26.05deg 47deg,#0000 50deg),conic-gradient(from 64.25deg at 0 1.3px,#0000 1.5deg,#fff4ce 4.5deg 25.45deg,#d6ac56 26.05deg 47deg,#0000 50deg),conic-gradient(from 0deg at 1.3px 1.3px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),conic-gradient(from 154.38deg at 1px 0,#0000 1.5deg,#d6ac56 4.5deg 25.32deg,#fff4ce 25.92deg 46.74deg,#0000 49.74deg),conic-gradient(from 244.38deg at 2.9px 1px,#0000 1.5deg,#805a26 4.5deg 25.32deg,#f0d384 25.92deg 46.74deg,#0000 49.74deg),conic-gradient(from 334.38deg at 1px 2.9px,#0000 1.5deg,#f0d384 4.5deg 25.32deg,#a67a34 25.92deg 46.74deg,#0000 49.74deg),conic-gradient(from 64.38deg at 0 1px,#0000 1.5deg,#fff4ce 4.5deg 25.32deg,#d6ac56 25.92deg 46.74deg,#0000 49.74deg),conic-gradient(from 0deg at 1px 1px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(#0000 43.8%,rgba(150,128,112,.07) 58%,rgba(150,128,112,.16) 67.2%,rgba(255,250,236,.35) 69.3%,#0000 70.7%),radial-gradient(rgba(255,252,242,.45),rgba(255,252,242,.15) 38.9%,#0000 70.7%),radial-gradient(#fffef8 31.8%,#0000 70.7%),radial-gradient(rgba(212,200,186,.55) 38.9%,#0000 70.7%),radial-gradient(rgba(255,252,242,.36),rgba(255,252,242,.12) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.92) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.32),rgba(255,252,242,.1) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.88) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.25),rgba(255,252,242,.08) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.82) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.34),rgba(255,252,242,.11) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.9) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.27),rgba(255,252,242,.09) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.84) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.25),rgba(255,252,242,.08) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.82) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.23),rgba(255,252,242,.07) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.8) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.2),rgba(255,252,242,.07) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.78) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.23),rgba(255,252,242,.07) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.8) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.23),rgba(255,252,242,.07) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.8) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.2),rgba(255,252,242,.07) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.78) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.23),rgba(255,252,242,.07) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.8) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.25),rgba(255,252,242,.08) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.82) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.18),rgba(255,252,242,.06) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.76) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.18),rgba(255,252,242,.06) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.76) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.23),rgba(255,252,242,.07) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.8) 31.8%,#0000 70.7%),radial-gradient(rgba(255,252,242,.16),rgba(255,252,242,.05) 38.9%,#0000 70.7%),radial-gradient(rgba(255,254,248,.74) 31.8%,#0000 70.7%),linear-gradient(276.7deg,#0000 32.8%,rgba(255,252,242,.35),#0000 67.2%),linear-gradient(277.9deg,#0000 34%,rgba(255,252,242,.24),#0000 66%),linear-gradient(278.9deg,#0000 33.9%,rgba(255,252,242,.13),#0000 66.1%),linear-gradient(304.8deg,#0000 41.1%,rgba(255,252,242,.35),#0000 58.9%),linear-gradient(300.8deg,#0000 40.3%,rgba(255,252,242,.24),#0000 59.7%),linear-gradient(297.6deg,#0000 39.2%,rgba(255,252,242,.13),#0000 60.8%),linear-gradient(330.5deg,#0000 41.4%,rgba(255,252,242,.29),#0000 58.6%),linear-gradient(322.4deg,#0000 41.2%,rgba(255,252,242,.13),#0000 58.8%),linear-gradient(359.2deg,#0000 16.9%,rgba(255,252,242,.29),#0000 83.1%),linear-gradient(350.2deg,#0000 31.1%,rgba(255,252,242,.13),#0000 68.9%),linear-gradient(25.3deg,#0000 38.7%,rgba(255,252,242,.29),#0000 61.3%),linear-gradient(16.8deg,#0000 33.2%,rgba(255,252,242,.13),#0000 66.8%),linear-gradient(64.7deg,#0000 35.1%,rgba(255,252,242,.29),#0000 64.9%),linear-gradient(58.7deg,#0000 32.8%,rgba(255,252,242,.13),#0000 67.2%),linear-gradient(295.3deg,#0000 35.8%,rgba(255,252,242,.29),#0000 64.2%),linear-gradient(298.9deg,#0000 32.1%,rgba(255,252,242,.13),#0000 67.9%),linear-gradient(339.9deg,#0000 38%,rgba(255,252,242,.29),#0000 62%),linear-gradient(352.1deg,#0000 26.4%,rgba(255,252,242,.13),#0000 73.6%),linear-gradient(7.4deg,#0000 30.1%,rgba(255,252,242,.35),#0000 69.9%),linear-gradient(15.3deg,#0000 34.3%,rgba(255,252,242,.24),#0000 65.7%),linear-gradient(24deg,#0000 35.8%,rgba(255,252,242,.13),#0000 64.2%),linear-gradient(33.7deg,#0000 42.1%,rgba(255,252,242,.35),#0000 57.9%),linear-gradient(42.4deg,#0000 41.7%,rgba(255,252,242,.24),#0000 58.3%),linear-gradient(51deg,#0000 40.5%,rgba(255,252,242,.13),#0000 59.5%),linear-gradient(59.3deg,#0000 40%,rgba(255,252,242,.35),#0000 60%),linear-gradient(65deg,#0000 38.2%,rgba(255,252,242,.24),#0000 61.8%),linear-gradient(70deg,#0000 35.9%,rgba(255,252,242,.13),#0000 64.1%),linear-gradient(274.3deg,#0000 20.4%,rgba(255,252,242,.24),#0000 79.6%),linear-gradient(276.3deg,#0000 20.1%,rgba(255,252,242,.1),#0000 79.9%),linear-gradient(311.5deg,#0000 35%,rgba(255,252,242,.24),#0000 65%),linear-gradient(313.3deg,#0000 32.9%,rgba(255,252,242,.1),#0000 67.1%),linear-gradient(350.3deg,#0000 26.5%,rgba(255,252,242,.24),#0000 73.5%),linear-gradient(351.7deg,#0000 22.9%,rgba(255,252,242,.1),#0000 77.1%),linear-gradient(37.3deg,#0000 34.3%,rgba(255,252,242,.24),#0000 65.7%),linear-gradient(37deg,#0000 32.2%,rgba(255,252,242,.1),#0000 67.8%),linear-gradient(78deg,#0000 27.7%,rgba(255,252,242,.24),#0000 72.3%),linear-gradient(76.4deg,#0000 26.3%,rgba(255,252,242,.1),#0000 73.7%),linear-gradient(300.4deg,#0000 33.9%,rgba(255,252,242,.24),#0000 66.1%),linear-gradient(298.5deg,#0000 31.1%,rgba(255,252,242,.1),#0000 68.9%),linear-gradient(338.6deg,#0000 32.7%,rgba(255,252,242,.24),#0000 67.3%),linear-gradient(336.8deg,#0000 30.6%,rgba(255,252,242,.1),#0000 69.4%),linear-gradient(21.3deg,#0000 30.8%,rgba(255,252,242,.24),#0000 69.2%),linear-gradient(21.1deg,#0000 27.9%,rgba(255,252,242,.1),#0000 72.1%),linear-gradient(64.5deg,#0000 33.1%,rgba(255,252,242,.24),#0000 66.9%),linear-gradient(65.9deg,#0000 30%,rgba(255,252,242,.1),#0000 70%),linear-gradient(293.2deg,#0000 34%,rgba(255,252,242,.09),#0000 66%),linear-gradient(.6deg,#0000 12.6%,rgba(255,252,242,.09),#0000 87.4%),linear-gradient(76.2deg,#0000 29.4%,rgba(255,252,242,.09),#0000 70.6%),linear-gradient(314deg,#0000 34.8%,rgba(255,252,242,.09),#0000 65.2%),linear-gradient(39.1deg,#0000 34.5%,rgba(255,252,242,.09),#0000 65.5%),linear-gradient(330.4deg,#0000 31.9%,rgba(255,252,242,.07),#0000 68.1%),linear-gradient(298.3deg,#0000 32.8%,rgba(255,252,242,.07),#0000 67.2%),linear-gradient(80.2deg,#0000 27.2%,rgba(255,252,242,.09),#0000 72.8%),linear-gradient(303.6deg,#0000 31.4%,rgba(255,252,242,.22),#0000 68.6%),linear-gradient(300.2deg,#0000 27.6%,rgba(255,252,242,.09),#0000 72.4%),linear-gradient(4.2deg,#0000 18.8%,rgba(255,252,242,.22),#0000 81.2%),linear-gradient(7.6deg,#0000 18.9%,rgba(255,252,242,.09),#0000 81.1%),linear-gradient(45.5deg,#0000 34.9%,rgba(255,252,242,.22),#0000 65.1%),linear-gradient(50deg,#0000 32.1%,rgba(255,252,242,.09),#0000 67.9%),linear-gradient(76.1deg,#0000 30.9%,rgba(255,252,242,.09),#0000 69.1%),linear-gradient(279.9deg,#0000 25.9%,rgba(255,252,242,.09),#0000 74.1%),linear-gradient(41.2deg,#0000 31.5%,rgba(255,252,242,.18),#0000 68.5%),linear-gradient(50.1deg,#0000 30.4%,rgba(255,252,242,.08),#0000 69.6%),linear-gradient(327.1deg,#0000 31.4%,rgba(255,252,242,.18),#0000 68.6%),linear-gradient(319.2deg,#0000 30.4%,rgba(255,252,242,.08),#0000 69.6%),linear-gradient(9.1deg,#0000 24.1%,rgba(255,252,242,.18),#0000 75.9%),linear-gradient(14.4deg,#0000 25.1%,rgba(255,252,242,.08),#0000 74.9%),linear-gradient(300.9deg,#0000 35.8%,rgba(255,252,242,.07),#0000 64.2%),linear-gradient(51.2deg,#0000 30.4%,rgba(255,252,242,.16),#0000 69.6%),linear-gradient(49.7deg,#0000 28.9%,rgba(255,252,242,.07),#0000 71.1%),linear-gradient(277.1deg,#0000 20.5%,rgba(255,252,242,.07),#0000 79.5%),linear-gradient(61deg,#0000 29.6%,rgba(255,252,242,.15),#0000 70.4%),linear-gradient(19.7deg,#0000 26.1%,rgba(255,252,242,.06),#0000 73.9%),linear-gradient(78.8deg,#0000 24.4%,rgba(255,252,242,.06),#0000 75.6%),linear-gradient(290deg,#0000 29.5%,rgba(255,252,242,.06),#0000 70.5%),linear-gradient(330.2deg,#0000 26.5%,rgba(255,252,242,.15),#0000 73.5%),linear-gradient(339.1deg,#0000 23.4%,rgba(255,252,242,.06),#0000 76.6%),linear-gradient(286.7deg,#0000 31%,rgba(255,252,242,.06),#0000 69%),linear-gradient(82.9deg,#0000 22.1%,rgba(255,252,242,.06),#0000 77.9%),linear-gradient(11.3deg,#0000 26.2%,rgba(255,252,242,.06),#0000 73.8%),linear-gradient(34.7deg,#0000 32.7%,rgba(255,252,242,.06),#0000 67.3%),linear-gradient(357.4deg,#0000 15%,rgba(255,252,242,.06),#0000 85%),linear-gradient(8.5deg,#0000 20.9%,rgba(255,252,242,.06),#0000 79.1%),radial-gradient(rgba(150,141,139,.9) 38.9%,#0000 70.7%),radial-gradient(rgba(140,131,129,.9) 38.9%,#0000 70.7%),radial-gradient(rgba(166,156,151,.9) 38.9%,#0000 70.7%),radial-gradient(rgba(170,160,154,.9) 38.9%,#0000 70.7%),radial-gradient(rgba(155,145,140,.91),rgba(155,145,140,.73) 21.2%,rgba(155,145,140,.43) 38.9%,rgba(155,145,140,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(163,154,147,.69),rgba(163,154,147,.55) 21.2%,rgba(163,154,147,.32) 38.9%,rgba(163,154,147,.1) 56.6%,#0000 70.7%),radial-gradient(rgba(149,141,142,.64),rgba(149,141,142,.51) 21.2%,rgba(149,141,142,.3) 38.9%,rgba(149,141,142,.1) 56.6%,#0000 70.7%),radial-gradient(rgba(166,156,149,.51),rgba(166,156,149,.4) 21.2%,rgba(166,156,149,.24) 38.9%,rgba(166,156,149,.08) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.65),rgba(162,152,146,.52) 21.2%,rgba(162,152,146,.31) 38.9%,rgba(162,152,146,.1) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(167,158,151,.74),rgba(167,158,151,.59) 21.2%,rgba(167,158,151,.35) 38.9%,rgba(167,158,151,.11) 56.6%,#0000 70.7%),radial-gradient(rgba(157,147,141,.78),rgba(157,147,141,.63) 21.2%,rgba(157,147,141,.37) 38.9%,rgba(157,147,141,.12) 56.6%,#0000 70.7%),radial-gradient(rgba(158,149,143,.92),rgba(158,149,143,.74) 21.2%,rgba(158,149,143,.43) 38.9%,rgba(158,149,143,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(155,145,140,.92),rgba(155,145,140,.74) 21.2%,rgba(155,145,140,.43) 38.9%,rgba(155,145,140,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(148,137,133,.92),rgba(148,137,133,.74) 21.2%,rgba(148,137,133,.43) 38.9%,rgba(148,137,133,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(175,166,158,.54),rgba(175,166,158,.43) 21.2%,rgba(175,166,158,.25) 38.9%,rgba(175,166,158,.08) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(163,153,146,.92),rgba(163,153,146,.74) 21.2%,rgba(163,153,146,.43) 38.9%,rgba(163,153,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(166,156,149,.92),rgba(166,156,149,.74) 21.2%,rgba(166,156,149,.43) 38.9%,rgba(166,156,149,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(155,145,140,.92),rgba(155,145,140,.74) 21.2%,rgba(155,145,140,.43) 38.9%,rgba(155,145,140,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(167,157,151,.92),rgba(167,157,151,.74) 21.2%,rgba(167,157,151,.43) 38.9%,rgba(167,157,151,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(173,164,156,.8),rgba(173,164,156,.64) 21.2%,rgba(173,164,156,.38) 38.9%,rgba(173,164,156,.12) 56.6%,#0000 70.7%),radial-gradient(rgba(149,141,142,.92),rgba(149,141,142,.74) 21.2%,rgba(149,141,142,.43) 38.9%,rgba(149,141,142,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(163,153,147,.92),rgba(163,153,147,.74) 21.2%,rgba(163,153,147,.43) 38.9%,rgba(163,153,147,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(175,166,157,.92),rgba(175,166,157,.74) 21.2%,rgba(175,166,157,.43) 38.9%,rgba(175,166,157,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(169,159,153,.92),rgba(169,159,153,.74) 21.2%,rgba(169,159,153,.43) 38.9%,rgba(169,159,153,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(167,157,151,.92),rgba(167,157,151,.74) 21.2%,rgba(167,157,151,.43) 38.9%,rgba(167,157,151,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(157,147,141,.92),rgba(157,147,141,.74) 21.2%,rgba(157,147,141,.43) 38.9%,rgba(157,147,141,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(163,153,147,.92),rgba(163,153,147,.74) 21.2%,rgba(163,153,147,.43) 38.9%,rgba(163,153,147,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(166,156,150,.92),rgba(166,156,150,.74) 21.2%,rgba(166,156,150,.43) 38.9%,rgba(166,156,150,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(155,145,140,.92),rgba(155,145,140,.74) 21.2%,rgba(155,145,140,.43) 38.9%,rgba(155,145,140,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(172,163,155,.92),rgba(172,163,155,.74) 21.2%,rgba(172,163,155,.43) 38.9%,rgba(172,163,155,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(150,142,142,.92),rgba(150,142,142,.74) 21.2%,rgba(150,142,142,.43) 38.9%,rgba(150,142,142,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(148,137,133,.92),rgba(148,137,133,.74) 21.2%,rgba(148,137,133,.43) 38.9%,rgba(148,137,133,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(166,156,149,.92),rgba(166,156,149,.74) 21.2%,rgba(166,156,149,.43) 38.9%,rgba(166,156,149,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(174,165,157,.51),rgba(174,165,157,.41) 21.2%,rgba(174,165,157,.24) 38.9%,rgba(174,165,157,.08) 56.6%,#0000 70.7%),radial-gradient(rgba(157,147,141,.92),rgba(157,147,141,.74) 21.2%,rgba(157,147,141,.43) 38.9%,rgba(157,147,141,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(148,137,133,.89),rgba(148,137,133,.71) 21.2%,rgba(148,137,133,.42) 38.9%,rgba(148,137,133,.13) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(155,145,140,.92),rgba(155,145,140,.74) 21.2%,rgba(155,145,140,.43) 38.9%,rgba(155,145,140,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(174,165,157,.78),rgba(174,165,157,.62) 21.2%,rgba(174,165,157,.37) 38.9%,rgba(174,165,157,.12) 56.6%,#0000 70.7%),radial-gradient(rgba(166,156,149,.92),rgba(166,156,149,.74) 21.2%,rgba(166,156,149,.43) 38.9%,rgba(166,156,149,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(158,149,143,.62),rgba(158,149,143,.49) 21.2%,rgba(158,149,143,.29) 38.9%,rgba(158,149,143,.09) 56.6%,#0000 70.7%),radial-gradient(rgba(151,143,143,.92),rgba(151,143,143,.74) 21.2%,rgba(151,143,143,.43) 38.9%,rgba(151,143,143,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(167,157,151,.92),rgba(167,157,151,.74) 21.2%,rgba(167,157,151,.43) 38.9%,rgba(167,157,151,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(163,154,147,.92),rgba(163,154,147,.74) 21.2%,rgba(163,154,147,.43) 38.9%,rgba(163,154,147,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(158,149,144,.92),rgba(158,149,144,.74) 21.2%,rgba(158,149,144,.43) 38.9%,rgba(158,149,144,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(157,147,141,.92),rgba(157,147,141,.74) 21.2%,rgba(157,147,141,.43) 38.9%,rgba(157,147,141,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(167,157,151,.92),rgba(167,157,151,.74) 21.2%,rgba(167,157,151,.43) 38.9%,rgba(167,157,151,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(158,148,143,.92),rgba(158,148,143,.74) 21.2%,rgba(158,148,143,.43) 38.9%,rgba(158,148,143,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(159,149,143,.92),rgba(159,149,143,.74) 21.2%,rgba(159,149,143,.43) 38.9%,rgba(159,149,143,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(158,148,143,.92),rgba(158,148,143,.74) 21.2%,rgba(158,148,143,.43) 38.9%,rgba(158,148,143,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(167,157,151,.92),rgba(167,157,151,.74) 21.2%,rgba(167,157,151,.43) 38.9%,rgba(167,157,151,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.78),rgba(162,152,146,.62) 21.2%,rgba(162,152,146,.37) 38.9%,rgba(162,152,146,.12) 56.6%,#0000 70.7%),radial-gradient(rgba(149,141,142,.92),rgba(149,141,142,.74) 21.2%,rgba(149,141,142,.43) 38.9%,rgba(149,141,142,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(155,145,140,.92),rgba(155,145,140,.74) 21.2%,rgba(155,145,140,.43) 38.9%,rgba(155,145,140,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(175,166,157,.32),rgba(175,166,157,.26) 21.2%,rgba(175,166,157,.15) 38.9%,rgba(175,166,157,.05) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,153,148,.92),rgba(162,153,148,.74) 21.2%,rgba(162,153,148,.43) 38.9%,rgba(162,153,148,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(164,154,148,.52),rgba(164,154,148,.42) 21.2%,rgba(164,154,148,.25) 38.9%,rgba(164,154,148,.08) 56.6%,#0000 70.7%),radial-gradient(rgba(155,145,140,.92),rgba(155,145,140,.74) 21.2%,rgba(155,145,140,.43) 38.9%,rgba(155,145,140,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(152,143,143,.92),rgba(152,143,143,.74) 21.2%,rgba(152,143,143,.43) 38.9%,rgba(152,143,143,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(148,137,133,.45),rgba(148,137,133,.36) 21.2%,rgba(148,137,133,.21) 38.9%,rgba(148,137,133,.07) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.44),rgba(162,152,146,.35) 21.2%,rgba(162,152,146,.21) 38.9%,rgba(162,152,146,.07) 56.6%,#0000 70.7%),radial-gradient(rgba(166,156,149,.92),rgba(166,156,149,.74) 21.2%,rgba(166,156,149,.43) 38.9%,rgba(166,156,149,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(155,145,140,.88),rgba(155,145,140,.71) 21.2%,rgba(155,145,140,.41) 38.9%,rgba(155,145,140,.13) 56.6%,#0000 70.7%),radial-gradient(rgba(157,147,141,.92),rgba(157,147,141,.74) 21.2%,rgba(157,147,141,.43) 38.9%,rgba(157,147,141,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(166,156,149,.92),rgba(166,156,149,.74) 21.2%,rgba(166,156,149,.43) 38.9%,rgba(166,156,149,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(175,166,157,.91),rgba(175,166,157,.73) 21.2%,rgba(175,166,157,.43) 38.9%,rgba(175,166,157,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(168,158,151,.57),rgba(168,158,151,.45) 21.2%,rgba(168,158,151,.27) 38.9%,rgba(168,158,151,.09) 56.6%,#0000 70.7%),radial-gradient(rgba(160,150,145,.22),rgba(160,150,145,.17) 21.2%,rgba(160,150,145,.1) 38.9%,rgba(160,150,145,.03) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.84),rgba(162,152,146,.67) 21.2%,rgba(162,152,146,.4) 38.9%,rgba(162,152,146,.13) 56.6%,#0000 70.7%),radial-gradient(rgba(155,145,140,.92),rgba(155,145,140,.74) 21.2%,rgba(155,145,140,.43) 38.9%,rgba(155,145,140,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(163,153,146,.92),rgba(163,153,146,.74) 21.2%,rgba(163,153,146,.43) 38.9%,rgba(163,153,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(167,158,151,.92),rgba(167,158,151,.74) 21.2%,rgba(167,158,151,.43) 38.9%,rgba(167,158,151,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(167,157,151,.92),rgba(167,157,151,.74) 21.2%,rgba(167,157,151,.43) 38.9%,rgba(167,157,151,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(175,166,157,.92),rgba(175,166,157,.74) 21.2%,rgba(175,166,157,.43) 38.9%,rgba(175,166,157,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.82),rgba(162,152,146,.66) 21.2%,rgba(162,152,146,.39) 38.9%,rgba(162,152,146,.12) 56.6%,#0000 70.7%),radial-gradient(rgba(149,141,142,.92),rgba(149,141,142,.74) 21.2%,rgba(149,141,142,.43) 38.9%,rgba(149,141,142,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(149,141,142,.92),rgba(149,141,142,.74) 21.2%,rgba(149,141,142,.43) 38.9%,rgba(149,141,142,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.92),rgba(162,152,146,.74) 21.2%,rgba(162,152,146,.43) 38.9%,rgba(162,152,146,.14) 56.6%,#0000 70.7%),radial-gradient(rgba(162,152,146,.62),rgba(162,152,146,.5) 21.2%,rgba(162,152,146,.29) 38.9%,rgba(162,152,146,.09) 56.6%,#0000 70.7%),radial-gradient(rgba(253,248,236,.55) 10.6%,rgba(253,248,236,.25) 42.4%,#0000 70.7%),radial-gradient(rgba(252,246,233,.4) 10.6%,rgba(252,246,233,.18) 42.4%,#0000 70.7%),radial-gradient(rgba(240,231,216,.35) 10.6%,rgba(240,231,216,.16) 42.4%,#0000 70.7%),radial-gradient(rgba(236,227,212,.4) 10.6%,rgba(236,227,212,.18) 42.4%,#0000 70.7%),radial-gradient(rgba(236,227,212,.4) 10.6%,rgba(236,227,212,.18) 42.4%,#0000 70.7%),radial-gradient(rgba(236,227,212,.4) 10.6%,rgba(236,227,212,.18) 42.4%,#0000 70.7%),radial-gradient(rgba(252,246,234,.35) 10.6%,rgba(252,246,234,.16) 42.4%,#0000 70.7%),radial-gradient(rgba(244,236,220,.3) 10.6%,rgba(244,236,220,.14) 42.4%,#0000 70.7%),radial-gradient(rgba(244,236,220,.3) 10.6%,rgba(244,236,220,.14) 42.4%,#0000 70.7%),radial-gradient(rgba(244,236,220,.3) 10.6%,rgba(244,236,220,.14) 42.4%,#0000 70.7%),radial-gradient(#faf3e3,#f7efde 38.9%,#efe4cc 66.5%,#e9dcc1 70%,#0000 70.7%),radial-gradient(42px 28px at 42px,rgba(255,243,214,.55),rgba(255,243,214,.22) 40%,rgba(255,243,214,.066) 70%,#0000);
  background-size: 1.56px 1.56px,2.6px 3.6px,3.6px 2.6px,2.6px 3.6px,3.6px 2.6px,2.6px 2.6px,2px 2.9px,2.9px 2px,2px 2.9px,2.9px 2px,2px 2px,46px 46px,2.1px 1.8px,.8px .7px,1.5px 1.3px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 1.8px,.8px .7px,2.1px 6.8px,2.6px 7.9px,2.9px 8.2px,3.7px 4.6px,3.9px 5.2px,4px 5.7px,5.7px 4.1px,5.9px 5.1px,5.6px 1.6px,5.7px 2.6px,4.6px 3.1px,4.5px 2.8px,2.5px 3.2px,2.7px 3px,2.6px 3.5px,2.6px 3px,5px 3px,4.4px 2.3px,4.7px 1.9px,4.6px 2.6px,4.5px 3.2px,5.3px 4.1px,5.1px 4.9px,4.8px 5.3px,3.3px 4.3px,3.3px 4.8px,3.2px 5.1px,1.6px 2.6px,2px 2.6px,2.5px 2.6px,2.8px 2.8px,2.9px 1.9px,2.9px 2.1px,2.6px 2.4px,2.8px 2.6px,1.9px 2.7px,2.2px 2.8px,2.4px 2.7px,2.5px 2.8px,2.9px 2.2px,2.9px 2.5px,2.5px 2.1px,2.5px 2.3px,2.3px 2.7px,2.4px 2.8px,2.9px 3.9px,2.7px 1.8px,2.4px 3.7px,3.1px 3.1px,3.2px 3px,2.9px 2.6px,2.7px 3.2px,2.3px 4px,2.1px 2.2px,2.2px 2.2px,2.1px 1.6px,2px 1.9px,2.5px 2.6px,2.6px 2.7px,2.6px 4.2px,2.2px 3.5px,2.1px 2.1px,2.4px 2.4px,2.2px 2.1px,2.4px 2.4px,2.3px 1.8px,2.5px 2.1px,3.2px 3.8px,2px 2px,2.3px 2.2px,2px 2.5px,1.9px 2px,2.3px 2.2px,2.1px 2.7px,2.4px 2.9px,1.6px 1.7px,1.8px 2px,2.6px 3.7px,2px 3px,3.2px 2.2px,2.9px 2.7px,2.2px 1.8px,2.3px 2px,1.3px .8px,.7px 1.9px,.9px .6px,.5px .4px,20px 20px,20px 20px,20px 20px,20px 20px,20px 15px,11px 11px,11px 8px,8px 11px,5.8px 8px,8px 8px,15px 15px,5.8px 5.8px,8px 5.8px,8px 11px,8px 8px,5.8px 5.8px,8px 11px,4.2px 5.8px,5.8px 4.2px,5.8px 8px,5.8px 4.2px,8px 11px,5.8px 5.8px,5.8px 5.8px,4.2px 3px,4.2px 5.8px,3px 4.2px,4.2px 5.8px,4.2px 5.8px,4.2px 5.8px,4.2px 4.2px,3px 4.2px,8px 5.8px,4.2px 4.2px,4.2px 5.8px,5.8px 4.2px,4.2px 3px,3px 4.2px,5.8px 4.2px,3px 4.2px,3px 4.2px,5.8px 5.8px,5.8px 4.2px,4.2px 3px,4.2px 5.8px,3px 4.2px,3px 4.2px,3px 4.2px,4.2px 3px,3px 3px,5.8px 4.2px,3px 3px,3px 4.2px,3px 3px,3px 3px,3px 3px,4.2px 4.2px,4.2px 3px,3px 3px,3px 3px,3px 4.2px,3px 4.2px,3px 3px,3px 3px,3px 4.2px,3px 4.2px,3px 3px,3px 3px,3px 3px,3px 4.2px,4.2px 3px,3px 3px,3px 4.2px,3px 3px,3px 3px,3px 3px,3px 3px,4.2px 3px,3px 3px,3px 3px,3px 3px,3px 3px,3px 3px,3px 3px,3px 3px,3px 4.2px,3px 3px,3px 4.2px,3px 3px,19.4px 6.2px,7.6px 6.3px,8.7px 2.4px,1.4px 2.7px,1.4px 2.7px,1.4px 2.7px,6.3px 6.1px,2.2px 2.4px,2.2px 2.4px,2.2px 2.4px,46px 46px,84px 56px;
  background-position: 22.77px 34.77px,22.7px 31.6px,24.8px 34.7px,22.7px 36.8px,19.6px 34.7px,22.7px 34.7px,96px 17.6px,97.5px 20px,96px 21.5px,93.6px 20px,96px 20px,37px 7px,55.7px 44.9px,56.3px 45.4px,56px 45.1px,51.2px 25.3px,51.8px 25.8px,44.9px 25.8px,45.6px 26.4px,43.5px 19.8px,44.1px 20.4px,75.1px 22.7px,75.7px 23.3px,57.8px 7px,58.4px 7.6px,74.3px 41.2px,74.9px 41.8px,75.4px 41.8px,76px 42.3px,78.8px 32.6px,79.5px 33.2px,36.7px 25.7px,37.4px 26.3px,67.3px 8.8px,68px 9.4px,40.2px 38.7px,40.9px 39.2px,65px 22.6px,65.7px 23.2px,71.4px 29.3px,72px 29.8px,62.5px 23.3px,63.1px 23.9px,65.8px 28px,66.4px 28.5px,75.7px 29.9px,76.4px 30.5px,63px 28.4px,63.7px 28.9px,56px 39.2px,56.7px 31.8px,57.7px 24.2px,56.1px 41.7px,58.5px 37.4px,61px 32.8px,56.3px 42.4px,60.9px 38.7px,56.5px 45px,61.6px 44px,56.3px 45.1px,60.1px 46.7px,56.1px 45.3px,57.1px 47.6px,54.8px 45.3px,53.7px 47.9px,52.1px 45.1px,48.4px 46.5px,52.3px 44.5px,48.3px 43.4px,44.7px 41.8px,51.9px 42.2px,47.9px 38.6px,44.4px 34.5px,54.1px 41.9px,52.2px 38px,50.6px 33.9px,51.5px 23.8px,51.5px 21.6px,51.6px 24.1px,52.8px 22.5px,51.9px 25px,54.2px 24.6px,51.7px 25.5px,53.1px 26.6px,51.5px 25.9px,51.8px 27.9px,50.5px 25.7px,49.5px 27.4px,49.7px 25.5px,47.6px 26.2px,50.1px 24.8px,48.4px 24.1px,50.6px 23.9px,49.7px 22px,45.2px 23.3px,45.8px 25.9px,45.1px 26.4px,43.6px 26.1px,43.4px 24.5px,44px 18.9px,42.6px 20.2px,74.7px 20px,75.5px 22px,76.1px 20.8px,75.9px 22.9px,77.4px 22.9px,75.5px 23px,76.8px 24.4px,75.3px 23.3px,74.8px 23.3px,58.3px 7.3px,59.1px 8.2px,57.2px 7.3px,55.9px 8px,58.6px 7.2px,60.2px 7.4px,74.5px 38.8px,74px 40.7px,73.1px 39.6px,74.2px 41.8px,75.2px 41.2px,78px 32.2px,78.6px 31.2px,79px 31.1px,37.3px 25.6px,38px 25.1px,36.9px 23.3px,36.9px 26.4px,65.5px 8.4px,40.7px 38.8px,74.8px 29.9px,74.8px 29.7px,57px 11.6px,38.3px 31.1px,70.9px 11.1px,46.8px 47.3px,43.5px 7.5px,36px 18px,62.5px 17.5px,54.5px 9.5px,42.5px 30px,40.5px 13px,53.5px 23px,73.5px 28.5px,69.6px 32.5px,38px 19px,46px 7.5px,76.1px 20.1px,58.5px 8.1px,38.5px 24px,47px 24.5px,44.6px 11.1px,63.5px 13px,44.4px 36.6px,52.1px 23.9px,52.6px 34.5px,55.6px 8.9px,65.5px 22.5px,47.1px 9.6px,40.1px 16.1px,63.4px 9px,58.4px 26.1px,43.5px 33.9px,75.9px 27.1px,38.4px 23.1px,48.9px 30.6px,42.9px 13.4px,70px 31.4px,53.5px 17.6px,66.9px 13.9px,71.4px 22.1px,40.1px 30.4px,77.4px 23.5px,60px 22.4px,50.1px 8.9px,75.5px 34.4px,76.5px 19.4px,49.6px 33.6px,50.6px 18.9px,53.9px 9.5px,61.9px 16.1px,70px 35.9px,69px 29.4px,49px 28.9px,53.9px 39px,40px 19.5px,44.1px 25.4px,58px 20px,77.5px 29.9px,52px 24.5px,42.5px 15.5px,44.5px 36px,70.4px 33.4px,73.9px 27px,55.5px 24px,47px 10.5px,67px 27.4px,57px 14.4px,65.5px 9px,51.5px 38px,67.5px 21.4px,42.5px 31.9px,49.5px 18.5px,73px 25.5px,79px 22.5px,38px 23.4px,62.9px 19.5px,46px 39px,76.5px 32.4px,63px 15.5px,59px 9.5px,49.5px 9.5px,79.5px 26px,46.9px 25px,38.5px 22px,56px 13.5px,51.5px 33.5px,57px 26px,60px 25px,62px 9px,44.5px 12.5px,66.5px 24.9px,70px 23.5px,55.5px 35.9px,46px 11px,50.3px 43.8px,68.1px 39.8px,62.6px 9.1px,79.2px 38.7px,80px 36.4px,80.9px 34.1px,60.7px 32.8px,73.7px 12.4px,75.3px 14.2px,76.9px 16.1px,37px 7px,18px 2px;
  background-repeat: no-repeat;
}

#chapters .userstuff blockquote {
  position: relative;
  margin: 2em .4em;
  padding: 1.3em 1.6em 1.2em 3.6em;
  border: 0;
  border-radius: 16px;
  background: linear-gradient(#f1ecfb,#ebe4f8);
  box-shadow: inset 0 0 0 1px rgba(159,153,194,.35);
  font-style: italic;
  color: #4a4170;
}

#chapters .userstuff blockquote:before {
  content: "\263E";
  position: absolute;
  top: .55em;
  left: .7em;
  font-style: normal;
  font-size: 30px;
  line-height: 1;
  color: #c9b27a;
}

#kudos p.kudos:after {
  content: "";
  position: absolute;
  top: 17px;
  left: 50%;
  width: 90px;
  height: 24px;
  margin-left: -45px;
  background-image: radial-gradient(1.32px at 1.32px,rgba(255,255,255,.9),rgba(255,252,236,.45) 45%,#0000),conic-gradient(from 154.83deg at 2.2px 0,#0000 1.5deg,#d6ac56 4.5deg 24.87deg,#fff4ce 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 244.83deg at 5.9px 2.2px,#0000 1.5deg,#805a26 4.5deg 24.87deg,#f0d384 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 334.83deg at 2.2px 5.9px,#0000 1.5deg,#f0d384 4.5deg 24.87deg,#a67a34 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 64.83deg at 0 2.2px,#0000 1.5deg,#fff4ce 4.5deg 24.87deg,#d6ac56 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 0deg at 2.2px 2.2px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(.87px at .87px,rgba(255,255,255,.9),rgba(255,252,236,.45) 45%,#0000),conic-gradient(from 154.78deg at 1.45px 0,#0000 1.5deg,#d6ac56 4.5deg 24.92deg,#fff4ce 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 244.78deg at 4.05px 1.45px,#0000 1.5deg,#805a26 4.5deg 24.92deg,#f0d384 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 334.78deg at 1.45px 4.05px,#0000 1.5deg,#f0d384 4.5deg 24.92deg,#a67a34 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 64.78deg at 0 1.45px,#0000 1.5deg,#fff4ce 4.5deg 24.92deg,#d6ac56 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 0deg at 1.45px 1.45px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(.87px at .87px,rgba(255,255,255,.9),rgba(255,252,236,.45) 45%,#0000),conic-gradient(from 154.78deg at 1.45px 0,#0000 1.5deg,#d6ac56 4.5deg 24.92deg,#fff4ce 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 244.78deg at 4.05px 1.45px,#0000 1.5deg,#805a26 4.5deg 24.92deg,#f0d384 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 334.78deg at 1.45px 4.05px,#0000 1.5deg,#f0d384 4.5deg 24.92deg,#a67a34 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 64.78deg at 0 1.45px,#0000 1.5deg,#fff4ce 4.5deg 24.92deg,#d6ac56 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 0deg at 1.45px 1.45px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg);
  background-size: 2.64px 2.64px,4.4px 5.9px,5.9px 4.4px,4.4px 5.9px,5.9px 4.4px,4.4px 4.4px,1.74px 1.74px,2.9px 4.05px,4.05px 2.9px,2.9px 4.05px,4.05px 2.9px,2.9px 2.9px,1.74px 1.74px,2.9px 4.05px,4.05px 2.9px,2.9px 4.05px,4.05px 2.9px,2.9px 2.9px;
  background-position: 42.91px 9.91px,42.8px 4.4px,46.7px 9.8px,42.8px 13.7px,37.4px 9.8px,42.8px 9.8px,13.62px 10.62px,13.55px 7px,15.95px 10.55px,13.55px 12.95px,10px 10.55px,13.55px 10.55px,73.62px 10.62px,73.55px 7px,75.95px 10.55px,73.55px 12.95px,70px 10.55px,73.55px 10.55px;
  background-repeat: no-repeat;
}

#comments_placeholder h3.heading {
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  letter-spacing: 0;
  text-transform: none;
}

form.filters legend {
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  letter-spacing: 0;
  text-transform: none;
}

#footer {
  position: relative;
  z-index: 1;
  margin-top: 70px;
  padding: 150px 4% 48px;
  border: 0;
  text-align: center;
  color: #f3eefe;
  background-color: #4a4691;
  background-image: linear-gradient(#f7e9f1,#f7e9f1 10px,#0000 40px),radial-gradient(170px 5.5px at 140px 166px,rgba(255,226,238,.1),rgba(255,226,238,.05) 45%,#0000),radial-gradient(110px 3.6px at 360px 150px,rgba(255,226,238,.085),rgba(255,226,238,.043) 45%,#0000),radial-gradient(190px 6.5px at 430px 182px,rgba(255,226,238,.07),rgba(255,226,238,.035) 45%,#0000),radial-gradient(120px 3px at 90px 151px,rgba(255,226,238,.07),rgba(255,226,238,.035) 45%,#0000),radial-gradient(1.5px at 40px 400px,rgba(255,255,255,.95),rgba(255,255,255,.57) 32%,#0000),radial-gradient(1.2px at 120px 372px,rgba(236,240,255,.8),rgba(236,240,255,.48) 32%,#0000),radial-gradient(1.4px at 22px 343px,rgba(255,246,226,.85),rgba(255,246,226,.51) 32%,#0000),radial-gradient(1px at 150px 391px,rgba(255,255,255,.7),rgba(255,255,255,.42) 32%,#0000),radial-gradient(1.1px at 80px 328px,rgba(232,238,255,.7),rgba(232,238,255,.42) 32%,#0000),radial-gradient(1.7px at 200px 356px,rgba(255,250,236,.9),rgba(255,250,236,.54) 32%,#0000),radial-gradient(.9px at 60px 380px,#fff9,rgba(255,255,255,.36) 32%,#0000),radial-gradient(1px at 240px 337px,rgba(255,244,230,.65),rgba(255,244,230,.39) 32%,#0000),radial-gradient(1px at 90px 302px,rgba(255,255,255,.55),rgba(255,255,255,.33) 32%,#0000),radial-gradient(1.1px at 30px 276px,rgba(240,242,255,.5),rgba(240,242,255,.3) 32%,#0000),radial-gradient(.9px at 160px 285px,rgba(255,248,236,.45),rgba(255,248,236,.27) 32%,#0000),radial-gradient(1px at 70px 256px,rgba(255,255,255,.42),rgba(255,255,255,.252) 32%,#0000),radial-gradient(1.2px at 200px 312px,rgba(236,240,255,.55),rgba(236,240,255,.33) 32%,#0000),radial-gradient(.9px at 100px 217px,rgba(255,255,255,.32),rgba(255,255,255,.192) 32%,#0000),radial-gradient(.9px at 40px 197px,rgba(255,246,236,.28),rgba(255,246,236,.168) 32%,#0000),radial-gradient(1px at 210px 230px,rgba(255,255,255,.34),rgba(255,255,255,.204) 32%,#0000),radial-gradient(6.08px at 250px 388px,#fffcf0,rgba(255,252,240,.85) 12%,rgba(255,252,240,.22) 30%,#0000),radial-gradient(5.76px at 90px 354px,rgba(236,242,255,.95),rgba(236,242,255,.807) 12%,rgba(236,242,255,.209) 30%,#0000),linear-gradient(104deg,#0000 30%,rgba(236,230,255,.06) 40%,rgba(244,238,255,.12) 49%,rgba(236,230,255,.06) 58%,#0000 70%),linear-gradient(#efd2e2,#e2bdd6 63px,#ad97cb 148px,#7470b2 253px,#44478f 340px,#2b2c69 430px);
  background-size: 100% 40px,523px 190px,523px 190px,607px 200px,467px 195px,157px 408px,173px 380px,191px 351px,211px 399px,229px 336px,251px 364px,269px 388px,283px 345px,167px 310px,197px 284px,223px 293px,241px 264px,263px 320px,181px 225px,233px 205px,307px 238px,331px 398px,419px 364px,auto,auto;
  background-position: 0 0;
  background-repeat: no-repeat,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,repeat-x,no-repeat,no-repeat;
}

#footer:before {
  content: "Bonne nuit";
  display: block;
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-size: 52px;
  line-height: 1.1;
  color: #fffaff;
  font-style: normal;
  letter-spacing: 0;
  text-transform: none;
}

#footer ul.navigation:before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  z-index: -1;
  height: 170px;
  font-size: 16px;
  background-image: linear-gradient(#f7e9f1,#f7e9f1 14px,rgba(247,233,241,.72) 28px,rgba(247,233,241,.32) 42px,#0000 56px),radial-gradient(76px 9px,rgba(244,239,250,.374),rgba(244,239,250,.299) 35%,rgba(244,239,250,.112) 70%,#0000),radial-gradient(90.4px 13px,rgba(244,239,250,.343),rgba(244,239,250,.274) 35%,rgba(244,239,250,.103) 70%,#0000),radial-gradient(87.4px 9.4px,rgba(244,239,250,.305),rgba(244,239,250,.244) 35%,rgba(244,239,250,.091) 70%,#0000),radial-gradient(86.8px 10.7px,rgba(244,239,250,.489),rgba(244,239,250,.391) 35%,rgba(244,239,250,.147) 70%,#0000),radial-gradient(22px 13px,#fff5,#0000),radial-gradient(14px 9px,#fff4,#0000),radial-gradient(10px 6px,#fff6,#0000),radial-gradient(8.5px 5px,#fff5,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(6.6px 3.8px,#fff5,#0000),radial-gradient(4.7px 2.7px,#fff3,#0000),radial-gradient(9.5px 3.3px,rgba(206,195,230,.21),#0000),radial-gradient(7.9px 2.8px,rgba(206,195,230,.25),#0000),radial-gradient(8.7px 3px,rgba(206,195,230,.18),#0000),radial-gradient(29px 14px,rgba(206,195,230,.36),#0000),radial-gradient(27px,#ebe6f6 81%,#0000),radial-gradient(30px 29px,#ebe6f6 82%,#0000),radial-gradient(12px,#ebe6f6 80%,#0000),radial-gradient(10px,#ebe6f6 76%,#0000),radial-gradient(11px,#ebe6f6 78%,#0000),radial-gradient(22px 21px,#ebe6f6 75%,#0000),radial-gradient(8px,#ebe6f6 69%,#0000),radial-gradient(8px,#ebe6f6 69%,#0000),radial-gradient(5px,#ebe6f6 56%,#0000),radial-gradient(6px,#ebe6f6 32%,#0000),radial-gradient(12px 7px,#fff5,#0000),radial-gradient(5.5px 3.2px,#fff4,#0000),radial-gradient(4.7px 2.7px,#fff5,#0000),radial-gradient(15px,#ede8f6 51%,#0000),radial-gradient(6px,#ede8f6 45%,#0000),radial-gradient(21px 20px,#ede8f6 63%,#0000),radial-gradient(5px,#ede8f6 39%,#0000),radial-gradient(6px,#ede8f6 48%,#0000),radial-gradient(17px 15px,#ede8f6 52%,#0000),radial-gradient(34px 21px,#fff5,#0000),radial-gradient(27px 11px,#fff3,#0000),radial-gradient(27px 13px,#fff3,#0000),radial-gradient(17px 10px,#fff4,#0000),radial-gradient(16px 9px,#fff5,#0000),radial-gradient(13px 7px,#fff4,#0000),radial-gradient(15px 9px,#fff3,#0000),radial-gradient(13px 7px,#fff3,#0000),radial-gradient(16px 5px,rgba(210,200,232,.22),#0000),radial-gradient(15px 5px,rgba(210,200,232,.18),#0000),radial-gradient(11.7px 4.1px,rgba(210,200,232,.26),#0000),radial-gradient(89px 21px,rgba(210,200,232,.36),#0000),radial-gradient(52px 48px,#eee9f7 91%,#0000),radial-gradient(20px,#eee9f7 90%,#0000),radial-gradient(19px,#eee9f7 89%,#0000),radial-gradient(19px,#eee9f7 90%,#0000),radial-gradient(15px,#eee9f7 86%,#0000),radial-gradient(15px,#eee9f7 76%,#0000),radial-gradient(10px,#eee9f7 81%,#0000),radial-gradient(17px,#eee9f7 88%,#0000),radial-gradient(33px 26px,#eee9f7 83%,#0000),radial-gradient(15px,#eee9f7 87%,#0000),radial-gradient(12px,#eee9f7 84%,#0000),radial-gradient(20px 14px,#eee9f7 68%,#0000),radial-gradient(9px,#eee9f7 69%,#0000),radial-gradient(32px 20px,#fff6,#0000),radial-gradient(21px 13px,#fff4,#0000),radial-gradient(24px 10px,#fff4,#0000),radial-gradient(17px 10px,#fff6,#0000),radial-gradient(15px 8px,#fff6,#0000),radial-gradient(13px 8px,#fff5,#0000),radial-gradient(10px 6px,#fff4,#0000),radial-gradient(10px 6px,#fff3,#0000),radial-gradient(15px 5px,rgba(208,198,231,.2),#0000),radial-gradient(13.5px 4.7px,rgba(208,198,231,.26),#0000),radial-gradient(12.1px 4.2px,rgba(208,198,231,.19),#0000),radial-gradient(31px 20px,rgba(208,198,231,.18),#0000),radial-gradient(62px 22px,rgba(208,198,231,.36),#0000),radial-gradient(45px 42px,#eee9f7 84%,#0000),radial-gradient(15px,#eee9f7 77%,#0000),radial-gradient(17px,#eee9f7 82%,#0000),radial-gradient(19px,#eee9f7 84%,#0000),radial-gradient(17px,#eee9f7 71%,#0000),radial-gradient(13px,#eee9f7 55%,#0000),radial-gradient(15px,#eee9f7 80%,#0000),radial-gradient(29px 27px,#eee9f7 75%,#0000),radial-gradient(12px,#eee9f7 74%,#0000),radial-gradient(11px,#eee9f7 71%,#0000),radial-gradient(6px,#eee9f7 20%,#0000),radial-gradient(29px 21px,#eee9f7 68%,#0000),radial-gradient(12px,#eee9f7 65%,#0000),radial-gradient(42px 18px,#fff3,#0000),radial-gradient(30px 11px,#fff2,#0000),radial-gradient(16px 9px,#fff2,#0000),radial-gradient(11px 7px,#fff3,#0000),radial-gradient(12px 7px,#fff3,#0000),radial-gradient(76px 19px,rgba(206,197,231,.36),#0000),radial-gradient(52px 35px,#eae5f6 65%,#0000),radial-gradient(13px,#eae5f6 58%,#0000),radial-gradient(13px,#eae5f6 57%,#0000),radial-gradient(19px,#eae5f6 71%,#0000),radial-gradient(13px,#eae5f6 58%,#0000),radial-gradient(36px 21px,#eae5f6 42%,#0000),radial-gradient(29px 19px,#eae5f6 35%,#0000),radial-gradient(34.8px 3.2px,rgba(234,229,246,.58),rgba(234,229,246,.46) 35%,rgba(234,229,246,.17) 70%,#0000),radial-gradient(5.6px 3.2px,#fff4,#0000),radial-gradient(6px,#eee9f7 44%,#0000),radial-gradient(16px,#eee9f7 54%,#0000),radial-gradient(6px,#eee9f7 50%,#0000),radial-gradient(3.6px,#eee9f7 20%,#0000),radial-gradient(3.6px,#eee9f7 20%,#0000),radial-gradient(4.1px,#eee9f7 21%,#0000),radial-gradient(4.3px,#eee9f7 20%,#0000),radial-gradient(10px 6px,#fff6,#0000),radial-gradient(12px 6px,#ece7f6 20%,#0000),radial-gradient(3.9px,#ece7f6 20%,#0000),radial-gradient(26px 16px,#fff6,#0000),radial-gradient(17px 11px,#fff4,#0000),radial-gradient(16px 10px,#fff4,#0000),radial-gradient(12px 7px,#fff5,#0000),radial-gradient(13px 7px,#fff4,#0000),radial-gradient(13px 8px,#fff6,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(11.4px 4px,rgba(208,196,229,.18),#0000),radial-gradient(11.7px 4.1px,rgba(208,196,229,.22),#0000),radial-gradient(12.5px 4.4px,rgba(208,196,229,.19),#0000),radial-gradient(25px 16px,rgba(208,196,229,.18),#0000),radial-gradient(51px 19px,rgba(208,196,229,.36),#0000),radial-gradient(38px 35px,#efe7f5 84%,#0000),radial-gradient(16px,#efe7f5 81%,#0000),radial-gradient(14px,#efe7f5 82%,#0000),radial-gradient(15px,#efe7f5 82%,#0000),radial-gradient(12px,#efe7f5 64%,#0000),radial-gradient(9px,#efe7f5 44%,#0000),radial-gradient(10px,#efe7f5 73%,#0000),radial-gradient(25px 24px,#efe7f5 76%,#0000),radial-gradient(11px,#efe7f5 76%,#0000),radial-gradient(19px,#efe7f5 71%,#0000),radial-gradient(22px,#efe7f5 73%,#0000),radial-gradient(10px,#efe7f5 69%,#0000),radial-gradient(6px,#efe7f5 20%,#0000),radial-gradient(4.9px,#efe7f5 47%,#0000),radial-gradient(3.6px,#efe7f5 20%,#0000),radial-gradient(23px 14px,#fff5,#0000),radial-gradient(16px 10px,#fff4,#0000),radial-gradient(9px 5px,#fff5,#0000),radial-gradient(11px 6px,#fff6,#0000),radial-gradient(11px 6px,#fff4,#0000),radial-gradient(8.3px 4.8px,#fff5,#0000),radial-gradient(5.8px 3.4px,#fff4,#0000),radial-gradient(8.8px 3.1px,rgba(212,201,232,.25),#0000),radial-gradient(10.3px 3.6px,rgba(212,201,232,.22),#0000),radial-gradient(9.9px 3.4px,rgba(212,201,232,.21),#0000),radial-gradient(46px 14px,rgba(212,201,232,.36),#0000),radial-gradient(32px 31px,#ede6f5 84%,#0000),radial-gradient(12px,#ede6f5 81%,#0000),radial-gradient(11px,#ede6f5 79%,#0000),radial-gradient(13px,#ede6f5 82%,#0000),radial-gradient(12px,#ede6f5 78%,#0000),radial-gradient(11px,#ede6f5 79%,#0000),radial-gradient(8px,#ede6f5 63%,#0000),radial-gradient(10px,#ede6f5 76%,#0000),radial-gradient(5px,#ede6f5 20%,#0000),radial-gradient(5.9px 3.6px,#fff5,#0000),radial-gradient(7px,#ece7f6 20%,#0000),radial-gradient(1.9px at 483px,#ece7f6 20%,#0000),radial-gradient(28px 6px,#fff4,#0000),radial-gradient(48px 10px,#fff5,#0000),radial-gradient(25px 6px,#fff4,#0000),radial-gradient(10px 6px,#fff3,#0000),radial-gradient(15px 9px,#fff5,#0000),radial-gradient(10px 6px,#fff5,#0000),radial-gradient(15px 9px,#fff4,#0000),radial-gradient(141px 10px,rgba(205,195,230,.36),#0000),radial-gradient(6px,#ebe6f6 57%,#0000),radial-gradient(34px 13px,#ebe6f6 54%,#0000),radial-gradient(11px,#ebe6f6 76%,#0000),radial-gradient(58px 20px,#ebe6f6 71%,#0000),radial-gradient(14px,#ebe6f6 81%,#0000),radial-gradient(18px,#ebe6f6 85%,#0000),radial-gradient(12px,#ebe6f6 78%,#0000),radial-gradient(18px,#ebe6f6 85%,#0000),radial-gradient(15px,#ebe6f6 82%,#0000),radial-gradient(31px 11px,#ebe6f6 47%,#0000),radial-gradient(6px,#ebe6f6 53%,#0000),radial-gradient(25px 15px,#fff6,#0000),radial-gradient(17px 10px,#fff4,#0000),radial-gradient(15px 9px,#fff4,#0000),radial-gradient(11px 6px,#fff5,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(13.8px 4.8px,rgba(210,197,230,.2),#0000),radial-gradient(37px 15px,rgba(210,197,230,.36),#0000),radial-gradient(36px 35px,#ede4f3 81%,#0000),radial-gradient(15px,#ede4f3 77%,#0000),radial-gradient(17px,#ede4f3 83%,#0000),radial-gradient(12px,#ede4f3 76%,#0000),radial-gradient(25px 23px,#ede4f3 71%,#0000),radial-gradient(8px,#ede4f3 57%,#0000),radial-gradient(11px,#ede4f3 72%,#0000),radial-gradient(7px,#ede4f3 20%,#0000),radial-gradient(8px,#ede4f3 64%,#0000),radial-gradient(25px 15px,#fff5,#0000),radial-gradient(14px 8px,#fff3,#0000),radial-gradient(17px 10px,#fff3,#0000),radial-gradient(12px 7px,#fff4,#0000),radial-gradient(12px 7px,#fff4,#0000),radial-gradient(6.5px 3.8px,#fff3,#0000),radial-gradient(5.2px 3px,#fff2,#0000),radial-gradient(5.7px 3.3px,#fff3,#0000),radial-gradient(11.3px 3.9px,rgba(207,197,231,.15),#0000),radial-gradient(11.3px 3.9px,rgba(207,197,231,.12),#0000),radial-gradient(51px 16px,rgba(207,197,231,.36),#0000),radial-gradient(30px,#eae5f6 74%,#0000),radial-gradient(34px 31px,#eae5f6 75%,#0000),radial-gradient(9px,#eae5f6 42%,#0000),radial-gradient(14px,#eae5f6 75%,#0000),radial-gradient(14px,#eae5f6 75%,#0000),radial-gradient(9px,#eae5f6 49%,#0000),radial-gradient(11px,#eae5f6 67%,#0000),radial-gradient(8px,#eae5f6 53%,#0000),radial-gradient(17px,#eae5f6 53%,#0000),radial-gradient(6px,#eae5f6 41%,#0000),radial-gradient(4.8px,#eae5f6 26%,#0000),radial-gradient(6px,#eae5f6 20%,#0000),radial-gradient(23px 21px,#eae5f6 62%,#0000),radial-gradient(7px,#eae5f6 47%,#0000),radial-gradient(7px 3.7px,rgba(234,229,246,.71),rgba(234,229,246,.57) 35%,rgba(234,229,246,.21) 70%,#0000),radial-gradient(26px 9px,#fff4,#0000),radial-gradient(7.7px 4.5px,#fff4,#0000),radial-gradient(10px 6px,#fff3,#0000),radial-gradient(11px 6px,#fff3,#0000),radial-gradient(11px 7px,#fff5,#0000),radial-gradient(10px 6px,#fff3,#0000),radial-gradient(125px 8px,rgba(205,194,229,.36),#0000),radial-gradient(36px 11px,#ece7f6 49%,#0000),radial-gradient(9px,#ece7f6 70%,#0000),radial-gradient(9px,#ece7f6 71%,#0000),radial-gradient(9px,#ece7f6 71%,#0000),radial-gradient(31px 9px,#ece7f6 35%,#0000),radial-gradient(4.6px,#ece7f6 44%,#0000),radial-gradient(8px,#ece7f6 66%,#0000),radial-gradient(32px 18px,#ece7f6 69%,#0000),radial-gradient(13px,#ece7f6 81%,#0000),radial-gradient(11px,#ece7f6 77%,#0000),radial-gradient(13px,#ece7f6 80%,#0000),radial-gradient(13px,#ece7f6 81%,#0000),radial-gradient(33px 13px,#ece7f6 55%,#0000),radial-gradient(8px,#ece7f6 67%,#0000),radial-gradient(11px,#ece7f6 77%,#0000),radial-gradient(10px,#ece7f6 75%,#0000),radial-gradient(19px 12px,#fff7,#0000),radial-gradient(11px 7px,#fff4,#0000),radial-gradient(7.5px 4.4px,#fff7,#0000),radial-gradient(7.6px 4.4px,#fff6,#0000),radial-gradient(9px 5px,#fff7,#0000),radial-gradient(7px 2.4px,rgba(208,196,230,.2),#0000),radial-gradient(8.6px 3px,rgba(208,196,230,.26),#0000),radial-gradient(9px,#eee6f4 67%,#0000),radial-gradient(9px,#eee6f4 67%,#0000),radial-gradient(11px,#eee6f4 73%,#0000),radial-gradient(9px,#eee6f4 68%,#0000),radial-gradient(16px,#eee6f4 60%,#0000),radial-gradient(4.6px,#eee6f4 38%,#0000),radial-gradient(4.4px,#eee6f4 20%,#0000),radial-gradient(18px 11px,#fff5,#0000),radial-gradient(14px 8px,#fff4,#0000),radial-gradient(8.2px 4.8px,#fff4,#0000),radial-gradient(7.8px 4.5px,#fff3,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(7.8px 4.5px,#fff5,#0000),radial-gradient(5.4px 3.1px,#fff3,#0000),radial-gradient(7.6px 2.7px,rgba(207,195,229,.18),#0000),radial-gradient(7.2px 2.5px,rgba(207,195,229,.23),#0000),radial-gradient(41px 13px,rgba(207,195,229,.36),#0000),radial-gradient(22px,#ede5f4 71%,#0000),radial-gradient(28px 27px,#ede5f4 76%,#0000),radial-gradient(10px,#ede5f4 69%,#0000),radial-gradient(10px,#ede5f4 69%,#0000),radial-gradient(9px,#ede5f4 67%,#0000),radial-gradient(17px,#ede5f4 61%,#0000),radial-gradient(9px,#ede5f4 67%,#0000),radial-gradient(6px,#ede5f4 53%,#0000),radial-gradient(6px,#ede5f4 20%,#0000),radial-gradient(10px 9px,#ede5f4 29%,#0000),radial-gradient(3.4px,#ede5f4 20%,#0000),radial-gradient(2.3px,#ede5f4 20%,#0000),radial-gradient(20px 12px,#fff6,#0000),radial-gradient(17px 10px,#fff5,#0000),radial-gradient(10px 6px,#fff5,#0000),radial-gradient(8.5px 4.9px,#fff5,#0000),radial-gradient(7.6px 4.4px,#fff6,#0000),radial-gradient(10px 6px,#fff7,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(8.9px 3.1px,rgba(210,197,230,.26),#0000),radial-gradient(7.9px 2.8px,rgba(210,197,230,.21),#0000),radial-gradient(7.1px 2.5px,rgba(210,197,230,.22),#0000),radial-gradient(19px 12px,rgba(210,197,230,.18),#0000),radial-gradient(16px 10px,rgba(210,197,230,.18),#0000),radial-gradient(33px 17px,rgba(210,197,230,.36),#0000),radial-gradient(24px,#efe6f4 73%,#0000),radial-gradient(29px,#efe6f4 78%,#0000),radial-gradient(10px,#efe6f4 52%,#0000),radial-gradient(9px,#efe6f4 67%,#0000),radial-gradient(11px,#efe6f4 74%,#0000),radial-gradient(10px,#efe6f4 71%,#0000),radial-gradient(8px,#efe6f4 27%,#0000),radial-gradient(11px,#efe6f4 74%,#0000),radial-gradient(20px,#efe6f4 68%,#0000),radial-gradient(22px 21px,#efe6f4 70%,#0000),radial-gradient(11px,#efe6f4 74%,#0000),radial-gradient(10px,#efe6f4 72%,#0000),radial-gradient(5px,#efe6f4 20%,#0000),radial-gradient(14px 8px,#fff6,#0000),radial-gradient(12px 7px,#fff5,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(6.4px 3.7px,#fff5,#0000),radial-gradient(5.9px 2.1px,rgba(212,199,230,.26),#0000),radial-gradient(27px 14px,rgba(212,199,230,.36),#0000),radial-gradient(26px 8px,#efe5f4 20%,#0000),radial-gradient(17px,#efe5f4 74%,#0000),radial-gradient(20px 18px,#efe5f4 76%,#0000),radial-gradient(6px,#efe5f4 52%,#0000),radial-gradient(7px,#efe5f4 73%,#0000),radial-gradient(7px,#efe5f4 69%,#0000),radial-gradient(4.5px,#efe5f4 24%,#0000),radial-gradient(5px,#efe5f4 63%,#0000),radial-gradient(4.3px,#efe5f4 22%,#0000),radial-gradient(14px,#efe5f4 69%,#0000),radial-gradient(15px 14px,#efe5f4 69%,#0000),radial-gradient(7px,#efe5f4 60%,#0000),radial-gradient(4.3px,#efe5f4 20%,#0000),radial-gradient(4.8px,#efe5f4 59%,#0000),radial-gradient(11px,#efe5f4 59%,#0000),radial-gradient(11.6px 3.6px,rgba(239,229,244,.59),rgba(239,229,244,.47) 35%,rgba(239,229,244,.18) 70%,#0000),radial-gradient(15px 9px,#fff5,#0000),radial-gradient(16px 8px,#fff4,#0000),radial-gradient(17px 10px,#fff5,#0000),radial-gradient(4.6px 2.7px,#fff5,#0000),radial-gradient(8.3px 4.8px,#fff3,#0000),radial-gradient(5.6px 3.2px,#fff4,#0000),radial-gradient(5.7px 3.3px,#fff5,#0000),radial-gradient(5.9px 3.4px,#fff5,#0000),radial-gradient(5.2px 1.8px at 426.8px,rgba(209,197,230,.15),#0000),radial-gradient(5.3px 1.9px at 438.8px,rgba(209,197,230,.12),#0000),radial-gradient(61px 10px,rgba(209,197,230,.36),#0000),radial-gradient(22px 21px,#efe6f4 72%,#0000),radial-gradient(6px,#efe6f4 20%,#0000),radial-gradient(5px,#efe6f4 49%,#0000),radial-gradient(5px,#efe6f4 20%,#0000),radial-gradient(5px,#efe6f4 20%,#0000),radial-gradient(19px 15px,#efe6f4 61%,#0000),radial-gradient(10px,#efe6f4 72%,#0000),radial-gradient(20px,#efe6f4 70%,#0000),radial-gradient(23px 22px,#efe6f4 73%,#0000),radial-gradient(7px,#efe6f4 59%,#0000),radial-gradient(6px,#efe6f4 58%,#0000),radial-gradient(7px,#efe6f4 50%,#0000),radial-gradient(7px,#efe6f4 32%,#0000),radial-gradient(7px,#efe6f4 60%,#0000),radial-gradient(27px 9px,#efe6f4 31%,#0000),radial-gradient(7px,#efe6f4 63%,#0000),radial-gradient(14px 9px,#fff6,#0000),radial-gradient(11px 7px,#fff5,#0000),radial-gradient(8px 5px,#fff4,#0000),radial-gradient(8px 4.7px,#fff6,#0000),radial-gradient(7.8px 4.5px,#fff6,#0000),radial-gradient(5.1px 3px,#fff7,#0000),radial-gradient(6px 3.5px,#fff4,#0000),radial-gradient(7.5px 2.6px,rgba(211,201,232,.25),#0000),radial-gradient(7.3px 2.5px,rgba(211,201,232,.23),#0000),radial-gradient(4.8px 1.7px at 484px,rgba(211,201,232,.21),#0000),radial-gradient(14px 9px,rgba(211,201,232,.18),#0000),radial-gradient(30px 12px,rgba(211,201,232,.36),#0000),radial-gradient(18px,#ede7f6 72%,#0000),radial-gradient(20px 19px,#ede7f6 74%,#0000),radial-gradient(6px,#ede7f6 48%,#0000),radial-gradient(9px,#ede7f6 76%,#0000),radial-gradient(9px,#ede7f6 75%,#0000),radial-gradient(6px,#ede7f6 61%,#0000),radial-gradient(6px,#ede7f6 26%,#0000),radial-gradient(13px,#ede7f6 63%,#0000),radial-gradient(15px,#ede7f6 67%,#0000),radial-gradient(7px,#ede7f6 68%,#0000),radial-gradient(3.5px,#ede7f6 20%,#0000),radial-gradient(4.5px,#ede7f6 50%,#0000),radial-gradient(10px,#ede7f6 51%,#0000),radial-gradient(12px 11px,#ede7f6 53%,#0000),radial-gradient(4.3px,#ede7f6 48%,#0000),radial-gradient(8px 7px,#ede7f6 30%,#0000),radial-gradient(12.7px 2.8px,rgba(237,231,246,.49),rgba(237,231,246,.39) 35%,rgba(237,231,246,.15) 70%,#0000),radial-gradient(11px 6px,#fff6,#0000),radial-gradient(8px 5px,#fff5,#0000),radial-gradient(6.5px 3.9px,#fff4,#0000),radial-gradient(6.3px 3.7px,#fff5,#0000),radial-gradient(5.9px 2px,rgba(208,197,231,.24),#0000),radial-gradient(21px 7px,rgba(208,197,231,.36),#0000),radial-gradient(15px,#eae4f5 63%,#0000),radial-gradient(7px,#eae4f5 66%,#0000),radial-gradient(3.9px,#eae4f5 37%,#0000),radial-gradient(5px,#eae4f5 53%,#0000),radial-gradient(13px,#eae4f5 57%,#0000),radial-gradient(4.5px,#eae4f5 46%,#0000),radial-gradient(2.5px,#eae4f5 20%,#0000),radial-gradient(3.7px,#eae4f5 20%,#0000),radial-gradient(4.2px,#eae4f5 42%,#0000),radial-gradient(9px,#eae4f5 42%,#0000),radial-gradient(3.1px,#eae4f5 22%,#0000),radial-gradient(18px 7px,#fff2,#0000),radial-gradient(26px 10px,rgba(208,196,230,.36),#0000),radial-gradient(21px 15px,#ebe3f4 20%,#0000),linear-gradient(0deg,#0000,rgba(241,220,236,.4) 60%),radial-gradient(156.5px 8.3px,rgba(242,222,236,.356),rgba(242,222,236,.285) 35%,rgba(242,222,236,.107) 70%,#0000),radial-gradient(123.4px 10.7px,rgba(242,222,236,.413),rgba(242,222,236,.33) 35%,rgba(242,222,236,.124) 70%,#0000),radial-gradient(91.6px 8.1px,rgba(242,222,236,.414),rgba(242,222,236,.331) 35%,rgba(242,222,236,.124) 70%,#0000),radial-gradient(77.7px 13px,rgba(242,222,236,.384),rgba(242,222,236,.307) 35%,rgba(242,222,236,.115) 70%,#0000),radial-gradient(10px 6px,#fff4,#0000),radial-gradient(8.5px 3.7px,#fff3,#0000),radial-gradient(6.9px 4.2px,#fff3,#0000),radial-gradient(3.7px 1.3px at 344.8px,rgba(213,182,212,.11),#0000),radial-gradient(25px 6px,rgba(213,182,212,.34),#0000),radial-gradient(24.2px 4px,#f3dae6 20%,#0000),radial-gradient(15px 14px,#f3dae6 43%,#0000),radial-gradient(3.7px,#f3dae6 20%,#0000),radial-gradient(4.6px,#f3dae6 23%,#0000),radial-gradient(3.5px,#f3dae6 20%,#0000),radial-gradient(10px 7px,#f3dae6 20%,#0000),radial-gradient(10px 9px,#f3dae6 20%,#0000),radial-gradient(2.5px,#f3dae6 20%,#0000),radial-gradient(2.2px,#f3dae6 20%,#0000),radial-gradient(2.6px,#f3dae6 20%,#0000),radial-gradient(9px 7px,#f1d9e7 20%,#0000),radial-gradient(9.2px 3.4px,#fff3,#0000),radial-gradient(11px 7px,#fff4,#0000),radial-gradient(3.6px 1.3px at 452.2px,rgba(206,175,210,.1),#0000),radial-gradient(32px 6px,rgba(206,175,210,.34),#0000),radial-gradient(31.2px 4px,#efd8e7 20%,#0000),radial-gradient(16px 15px,#efd8e7 43%,#0000),radial-gradient(4px,#efd8e7 20%,#0000),radial-gradient(5px,#efd8e7 26%,#0000),radial-gradient(4.5px,#efd8e7 20%,#0000),radial-gradient(11px 5px,#efd8e7 20%,#0000),radial-gradient(21px 13px,#fff5,#0000),radial-gradient(12px 7px,#fff4,#0000),radial-gradient(11px 7px,#fff4,#0000),radial-gradient(10.5px 3.7px,rgba(209,179,213,.2),#0000),radial-gradient(9.7px 3.4px,rgba(209,179,213,.2),#0000),radial-gradient(20px 13px,rgba(209,179,213,.17),#0000),radial-gradient(55px 20px,rgba(209,179,213,.34),#0000),radial-gradient(28px,#ecd5e8 71%,#0000),radial-gradient(12px,#ecd5e8 46%,#0000),radial-gradient(13px,#ecd5e8 72%,#0000),radial-gradient(12px,#ecd5e8 70%,#0000),radial-gradient(10px,#ecd5e8 64%,#0000),radial-gradient(15px,#ecd5e8 45%,#0000),radial-gradient(16px 15px,#ecd5e8 48%,#0000),radial-gradient(22px 13px,#ecd5e8 37%,#0000),radial-gradient(13px 8px,#fff6,#0000),radial-gradient(9px 5px,#fff5,#0000),radial-gradient(7px 4.1px,#fff7,#0000),radial-gradient(6.5px 2.3px,rgba(210,179,211,.21),#0000),radial-gradient(30px 9px,rgba(210,179,211,.34),#0000),radial-gradient(16px,#f1d9e6 40%,#0000),radial-gradient(19px 18px,#f1d9e6 44%,#0000),radial-gradient(8px,#f1d9e6 45%,#0000),radial-gradient(4.7px,#f1d9e6 20%,#0000),radial-gradient(6px,#f1d9e6 21%,#0000),radial-gradient(11px,#f1d9e6 20%,#0000),radial-gradient(13px 11px,#f1d9e6 20%,#0000),radial-gradient(3.6px,#f1d9e6 20%,#0000),radial-gradient(11px 7px,#f1d9e6 20%,#0000),radial-gradient(22px 13px,#fff5,#0000),radial-gradient(17px 10px,#fff4,#0000),radial-gradient(12px 7px,#fff5,#0000),radial-gradient(7.7px 4.5px,#fff3,#0000),radial-gradient(11.4px 4px,rgba(206,176,210,.18),#0000),radial-gradient(9px 3.2px,rgba(206,176,210,.16),#0000),radial-gradient(21px 14px,rgba(206,176,210,.17),#0000),radial-gradient(34px 15px,rgba(206,176,210,.34),#0000),radial-gradient(27px,#efd8e7 69%,#0000),radial-gradient(31px 28px,#efd8e7 71%,#0000),radial-gradient(14px,#efd8e7 74%,#0000),radial-gradient(11px,#efd8e7 67%,#0000),radial-gradient(9px,#efd8e7 56%,#0000),radial-gradient(21px,#efd8e7 61%,#0000),radial-gradient(24px 23px,#efd8e7 65%,#0000),radial-gradient(9px,#efd8e7 58%,#0000),radial-gradient(8px,#efd8e7 54%,#0000),radial-gradient(9px,#efd8e7 20%,#0000),radial-gradient(3.3px,#efd8e7 20%,#0000),radial-gradient(23.8px 4.1px,rgba(239,216,231,.6),rgba(239,216,231,.48) 35%,rgba(239,216,231,.18) 70%,#0000),radial-gradient(20px 12px,#fff5,#0000),radial-gradient(10px 6px,#fff5,#0000),radial-gradient(9.5px 3.3px,rgba(212,182,213,.25),#0000),radial-gradient(7.6px 2.7px,rgba(212,182,213,.17),#0000),radial-gradient(20px 13px,rgba(212,182,213,.17),#0000),radial-gradient(44px 14px,rgba(212,182,213,.34),#0000),radial-gradient(25px,#f1d9e7 68%,#0000),radial-gradient(29px 28px,#f1d9e7 72%,#0000),radial-gradient(11px,#f1d9e7 56%,#0000),radial-gradient(12px,#f1d9e7 70%,#0000),radial-gradient(9px,#f1d9e7 62%,#0000),radial-gradient(9px,#f1d9e7 61%,#0000),radial-gradient(19px 14px,#f1d9e7 44%,#0000),radial-gradient(6px,#f1d9e7 44%,#0000),radial-gradient(18px 13px,#f1d9e7 39%,#0000),radial-gradient(8px,#f1d9e7 47%,#0000),radial-gradient(30px 12px,#fff3,#0000),radial-gradient(44px 13px,rgba(210,180,212,.34),#0000),radial-gradient(44px 8px,#f0d9e7 20%,#0000),radial-gradient(37px 24px,#f0d9e7 20%,#0000),radial-gradient(27px 13px,#f0d9e7 20%,#0000),radial-gradient(22.6px 3.4px,rgba(240,217,231,.48),rgba(240,217,231,.38) 35%,rgba(240,217,231,.14) 70%,#0000),radial-gradient(14px 9px,#fff6,#0000),radial-gradient(9px 6px,#fff4,#0000),radial-gradient(6.4px 3.7px,#fff4,#0000),radial-gradient(6px 2.1px,rgba(209,179,214,.25),#0000),radial-gradient(6px 2.1px,rgba(209,179,214,.21),#0000),radial-gradient(14px 9px,rgba(209,179,214,.17),#0000),radial-gradient(28px 9px,rgba(209,179,214,.34),#0000),radial-gradient(17px,#ecd5e8 46%,#0000),radial-gradient(20px 18px,#ecd5e8 49%,#0000),radial-gradient(7px,#ecd5e8 44%,#0000),radial-gradient(4.8px,#ecd5e8 20%,#0000),radial-gradient(7px,#ecd5e8 44%,#0000),radial-gradient(11px,#ecd5e8 20%,#0000),radial-gradient(14px 12px,#ecd5e8 24%,#0000),radial-gradient(3.5px,#ecd5e8 20%,#0000),radial-gradient(4.1px,#ecd5e8 20%,#0000),radial-gradient(11px 6px,#ecd5e8 20%,#0000),radial-gradient(16.7px 4.3px,rgba(236,213,232,.43),rgba(236,213,232,.35) 35%,rgba(236,213,232,.13) 70%,#0000),radial-gradient(12px 8px,#fff5,#0000),radial-gradient(4px 1.4px at 365.1px,rgba(211,182,213,.21),#0000),radial-gradient(21px 10px,rgba(211,182,213,.34),#0000),radial-gradient(15px,#efd8e7 34%,#0000),radial-gradient(17px,#efd8e7 39%,#0000),radial-gradient(5px,#efd8e7 20%,#0000),radial-gradient(3.4px,#efd8e7 20%,#0000),radial-gradient(13px 8px,#fff5,#0000),radial-gradient(10px 6px,#fff4,#0000),radial-gradient(6.6px 3.9px,#fff4,#0000),radial-gradient(6.2px 2.2px,rgba(208,179,212,.24),#0000),radial-gradient(24px 11px,rgba(208,179,212,.34),#0000),radial-gradient(16px,#ecd6e7 46%,#0000),radial-gradient(19px,#ecd6e7 53%,#0000),radial-gradient(8px,#ecd6e7 48%,#0000),radial-gradient(6px,#ecd6e7 36%,#0000),radial-gradient(12px,#ecd6e7 26%,#0000),radial-gradient(14px 13px,#ecd6e7 32%,#0000),radial-gradient(4.6px,#ecd6e7 20%,#0000),radial-gradient(9px 5px,#ecd6e7 20%,#0000),radial-gradient(5.1px 3.1px,#fff5,#0000),radial-gradient(7.1px 3.7px,rgba(210,180,214,.34),#0000),radial-gradient(6.9px 4px,#ebd5e9 20%,#0000),radial-gradient(6px,#ebd5e9 20%,#0000),radial-gradient(1.8px at 376.2px,#ebd5e9 20%,#0000),radial-gradient(3.3px,#ebd5e9 20%,#0000),radial-gradient(3.9px,#ebd5e9 20%,#0000),radial-gradient(1.1px at 372.3px,#ebd5e9 19%,#0000),radial-gradient(.8px at 371.9px,#ebd5e9 -15%,#0000),radial-gradient(17px 10px,#fff4,#0000),radial-gradient(13px 8px,#fff3,#0000),radial-gradient(9px 5px,#fff4,#0000),radial-gradient(8.1px 2.8px,rgba(205,174,209,.16),#0000),radial-gradient(16px 11px,rgba(205,174,209,.17),#0000),radial-gradient(33px 11px,rgba(205,174,209,.34),#0000),radial-gradient(21px,#efd8e7 50%,#0000),radial-gradient(23px 21px,#efd8e7 51%,#0000),radial-gradient(10px,#efd8e7 54%,#0000),radial-gradient(7px,#efd8e7 33%,#0000),radial-gradient(18px,#efd8e7 42%,#0000),radial-gradient(4.6px,#efd8e7 20%,#0000),radial-gradient(15px 8px,#efd8e7 20%,#0000),radial-gradient(6.5px 3.7px,rgba(239,216,231,.88),rgba(239,216,231,.71) 35%,rgba(239,216,231,.26) 70%,#0000),radial-gradient(4.6px 2.7px,rgba(239,216,231,.73),rgba(239,216,231,.59) 35%,rgba(239,216,231,.22) 70%,#0000),radial-gradient(4.5px 3px,rgba(239,216,231,.92),rgba(239,216,231,.73) 35%,rgba(239,216,231,.27) 70%,#0000),radial-gradient(5.9px 4.1px,rgba(239,216,231,.8),rgba(239,216,231,.64) 35%,rgba(239,216,231,.24) 70%,#0000),radial-gradient(33px 13px,#fff3,#0000),radial-gradient(22px 8px,#fff2,#0000),radial-gradient(32px 13px,rgba(209,179,213,.17),#0000),radial-gradient(62px 12px,rgba(209,179,213,.34),#0000),radial-gradient(61px 7px,#ecd5e8 20%,#0000),radial-gradient(40px 25px,#ecd5e8 20%,#0000),radial-gradient(27px 17px,#ecd5e8 20%,#0000),radial-gradient(16px 10px,#fff5,#0000),radial-gradient(11px 7px,#fff5,#0000),radial-gradient(9px 5px,#fff6,#0000),radial-gradient(6.1px 3.5px,#fff4,#0000),radial-gradient(8.3px 2.9px,rgba(207,176,210,.24),#0000),radial-gradient(5.3px 1.9px at 395.9px,rgba(207,176,210,.25),#0000),radial-gradient(15px 10px,rgba(207,176,210,.17),#0000),radial-gradient(28px 11px,rgba(207,176,210,.34),#0000),radial-gradient(19px,#efd8e7 52%,#0000),radial-gradient(24px 23px,#efd8e7 60%,#0000),radial-gradient(10px,#efd8e7 59%,#0000),radial-gradient(7px,#efd8e7 36%,#0000),radial-gradient(13px,#efd8e7 29%,#0000),radial-gradient(15px,#efd8e7 37%,#0000),radial-gradient(7px,#efd8e7 40%,#0000),radial-gradient(3.9px,#efd8e7 20%,#0000),radial-gradient(6px,#efd8e7 26%,#0000),radial-gradient(16px 14px,#efd8e7 34%,#0000),radial-gradient(4.3px,#efd8e7 20%,#0000),radial-gradient(3.1px,#efd8e7 20%,#0000),radial-gradient(18px 4.9px,#fff4,#0000),radial-gradient(13px 5px,#fff5,#0000),radial-gradient(7.7px 4.5px,#fff6,#0000),radial-gradient(48px 7px,rgba(207,176,210,.34),#0000),radial-gradient(22px 10px,#f0d8e7 20%,#0000),radial-gradient(9px,#f0d8e7 59%,#0000),radial-gradient(16px 11px,#f0d8e7 25%,#0000),radial-gradient(23px 3.3px,rgba(240,216,231,.42),rgba(240,216,231,.33) 35%,rgba(240,216,231,.12) 70%,#0000),radial-gradient(21.5px 4.2px,#fff4,#0000),radial-gradient(18px 7px,#fff5,#0000),radial-gradient(16.8px 4.8px,#fff4,#0000),radial-gradient(7.8px 4.5px,#fff3,#0000),radial-gradient(7.3px 2.5px,rgba(210,179,211,.1),#0000),radial-gradient(18px 7px,rgba(210,179,211,.17),#0000),radial-gradient(91px 6px,rgba(210,179,211,.34),#0000),radial-gradient(89.4px 4px,#f1d9e6 20%,#0000),radial-gradient(26px 8px,#f1d9e6 20%,#0000),radial-gradient(25px 5px,#f1d9e6 20%,#0000),radial-gradient(22px 13px,#f1d9e6 20%,#0000),radial-gradient(9px,#f1d9e6 46%,#0000),radial-gradient(20px 10px,#f1d9e6 20%,#0000),radial-gradient(11px 7px,#fff5,#0000),radial-gradient(7.2px 4.4px,#fff4,#0000),radial-gradient(6.1px 3.5px,#fff4,#0000),radial-gradient(5.6px 2px,rgba(209,179,211,.23),#0000),radial-gradient(22px 9px,rgba(209,179,211,.34),#0000),radial-gradient(14px,#eed7e7 37%,#0000),radial-gradient(16px 15px,#eed7e7 43%,#0000),radial-gradient(7px,#eed7e7 43%,#0000),radial-gradient(6px,#eed7e7 37%,#0000),radial-gradient(11px,#eed7e7 20%,#0000),radial-gradient(13px 12px,#eed7e7 25%,#0000),radial-gradient(3.3px,#eed7e7 20%,#0000),radial-gradient(20.3px 4.6px,#fff3,#0000),radial-gradient(27px 7px,#fff4,#0000),radial-gradient(7.6px 4.4px,#fff4,#0000),radial-gradient(9px 5px,#fff5,#0000),radial-gradient(26px 7px,rgba(213,183,214,.17),#0000),radial-gradient(99px 7px,rgba(213,183,214,.34),#0000),radial-gradient(97.4px 4.3px,#f1d9e7 20%,#0000),radial-gradient(34px 6px,#f1d9e7 20%,#0000),radial-gradient(25px 9px,#f1d9e7 20%,#0000),radial-gradient(9px,#f1d9e7 55%,#0000),radial-gradient(33px 13px,#f1d9e7 34%,#0000),radial-gradient(10px,#f1d9e7 62%,#0000),radial-gradient(11px,#f1d9e7 63%,#0000),radial-gradient(26px 7px,#f1d9e7 20%,#0000),radial-gradient(22px 6px,#f1d9e7 20%,#0000),radial-gradient(48.7px 3.7px,rgba(241,217,231,.58),rgba(241,217,231,.47) 35%,rgba(241,217,231,.17) 70%,#0000),radial-gradient(11px 6px,#fff6,#0000),radial-gradient(9px 5px,#fff5,#0000),radial-gradient(22px 11px,rgba(212,183,214,.34),#0000),radial-gradient(13px,#f0d8e7 21%,#0000),radial-gradient(14px 13px,#f0d8e7 20%,#0000),radial-gradient(11px,#f0d8e7 20%,#0000),radial-gradient(12px,#f0d8e7 20%,#0000),radial-gradient(12px 11px,#f0d8e7 20%,#0000),radial-gradient(3.4px,#f0d8e7 20%,#0000),radial-gradient(10px,#f0d8e7 20%,#0000),radial-gradient(3.2px,#f0d8e7 20%,#0000),radial-gradient(4.4px,#f0d8e7 20%,#0000),radial-gradient(5.1px 4.8px,#f0d8e7 20%,#0000),radial-gradient(1.3px at 366.9px,#f0d8e7 20%,#0000),radial-gradient(1.5px at 366.9px,#f0d8e7 20%,#0000),radial-gradient(13px 8px,#fff5,#0000),radial-gradient(9px 6px,#fff4,#0000),radial-gradient(4.3px 1.5px at 355.9px,rgba(209,179,213,.23),#0000),radial-gradient(25px 11px,rgba(209,179,213,.34),#0000),radial-gradient(16px,#ecd5e8 46%,#0000),radial-gradient(19px 17px,#ecd5e8 48%,#0000),radial-gradient(5px,#ecd5e8 24%,#0000),radial-gradient(11px,#ecd5e8 21%,#0000),radial-gradient(12px,#ecd5e8 27%,#0000),radial-gradient(3.4px,#ecd5e8 20%,#0000),radial-gradient(13px 3.7px,rgba(236,213,232,.43),rgba(236,213,232,.34) 35%,rgba(236,213,232,.13) 70%,#0000),radial-gradient(18px 8px,rgba(210,182,215,.34),#0000),radial-gradient(13px 8px,#ead4e8 20%,#0000),radial-gradient(10px 6px,#ead4e8 20%,#0000),radial-gradient(8px 5px,#ead4e8 20%,#0000),radial-gradient(9px 3px,#fff4,#0000),radial-gradient(12.3px 3.2px,rgba(211,183,215,.34),#0000),radial-gradient(11px 6px,#ead4e8 20%,#0000),radial-gradient(6.9px 4.5px,#ead4e8 20%,#0000),linear-gradient(0deg,#0000,rgba(238,216,234,.45) 60%),radial-gradient(24px 10px,rgba(202,185,223,.26),#0000),radial-gradient(22px 15px,#ddceea 33%,#0000),radial-gradient(11px,#ddceea 58%,#0000),radial-gradient(30px 12px,#fff1,#0000),radial-gradient(65px 12px,rgba(199,183,222,.26),#0000),radial-gradient(36px 24px,#dbceea 20%,#0000),radial-gradient(30px 14px,#dbceea 20%,#0000),radial-gradient(22px 8px,rgba(200,185,224,.26),#0000),radial-gradient(10px 6px,#d8cbea 20%,#0000),radial-gradient(10px 6px,#d8cbea 20%,#0000),radial-gradient(11px 6px,#dccdea 20%,#0000),radial-gradient(10px 7px,#dccdea 20%,#0000),radial-gradient(29px 5px,rgba(204,189,225,.26),#0000),radial-gradient(28.7px 4px,#ddd0ec 20%,#0000),radial-gradient(11px 7px,#ddd0ec 20%,#0000),radial-gradient(10px 7px,#ddd0ec 20%,#0000),radial-gradient(10px 6px,#ddd0ec 20%,#0000),radial-gradient(35px 13px,#fff1,#0000),radial-gradient(68px 14px,rgba(200,185,223,.26),#0000),radial-gradient(43px 25px,#d8cbea 20%,#0000),radial-gradient(35px 17px,#d8cbea 20%,#0000),radial-gradient(32px 19px,#d8cbea 20%,#0000),radial-gradient(47px 13px,rgba(202,185,223,.26),#0000),radial-gradient(46px 7px,#deceea 20%,#0000),radial-gradient(30px 19px,#deceea 25%,#0000),radial-gradient(14px,#deceea 40%,#0000),radial-gradient(11px,#deceea 42%,#0000),radial-gradient(22px 12px,#deceea 20%,#0000),radial-gradient(20px 10px,#deceea 20%,#0000),radial-gradient(23.2px 3.9px,rgba(222,206,234,.5),rgba(222,206,234,.4) 35%,rgba(222,206,234,.15) 70%,#0000),radial-gradient(28px 10px,#fff1,#0000),radial-gradient(54px 10px,rgba(200,185,223,.26),#0000),radial-gradient(34px 20px,#d8ccea 20%,#0000),radial-gradient(19px 11px,#d8ccea 20%,#0000),radial-gradient(20px 9px,#d8ccea 20%,#0000),radial-gradient(19.2px 4.8px,#d8ccea 20%,#0000),radial-gradient(40px 11px,rgba(200,184,223,.26),#0000),radial-gradient(22px 15px,#d9ccea 38%,#0000),radial-gradient(11px,#d9ccea 62%,#0000),radial-gradient(9px,#d9ccea 52%,#0000),radial-gradient(15px 9px,#d9ccea 20%,#0000),radial-gradient(16px 10px,#d9ccea 20%,#0000),radial-gradient(14px 8px,#d9ccea 20%,#0000),radial-gradient(32px 8px,#fff2,#0000),radial-gradient(119px 7px,rgba(198,183,221,.26),#0000),radial-gradient(117.1px 4px,#dbcdea 20%,#0000),radial-gradient(39px 7px,#dbcdea 20%,#0000),radial-gradient(39px 6px,#dbcdea 20%,#0000),radial-gradient(39px 15px,#dbcdea 20%,#0000),radial-gradient(13px,#dbcdea 54%,#0000),radial-gradient(39px 6px,#dbcdea 20%,#0000),radial-gradient(51px 14px,rgba(198,182,221,.26),#0000),radial-gradient(30px 20px,#dbcdea 37%,#0000),radial-gradient(12px,#dbcdea 43%,#0000),radial-gradient(14px,#dbcdea 60%,#0000),radial-gradient(25px 14px,#dbcdea 20%,#0000),radial-gradient(23px 16px,#dbcdea 20%,#0000),radial-gradient(28.5px 3.7px,rgba(219,205,234,.51),rgba(219,205,234,.41) 35%,rgba(219,205,234,.15) 70%,#0000),radial-gradient(22px 7px,#dbcdea 20%,#0000),radial-gradient(22px 11px,rgba(203,188,225,.26),#0000),radial-gradient(16px 11px,#dccfeb 20%,#0000),radial-gradient(13px 8px,#dccfeb 20%,#0000),radial-gradient(27px 6px,#fff2,#0000),radial-gradient(118px 6px,rgba(199,183,222,.26),#0000),radial-gradient(115.2px 4px,#dcceea 20%,#0000),radial-gradient(33px 9px,#dcceea 20%,#0000),radial-gradient(33px 8px,#dcceea 20%,#0000),radial-gradient(33px 11px,#dcceea 20%,#0000),radial-gradient(33px 6px,#dcceea 20%,#0000),radial-gradient(30px 7px,rgba(200,184,222,.26),#0000),radial-gradient(29.2px 4px,#daccea 20%,#0000),radial-gradient(16px 10px,#daccea 20%,#0000),radial-gradient(13px 6px,#daccea 20%,#0000),radial-gradient(34px 10px,rgba(202,186,224,.26),#0000),radial-gradient(18px 11px,#d9cbe9 20%,#0000),radial-gradient(6.9px 3.7px,rgba(203,188,224,.26),#0000),radial-gradient(6.7px 4px,#dccfeb 20%,#0000),radial-gradient(7.4px 4.6px,#dccfeb 20%,#0000),radial-gradient(18px 12px,#dbcdea 20%,#0000),radial-gradient(10.7px 3.3px,#fff2,#0000),radial-gradient(13px 7px,#dbcdea 20%,#0000),radial-gradient(26px 11px,rgba(201,185,223,.26),#0000),radial-gradient(21px 13px,#daccea 26%,#0000),radial-gradient(8px,#daccea 48%,#0000),radial-gradient(8px,#daccea 43%,#0000),radial-gradient(17px 11px,#daccea 20%,#0000),linear-gradient(0deg,#0000,rgba(226,210,236,.3) 60%),radial-gradient(18px 8px,#fff2,#0000),radial-gradient(13.5px 4.3px,#fff3,#0000),radial-gradient(112px 9px,rgba(222,206,234,.68),rgba(222,206,234,.54) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(87px 12px,rgba(222,206,234,.71),rgba(222,206,234,.57) 35%,rgba(222,206,234,.21) 70%,#0000),radial-gradient(113px 8px,rgba(222,206,234,.66),rgba(222,206,234,.53) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(25px 17px,rgba(222,206,234,.83),rgba(222,206,234,.66) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(19px 9px,rgba(222,206,234,.83),rgba(222,206,234,.67) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(43px 18px,rgba(222,206,234,.9),rgba(222,206,234,.72) 35%,rgba(222,206,234,.27) 70%,#0000),radial-gradient(43px 18px,rgba(222,206,234,.87),rgba(222,206,234,.69) 35%,rgba(222,206,234,.26) 70%,#0000),radial-gradient(24px 6px,#fff3,#0000),radial-gradient(11px 7px,#fff2,#0000),radial-gradient(96px 8px,rgba(217,204,234,.74),rgba(217,204,234,.59) 35%,rgba(217,204,234,.22) 70%,#0000),radial-gradient(95px 8px,rgba(217,204,234,.67),rgba(217,204,234,.54) 35%,rgba(217,204,234,.2) 70%,#0000),radial-gradient(90px 4.5px,rgba(217,204,234,.71),rgba(217,204,234,.57) 35%,rgba(217,204,234,.21) 70%,#0000),radial-gradient(34px 11px,rgba(217,204,234,.81),rgba(217,204,234,.65) 35%,rgba(217,204,234,.24) 70%,#0000),radial-gradient(15px 13px,rgba(217,204,234,.84),rgba(217,204,234,.67) 35%,rgba(217,204,234,.25) 70%,#0000),radial-gradient(38px 12px,rgba(217,204,234,.79),rgba(217,204,234,.63) 35%,rgba(217,204,234,.24) 70%,#0000),radial-gradient(28px 3.8px,#fff3,#0000),radial-gradient(22.9px 4.5px,#fff2,#0000),radial-gradient(67px 7px,rgba(218,204,234,.71),rgba(218,204,234,.57) 35%,rgba(218,204,234,.21) 70%,#0000),radial-gradient(59px 7px,rgba(218,204,234,.73),rgba(218,204,234,.58) 35%,rgba(218,204,234,.22) 70%,#0000),radial-gradient(55px 9px,rgba(218,204,234,.66),rgba(218,204,234,.53) 35%,rgba(218,204,234,.2) 70%,#0000),radial-gradient(40px 8px,rgba(218,204,234,.91),rgba(218,204,234,.73) 35%,rgba(218,204,234,.27) 70%,#0000),radial-gradient(33px 9px,rgba(218,204,234,.81),rgba(218,204,234,.65) 35%,rgba(218,204,234,.24) 70%,#0000),radial-gradient(22px 7px,rgba(218,204,234,.93),rgba(218,204,234,.74) 35%,rgba(218,204,234,.28) 70%,#0000),radial-gradient(41px 11px,rgba(218,204,234,.89),rgba(218,204,234,.71) 35%,rgba(218,204,234,.27) 70%,#0000),radial-gradient(13px 7px,#fff2,#0000),radial-gradient(15.8px 3.9px,#fff2,#0000),radial-gradient(74px 9px,rgba(220,205,234,.7),rgba(220,205,234,.56) 35%,rgba(220,205,234,.21) 70%,#0000),radial-gradient(69px 10px,rgba(220,205,234,.8),rgba(220,205,234,.64) 35%,rgba(220,205,234,.24) 70%,#0000),radial-gradient(18px 14px,rgba(220,205,234,.84),rgba(220,205,234,.67) 35%,rgba(220,205,234,.25) 70%,#0000),radial-gradient(23px 8px,rgba(220,205,234,.79),rgba(220,205,234,.63) 35%,rgba(220,205,234,.24) 70%,#0000),radial-gradient(18px 12px,rgba(220,205,234,.84),rgba(220,205,234,.67) 35%,rgba(220,205,234,.25) 70%,#0000),radial-gradient(29.8px 4.9px,#fff3,#0000),radial-gradient(22.5px 4.9px,#fff2,#0000),radial-gradient(99px 8px,rgba(224,207,235,.74),rgba(224,207,235,.59) 35%,rgba(224,207,235,.22) 70%,#0000),radial-gradient(122px 7px,rgba(224,207,235,.82),rgba(224,207,235,.65) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(119.1px 4.3px,rgba(224,207,235,.82),rgba(224,207,235,.66) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(43px 10px,rgba(224,207,235,.84),rgba(224,207,235,.67) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(32px 10px,rgba(224,207,235,.81),rgba(224,207,235,.64) 35%,rgba(224,207,235,.24) 70%,#0000),radial-gradient(24px 6px,#fff2,#0000),radial-gradient(12.2px 3.9px,#fff3,#0000),radial-gradient(85px 6px,rgba(222,206,234,.7),rgba(222,206,234,.56) 35%,rgba(222,206,234,.21) 70%,#0000),radial-gradient(70px 7px,rgba(222,206,234,.81),rgba(222,206,234,.65) 35%,rgba(222,206,234,.24) 70%,#0000),radial-gradient(97px 7px,rgba(222,206,234,.68),rgba(222,206,234,.54) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(35px 11px,rgba(222,206,234,.8),rgba(222,206,234,.64) 35%,rgba(222,206,234,.24) 70%,#0000),radial-gradient(17px 8px,rgba(222,206,234,.84),rgba(222,206,234,.67) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(26.9px 4.6px,#fff3,#0000),radial-gradient(18.3px 4.2px,#fff3,#0000),radial-gradient(62px 7px,rgba(219,205,234,.67),rgba(219,205,234,.53) 35%,rgba(219,205,234,.2) 70%,#0000),radial-gradient(59px 5px,rgba(219,205,234,.86),rgba(219,205,234,.69) 35%,rgba(219,205,234,.26) 70%,#0000),radial-gradient(70px 8px,rgba(219,205,234,.74),rgba(219,205,234,.59) 35%,rgba(219,205,234,.22) 70%,#0000),radial-gradient(59px 4.9px,rgba(219,205,234,.67),rgba(219,205,234,.54) 35%,rgba(219,205,234,.2) 70%,#0000),radial-gradient(38px 9px,rgba(219,205,234,.84),rgba(219,205,234,.67) 35%,rgba(219,205,234,.25) 70%,#0000),radial-gradient(26px 8px,rgba(219,205,234,.92),rgba(219,205,234,.74) 35%,rgba(219,205,234,.28) 70%,#0000),radial-gradient(24px 13px,rgba(219,205,234,.79),rgba(219,205,234,.63) 35%,rgba(219,205,234,.24) 70%,#0000),linear-gradient(#0000 34px,rgba(212,197,230,.85) 74px,rgba(212,197,230,.85) 96px,#0000 150px);
  background-size: 100% 56px,99.4em 19.1px,151.2em 26.9px,107.9em 19.8px,101.1em 22.3px,160em 26px,160em 18px,160em 12px,160em 10px,160em 10px,160em 7.6px,160em 5.4px,160em 6.6px,160em 5.6px,160em 6px,160em 28px,160em 54px,160em 58px,160em 24px,160em 20px,160em 22px,160em 42px,160em 16px,160em 16px,160em 10px,160em 12px,137.4em 14px,137.4em 6.4px,137.4em 5.4px,137.4em 30px,137.4em 12px,137.4em 40px,137.4em 10px,137.4em 12px,137.4em 30px,166em 42px,166em 22px,166em 26px,166em 20px,166em 18px,166em 14px,166em 18px,166em 14px,166em 10px,166em 10px,166em 8.2px,166em 42px,166em 96px,166em 40px,166em 38px,166em 38px,166em 30px,166em 30px,166em 20px,166em 34px,166em 52px,166em 30px,166em 24px,166em 28px,166em 18px,137.4em 40px,137.4em 26px,137.4em 20px,137.4em 20px,137.4em 16px,137.4em 16px,137.4em 12px,137.4em 12px,137.4em 10px,137.4em 9.4px,137.4em 8.4px,137.4em 40px,137.4em 44px,137.4em 84px,137.4em 30px,137.4em 34px,137.4em 38px,137.4em 34px,137.4em 26px,137.4em 30px,137.4em 54px,137.4em 24px,137.4em 22px,137.4em 12px,137.4em 42px,137.4em 24px,160em 36px,160em 22px,160em 18px,160em 14px,160em 14px,160em 38px,160em 70px,160em 26px,160em 26px,160em 38px,160em 26px,160em 42px,160em 38px,160em 6.4px,85.3em 6.4px,85.3em 12px,85.3em 32px,85.3em 12px,85.3em 7.2px,85.3em 7.2px,85.3em 8.2px,85.3em 8.6px,82.3em 12px,82.3em 12px,82.3em 7.8px,85.3em 32px,85.3em 22px,85.3em 20px,85.3em 14px,85.3em 14px,85.3em 16px,85.3em 10px,85.3em 8px,85.3em 8.2px,85.3em 8.8px,85.3em 32px,85.3em 38px,85.3em 70px,85.3em 32px,85.3em 28px,85.3em 30px,85.3em 24px,85.3em 18px,85.3em 20px,85.3em 48px,85.3em 22px,85.3em 38px,85.3em 44px,85.3em 20px,85.3em 12px,85.3em 9.8px,85.3em 7.2px,166em 28px,166em 20px,166em 10px,166em 12px,166em 12px,166em 9.6px,166em 6.8px,166em 6.2px,166em 7.2px,166em 6.8px,166em 28px,166em 62px,166em 24px,166em 22px,166em 26px,166em 24px,166em 22px,166em 16px,166em 20px,166em 10px,156.6em 7.2px,156.6em 14px,156.6em 3.8px,85.9em 12px,85.9em 20px,85.9em 12px,85.9em 12px,85.9em 18px,85.9em 12px,85.9em 18px,85.9em 20px,85.9em 12px,85.9em 26px,85.9em 22px,85.9em 40px,85.9em 28px,85.9em 36px,85.9em 24px,85.9em 36px,85.9em 30px,85.9em 22px,85.9em 12px,137.4em 30px,137.4em 20px,137.4em 18px,137.4em 12px,137.4em 10px,137.4em 9.6px,137.4em 30px,137.4em 70px,137.4em 30px,137.4em 34px,137.4em 24px,137.4em 46px,137.4em 16px,137.4em 22px,137.4em 14px,137.4em 16px,156.6em 30px,156.6em 16px,156.6em 20px,156.6em 14px,156.6em 14px,156.6em 7.6px,156.6em 6px,156.6em 6.6px,156.6em 7.8px,156.6em 7.8px,156.6em 32px,156.6em 60px,156.6em 62px,156.6em 18px,156.6em 28px,156.6em 28px,156.6em 18px,156.6em 22px,156.6em 16px,156.6em 34px,156.6em 12px,156.6em 9.6px,156.6em 12px,156.6em 42px,156.6em 14px,156.6em 7.4px,127.8em 18px,127.8em 9px,127.8em 12px,127.8em 12px,127.8em 14px,127.8em 12px,127.8em 16px,127.8em 22px,127.8em 18px,127.8em 18px,127.8em 18px,127.8em 18px,127.8em 9.2px,127.8em 16px,127.8em 36px,127.8em 26px,127.8em 22px,127.8em 26px,127.8em 26px,127.8em 26px,127.8em 16px,127.8em 22px,127.8em 20px,85.9em 24px,85.9em 14px,85.9em 8.8px,85.9em 8.8px,85.9em 10px,85.9em 4.8px,85.9em 6px,85.9em 18px,85.9em 18px,85.9em 22px,85.9em 18px,85.9em 32px,85.9em 9.2px,85.9em 8.8px,85.3em 22px,85.3em 16px,85.3em 9.6px,85.3em 9px,85.3em 10px,85.3em 9px,85.3em 6.2px,85.3em 5.4px,85.3em 5px,85.3em 26px,85.3em 44px,85.3em 54px,85.3em 20px,85.3em 20px,85.3em 18px,85.3em 34px,85.3em 18px,85.3em 12px,85.3em 12px,85.3em 18px,85.3em 6.8px,85.3em 4.6px,82.3em 24px,82.3em 20px,82.3em 12px,82.3em 9.8px,82.3em 8.8px,82.3em 12px,82.3em 10px,82.3em 6.2px,82.3em 5.6px,82.3em 5px,82.3em 24px,82.3em 20px,82.3em 34px,82.3em 48px,82.3em 58px,82.3em 20px,82.3em 18px,82.3em 22px,82.3em 20px,82.3em 16px,82.3em 22px,82.3em 40px,82.3em 42px,82.3em 22px,82.3em 20px,82.3em 10px,127.8em 16px,127.8em 14px,127.8em 10px,127.8em 7.4px,127.8em 4.2px,127.8em 28px,127.8em 16px,127.8em 34px,127.8em 36px,127.8em 12px,127.8em 14px,127.8em 14px,127.8em 9px,127.8em 10px,127.8em 8.6px,127.8em 28px,127.8em 28px,127.8em 14px,127.8em 8.6px,127.8em 9.6px,127.8em 22px,127.8em 7.2px,82.1em 18px,82.1em 16px,82.1em 20px,82.1em 5.4px,82.1em 9.6px,82.1em 6.4px,82.1em 6.6px,82.1em 6.8px,82.1em 3.6px,82.1em 3.8px,82.1em 20px,82.1em 42px,82.1em 12px,82.1em 10px,82.1em 10px,82.1em 10px,82.1em 30px,82.1em 20px,82.1em 40px,82.1em 44px,82.1em 14px,82.1em 12px,82.1em 14px,82.1em 14px,82.1em 14px,82.1em 18px,82.1em 14px,82.3em 18px,82.3em 14px,82.3em 10px,82.3em 9.4px,82.3em 9px,82.3em 6px,82.3em 7px,82.3em 5.2px,82.3em 5px,82.3em 3.4px,82.3em 18px,82.3em 24px,82.3em 36px,82.3em 38px,82.3em 12px,82.3em 18px,82.3em 18px,82.3em 12px,82.3em 12px,82.3em 26px,82.3em 30px,82.3em 14px,82.3em 7px,82.3em 9px,82.3em 20px,82.3em 22px,82.3em 8.6px,82.3em 14px,82.3em 5.6px,82.1em 12px,82.1em 10px,82.1em 7.8px,82.1em 7.4px,82.1em 4px,82.1em 14px,82.1em 30px,82.1em 14px,82.1em 7.8px,82.1em 10px,82.1em 26px,82.1em 9px,82.1em 5px,82.1em 7.4px,82.1em 8.4px,82.1em 18px,82.1em 6.2px,156.6em 14px,156.6em 20px,156.6em 30px,100% 64px,104.8em 17.7px,76.9em 22.4px,92.6em 17.3px,104.4em 27.1px,109.1em 12px,109.1em 7.4px,109.1em 8.4px,109.1em 2.6px,109.1em 12px,109.1em 8px,109.1em 28px,109.1em 7.4px,109.1em 9.2px,109.1em 7px,109.1em 14px,109.1em 18px,109.1em 5px,109.1em 4.4px,109.1em 5.2px,163em 14px,161.8em 6.8px,161.8em 14px,161.8em 2.6px,161.8em 12px,161.8em 8px,161.8em 30px,161.8em 8px,161.8em 10px,161.8em 9px,161.8em 10px,163em 26px,163em 14px,163em 14px,163em 7.4px,163em 6.8px,163em 26px,163em 40px,163em 56px,163em 24px,163em 26px,163em 24px,163em 20px,163em 30px,163em 30px,163em 26px,88.8em 16px,88.8em 10px,88.8em 8.2px,88.8em 4.6px,88.8em 18px,88.8em 32px,88.8em 36px,88.8em 16px,88.8em 9.4px,88.8em 12px,88.8em 22px,88.8em 22px,88.8em 7.2px,88.8em 14px,109.1em 26px,109.1em 20px,109.1em 14px,109.1em 9px,109.1em 8px,109.1em 6.4px,109.1em 28px,109.1em 30px,109.1em 54px,109.1em 56px,109.1em 28px,109.1em 22px,109.1em 18px,109.1em 42px,109.1em 46px,109.1em 18px,109.1em 16px,109.1em 18px,109.1em 6.6px,109.1em 8.2px,161.8em 24px,161.8em 12px,161.8em 6.6px,161.8em 5.4px,161.8em 26px,161.8em 28px,161.8em 50px,161.8em 56px,161.8em 22px,161.8em 24px,161.8em 18px,161.8em 18px,161.8em 28px,161.8em 12px,161.8em 26px,161.8em 16px,88.8em 24px,88.8em 26px,88.8em 16px,88.8em 48px,88.8em 26px,88.8em 6.8px,98.7em 18px,98.7em 12px,98.7em 7.4px,98.7em 4.2px,98.7em 4.2px,98.7em 18px,98.7em 18px,98.7em 34px,98.7em 36px,98.7em 14px,98.7em 9.6px,98.7em 14px,98.7em 22px,98.7em 24px,98.7em 7px,98.7em 8.2px,98.7em 12px,98.7em 8.6px,161.8em 16px,161.8em 2.8px,161.8em 20px,161.8em 30px,161.8em 34px,161.8em 10px,161.8em 6.8px,109.1em 16px,109.1em 12px,109.1em 7.8px,109.1em 4.4px,109.1em 22px,109.1em 32px,109.1em 38px,109.1em 16px,109.1em 12px,109.1em 24px,109.1em 26px,109.1em 9.2px,109.1em 10px,81.2em 6.2px,81.2em 7.4px,81.2em 8px,81.2em 12px,81.2em 3.6px,81.2em 6.6px,81.2em 7.8px,81.2em 2.2px,81.2em 1.6px,81.2em 20px,81.2em 16px,81.2em 10px,81.2em 5.6px,81.2em 22px,81.2em 22px,81.2em 42px,81.2em 42px,81.2em 20px,81.2em 14px,81.2em 36px,81.2em 9.2px,81.2em 16px,81.2em 7.4px,81.2em 5.4px,81.2em 6px,81.2em 8.2px,98.7em 26px,98.7em 16px,98.7em 26px,98.7em 24px,98.7em 14px,98.7em 50px,98.7em 34px,117.1em 20px,117.1em 14px,117.1em 10px,117.1em 7px,117.1em 5.8px,117.1em 3.8px,117.1em 20px,117.1em 22px,117.1em 38px,117.1em 46px,117.1em 20px,117.1em 14px,117.1em 26px,117.1em 30px,117.1em 14px,117.1em 7.8px,117.1em 12px,117.1em 28px,117.1em 8.6px,117.1em 6.2px,113.6em 9.8px,113.6em 10px,113.6em 9px,113.6em 14px,113.6em 20px,113.6em 18px,113.6em 22px,113.6em 6.6px,112em 8.4px,112em 14px,112em 9.6px,112em 9px,112em 5px,112em 14px,112em 12px,112em 8px,112em 16px,112em 10px,112em 26px,112em 18px,112em 20px,117.1em 14px,117.1em 8.8px,117.1em 7px,117.1em 4px,117.1em 18px,117.1em 28px,117.1em 30px,117.1em 14px,117.1em 12px,117.1em 22px,117.1em 24px,117.1em 6.6px,83.6em 9.2px,83.6em 14px,83.6em 8.8px,83.6em 10px,83.6em 14px,83.6em 14px,83.6em 8.6px,83.6em 12px,83.6em 18px,83.6em 18px,83.6em 26px,83.6em 20px,83.6em 22px,83.6em 14px,83.6em 12px,83.6em 7.4px,112em 12px,112em 10px,112em 22px,112em 26px,112em 26px,112em 22px,112em 24px,112em 22px,112em 6.8px,112em 20px,112em 6.4px,112em 8.8px,112em 9.6px,112em 2.6px,112em 3px,83.6em 16px,83.6em 12px,83.6em 3px,83.6em 22px,83.6em 32px,83.6em 34px,83.6em 10px,83.6em 22px,83.6em 24px,83.6em 6.8px,83.6em 7.4px,81.2em 16px,81.2em 16px,81.2em 12px,81.2em 10px,113.6em 6px,113.6em 6.4px,113.6em 12px,113.6em 9px,100% 100px,91.5em 20px,91.5em 30px,91.5em 22px,127.4em 24px,127.4em 24px,127.4em 48px,127.4em 28px,86.5em 16px,86.5em 12px,86.5em 12px,103.5em 12px,103.5em 14px,101.8em 10px,101.8em 8px,101.8em 14px,101.8em 14px,101.8em 12px,91.5em 26px,91.5em 28px,91.5em 50px,91.5em 34px,91.5em 38px,101.8em 26px,101.8em 14px,101.8em 38px,101.8em 28px,101.8em 22px,101.8em 24px,101.8em 20px,101.8em 7.8px,86.5em 20px,86.5em 20px,86.5em 40px,86.5em 22px,86.5em 18px,86.5em 9.6px,103.5em 22px,103.5em 30px,103.5em 22px,103.5em 18px,103.5em 18px,103.5em 20px,103.5em 16px,93.9em 16px,93.9em 14px,93.9em 8px,93.9em 14px,93.9em 12px,93.9em 30px,93.9em 26px,93.9em 12px,91.8em 28px,91.8em 40px,91.8em 24px,91.8em 28px,91.8em 28px,91.8em 32px,91.8em 7.4px,159.3em 14px,93.9em 22px,93.9em 22px,93.9em 16px,148.2em 12px,148.2em 12px,148.2em 8px,148.2em 18px,148.2em 16px,148.2em 22px,148.2em 12px,103.5em 14px,103.5em 8px,103.5em 20px,103.5em 12px,101.8em 20px,101.8em 22px,148.2em 7.4px,148.2em 8px,148.2em 9.2px,148.2em 24px,159.3em 6.6px,159.3em 14px,91.8em 22px,91.8em 26px,91.8em 16px,91.8em 16px,91.8em 22px,100% 60px,97.1em 16px,97.1em 8.6px,97.1em 18px,97.1em 24px,97.1em 16px,97.1em 34px,97.1em 18px,97.1em 36px,97.1em 36px,140.1em 12px,140.1em 14px,140.1em 16px,140.1em 16px,140.1em 9px,140.1em 22px,140.1em 26px,140.1em 24px,111.4em 7.6px,111.4em 9px,111.4em 14px,111.4em 14px,111.4em 18px,111.4em 16px,111.4em 18px,111.4em 14px,111.4em 22px,101.6em 14px,101.6em 7.8px,101.6em 18px,101.6em 20px,101.6em 28px,101.6em 16px,101.6em 24px,84.1em 9.8px,84.1em 9.8px,84.1em 16px,84.1em 14px,84.1em 8.6px,84.1em 20px,84.1em 20px,86.4em 12px,86.4em 7.8px,86.4em 12px,86.4em 14px,86.4em 14px,86.4em 22px,86.4em 16px,82.8em 9.2px,82.8em 8.4px,82.8em 14px,82.8em 10px,82.8em 16px,82.8em 9.8px,82.8em 18px,82.8em 16px,82.8em 26px,100% 170px;
  background-position: 0 0,465.1px 23.7px,-1060.6px 18.7px,579.2px 25.5px,309.2px 11.6px,771px 31px,750px 28px,784px 49px,769.4px 50.8px,760px 44px,745.5px 38px,739.4px 33.5px,786.6px 37.1px,771.6px 40.9px,762.1px 32.5px,774px 7px,776px 4px,776px -3px,786px 38px,771px 42px,761px 33px,753px 0,757px 34px,747px 31px,740px 29px,736px 21px,277.8px 26px,294.9px 32.3px,318.5px 33.1px,280.8px 10px,271.8px 23px,306.8px 1px,319.8px 28px,295.8px 27px,326.8px 4px,-441px 40px,-397px 28px,-493px 27px,-429px 71px,-454px 64px,-464px 66px,-386px 37px,-484px 45px,-425px 52px,-450px 46px,-460.9px 50.7px,-418px 7px,-433px -10px,-426px 53px,-451px 47px,-401px 42px,-462px 52px,-474px 35px,-367px 24px,-384px 22px,-486px 1px,-482px 31px,-507px 29px,-352px 6px,-339px 13px,396.8px 47px,359.8px 35px,435.8px 29px,387.8px 73px,410.8px 73px,426.8px 62px,355.8px 53px,459.8px 31px,391.8px 55px,414.1px 55.6px,430.5px 47.4px,411.8px 19px,406.8px 8px,406.8px -5px,429.8px 49px,412.8px 57px,390.8px 56px,376.8px 41px,442.8px 32px,429.8px 46px,363.8px 1px,357.8px 42px,347.8px 32px,339.8px 22px,441.8px 8px,461.8px 20px,819px 31px,863px 28px,819px 57px,840px 57px,857px 51px,847px 8px,829px -4px,859px 40px,842px 45px,822px 39px,798px 36px,870px 7px,780px 5px,895.5px 27.4px,-231px 30px,-267.2px 16px,-228.2px 5px,-230.2px 24px,-215.3px 20.7px,-218.2px 26.1px,-237.4px 26.4px,-240.8px 19.8px,281.6px 21px,238.6px 14px,292.1px 26.1px,-326.2px 48px,-355.2px 34px,-292.2px 31px,-317.2px 72px,-333.2px 70px,-303.2px 59px,-353.2px 49px,-313.7px 57.3px,-329.8px 54.9px,-299.9px 43.9px,-314.2px 26px,-319.2px 12px,-319.2px 1px,-301.2px 45px,-314.2px 59px,-330.2px 56px,-343.2px 46px,-288.2px 33px,-295.2px 44px,-350.2px 5px,-351.2px 39px,-288.2px 12px,-288.2px 6px,-277.2px 28px,-270.2px 26px,-376.1px 24.6px,-379.1px 20.6px,-358px 34px,-325px 30px,-352px 56px,-364px 53px,-342px 49px,-317.9px 43.5px,-309.5px 38.8px,-350px 44.2px,-360.8px 39.8px,-339px 36.4px,-346px 13px,-352px 2px,-340px 38px,-351px 45px,-362px 41px,-331px 33px,-367px 39px,-307px 29px,-316px 34px,-303px 28px,-41.1px 24.7px,-39.8px 18px,46em 23.7px,-264.6px 24px,-190.6px 29px,-144.6px 24px,-268.6px 29px,-208.6px 37px,-186.6px 40px,-159.6px 33px,-245.6px 14px,-287.6px 19px,-257.6px 10px,-266.6px 19px,-178.6px 9px,-133.6px 17px,-156.6px 17px,-184.6px 29px,-205.6px 20px,-226.6px 15px,-138.6px 13px,-111.6px 19px,453.8px 37px,487.8px 32px,461.8px 56px,445.8px 56px,491.8px 45px,465.2px 39px,475.8px 14px,458.8px 1px,478.8px 34px,463.8px 41px,447.8px 45px,491.8px 7px,504.8px 32px,492.8px 35px,510.8px 27px,503.8px 35px,-93.8px 40px,-124.8px 35px,-66.8px 27px,-94.8px 61px,-76.8px 56px,-111px 53.6px,-119.7px 47px,-47.7px 38.5px,-91.5px 46.9px,-73.8px 41.9px,-90.8px 14px,-87.8px 10px,-88.8px 5px,-65.8px 42px,-74.8px 43px,-92.8px 48px,-109.8px 43px,-69.8px 41px,-109.8px 46px,-121.8px 17px,-118.8px 42px,-133.8px 33.2px,-136.8px 26px,-62.8px 9px,-46.8px 32px,-32.5px 35.5px,-255.4px 28px,-389px 30.6px,-244.4px 39px,-258.4px 37px,-272.4px 31px,-175.4px 31px,-269.4px 17px,-378.4px 14px,-350.4px 17px,-387.4px 22px,-406.4px 17px,-317.4px 14px,-290.6px 19.9px,-335.4px 19px,-249.4px 10px,-226.4px 19px,-242.4px 29px,-256.4px 25px,-270.4px 20px,-177.4px 13px,-149.4px 19px,-173.4px 22px,-199.4px 19px,-359.6px 49px,-388.6px 32px,-360.1px 67.2px,-349.9px 66.5px,-367.6px 63px,-358.1px 58.6px,-365.3px 51.4px,-348.6px 58px,-358.6px 59px,-365.6px 52px,-368.6px 38px,-384.6px 11px,-393.2px 31.4px,-396.9px 26.2px,-377.2px 41px,-398.2px 34px,-372px 57.7px,-387px 52.1px,-360.2px 50px,-396.2px 45.5px,-405.5px 39.8px,-369.9px 48.2px,-385px 43px,-369.2px 17px,-372.2px 19px,-373.2px 6px,-358.2px 40px,-370.2px 48px,-385.2px 44px,-395.2px 17px,-395.2px 37px,-404.2px 34px,-409.2px 27px,-409.2px 16px,-414.9px 26.3px,-417.7px 23.3px,300.6px 51px,275.6px 45px,303.6px 69px,291px 64.7px,314.8px 65.8px,281.6px 58px,267.6px 53px,306.3px 58.3px,293.2px 54.8px,316.7px 56.8px,309.6px 34px,282.6px 30px,298.6px 16px,305.6px 27px,303.6px 5px,321.6px 49px,316.6px 57px,305.6px 59px,292.6px 56px,326.6px 32px,319.6px 39px,279.6px 25px,279.6px 11px,283.6px 48px,268.6px 43px,261.6px 27px,-339.4px 49px,-318.4px 34px,-354.4px 36px,-331.5px 59.3px,-329.8px 51.9px,-329.4px 17px,-332.4px 17px,-336.4px 31px,-335.4px 12px,-324.4px 48px,-330.4px 53px,-343.4px 52px,-322.1px 39.4px,-347.4px 45px,-351.4px 39.9px,-315.4px 20px,-314.4px 15px,-307.4px 32px,-302.4px 26.4px,-305.9px 31.6px,-352.4px 25px,-301.2px 28.7px,479.2px 31px,511.2px 29px,537.2px 35px,470.2px 46.1px,509.6px 39.5px,536.6px 50.1px,548.6px 49.2px,527.9px 45.1px,48em 43.6px,48em 42.5px,540.2px 19px,483.2px 12px,501.2px 32px,471.2px 42px,466.2px 34px,465.5px 24px,515.2px 15px,511.2px 30px,541.2px 15px,541.2px 11px,549.2px 43px,537.2px 45px,527.2px 36px,558.2px 33px,529.2px 39px,577.2px 18px,599.2px 20px,361.6px 44px,381.6px 37px,342.6px 32px,368.3px 56.3px,356.1px 52.6px,376.3px 50.3px,381.4px 45.8px,370.3px 46.9px,358.1px 43.5px,34.5em 44.4px,367.6px 31px,371.6px 20px,364.6px 26px,364.6px 15px,377.6px 45px,369.6px 48px,357.6px 44px,353.6px 39px,349.6px 31px,384.6px 24px,383.6px 16px,382.6px 39px,396.7px 30.3px,393.1px 34.2px,344.6px 22px,344.6px 18px,338.5px 30.8px,395.6px 20px,330px 27px,421.2px 32px,436.2px 29px,407.3px 26.5px,425.5px 40.1px,427.1px 32.9px,427.2px 21px,424.2px 16px,426.2px 34px,433.1px 35.6px,416.2px 35px,437.2px 16px,440.1px 32.3px,448.1px 24.8px,447.5px 27.2px,444.4px 32.1px,409.2px 19px,404px 29.3px,-147.8px 32px,-148.8px 22px,-143.8px 17px,0 10px,775.8px 44.4px,127.3px 42.7px,-428.6px 37.2px,-156.5px 43.2px,301.2px 48px,319.6px 45px,336.6px 45.6px,51.5em 51.8px,322.2px 39px,319.1px 39px,303.2px 34px,311.8px 52.8px,295.7px 52.2px,291.8px 42px,321.2px 38px,338.2px 37px,346.2px 41.6px,344.5px 49.7px,333px 48.9px,293px 40px,-1231.7px 47.5px,-1216.2px 48px,138em 54.6px,-1203.2px 41px,-1206.2px 41.2px,-1213.2px 36px,-1201.2px 44.4px,-1204.2px 54px,-1223.2px 55px,-1183.2px 41px,351px 84px,376px 70px,361px 101px,363.7px 88.7px,348.1px 87.2px,361px 66px,368px 40px,356px 45px,373px 79px,363px 90px,347px 88px,340px 79px,379px 55px,379px 47px,327px 41px,-239.2px 58px,-219.2px 58px,-237.5px 69.6px,-235.7px 61.4px,-234.2px 42px,-236.2px 42px,-236.2px 36px,-236.2px 62px,-223.6px 58.3px,-246.2px 58px,-217.2px 46px,-217.2px 40px,-207.3px 45.5px,-257.2px 41px,377.2px 68px,353.2px 65px,388.2px 86px,355.6px 79.7px,391.2px 71.4px,371px 71.8px,387.2px 48px,375.2px 42px,382.2px 41px,384.2px 33px,390.2px 73px,370.2px 73px,401.2px 69px,357.2px 43px,356.2px 35px,357.2px 71px,342.2px 63px,341.2px 43px,335.8px 52.1px,419.5px 51.1px,-1259.2px 67px,-1252.2px 84px,-1249.9px 72px,-1268.5px 68.1px,-1249.2px 48px,-1249.2px 43px,-1254.2px 42px,-1254.2px 33px,-1238.2px 64px,-1250.2px 73px,-1269.2px 69px,-1270.2px 68px,-1280.2px 42px,-1294.2px 55px,-1225.2px 40px,-1214.2px 47px,-277.2px 63px,-277.2px 46px,-283.2px 44px,-269.2px 39px,-305.2px 45px,-335.8px 54.2px,169.4px 61px,152.4px 55px,174px 73.7px,175.7px 66.2px,164.2px 61.1px,176.4px 48px,177.4px 46px,173.4px 44px,173.4px 41px,175.4px 67px,187.9px 62.4px,163.4px 62px,154.4px 45px,154.4px 43px,146.3px 58.4px,144.1px 48.6px,194.4px 47px,127.2px 49.1px,1285.6px 67px,138em 61.7px,-1288.2px 47px,1288.6px 52px,1288.6px 41px,1278.6px 62px,1274px 50.3px,415.2px 72px,436.2px 67px,417.9px 82.8px,419.6px 75.1px,432.2px 49px,419.2px 56px,418.2px 42px,419.2px 76px,408.2px 66px,439.2px 55px,438.2px 45px,447.7px 58.8px,446.2px 48px,361.4px 57.4px,362.1px 50.7px,361.2px 49.6px,362.4px 51px,39.5em 57.1px,356.9px 53.8px,356.5px 49.6px,39.5em 55.9px,39.5em 55.3px,396.4px 68px,417.4px 58px,399.4px 81px,401.4px 70.9px,404.4px 52px,403.4px 49px,400.4px 46px,402.4px 44px,400.4px 72px,389.4px 70px,419.4px 44px,433.8px 53.6px,378.4px 48px,361.4px 62.3px,364.2px 64.1px,357.8px 61.2px,368.8px 56.4px,199.4px 66px,245.4px 64px,214.4px 48px,216.4px 49px,209.4px 49px,207.4px 41px,251.4px 46px,-26.8px 70px,-6.8px 69px,-28.8px 83px,-8.9px 76.9px,-26.3px 72.6px,31.5em 70.4px,-19.8px 57px,-20.8px 50px,-22.8px 52px,-23.8px 41px,-26.8px 74px,-36.8px 71px,-4.8px 56px,-4.8px 45px,-7.8px 70px,7.6px 54.1px,3.2px 63px,-43.8px 47px,-52.1px 64.7px,-57px 55.2px,692.4px 61.7px,720.2px 62px,691.3px 65.6px,734.2px 53px,697.2px 52px,693.2px 57px,723.2px 51px,685.5px 54.7px,428.2px 60.6px,492px 61px,532.8px 59.3px,479.4px 63.5px,481.4px 54.4px,500px 51px,515px 53px,507.1px 52.6px,433px 53px,470px 53px,496px 48px,481px 55px,537px 49px,-53.8px 71px,-37.1px 70.1px,-56.7px 80.2px,-55.1px 73.1px,-48.8px 53px,-50.8px 57px,-50.8px 49px,-55.8px 74px,-59.8px 67px,-65.8px 49px,-65.8px 50px,-74.3px 65.3px,61.6px 62.7px,85.2px 64px,56px 64.9px,70.2px 67px,98.2px 54px,113.2px 54px,103.8px 53.4px,29.2px 53px,66.2px 54px,57.2px 57px,92.2px 51px,116.2px 56px,72.2px 57px,158.2px 52px,191.2px 53px,7.6px 55.6px,478px 80px,466px 73px,481px 54px,481px 66px,480px 59px,468px 62px,468px 56px,468px 52px,460.6px 71.1px,495px 57px,500.9px 63px,457.9px 58.8px,457.8px 54.4px,61.5em 62.5px,61.5em 60.4px,46.2px 78px,62.2px 69px,22em 70.8px,52.2px 55px,50.2px 61px,50.2px 50px,39.2px 72px,65.2px 58px,34.2px 51px,27.1px 67.5px,20.6px 59.9px,447.4px 55px,446.4px 55px,435.4px 56px,457.4px 56px,660.7px 67.2px,666.8px 62px,663.2px 61px,671.7px 61px,0 10px,-674px 59px,-673px 55px,-674px 68px,270.8px 76px,279.8px 60px,277.8px 52px,311.8px 58px,-379px 62px,-388px 62px,-398px 61px,-423px 62px,-410px 62px,317.6px 65px,314.8px 63.6px,292.6px 63px,316.6px 62px,337.6px 62px,-710px 85px,-690px 63px,-702px 61px,-656px 62px,722px 58px,262.6px 64px,257.6px 63px,256.6px 60px,277.6px 67px,246.6px 80px,228.6px 63px,288.6px 62px,312.4px 67.8px,-348px 81px,-343px 65px,-342px 61px,-374px 65px,-309px 64px,-389.6px 65px,-366px 66px,-363px 62px,-349px 70px,-376px 74px,-387px 66px,-342px 65px,-399px 65px,65.8px 77px,56.8px 67px,46.2px 66.7px,-52.2px 67px,16.8px 67px,72.8px 62px,46.8px 68px,144.8px 67px,292.6px 66px,288.6px 60px,308.6px 71px,280.6px 76px,257.6px 66px,319.6px 61px,234.1px 79.2px,-70.4px 66px,-5.2px 68px,.8px 66px,-19.2px 69px,763.4px 79px,749.4px 70px,740.9px 69.3px,651.4px 68px,704.4px 69px,770.4px 69px,830.4px 69px,-323px 71px,-325.9px 70.5px,-325px 69px,-304px 70px,209.6px 71px,207.6px 70px,629.3px 72.4px,628.1px 71.3px,628.1px 71.8px,786.4px 69px,43px 79.6px,45.6px 73px,342.6px 73px,347.6px 71px,362.6px 79px,342.6px 86px,327.6px 71px,0 40px,-638.4px 91px,-685.7px 84.8px,-745.4px 76px,-605.4px 75px,-506.4px 75px,-634.4px 75px,-682.4px 76px,-654.4px 75px,-681.4px 75px,-681.4px 83px,-747.4px 85px,-768.4px 74px,-725.4px 72px,-593.9px 72.7px,-676.4px 73px,-744.4px 73px,-573.4px 73px,396.9px 87.5px,401.1px 88.5px,288.8px 79px,329.8px 80px,467.8px 78px,402.8px 80px,405.8px 80px,345.8px 81px,277.8px 80px,-166.8px 81px,-106.9px 76.3px,-205.8px 67px,29.2px 66px,-163.8px 68px,-103.8px 69px,-141.8px 68px,359.3px 79.7px,331.6px 79.7px,291.2px 68px,425.2px 72px,559.1px 71.2px,366.2px 70px,336.2px 70px,-487.6px 88px,-509.1px 85.4px,-690.6px 78px,-593.6px 78px,-475.6px 76px,-481.6px 78px,-506.6px 78px,115.4px 87.4px,7px 86.9px,-70.4px 80px,18.6px 78px,74.6px 77px,133.3px 79.2px,121.6px 79px,10.6px 79px,153.6px 78px,0 0;
  background-repeat: repeat-x;
}

#footer:after {
  content: "\2726   sweet dreams, since 2008   \2726";
  display: block;
  margin-top: 14px;
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-size: 9.5px;
  letter-spacing: .32em;
  text-transform: uppercase;
  white-space: pre;
  color: #d9d2f2;
}

#main.stats-index dl.statistics,
#bookmark-form dl,
#bookmark-form fieldset dl,
form.filters dl,
form.filters dd,
#main div.wrapper,
fieldset,
.listbox,
fieldset fieldset.listbox {
  overflow: visible;
}

.listbox,
fieldset fieldset.listbox {
  display: flow-root;
}

fieldset dl {
  margin: 4px -4px;
  padding: 4px;
}

li.picture.blurb {
  padding-left: 114px;
}

li.picture.blurb .header {
  min-height: 60px;
  padding-bottom: 10px;
  border-bottom: 1px solid rgba(159,153,194,.35);
}

li.picture.blurb .header div.icon,
li.picture.blurb .header p.icon,
.index .picture .icon {
  position: absolute;
  top: 32px;
  left: 36px;
  float: none;
  width: 58px;
  height: 58px;
  margin: 0;
  padding: 0;
}

li.picture.blurb .header .icon a {
  display: block;
  border: 0;
}

li.picture.blurb .header .icon img,
.picture .icon img {
  position: static;
  display: block;
  width: 52px;
  height: 52px;
  margin: 3px;
  border-radius: 50%;
}

li.picture.blurb .header h4.heading {
  order: 1;
}

li.picture.blurb .header h5.heading {
  order: 2;
  flex: 0 0 100%;
  margin: 2px 0 0;
  font-family: Palatino,"Palatino Linotype","Book Antiqua","Iowan Old Style",Georgia,serif;
  font-style: italic;
  font-size: 14px;
  font-weight: 400;
  color: #857ca6;
}

#main div.post.comment fieldset > p:not(.notice):not(.footnote):not(.submit):not(.character_counter) {
  clear: none;
  margin: 0;
  padding: 0;
}

#main div.post.comment label.landmark {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  margin: 0;
}

#main div.post.comment p.footnote span.symbol {
  vertical-align: middle;
}

#comments_placeholder {
  margin-top: 26px;
}

.datetime abbr,
.posted abbr {
  border: 0;
  text-decoration: none;
  cursor: inherit;
}