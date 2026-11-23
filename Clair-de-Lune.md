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
  box-shadow: none;
}

#header #login,
#header .dropdown,
#header #login .user {
  background: transparent;
}

#header>nav:last-of-type {
  order: 1;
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
  padding: 6px;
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
  background-color: rgba(255,255,255,0);
  background-image: linear-gradient(rgba(240,213,140,0),rgba(240,213,140,0)),linear-gradient(rgba(240,213,140,0),rgba(240,213,140,0)),linear-gradient(rgba(240,213,140,0),rgba(240,213,140,0)),linear-gradient(rgba(240,213,140,0),rgba(240,213,140,0));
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
  background-image: radial-gradient(circle closest-side,#fffaf0 0,#e9c46a 45%,rgba(217,178,95,0) 100%),radial-gradient(closest-side,rgba(208,168,69,.95),rgba(208,168,69,0)),radial-gradient(closest-side,rgba(208,168,69,.95),rgba(208,168,69,0)),radial-gradient(circle closest-side,rgba(233,196,106,.45) 0,rgba(233,196,106,0) 100%);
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
  background: linear-gradient(135deg,#d9d3f0 0,#ffffff 50%,#e9d3a6 100%);
}

#header #greeting img.icon {
  display: block;
  width: 26px;
  height: 26px;
  border-radius: 50%;
  background: #fdfbff;
}

#header #greeting .user {
  display: inline-block;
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
  background: linear-gradient(180deg,#ffffff 0,#f6f1fc 100%);
  box-shadow: inset 0 1px 0 #ffffff,0 4px 10px -6px rgba(70,59,120,.5);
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
  background: linear-gradient(180deg,#efe9fd 0,#dcd2f6 100%);
  box-shadow: inset 0 1px 0 #ffffff,0 4px 10px -6px rgba(70,59,120,.5);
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
  background: linear-gradient(180deg,#6f68b0 0,#46418a 60%,#33306c 100%);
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
  color: #ffffff;
}

img[src*="lockblue"],
img[src*="lockred"],
img[src*="lockblack"] {
  box-sizing: content-box;
  width: 0;
  height: 0;
  margin: 0 0 0 7px;
  padding: 7.5px;
  border: 0;
  border-radius: 4px;
  vertical-align: -3px;
  background-image: conic-gradient(from 164deg at 50% 0,#fffaf0 0 32deg,rgba(255,250,240,0) 32deg),radial-gradient(circle closest-side,#fffaf0 0,#fffaf0 70%,rgba(255,250,240,0) 100%),linear-gradient(160deg,#c3b4ea 0,#7e6fc0 100%);
  background-size: 4px 5px,4.6px 4.6px,100% 100%;
  background-position: 5.5px 6.8px,5.2px 3.9px,0 0;
  background-repeat: no-repeat,no-repeat,no-repeat;
  box-shadow: inset 0 0 0 1px rgba(201,168,94,.75),inset 0 0 0 2px rgba(255,255,255,.45),0 1px 2px rgba(60,40,90,.25);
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  font-size: 25px;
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
  vertical-align: -3px;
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
  color: #ffffff;
}

.required-tags span.rating-general-audience:before {
  content: "G";
  background: linear-gradient(160deg,#a9d6b6 0,#6aa682 100%);
}

.required-tags span.rating-teen:before {
  content: "T";
  background: linear-gradient(160deg,#acb9ec 0,#6f80c9 100%);
}

.required-tags span.rating-mature:before {
  content: "M";
  background: linear-gradient(160deg,#f2c58c 0,#cf8c45 100%);
}

.required-tags span.rating-explicit:before {
  content: "E";
  background: linear-gradient(160deg,#e48ea3 0,#a63a58 100%);
}

.required-tags span.rating-notrated:before {
  content: "?";
  background: linear-gradient(160deg,#d5d0e4 0,#9d96b8 100%);
}

.required-tags span.warning-no:before {
  content: "\2713";
  background: linear-gradient(160deg,#ffffff 0,#ece6f6 100%);
  font-size: 12px;
  color: #8a7fc0;
}

.required-tags span.warning-choosenotto:before {
  content: "?";
  background: linear-gradient(160deg,#f6d79a 0,#d9a24f 100%);
}

.required-tags span.warning-yes:before {
  content: "!";
  background: linear-gradient(160deg,#ef9fb3 0,#b8476f 100%);
}

.required-tags span.category-femslash:before {
  content: "F/F";
  background: linear-gradient(160deg,#f2b8cb 0,#d27596 100%);
  font-size: 8px;
}

.required-tags span.category-het:before {
  content: "F/M";
  background: linear-gradient(160deg,#cdb9ef 0,#9a7fd1 100%);
  font-size: 8px;
}

.required-tags span.category-gen:before {
  content: "Gen";
  background: linear-gradient(160deg,#b9e0c5 0,#79b48f 100%);
  font-size: 8px;
}

.required-tags span.category-slash:before {
  content: "M/M";
  background: linear-gradient(160deg,#b4c9f1 0,#7393d6 100%);
  font-size: 8px;
}

.required-tags span.category-multi:before {
  content: "\2726";
  background: conic-gradient(from 200deg at 50% 50%,#f2b8cb 0,#cdb9ef 25%,#b4c9f1 50%,#b9e0c5 75%,#f2b8cb 100%),linear-gradient(160deg,#ffffff 0,#ffffff 100%);
  font-size: 11px;
}

.required-tags span.category-other:before {
  content: "\2026";
  background: linear-gradient(160deg,#d5d0e4 0,#9d96b8 100%);
  font-size: 11px;
}

.required-tags span.category-none:before {
  content: "\2013";
  background: linear-gradient(160deg,#ffffff 0,#ece6f6 100%);
  font-size: 11px;
  color: #9d96b8;
}

.required-tags span.complete-yes:before {
  content: "\2726";
  background: linear-gradient(160deg,#f6dfa0 0,#c99a42 100%);
  font-size: 12px;
}

.required-tags span.complete-no:before {
  content: "\2026";
  background: linear-gradient(135deg,rgba(246,223,160,0) 0,rgba(246,223,160,0) 50%,#e9c97f 50%),linear-gradient(160deg,#ffffff 0,#ffffff 100%);
  font-size: 12px;
  color: #8a6a2e;
}

.required-tags span.external-work:before {
  content: "\2197";
  background: linear-gradient(160deg,#d8d2ea 0,#a59dc4 100%);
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
  background: linear-gradient(135deg,#d9d3f0 0,#ffffff 50%,#e9d3a6 100%);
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
  background-image: radial-gradient(circle at 50% 50%,#6a5fb0 0,#6a5fb0 3px,rgba(106,95,176,0) 3.6px),radial-gradient(circle at 50% 50%,rgba(106,95,176,0) 5.6px,#6a5fb0 6.1px,#6a5fb0 7.3px,rgba(106,95,176,0) 7.8px);
}

li.bookmark p.status span.rec,
.bookmark p.status .rec {
  background-image: radial-gradient(circle at 50% 50%,#ffffff 0,#ffffff 2.4px,#b35488 2.9px,#b35488 7.6px,rgba(179,84,136,0) 8.1px);
}

li.bookmark p.status span.private,
.bookmark p.status .private,
li.bookmark p.status span.hidden,
.bookmark p.status .hidden {
  background-image: radial-gradient(circle at 50% 50%,rgba(133,124,166,0) 3.6px,#857ca6 4.1px,#857ca6 5.4px,rgba(133,124,166,0) 5.9px);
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
  background-image: linear-gradient(90deg,rgba(40,20,10,.38) 0,rgba(40,20,10,.38) 17.0%,rgba(40,20,10,0) 31.0%,rgba(40,20,10,0) 69.0%,rgba(40,20,10,.38) 83.0%,rgba(40,20,10,.38) 100%),linear-gradient(180deg,#a77d2c 0,#d6ae5a 18%,#f7e5a8 42%,#e6c679 58%,#c19845 82%,#97712c 100%);
}

li.bookmark.blurb>p.status span.private {
  background-image: linear-gradient(90deg,rgba(30,15,60,.38) 0,rgba(30,15,60,.38) 17.0%,rgba(30,15,60,0) 31.0%,rgba(30,15,60,0) 69.0%,rgba(30,15,60,.38) 83.0%,rgba(30,15,60,.38) 100%),linear-gradient(180deg,#6c58a6 0,#9a87cf 18%,#e4dbf7 42%,#bdaee5 58%,#8d79c4 82%,#67539e 100%);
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
  background-image: linear-gradient(90deg,rgba(159,153,194,0) 0,rgba(159,153,194,.45) 22%,rgba(159,153,194,.45) 78%,rgba(159,153,194,0) 100%);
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
  background-image: linear-gradient(90deg,rgba(40,20,10,.38) 0,rgba(40,20,10,.38) 18.0%,rgba(40,20,10,0) 28.0%,rgba(40,20,10,0) 72.0%,rgba(40,20,10,.38) 82.0%,rgba(40,20,10,.38) 100%),linear-gradient(180deg,#a77d2c 0,#d6ae5a 18%,#f7e5a8 42%,#e6c679 58%,#c19845 82%,#97712c 100%);
}

ol.bookmark.index li.short.blurb .header p.status span.private {
  background-image: linear-gradient(90deg,rgba(30,15,60,.38) 0,rgba(30,15,60,.38) 18.0%,rgba(30,15,60,0) 28.0%,rgba(30,15,60,0) 72.0%,rgba(30,15,60,.38) 82.0%,rgba(30,15,60,.38) 100%),linear-gradient(180deg,#6c58a6 0,#9a87cf 18%,#e4dbf7 42%,#bdaee5 58%,#8d79c4 82%,#67539e 100%);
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
  background: linear-gradient(180deg,#f3eefb 0,#efe8fa 100%);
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  font-family: Didot,"Bodoni 72","Bodoni MT","Big Caslon","Hoefler Text",Georgia,serif;
  font-style: italic;
  font-size: 34px;
  letter-spacing: 0;
  line-height: 1.3;
  text-align: center;
  color: #463b78;
  text-transform: none;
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
  background: radial-gradient(circle closest-side,rgba(159,153,194,0) 0,rgba(159,153,194,0) 74%,rgba(159,153,194,.7) 80%,rgba(159,153,194,.7) 96%,rgba(159,153,194,0) 100%);
  box-shadow: none;
}

#outer form.filters [type="checkbox"]:checked+.indicator:before,
#outer form.filters [type="radio"]:checked+.indicator:before {
  background-image: radial-gradient(circle 2.2px at 2.2px 2.2px,rgba(255,255,255,.95) 0,rgba(255,255,255,.5) 45%,rgba(255,255,255,0) 100%),radial-gradient(ellipse 4px 2.6px at 4px 2.6px,rgba(190,220,255,.5) 0,rgba(190,220,255,0) 100%),radial-gradient(circle 9px at 4.8px 4.4px,#fffefa 0,#fdeeee 32%,#f2d8dd 72%,#d9bcc9 100%);
  background-size: 4.4px 4.4px,8px 5.2px,14px 14px;
  background-position: 2.4px 2px,4.6px 8.2px,0 0;
  background-repeat: no-repeat;
  background-color: transparent;
  box-shadow: 0 1px 2px rgba(70,59,120,.35),0 0 5px rgba(251,239,210,.8);
}

#outer form.filters .exclude [type="checkbox"]:checked+.indicator:before {
  background-image: radial-gradient(circle 2.2px at 2.2px 2.2px,rgba(255,255,255,.95) 0,rgba(255,255,255,.5) 45%,rgba(255,255,255,0) 100%),radial-gradient(ellipse 4px 2.6px at 4px 2.6px,rgba(170,230,210,.4) 0,rgba(170,230,210,0) 100%),radial-gradient(circle 9px at 4.8px 4.4px,#9696b0 0,#5c5a80 30%,#343058 70%,#1e1b3a 100%);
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
  background: linear-gradient(180deg,#f4f0fa 0,#ffffff 22%,#fbf9ff 85%,#ebe5f5 100%);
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
  background: linear-gradient(180deg,#f4f0fa 0,#ffffff 22%,#fbf9ff 85%,#ebe5f5 100%);
  box-shadow: inset 0 0 0 1px rgba(120,110,160,.35),inset 0 -3px 0 #e2dbef,0 2px 4px -2px rgba(40,30,80,.4);
  color: #463b78;
}

#outer ol.pagination li span.current,
#outer ol.pagination li .current {
  transform: translate(0,3px);
  background: linear-gradient(180deg,#e2daf3 0,#efe9fa 25%,#e4dbf4 100%);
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
  background: linear-gradient(180deg,#2a2550 0,#3b3470 80%,#4d4588 100%);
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
  background: linear-gradient(180deg,#e9e3f3 0,#f7f4fc 100%);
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
  background: linear-gradient(180deg,#e9e3f3 0,#f7f4fc 100%);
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
  background-image: radial-gradient(circle 1.9px at 40px 30px,rgba(169,159,212,.5) 0,rgba(169,159,212,.3) .65px,rgba(169,159,212,0) 1.9px),radial-gradient(circle 1.6px at 150px 120px,rgba(169,159,212,.4) 0,rgba(169,159,212,.24) .5px,rgba(169,159,212,0) 1.6px),radial-gradient(circle 1.7px at 110px 150px,rgba(217,167,199,.45) 0,rgba(217,167,199,.27) .55px,rgba(217,167,199,0) 1.7px),linear-gradient(180deg,#ede7f6 0,#f7e9f1 100%);
  background-size: 211px 157px,211px 157px,157px 199px,auto;
  background-position: 0 0,0 0,0 0,0 0;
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
  background-image: radial-gradient(ellipse 170px 5.5px at 140px 24px,rgba(255,226,238,.1) 0,rgba(255,226,238,.05) 45%,rgba(255,226,238,0) 100%),radial-gradient(ellipse 110px 3.6px at 360px 40px,rgba(255,226,238,.085) 0,rgba(255,226,238,.043) 45%,rgba(255,226,238,0) 100%),radial-gradient(ellipse 190px 6.5px at 430px 18px,rgba(255,226,238,.07) 0,rgba(255,226,238,.035) 45%,rgba(255,226,238,0) 100%),radial-gradient(ellipse 120px 3px at 90px 44px,rgba(255,226,238,.07) 0,rgba(255,226,238,.035) 45%,rgba(255,226,238,0) 100%),radial-gradient(circle 1.5px at 40px 22px,rgba(255,255,255,.95) 0,rgba(255,255,255,.57) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 1.2px at 120px 64px,rgba(236,240,255,.8) 0,rgba(236,240,255,.48) 32%,rgba(236,240,255,0) 100%),radial-gradient(circle 1.4px at 22px 108px,rgba(255,246,226,.85) 0,rgba(255,246,226,.51) 32%,rgba(255,246,226,0) 100%),radial-gradient(circle 1px at 150px 36px,rgba(255,255,255,.7) 0,rgba(255,255,255,.42) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 1.1px at 80px 132px,rgba(232,238,255,.7) 0,rgba(232,238,255,.42) 32%,rgba(232,238,255,0) 100%),radial-gradient(circle 1.7px at 200px 88px,rgba(255,250,236,.9) 0,rgba(255,250,236,.54) 32%,rgba(255,250,236,0) 100%),radial-gradient(circle .9px at 60px 52px,rgba(255,255,255,.6) 0,rgba(255,255,255,.36) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 1px at 240px 118px,rgba(255,244,230,.65) 0,rgba(255,244,230,.39) 32%,rgba(255,244,230,0) 100%),radial-gradient(circle 1px at 90px 170px,rgba(255,255,255,.55) 0,rgba(255,255,255,.33) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 1.1px at 30px 210px,rgba(240,242,255,.5) 0,rgba(240,242,255,.3) 32%,rgba(240,242,255,0) 100%),radial-gradient(circle .9px at 160px 196px,rgba(255,248,236,.45) 0,rgba(255,248,236,.27) 32%,rgba(255,248,236,0) 100%),radial-gradient(circle 1px at 70px 240px,rgba(255,255,255,.42) 0,rgba(255,255,255,.252) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 1.2px at 200px 156px,rgba(236,240,255,.55) 0,rgba(236,240,255,.33) 32%,rgba(236,240,255,0) 100%),radial-gradient(circle .9px at 100px 300px,rgba(255,255,255,.32) 0,rgba(255,255,255,.192) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle .9px at 40px 330px,rgba(255,246,236,.28) 0,rgba(255,246,236,.168) 32%,rgba(255,246,236,0) 100%),radial-gradient(circle 1px at 210px 280px,rgba(255,255,255,.34) 0,rgba(255,255,255,.204) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 6.08px at 250px 40px,#fffcf0 0,rgba(255,252,240,.85) 12%,rgba(255,252,240,.22) 30%,rgba(255,252,240,0) 100%),radial-gradient(circle 5.76px at 90px 92px,rgba(236,242,255,.95) 0,rgba(236,242,255,.807) 12%,rgba(236,242,255,.209) 30%,rgba(236,242,255,0) 100%),radial-gradient(circle 150px at 150px 150px,rgba(255,241,214,.3) 0,rgba(255,241,214,.12) 45%,rgba(255,241,214,0) 100%),linear-gradient(180deg,#2b2c69 0,#44478f 26%,#7470b2 52%,#ad97cb 72%,#e2bdd6 88%,#efd2e2 100%);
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
  background-image: linear-gradient(180deg,rgba(237,231,246,0) 0,#ede7f6 24px),radial-gradient(ellipse 76px 9px at 420.3px 9.5px,rgba(244,239,250,.374),rgba(244,239,250,.299) 35%,rgba(244,239,250,.112) 70%,rgba(244,239,250,0)),radial-gradient(ellipse 90.4px 13px at 416.2px 13.5px,rgba(244,239,250,.343),rgba(244,239,250,.274) 35%,rgba(244,239,250,.103) 70%,rgba(244,239,250,0)),radial-gradient(ellipse 87.4px 9.4px at 418.4px 9.9px,rgba(244,239,250,.305),rgba(244,239,250,.244) 35%,rgba(244,239,250,.091) 70%,rgba(244,239,250,0)),radial-gradient(ellipse 86.8px 10.7px at 422px 11.2px,rgba(244,239,250,.489),rgba(244,239,250,.391) 35%,rgba(244,239,250,.147) 70%,rgba(244,239,250,0)),radial-gradient(ellipse 22px 13px at 371px 13px,#fff5,#0000),radial-gradient(ellipse 14px 9px at 350px 9px,#fff4,#0000),radial-gradient(ellipse 10px 6px at 384px 6px,#fff6,#0000),radial-gradient(ellipse 8.5px 5px at 369.4px 5px,#fff5,#0000),radial-gradient(ellipse 9px 5px at 360px 5px,#fff4,#0000),radial-gradient(ellipse 6.6px 3.8px at 345.5px 3.8px,#fff5,#0000),radial-gradient(ellipse 4.7px 2.7px at 339.4px 2.7px,#fff3,#0000),radial-gradient(ellipse 9.5px 3.3px at 386.6px 3.3px,rgba(206,195,230,.21),#0000),radial-gradient(ellipse 7.9px 2.8px at 371.6px 2.8px,rgba(206,195,230,.25),#0000),radial-gradient(ellipse 8.7px 3px at 362.1px 3px,rgba(206,195,230,.18),#0000),radial-gradient(ellipse 21px 14px at 381px 14px,rgba(206,195,230,.18),#0000),radial-gradient(ellipse 14px 9px at 357px 9px,rgba(206,195,230,.18),#0000),radial-gradient(ellipse 29px 14px at 374px 14px,rgba(206,195,230,.36),#0000),radial-gradient(ellipse 29px 8px at 370px 8px,#ebe6f6 20%,#0000),radial-gradient(circle 27px at 376px 27px,#ebe6f6 81%,#0000),radial-gradient(ellipse 30px 29px at 376px 29px,#ebe6f6 82%,#0000),radial-gradient(circle 10px at 393px 10px,#ebe6f6 75%,#0000),radial-gradient(circle 12px at 386px 12px,#ebe6f6 80%,#0000),radial-gradient(circle 10px at 371px 10px,#ebe6f6 76%,#0000),radial-gradient(circle 11px at 361px 11px,#ebe6f6 78%,#0000),radial-gradient(circle 7px at 399px 7px,#ebe6f6 20%,#0000),radial-gradient(circle 9px at 399px 9px,#ebe6f6 48%,#0000),radial-gradient(circle 9px at 359px 9px,#ebe6f6 74%,#0000),radial-gradient(circle 17px at 354px 17px,#ebe6f6 70%,#0000),radial-gradient(ellipse 22px 21px at 353px 21px,#ebe6f6 75%,#0000),radial-gradient(circle 8px at 357px 8px,#ebe6f6 69%,#0000),radial-gradient(circle 8px at 347px 8px,#ebe6f6 69%,#0000),radial-gradient(circle 5px at 340px 5px,#ebe6f6 56%,#0000),radial-gradient(circle 6px at 336px 6px,#ebe6f6 32%,#0000),radial-gradient(circle 6px at 336px 6px,#ebe6f6 20%,#0000),radial-gradient(ellipse 12px 7px at 305px 7px,#fff5,#0000),radial-gradient(ellipse 15px 9px at 330px 9px,#fff4,#0000),radial-gradient(ellipse 12px 7px at 351px 7px,#fff4,#0000),radial-gradient(ellipse 13px 5px at 364px 5px,#fff3,#0000),radial-gradient(ellipse 5.5px 3.2px at 322.1px 3.2px,#fff4,#0000),radial-gradient(ellipse 4.7px 2.7px at 345.7px 2.7px,#fff5,#0000),radial-gradient(ellipse 4.8px 1.7px at 299.4px 1.7px,rgba(203,192,228,.15),#0000),radial-gradient(ellipse 12px 8px at 311px 8px,rgba(203,192,228,.18),#0000),radial-gradient(ellipse 14px 9px at 336px 9px,rgba(203,192,228,.18),#0000),radial-gradient(ellipse 12px 7px at 356px 7px,rgba(203,192,228,.18),#0000),radial-gradient(ellipse 41px 9px at 342px 9px,rgba(203,192,228,.36),#0000),radial-gradient(circle 15px at 308px 15px,#ede8f6 51%,#0000),radial-gradient(ellipse 18px 16px at 308px 16px,#ede8f6 55%,#0000),radial-gradient(circle 6px at 299px 6px,#ede8f6 45%,#0000),radial-gradient(circle 4.7px at 294.1px 4.7px,#ede8f6 20%,#0000),radial-gradient(circle 18px at 333px 18px,#ede8f6 59%,#0000),radial-gradient(ellipse 21px 20px at 334px 20px,#ede8f6 63%,#0000),radial-gradient(circle 5px at 347px 5px,#ede8f6 39%,#0000),radial-gradient(circle 6px at 323px 6px,#ede8f6 48%,#0000),radial-gradient(circle 14px at 354px 14px,#ede8f6 49%,#0000),radial-gradient(ellipse 17px 15px at 354px 15px,#ede8f6 52%,#0000),radial-gradient(circle 4.5px at 364.5px 4.5px,#ede8f6 26%,#0000),radial-gradient(ellipse 16px 11px at 367px 11px,#ede8f6 32%,#0000),radial-gradient(ellipse 34px 21px at 407px 21px,#fff5,#0000),radial-gradient(ellipse 27px 11px at 451px 11px,#fff3,#0000),radial-gradient(ellipse 27px 13px at 355px 13px,#fff3,#0000),radial-gradient(ellipse 17px 10px at 419px 10px,#fff4,#0000),radial-gradient(ellipse 16px 9px at 394px 9px,#fff5,#0000),radial-gradient(ellipse 13px 7px at 384px 7px,#fff4,#0000),radial-gradient(ellipse 15px 9px at 462px 9px,#fff3,#0000),radial-gradient(ellipse 13px 7px at 364px 7px,#fff3,#0000),radial-gradient(ellipse 7.4px 4.3px at 507.9px 4.3px,#fff2,#0000),radial-gradient(ellipse 16px 5px at 423px 5px,rgba(210,200,232,.22),#0000),radial-gradient(ellipse 15px 5px at 398px 5px,rgba(210,200,232,.18),#0000),radial-gradient(ellipse 11.7px 4.1px at 387.1px 4.1px,rgba(210,200,232,.26),#0000),radial-gradient(ellipse 33px 22px at 423px 22px,rgba(210,200,232,.18),#0000),radial-gradient(ellipse 27px 11px at 464px 11px,rgba(210,200,232,.18),#0000),radial-gradient(ellipse 26px 13px at 367px 13px,rgba(210,200,232,.18),#0000),radial-gradient(ellipse 89px 21px at 430px 21px,rgba(210,200,232,.36),#0000),radial-gradient(ellipse 87px 14px at 422px 14px,#eee9f7 48%,#0000),radial-gradient(circle 41px at 415px 41px,#eee9f7 89%,#0000),radial-gradient(ellipse 52px 48px at 415px 48px,#eee9f7 91%,#0000),radial-gradient(circle 20px at 422px 20px,#eee9f7 90%,#0000),radial-gradient(circle 19px at 397px 19px,#eee9f7 89%,#0000),radial-gradient(circle 12px at 458px 12px,#eee9f7 66%,#0000),radial-gradient(circle 19px at 447px 19px,#eee9f7 90%,#0000),radial-gradient(circle 15px at 386px 15px,#eee9f7 86%,#0000),radial-gradient(circle 15px at 374px 15px,#eee9f7 76%,#0000),radial-gradient(ellipse 34px 22px at 458px 22px,#eee9f7 80%,#0000),radial-gradient(circle 10px at 481px 10px,#eee9f7 81%,#0000),radial-gradient(circle 17px at 464px 17px,#eee9f7 88%,#0000),radial-gradient(ellipse 33px 26px at 362px 26px,#eee9f7 83%,#0000),radial-gradient(circle 15px at 366px 15px,#eee9f7 87%,#0000),radial-gradient(circle 12px at 341px 12px,#eee9f7 84%,#0000),radial-gradient(ellipse 20px 14px at 496px 14px,#eee9f7 68%,#0000),radial-gradient(circle 9px at 509px 9px,#eee9f7 69%,#0000),radial-gradient(ellipse 32px 20px at 424px 20px,#fff6,#0000),radial-gradient(ellipse 21px 13px at 387px 13px,#fff4,#0000),radial-gradient(ellipse 24px 10px at 463px 10px,#fff4,#0000),radial-gradient(ellipse 17px 10px at 415px 10px,#fff6,#0000),radial-gradient(ellipse 15px 8px at 438px 8px,#fff6,#0000),radial-gradient(ellipse 13px 8px at 454px 8px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 383px 6px,#fff4,#0000),radial-gradient(ellipse 10px 6px at 487px 6px,#fff3,#0000),radial-gradient(ellipse 5.5px 3.2px at 360.4px 3.2px,#fff2,#0000),radial-gradient(ellipse 15px 5px at 419px 5px,rgba(208,198,231,.2),#0000),radial-gradient(ellipse 13.5px 4.7px at 441.3px 4.7px,rgba(208,198,231,.26),#0000),radial-gradient(ellipse 12.1px 4.2px at 457.7px 4.2px,rgba(208,198,231,.19),#0000),radial-gradient(ellipse 31px 20px at 439px 20px,rgba(208,198,231,.18),#0000),radial-gradient(ellipse 20px 13px at 396px 13px,rgba(208,198,231,.18),#0000),radial-gradient(ellipse 62px 22px at 434px 22px,rgba(208,198,231,.36),#0000),radial-gradient(ellipse 61px 14px at 427px 14px,#eee9f7 23%,#0000),radial-gradient(circle 39px at 432px 39px,#eee9f7 83%,#0000),radial-gradient(ellipse 45px 42px at 434px 42px,#eee9f7 84%,#0000),radial-gradient(circle 15px at 457px 15px,#eee9f7 77%,#0000),radial-gradient(circle 17px at 440px 17px,#eee9f7 82%,#0000),radial-gradient(circle 19px at 418px 19px,#eee9f7 84%,#0000),radial-gradient(circle 17px at 404px 17px,#eee9f7 71%,#0000),radial-gradient(circle 13px at 470px 13px,#eee9f7 55%,#0000),radial-gradient(circle 15px at 457px 15px,#eee9f7 80%,#0000),radial-gradient(circle 25px at 392px 25px,#eee9f7 73%,#0000),radial-gradient(ellipse 29px 27px at 391px 27px,#eee9f7 75%,#0000),radial-gradient(circle 12px at 385px 12px,#eee9f7 74%,#0000),radial-gradient(circle 11px at 375px 11px,#eee9f7 71%,#0000),radial-gradient(circle 6px at 367px 6px,#eee9f7 20%,#0000),radial-gradient(ellipse 29px 21px at 469px 21px,#eee9f7 68%,#0000),radial-gradient(circle 12px at 489px 12px,#eee9f7 65%,#0000),radial-gradient(ellipse 17px 12px at 373px 12px,#eee9f7 45%,#0000),radial-gradient(circle 6px at 361px 6px,#eee9f7 52%,#0000),radial-gradient(ellipse 42px 18px at 419px 18px,#fff3,#0000),radial-gradient(ellipse 30px 11px at 463px 11px,#fff2,#0000),radial-gradient(ellipse 24px 9px at 374px 9px,#fff2,#0000),radial-gradient(ellipse 16px 9px at 419px 9px,#fff2,#0000),radial-gradient(ellipse 11px 7px at 440px 7px,#fff3,#0000),radial-gradient(ellipse 12px 7px at 457px 7px,#fff3,#0000),radial-gradient(ellipse 9px 5px at 367px 5px,#fff2,#0000),radial-gradient(ellipse 41px 18px at 439px 18px,rgba(206,197,231,.18),#0000),radial-gradient(ellipse 29px 11px at 477px 11px,rgba(206,197,231,.18),#0000),radial-gradient(ellipse 76px 19px at 447px 19px,rgba(206,197,231,.36),#0000),radial-gradient(ellipse 74px 10px at 440px 10px,#eae5f6 20%,#0000),radial-gradient(ellipse 52px 35px at 429px 35px,#eae5f6 65%,#0000),radial-gradient(circle 13px at 459px 13px,#eae5f6 58%,#0000),radial-gradient(circle 13px at 442px 13px,#eae5f6 57%,#0000),radial-gradient(circle 19px at 422px 19px,#eae5f6 71%,#0000),radial-gradient(circle 13px at 398px 13px,#eae5f6 58%,#0000),radial-gradient(ellipse 36px 21px at 470px 21px,#eae5f6 42%,#0000),radial-gradient(ellipse 29px 19px at 380px 19px,#eae5f6 35%,#0000),radial-gradient(circle 11px at 368px 11px,#eae5f6 48%,#0000),radial-gradient(ellipse 29px 10px at 500px 10px,#eae5f6 20%,#0000),radial-gradient(ellipse 34.8px 3.2px at 495.5px 3.2px,rgba(234,229,246,.58),rgba(234,229,246,.46) 35%,rgba(234,229,246,.17) 70%,#0000),radial-gradient(ellipse 13px 5px at 461px 5px,#fff4,#0000),radial-gradient(ellipse 13.6px 4.2px at 487.7px 4.2px,#fff3,#0000),radial-gradient(ellipse 11px 7px at 512px 7px,#fff4,#0000),radial-gradient(ellipse 5px 2.9px at 475px 2.9px,#fff4,#0000),radial-gradient(ellipse 5.6px 3.2px at 512.2px 3.2px,#fff4,#0000),radial-gradient(ellipse 5.2px 1.8px at 513.7px 1.8px,rgba(207,197,230,.15),#0000),radial-gradient(ellipse 3.3px 1.2px at 506.1px 1.2px,rgba(207,197,230,.14),#0000),radial-gradient(ellipse 13px 5px at 467px 5px,rgba(207,197,230,.18),#0000),radial-gradient(ellipse 11px 7px at 517px 7px,rgba(207,197,230,.18),#0000),radial-gradient(ellipse 37px 6px at 492px 6px,rgba(207,197,230,.36),#0000),radial-gradient(ellipse 16px 10px at 464px 10px,#eee9f7 30%,#0000),radial-gradient(circle 6px at 476px 6px,#eee9f7 44%,#0000),radial-gradient(ellipse 17px 8px at 491px 8px,#eee9f7 20%,#0000),radial-gradient(circle 14px at 515px 14px,#eee9f7 48%,#0000),radial-gradient(circle 16px at 515px 16px,#eee9f7 54%,#0000),radial-gradient(circle 6px at 513px 6px,#eee9f7 50%,#0000),radial-gradient(circle 3.4px at 527.9px 3.4px,#eee9f7 20%,#0000),radial-gradient(circle 3.6px at 527.9px 3.6px,#eee9f7 20%,#0000),radial-gradient(circle 3.6px at 525px 3.6px,#eee9f7 20%,#0000),radial-gradient(circle 4.1px at 505.8px 4.1px,#eee9f7 21%,#0000),radial-gradient(circle 4.3px at 502.4px 4.3px,#eee9f7 20%,#0000),radial-gradient(ellipse 10px 2.9px at 342.6px 2.9px,#fff4,#0000),radial-gradient(ellipse 10.3px 2.5px at 356.7px 2.5px,#fff4,#0000),radial-gradient(ellipse 7.9px 3.4px at 375.8px 3.4px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 388px 6px,#fff6,#0000),radial-gradient(ellipse 3.3px 1.2px at 382.4px 1.2px,rgba(204,193,229,.14),#0000),radial-gradient(ellipse 32px 5px at 370px 5px,rgba(204,193,229,.36),#0000),radial-gradient(ellipse 31.5px 4px at 367.6px 4px,#ece7f6 20%,#0000),radial-gradient(ellipse 12px 6px at 345px 6px,#ece7f6 20%,#0000),radial-gradient(ellipse 13px 5px at 359px 5px,#ece7f6 20%,#0000),radial-gradient(ellipse 10px 7px at 378px 7px,#ece7f6 20%,#0000),radial-gradient(circle 12px at 390px 12px,#ece7f6 42%,#0000),radial-gradient(ellipse 14px 13px at 390px 13px,#ece7f6 43%,#0000),radial-gradient(circle 2.7px at 401.5px 2.7px,#ece7f6 20%,#0000),radial-gradient(circle 3.2px at 401.5px 3.2px,#ece7f6 20%,#0000),radial-gradient(circle 3.9px at 398.5px 3.9px,#ece7f6 20%,#0000),radial-gradient(circle 4.2px at 382.2px 4.2px,#ece7f6 22%,#0000),radial-gradient(circle 2.6px at 378.2px 2.6px,#ece7f6 20%,#0000),radial-gradient(ellipse 16px 3.2px at 341px 3.2px,rgba(236,231,246,.48),rgba(236,231,246,.38) 35%,rgba(236,231,246,.14) 70%,#0000),radial-gradient(ellipse 26px 16px at 417px 16px,#fff6,#0000),radial-gradient(ellipse 17px 11px at 388px 11px,#fff4,#0000),radial-gradient(ellipse 16px 10px at 451px 10px,#fff4,#0000),radial-gradient(ellipse 12px 7px at 426px 7px,#fff5,#0000),radial-gradient(ellipse 13px 7px at 410px 7px,#fff4,#0000),radial-gradient(ellipse 13px 8px at 440px 8px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 390px 5px,#fff4,#0000),radial-gradient(ellipse 8.3px 4.8px at 464.1px 4.8px,#fff2,#0000),radial-gradient(ellipse 11.4px 4px at 429.5px 4px,rgba(208,196,229,.18),#0000),radial-gradient(ellipse 11.7px 4.1px at 413.4px 4.1px,rgba(208,196,229,.22),#0000),radial-gradient(ellipse 12.5px 4.4px at 443.3px 4.4px,rgba(208,196,229,.19),#0000),radial-gradient(ellipse 25px 16px at 429px 16px,rgba(208,196,229,.18),#0000),radial-gradient(ellipse 17px 11px at 396px 11px,rgba(208,196,229,.18),#0000),radial-gradient(ellipse 16px 10px at 458px 10px,rgba(208,196,229,.18),#0000),radial-gradient(ellipse 51px 19px at 424px 19px,rgba(208,196,229,.36),#0000),radial-gradient(ellipse 50px 10px at 419px 10px,#efe7f5 20%,#0000),radial-gradient(circle 31px at 424px 31px,#efe7f5 82%,#0000),radial-gradient(ellipse 38px 35px at 424px 35px,#efe7f5 84%,#0000),radial-gradient(circle 16px at 442px 16px,#efe7f5 81%,#0000),radial-gradient(circle 14px at 429px 14px,#efe7f5 82%,#0000),radial-gradient(circle 15px at 413px 15px,#efe7f5 82%,#0000),radial-gradient(circle 12px at 400px 12px,#efe7f5 64%,#0000),radial-gradient(circle 9px at 455px 9px,#efe7f5 44%,#0000),radial-gradient(circle 10px at 448px 10px,#efe7f5 73%,#0000),radial-gradient(circle 21px at 392px 21px,#efe7f5 73%,#0000),radial-gradient(ellipse 25px 24px at 393px 24px,#efe7f5 76%,#0000),radial-gradient(circle 11px at 392px 11px,#efe7f5 76%,#0000),radial-gradient(circle 7px at 379px 7px,#efe7f5 60%,#0000),radial-gradient(circle 6px at 374px 6px,#efe7f5 20%,#0000),radial-gradient(circle 19px at 455px 19px,#efe7f5 71%,#0000),radial-gradient(circle 22px at 455px 22px,#efe7f5 73%,#0000),radial-gradient(circle 10px at 466px 10px,#efe7f5 69%,#0000),radial-gradient(circle 5px at 473px 5px,#efe7f5 20%,#0000),radial-gradient(circle 6px at 473px 6px,#efe7f5 20%,#0000),radial-gradient(circle 7px at 467px 7px,#efe7f5 62%,#0000),radial-gradient(circle 12px at 375px 12px,#efe7f5 51%,#0000),radial-gradient(ellipse 13px 12px at 374px 12px,#efe7f5 54%,#0000),radial-gradient(circle 4.9px at 367.1px 4.9px,#efe7f5 47%,#0000),radial-gradient(circle 3.6px at 364.1px 3.6px,#efe7f5 20%,#0000),radial-gradient(ellipse 23px 14px at 490px 14px,#fff5,#0000),radial-gradient(ellipse 16px 10px at 523px 10px,#fff4,#0000),radial-gradient(ellipse 13px 7px at 460px 7px,#fff3,#0000),radial-gradient(ellipse 9px 5px at 496px 5px,#fff5,#0000),radial-gradient(ellipse 11px 6px at 484px 6px,#fff6,#0000),radial-gradient(ellipse 11px 6px at 506px 6px,#fff4,#0000),radial-gradient(ellipse 8.3px 4.8px at 530.1px 4.8px,#fff5,#0000),radial-gradient(ellipse 5.8px 3.4px at 538.5px 3.4px,#fff4,#0000),radial-gradient(ellipse 6.6px 3.8px at 451.6px 3.8px,#fff3,#0000),radial-gradient(ellipse 8.8px 3.1px at 498px 3.1px,rgba(212,201,232,.25),#0000),radial-gradient(ellipse 10.3px 3.6px at 487.2px 3.6px,rgba(212,201,232,.22),#0000),radial-gradient(ellipse 9.9px 3.4px at 509px 3.4px,rgba(212,201,232,.21),#0000),radial-gradient(ellipse 22px 14px at 500px 14px,rgba(212,201,232,.18),#0000),radial-gradient(ellipse 16px 10px at 531px 10px,rgba(212,201,232,.18),#0000),radial-gradient(ellipse 46px 14px at 502px 14px,rgba(212,201,232,.36),#0000),radial-gradient(ellipse 45px 8px at 497px 8px,#ede6f5 20%,#0000),radial-gradient(circle 28px at 495px 28px,#ede6f5 82%,#0000),radial-gradient(ellipse 32px 31px at 496px 31px,#ede6f5 84%,#0000),radial-gradient(circle 12px at 508px 12px,#ede6f5 81%,#0000),radial-gradient(circle 11px at 497px 11px,#ede6f5 79%,#0000),radial-gradient(circle 13px at 486px 13px,#ede6f5 82%,#0000),radial-gradient(circle 12px at 517px 12px,#ede6f5 78%,#0000),radial-gradient(circle 11px at 481px 11px,#ede6f5 79%,#0000),radial-gradient(circle 7px at 471px 7px,#ede6f5 36%,#0000),radial-gradient(circle 20px at 527px 20px,#ede6f5 75%,#0000),radial-gradient(circle 22px at 527px 22px,#ede6f5 77%,#0000),radial-gradient(circle 8px at 541px 8px,#ede6f5 63%,#0000),radial-gradient(circle 10px at 532px 10px,#ede6f5 76%,#0000),radial-gradient(circle 6px at 544px 6px,#ede6f5 20%,#0000),radial-gradient(circle 5px at 545px 5px,#ede6f5 20%,#0000),radial-gradient(circle 7px at 540px 7px,#ede6f5 66%,#0000),radial-gradient(ellipse 16px 13px at 463px 13px,#ede6f5 62%,#0000),radial-gradient(circle 8px at 453px 8px,#ede6f5 63%,#0000),radial-gradient(ellipse 5.9px 3.6px at 475.7px 3.6px,#fff5,#0000),radial-gradient(ellipse 8.3px 4.8px at 480.7px 4.8px,rgba(204,193,229,.36),#0000),radial-gradient(ellipse 8.1px 4px at 479.5px 4px,#ece7f6 20%,#0000),radial-gradient(circle 7px at 477px 7px,#ece7f6 20%,#0000),radial-gradient(circle 9px at 477px 9px,#ece7f6 20%,#0000),radial-gradient(circle 1.9px at 483px 1.9px,#ece7f6 20%,#0000),radial-gradient(circle 1.9px at 470.9px 1.9px,#ece7f6 20%,#0000),radial-gradient(circle 1.5px at 470.1px 1.5px,#ece7f6 20%,#0000),radial-gradient(circle 5px at 484px 5px,#ece7f6 20%,#0000),radial-gradient(circle 6px at 484px 6px,#ece7f6 20%,#0000),radial-gradient(circle 1.4px at 489px 1.4px,#ece7f6 20%,#0000),radial-gradient(circle 1.4px at 487.3px 1.4px,#ece7f6 20%,#0000),radial-gradient(ellipse 27.9px 5px at 354px 5px,#fff3,#0000),radial-gradient(ellipse 28px 6px at 413px 6px,#fff4,#0000),radial-gradient(ellipse 48px 10px at 487px 10px,#fff5,#0000),radial-gradient(ellipse 25px 6px at 533px 6px,#fff4,#0000),radial-gradient(ellipse 5.3px 3.1px at 389.5px 3.1px,#fff2,#0000),radial-gradient(ellipse 10px 6px at 409px 6px,#fff3,#0000),radial-gradient(ellipse 15px 9px at 469px 9px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 491px 6px,#fff5,#0000),radial-gradient(ellipse 15px 9px at 518px 9px,#fff4,#0000),radial-gradient(ellipse 4.9px 2.9px at 564.9px 2.9px,#fff2,#0000),radial-gradient(ellipse 14.2px 5px at 473.3px 5px,rgba(205,195,230,.11),#0000),radial-gradient(ellipse 27px 5px at 367px 5px,rgba(205,195,230,.18),#0000),radial-gradient(ellipse 27px 7px at 426px 7px,rgba(205,195,230,.18),#0000),radial-gradient(ellipse 47px 10px at 509px 10px,rgba(205,195,230,.18),#0000),radial-gradient(ellipse 25px 6px at 545px 6px,rgba(205,195,230,.18),#0000),radial-gradient(ellipse 141px 10px at 432px 10px,rgba(205,195,230,.36),#0000),radial-gradient(ellipse 139px 6px at 418px 6px,#ebe6f6 20%,#0000),radial-gradient(ellipse 34px 7px at 301px 7px,#ebe6f6 20%,#0000),radial-gradient(ellipse 34px 10px at 361px 10px,#ebe6f6 41%,#0000),radial-gradient(circle 6px at 390px 6px,#ebe6f6 57%,#0000),radial-gradient(circle 5px at 331px 5px,#ebe6f6 50%,#0000),radial-gradient(ellipse 34px 13px at 420px 13px,#ebe6f6 54%,#0000),radial-gradient(circle 11px at 411px 11px,#ebe6f6 76%,#0000),radial-gradient(ellipse 58px 20px at 499px 20px,#ebe6f6 71%,#0000),radial-gradient(circle 14px at 544px 14px,#ebe6f6 81%,#0000),radial-gradient(circle 18px at 521px 18px,#ebe6f6 85%,#0000),radial-gradient(circle 12px at 493px 12px,#ebe6f6 78%,#0000),radial-gradient(circle 18px at 472px 18px,#ebe6f6 85%,#0000),radial-gradient(circle 15px at 451px 15px,#ebe6f6 82%,#0000),radial-gradient(ellipse 31px 11px at 539px 11px,#ebe6f6 47%,#0000),radial-gradient(circle 6px at 566px 6px,#ebe6f6 53%,#0000),radial-gradient(ellipse 25px 15px at 481px 15px,#fff6,#0000),radial-gradient(ellipse 17px 10px at 515px 10px,#fff4,#0000),radial-gradient(ellipse 15px 9px at 489px 9px,#fff4,#0000),radial-gradient(ellipse 11px 6px at 473px 6px,#fff5,#0000),radial-gradient(ellipse 8.4px 4.9px at 464.6px 4.9px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 519px 5px,#fff4,#0000),radial-gradient(ellipse 13.8px 4.8px at 492.4px 4.8px,rgba(210,197,230,.2),#0000),radial-gradient(ellipse 9.8px 3.4px at 475.7px 3.4px,rgba(210,197,230,.22),#0000),radial-gradient(ellipse 7.8px 2.7px at 466.8px 2.7px,rgba(210,197,230,.23),#0000),radial-gradient(ellipse 25px 16px at 493px 16px,rgba(210,197,230,.18),#0000),radial-gradient(ellipse 17px 11px at 523px 11px,rgba(210,197,230,.18),#0000),radial-gradient(ellipse 37px 15px at 503px 15px,rgba(210,197,230,.36),#0000),radial-gradient(ellipse 36px 8px at 498px 8px,#ede4f3 20%,#0000),radial-gradient(circle 31px at 487px 31px,#ede4f3 79%,#0000),radial-gradient(ellipse 36px 35px at 486px 35px,#ede4f3 81%,#0000),radial-gradient(circle 15px at 506px 15px,#ede4f3 77%,#0000),radial-gradient(circle 17px at 491px 17px,#ede4f3 83%,#0000),radial-gradient(circle 12px at 475px 12px,#ede4f3 76%,#0000),radial-gradient(circle 10px at 466px 10px,#ede4f3 70%,#0000),radial-gradient(circle 12px at 458px 12px,#ede4f3 51%,#0000),radial-gradient(circle 21px at 519px 21px,#ede4f3 68%,#0000),radial-gradient(ellipse 25px 23px at 519px 23px,#ede4f3 71%,#0000),radial-gradient(circle 8px at 532px 8px,#ede4f3 57%,#0000),radial-gradient(circle 11px at 520px 11px,#ede4f3 72%,#0000),radial-gradient(circle 5px at 538.9px 5px,#ede4f3 20%,#0000),radial-gradient(circle 7px at 538px 7px,#ede4f3 20%,#0000),radial-gradient(circle 8px at 531px 8px,#ede4f3 64%,#0000),radial-gradient(ellipse 25px 15px at 423px 15px,#fff5,#0000),radial-gradient(ellipse 14px 8px at 392px 8px,#fff3,#0000),radial-gradient(ellipse 17px 10px at 450px 10px,#fff3,#0000),radial-gradient(ellipse 12px 7px at 422px 7px,#fff4,#0000),radial-gradient(ellipse 12px 7px at 440px 7px,#fff4,#0000),radial-gradient(ellipse 6.5px 3.8px at 405.8px 3.8px,#fff3,#0000),radial-gradient(ellipse 5.2px 3px at 397.1px 3px,#fff2,#0000),radial-gradient(ellipse 5.7px 3.3px at 469.1px 3.3px,#fff3,#0000),radial-gradient(ellipse 11.3px 3.9px at 425.3px 3.9px,rgba(207,197,231,.15),#0000),radial-gradient(ellipse 11.3px 3.9px at 443px 3.9px,rgba(207,197,231,.12),#0000),radial-gradient(ellipse 24px 16px at 434px 16px,rgba(207,197,231,.18),#0000),radial-gradient(ellipse 13px 9px at 398px 9px,rgba(207,197,231,.18),#0000),radial-gradient(ellipse 16px 11px at 458px 11px,rgba(207,197,231,.18),#0000),radial-gradient(ellipse 51px 16px at 426px 16px,rgba(207,197,231,.36),#0000),radial-gradient(ellipse 50px 10px at 421px 10px,#eae5f6 20%,#0000),radial-gradient(circle 30px at 429px 30px,#eae5f6 74%,#0000),radial-gradient(ellipse 34px 31px at 428px 31px,#eae5f6 75%,#0000),radial-gradient(circle 9px at 451px 9px,#eae5f6 42%,#0000),radial-gradient(circle 14px at 442px 14px,#eae5f6 75%,#0000),radial-gradient(circle 14px at 424px 14px,#eae5f6 75%,#0000),radial-gradient(circle 9px at 407px 9px,#eae5f6 49%,#0000),radial-gradient(circle 11px at 447px 11px,#eae5f6 67%,#0000),radial-gradient(circle 8px at 407px 8px,#eae5f6 53%,#0000),radial-gradient(circle 17px at 395px 17px,#eae5f6 53%,#0000),radial-gradient(ellipse 20px 18px at 396px 18px,#eae5f6 56%,#0000),radial-gradient(circle 6px at 398px 6px,#eae5f6 41%,#0000),radial-gradient(circle 4.8px at 383px 4.8px,#eae5f6 26%,#0000),radial-gradient(circle 6px at 380px 6px,#eae5f6 20%,#0000),radial-gradient(circle 20px at 454px 20px,#eae5f6 62%,#0000),radial-gradient(ellipse 23px 21px at 454px 21px,#eae5f6 62%,#0000),radial-gradient(circle 4.5px at 473.7px 4.5px,#eae5f6 20%,#0000),radial-gradient(circle 4.5px at 473.8px 4.5px,#eae5f6 20%,#0000),radial-gradient(circle 7px at 470px 7px,#eae5f6 47%,#0000),radial-gradient(ellipse 13px 7px at 380px 7px,#eae5f6 20%,#0000),radial-gradient(ellipse 7px 3.7px at 484.3px 3.7px,rgba(234,229,246,.71),rgba(234,229,246,.57) 35%,rgba(234,229,246,.21) 70%,#0000),radial-gradient(ellipse 10px 5px at 483px 5px,rgba(234,229,246,.86),rgba(234,229,246,.69) 35%,rgba(234,229,246,.26) 70%,#0000),radial-gradient(ellipse 6.9px 4.9px at 478.1px 4.9px,rgba(234,229,246,.88),rgba(234,229,246,.71) 35%,rgba(234,229,246,.27) 70%,#0000),radial-gradient(ellipse 11px 6px at 473px 6px,rgba(234,229,246,.77),rgba(234,229,246,.62) 35%,rgba(234,229,246,.23) 70%,#0000),radial-gradient(ellipse 21.3px 3.6px at 470.1px 3.6px,rgba(234,229,246,.47),rgba(234,229,246,.37) 35%,rgba(234,229,246,.14) 70%,#0000),radial-gradient(ellipse 29px 6px at 309px 6px,#fff3,#0000),radial-gradient(ellipse 25px 4.4px at 370.8px 4.4px,#fff3,#0000),radial-gradient(ellipse 26px 9px at 439px 9px,#fff4,#0000),radial-gradient(ellipse 27px 6px at 511px 6px,#fff3,#0000),radial-gradient(ellipse 7.7px 4.5px at 305.4px 4.5px,#fff4,#0000),radial-gradient(ellipse 6.6px 3.8px at 357.5px 3.8px,#fff2,#0000),radial-gradient(ellipse 10px 6px at 450px 6px,#fff3,#0000),radial-gradient(ellipse 11px 6px at 436px 6px,#fff3,#0000),radial-gradient(ellipse 11px 7px at 422px 7px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 519px 6px,#fff3,#0000),radial-gradient(ellipse 9px 5px at 493px 5px,#fff3,#0000),radial-gradient(ellipse 6.8px 4px at 543.6px 4px,#fff2,#0000),radial-gradient(ellipse 9.1px 3.2px at 452.5px 3.2px,rgba(205,194,229,.1),#0000),radial-gradient(ellipse 29px 6px at 322px 6px,rgba(205,194,229,.18),#0000),radial-gradient(ellipse 24.4px 4.6px at 382.4px 4.6px,rgba(205,194,229,.18),#0000),radial-gradient(ellipse 26px 10px at 451px 10px,rgba(205,194,229,.18),#0000),radial-gradient(ellipse 26px 7px at 523px 7px,rgba(205,194,229,.18),#0000),radial-gradient(ellipse 125px 8px at 425px 8px,rgba(205,194,229,.36),#0000),radial-gradient(ellipse 123px 5px at 415px 5px,#ece7f6 20%,#0000),radial-gradient(ellipse 36px 11px at 316px 11px,#ece7f6 49%,#0000),radial-gradient(circle 9px at 344px 9px,#ece7f6 70%,#0000),radial-gradient(circle 9px at 307px 9px,#ece7f6 71%,#0000),radial-gradient(circle 9px at 288px 9px,#ece7f6 71%,#0000),radial-gradient(ellipse 31px 9px at 377px 9px,#ece7f6 35%,#0000),radial-gradient(circle 4.6px at 403.8px 4.6px,#ece7f6 44%,#0000),radial-gradient(circle 8px at 359px 8px,#ece7f6 66%,#0000),radial-gradient(ellipse 32px 18px at 445px 18px,#ece7f6 69%,#0000),radial-gradient(circle 13px at 468px 13px,#ece7f6 81%,#0000),radial-gradient(circle 11px at 452px 11px,#ece7f6 77%,#0000),radial-gradient(circle 13px at 438px 13px,#ece7f6 80%,#0000),radial-gradient(circle 13px at 424px 13px,#ece7f6 81%,#0000),radial-gradient(ellipse 33px 13px at 517px 13px,#ece7f6 55%,#0000),radial-gradient(circle 8px at 545px 8px,#ece7f6 67%,#0000),radial-gradient(circle 11px at 521px 11px,#ece7f6 77%,#0000),radial-gradient(circle 10px at 495px 10px,#ece7f6 75%,#0000),radial-gradient(ellipse 19px 12px at 318px 12px,#fff7,#0000),radial-gradient(ellipse 14px 8px at 347px 8px,#fff4,#0000),radial-gradient(ellipse 11px 7px at 289px 7px,#fff4,#0000),radial-gradient(ellipse 7.5px 4.4px at 317.5px 4.4px,#fff7,#0000),radial-gradient(ellipse 7.6px 4.4px at 327.7px 4.4px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 310px 5px,#fff7,#0000),radial-gradient(ellipse 7px 4.1px at 346.8px 4.1px,#fff4,#0000),radial-gradient(ellipse 7px 2.4px at 319.5px 2.4px,rgba(208,196,230,.2),#0000),radial-gradient(ellipse 7px 2.5px at 329.7px 2.5px,rgba(208,196,230,.22),#0000),radial-gradient(ellipse 8.6px 3px at 312.3px 3px,rgba(208,196,230,.26),#0000),radial-gradient(ellipse 19px 12px at 327px 12px,rgba(208,196,230,.18),#0000),radial-gradient(ellipse 14px 9px at 353px 9px,rgba(208,196,230,.18),#0000),radial-gradient(ellipse 39px 16px at 327px 16px,rgba(208,196,230,.36),#0000),radial-gradient(ellipse 39px 10px at 323px 10px,#eee6f4 20%,#0000),radial-gradient(circle 23px at 323px 23px,#eee6f4 73%,#0000),radial-gradient(ellipse 27px 24px at 323px 24px,#eee6f4 74%,#0000),radial-gradient(circle 11px at 337px 11px,#eee6f4 65%,#0000),radial-gradient(circle 9px at 329px 9px,#eee6f4 67%,#0000),radial-gradient(circle 9px at 319px 9px,#eee6f4 67%,#0000),radial-gradient(circle 11px at 312px 11px,#eee6f4 73%,#0000),radial-gradient(circle 9px at 309px 9px,#eee6f4 68%,#0000),radial-gradient(circle 17px at 350px 17px,#eee6f4 63%,#0000),radial-gradient(circle 20px at 351px 20px,#eee6f4 68%,#0000),radial-gradient(circle 8px at 348px 8px,#eee6f4 64%,#0000),radial-gradient(circle 6px at 366px 6px,#eee6f4 20%,#0000),radial-gradient(circle 4.4px at 366.8px 4.4px,#eee6f4 20%,#0000),radial-gradient(circle 7px at 362px 7px,#eee6f4 60%,#0000),radial-gradient(circle 14px at 292px 14px,#eee6f4 54%,#0000),radial-gradient(circle 16px at 293px 16px,#eee6f4 60%,#0000),radial-gradient(circle 4.6px at 284.4px 4.6px,#eee6f4 38%,#0000),radial-gradient(circle 4.4px at 280.7px 4.4px,#eee6f4 20%,#0000),radial-gradient(circle 4.7px at 281.3px 4.7px,#eee6f4 20%,#0000),radial-gradient(ellipse 18px 11px at 366px 11px,#fff5,#0000),radial-gradient(ellipse 14px 8px at 345px 8px,#fff4,#0000),radial-gradient(ellipse 14px 6px at 394px 6px,#fff3,#0000),radial-gradient(ellipse 8.2px 4.8px at 371.2px 4.8px,#fff4,#0000),radial-gradient(ellipse 7.8px 4.5px at 356.2px 4.5px,#fff3,#0000),radial-gradient(ellipse 9px 5px at 383px 5px,#fff4,#0000),radial-gradient(ellipse 7.8px 4.5px at 347px 4.5px,#fff5,#0000),radial-gradient(ellipse 5.4px 3.1px at 337.7px 3.1px,#fff3,#0000),radial-gradient(ellipse 5.6px 3.3px at 408.4px 3.3px,#fff3,#0000),radial-gradient(ellipse 7.6px 2.7px at 373.3px 2.7px,rgba(207,195,229,.18),#0000),radial-gradient(ellipse 7.2px 2.5px at 358.2px 2.5px,rgba(207,195,229,.23),#0000),radial-gradient(ellipse 8.3px 2.9px at 385.5px 2.9px,rgba(207,195,229,.18),#0000),radial-gradient(ellipse 18px 12px at 375px 12px,rgba(207,195,229,.18),#0000),radial-gradient(ellipse 13px 9px at 351px 9px,rgba(207,195,229,.18),#0000),radial-gradient(ellipse 41px 13px at 374px 13px,rgba(207,195,229,.36),#0000),radial-gradient(ellipse 40px 6px at 370px 6px,#ede5f4 20%,#0000),radial-gradient(circle 22px at 371px 22px,#ede5f4 71%,#0000),radial-gradient(ellipse 28px 27px at 370px 27px,#ede5f4 76%,#0000),radial-gradient(circle 10px at 385px 10px,#ede5f4 69%,#0000),radial-gradient(circle 10px at 373px 10px,#ede5f4 69%,#0000),radial-gradient(circle 9px at 358px 9px,#ede5f4 67%,#0000),radial-gradient(circle 6px at 393px 6px,#ede5f4 20%,#0000),radial-gradient(circle 7px at 390px 7px,#ede5f4 56%,#0000),radial-gradient(circle 17px at 348px 17px,#ede5f4 61%,#0000),radial-gradient(ellipse 20px 18px at 349px 18px,#ede5f4 64%,#0000),radial-gradient(circle 9px at 348px 9px,#ede5f4 67%,#0000),radial-gradient(circle 6px at 339px 6px,#ede5f4 53%,#0000),radial-gradient(circle 6px at 334px 6px,#ede5f4 20%,#0000),radial-gradient(ellipse 17px 11px at 398px 11px,#ede5f4 43%,#0000),radial-gradient(circle 7px at 409px 7px,#ede5f4 55%,#0000),radial-gradient(circle 9px at 334px 9px,#ede5f4 24%,#0000),radial-gradient(ellipse 10px 9px at 334px 9px,#ede5f4 29%,#0000),radial-gradient(circle 3.4px at 328.3px 3.4px,#ede5f4 20%,#0000),radial-gradient(circle 2.3px at 325.5px 2.3px,#ede5f4 20%,#0000),radial-gradient(circle 3.1px at 326.3px 3.1px,#ede5f4 20%,#0000),radial-gradient(ellipse 20px 12px at 407px 12px,#fff6,#0000),radial-gradient(ellipse 17px 10px at 382px 10px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 410px 6px,#fff5,#0000),radial-gradient(ellipse 8.5px 4.9px at 397.4px 4.9px,#fff5,#0000),radial-gradient(ellipse 7.6px 4.4px at 421.2px 4.4px,#fff6,#0000),radial-gradient(ellipse 10px 6px at 388px 6px,#fff7,#0000),radial-gradient(ellipse 9px 5px at 374px 5px,#fff4,#0000),radial-gradient(ellipse 8.9px 3.1px at 412.7px 3.1px,rgba(210,197,230,.26),#0000),radial-gradient(ellipse 7.9px 2.8px at 399.6px 2.8px,rgba(210,197,230,.21),#0000),radial-gradient(ellipse 7.1px 2.5px at 423.1px 2.5px,rgba(210,197,230,.22),#0000),radial-gradient(ellipse 19px 12px at 416px 12px,rgba(210,197,230,.18),#0000),radial-gradient(ellipse 16px 10px at 389px 10px,rgba(210,197,230,.18),#0000),radial-gradient(ellipse 33px 17px at 405px 17px,rgba(210,197,230,.36),#0000),radial-gradient(ellipse 32px 8px at 401px 8px,#efe6f4 20%,#0000),radial-gradient(circle 24px at 412px 24px,#efe6f4 73%,#0000),radial-gradient(circle 29px at 410px 29px,#efe6f4 78%,#0000),radial-gradient(circle 10px at 428px 10px,#efe6f4 52%,#0000),radial-gradient(circle 9px at 423px 9px,#efe6f4 67%,#0000),radial-gradient(circle 11px at 412px 11px,#efe6f4 74%,#0000),radial-gradient(circle 10px at 399px 10px,#efe6f4 71%,#0000),radial-gradient(circle 8px at 432px 8px,#efe6f4 20%,#0000),radial-gradient(circle 8px at 433px 8px,#efe6f4 27%,#0000),radial-gradient(circle 11px at 426px 11px,#efe6f4 74%,#0000),radial-gradient(circle 20px at 386px 20px,#efe6f4 68%,#0000),radial-gradient(ellipse 22px 21px at 386px 21px,#efe6f4 70%,#0000),radial-gradient(circle 11px at 390px 11px,#efe6f4 74%,#0000),radial-gradient(circle 10px at 375px 10px,#efe6f4 72%,#0000),radial-gradient(circle 5px at 368px 5px,#efe6f4 20%,#0000),radial-gradient(ellipse 24.3px 4.3px at 371.8px 4.3px,rgba(239,230,244,.6),rgba(239,230,244,.48) 35%,rgba(239,230,244,.18) 70%,#0000),radial-gradient(ellipse 14px 8px at 355px 8px,#fff6,#0000),radial-gradient(ellipse 12px 7px at 376px 7px,#fff5,#0000),radial-gradient(ellipse 9px 5px at 340px 5px,#fff4,#0000),radial-gradient(ellipse 6.4px 3.7px at 362.9px 3.7px,#fff5,#0000),radial-gradient(ellipse 5.9px 2.1px at 364.6px 2.1px,rgba(212,199,230,.26),#0000),radial-gradient(ellipse 27px 14px at 365px 14px,rgba(212,199,230,.36),#0000),radial-gradient(ellipse 26px 8px at 362px 8px,#efe5f4 20%,#0000),radial-gradient(circle 17px at 358px 17px,#efe5f4 74%,#0000),radial-gradient(ellipse 19px 17px at 358px 17px,#efe5f4 75%,#0000),radial-gradient(ellipse 20px 18px at 359px 18px,#efe5f4 76%,#0000),radial-gradient(circle 6px at 370px 6px,#efe5f4 52%,#0000),radial-gradient(circle 7px at 364px 7px,#efe5f4 73%,#0000),radial-gradient(circle 7px at 351px 7px,#efe5f4 69%,#0000),radial-gradient(circle 4.5px at 372.3px 4.5px,#efe5f4 24%,#0000),radial-gradient(circle 5px at 347px 5px,#efe5f4 63%,#0000),radial-gradient(circle 4.3px at 343px 4.3px,#efe5f4 22%,#0000),radial-gradient(circle 14px at 379px 14px,#efe5f4 69%,#0000),radial-gradient(ellipse 15px 14px at 380px 14px,#efe5f4 69%,#0000),radial-gradient(circle 7px at 387px 7px,#efe5f4 60%,#0000),radial-gradient(circle 3.3px at 392.4px 3.3px,#efe5f4 20%,#0000),radial-gradient(circle 4.3px at 392px 4.3px,#efe5f4 20%,#0000),radial-gradient(circle 4.8px at 388.5px 4.8px,#efe5f4 59%,#0000),radial-gradient(circle 11px at 342px 11px,#efe5f4 59%,#0000),radial-gradient(ellipse 12px 11px at 342px 11px,#efe5f4 60%,#0000),radial-gradient(circle 3.6px at 335.9px 3.6px,#efe5f4 44%,#0000),radial-gradient(circle 3.2px at 333.1px 3.2px,#efe5f4 20%,#0000),radial-gradient(circle 2.5px at 332.8px 2.5px,#efe5f4 20%,#0000),radial-gradient(ellipse 11.6px 3.6px at 393.2px 3.6px,rgba(239,229,244,.59),rgba(239,229,244,.47) 35%,rgba(239,229,244,.18) 70%,#0000),radial-gradient(ellipse 15px 9px at 368px 9px,#fff5,#0000),radial-gradient(ellipse 16px 8px at 400px 8px,#fff4,#0000),radial-gradient(ellipse 17px 10px at 426px 10px,#fff5,#0000),radial-gradient(ellipse 22.1px 4.3px at 460.9px 4.3px,#fff3,#0000),radial-gradient(ellipse 4.6px 2.7px at 359px 2.7px,#fff5,#0000),radial-gradient(ellipse 8.3px 4.8px at 398.4px 4.8px,#fff3,#0000),radial-gradient(ellipse 5.6px 3.2px at 425.4px 3.2px,#fff4,#0000),radial-gradient(ellipse 5.7px 3.3px at 437.4px 3.3px,#fff5,#0000),radial-gradient(ellipse 5.9px 3.4px at 416.7px 3.4px,#fff5,#0000),radial-gradient(ellipse 6.4px 3.7px at 487.2px 3.7px,#fff2,#0000),radial-gradient(ellipse 5.2px 1.8px at 426.8px 1.8px,rgba(209,197,230,.15),#0000),radial-gradient(ellipse 5.3px 1.9px at 438.8px 1.9px,rgba(209,197,230,.12),#0000),radial-gradient(ellipse 15px 10px at 376px 10px,rgba(209,197,230,.18),#0000),radial-gradient(ellipse 15px 8px at 407px 8px,rgba(209,197,230,.18),#0000),radial-gradient(ellipse 16px 11px at 434px 11px,rgba(209,197,230,.18),#0000),radial-gradient(ellipse 61px 10px at 429px 10px,rgba(209,197,230,.36),#0000),radial-gradient(ellipse 60px 5px at 423px 5px,#efe6f4 20%,#0000),radial-gradient(circle 19px at 372px 19px,#efe6f4 68%,#0000),radial-gradient(ellipse 22px 21px at 372px 21px,#efe6f4 72%,#0000),radial-gradient(circle 6px at 390px 6px,#efe6f4 20%,#0000),radial-gradient(circle 5px at 360px 5px,#efe6f4 49%,#0000),radial-gradient(circle 5px at 355px 5px,#efe6f4 20%,#0000),radial-gradient(circle 5px at 354.3px 5px,#efe6f4 20%,#0000),radial-gradient(ellipse 19px 15px at 404px 15px,#efe6f4 61%,#0000),radial-gradient(circle 10px at 400px 10px,#efe6f4 72%,#0000),radial-gradient(circle 20px at 430px 20px,#efe6f4 70%,#0000),radial-gradient(ellipse 23px 22px at 430px 22px,#efe6f4 73%,#0000),radial-gradient(circle 7px at 438px 7px,#efe6f4 59%,#0000),radial-gradient(circle 6px at 426px 6px,#efe6f4 58%,#0000),radial-gradient(circle 7px at 416px 7px,#efe6f4 50%,#0000),radial-gradient(circle 7px at 447px 7px,#efe6f4 32%,#0000),radial-gradient(circle 7px at 418px 7px,#efe6f4 60%,#0000),radial-gradient(ellipse 27px 9px at 466px 9px,#efe6f4 31%,#0000),radial-gradient(circle 7px at 488px 7px,#efe6f4 63%,#0000),radial-gradient(ellipse 14px 9px at 468px 9px,#fff6,#0000),radial-gradient(ellipse 11px 7px at 488px 7px,#fff5,#0000),radial-gradient(ellipse 8px 5px at 449px 5px,#fff4,#0000),radial-gradient(ellipse 8px 4.7px at 474.7px 4.7px,#fff6,#0000),radial-gradient(ellipse 7.8px 4.5px at 462.5px 4.5px,#fff6,#0000),radial-gradient(ellipse 5.1px 3px at 482.7px 3px,#fff7,#0000),radial-gradient(ellipse 6px 3.5px at 487.8px 3.5px,#fff4,#0000),radial-gradient(ellipse 7.5px 2.6px at 476.7px 2.6px,rgba(211,201,232,.25),#0000),radial-gradient(ellipse 7.3px 2.5px at 464.5px 2.5px,rgba(211,201,232,.23),#0000),radial-gradient(ellipse 4.8px 1.7px at 484px 1.7px,rgba(211,201,232,.21),#0000),radial-gradient(ellipse 14px 9px at 474px 9px,rgba(211,201,232,.18),#0000),radial-gradient(ellipse 11px 7px at 493px 7px,rgba(211,201,232,.18),#0000),radial-gradient(ellipse 30px 12px at 478px 12px,rgba(211,201,232,.36),#0000),radial-gradient(ellipse 29px 6px at 475px 6px,#ede7f6 20%,#0000),radial-gradient(circle 18px at 471px 18px,#ede7f6 72%,#0000),radial-gradient(ellipse 20px 19px at 471px 19px,#ede7f6 74%,#0000),radial-gradient(circle 6px at 484px 6px,#ede7f6 48%,#0000),radial-gradient(circle 9px at 476px 9px,#ede7f6 76%,#0000),radial-gradient(circle 9px at 464px 9px,#ede7f6 75%,#0000),radial-gradient(circle 6px at 460px 6px,#ede7f6 61%,#0000),radial-gradient(circle 6px at 456px 6px,#ede7f6 26%,#0000),radial-gradient(circle 13px at 491px 13px,#ede7f6 63%,#0000),radial-gradient(circle 15px at 490px 15px,#ede7f6 67%,#0000),radial-gradient(circle 7px at 489px 7px,#ede7f6 68%,#0000),radial-gradient(circle 3.5px at 503.1px 3.5px,#ede7f6 20%,#0000),radial-gradient(circle 4.5px at 499.5px 4.5px,#ede7f6 50%,#0000),radial-gradient(circle 10px at 451px 10px,#ede7f6 51%,#0000),radial-gradient(ellipse 12px 11px at 451px 11px,#ede7f6 53%,#0000),radial-gradient(circle 4.3px at 444.9px 4.3px,#ede7f6 48%,#0000),radial-gradient(circle 3.4px at 441.6px 3.4px,#ede7f6 20%,#0000),radial-gradient(circle 6px at 502px 6px,#ede7f6 24%,#0000),radial-gradient(ellipse 8px 7px at 502px 7px,#ede7f6 30%,#0000),radial-gradient(circle 1.6px at 508.9px 1.6px,#ede7f6 20%,#0000),radial-gradient(circle 1.7px at 508.7px 1.7px,#ede7f6 20%,#0000),radial-gradient(circle 2.4px at 507.2px 2.4px,#ede7f6 20%,#0000),radial-gradient(ellipse 12.7px 2.8px at 436.4px 2.8px,rgba(237,231,246,.49),rgba(237,231,246,.39) 35%,rgba(237,231,246,.15) 70%,#0000),radial-gradient(ellipse 11px 6px at 310px 6px,#fff6,#0000),radial-gradient(ellipse 8px 5px at 325px 5px,#fff5,#0000),radial-gradient(ellipse 6.5px 3.9px at 296.1px 3.9px,#fff4,#0000),radial-gradient(ellipse 6.3px 3.7px at 314.3px 3.7px,#fff5,#0000),radial-gradient(ellipse 5.9px 2px at 315.9px 2px,rgba(208,197,231,.24),#0000),radial-gradient(ellipse 21px 7px at 316px 7px,rgba(208,197,231,.36),#0000),radial-gradient(ellipse 21px 4.3px at 313.5px 4.3px,#eae4f5 20%,#0000),radial-gradient(circle 13px at 313px 13px,#eae4f5 58%,#0000),radial-gradient(circle 15px at 313px 15px,#eae4f5 63%,#0000),radial-gradient(circle 7px at 315px 7px,#eae4f5 66%,#0000),radial-gradient(circle 3.9px at 321.9px 3.9px,#eae4f5 37%,#0000),radial-gradient(circle 5px at 305px 5px,#eae4f5 53%,#0000),radial-gradient(circle 10px at 327px 10px,#eae4f5 48%,#0000),radial-gradient(circle 13px at 326px 13px,#eae4f5 57%,#0000),radial-gradient(circle 4.5px at 328.9px 4.5px,#eae4f5 46%,#0000),radial-gradient(circle 2.5px at 336.9px 2.5px,#eae4f5 20%,#0000),radial-gradient(circle 3.7px at 336.3px 3.7px,#eae4f5 20%,#0000),radial-gradient(circle 4.2px at 333.2px 4.2px,#eae4f5 42%,#0000),radial-gradient(circle 8px at 298px 8px,#eae4f5 31%,#0000),radial-gradient(circle 9px at 298px 9px,#eae4f5 42%,#0000),radial-gradient(circle 3.1px at 292.8px 3.1px,#eae4f5 22%,#0000),radial-gradient(circle 2.4px at 290.4px 2.4px,#eae4f5 20%,#0000),radial-gradient(ellipse 18px 7px at 369px 7px,#fff2,#0000),radial-gradient(ellipse 12.5px 4.9px at 346.8px 4.9px,#fff2,#0000),radial-gradient(ellipse 17px 8px at 377px 8px,rgba(208,196,230,.18),#0000),radial-gradient(ellipse 26px 10px at 368px 10px,rgba(208,196,230,.36),#0000),radial-gradient(ellipse 25.2px 4.9px at 364.5px 4.9px,#ebe3f4 20%,#0000),radial-gradient(ellipse 21px 15px at 373px 15px,#ebe3f4 20%,#0000),radial-gradient(ellipse 15px 10px at 350px 10px,#ebe3f4 20%,#0000),linear-gradient(180deg,rgba(241,220,236,0) 0,rgba(241,220,236,.4) 60%),radial-gradient(ellipse 156.5px 8.3px at 422.2px 8.8px,rgba(242,222,236,.356),rgba(242,222,236,.285) 35%,rgba(242,222,236,.107) 70%,rgba(242,222,236,0)),radial-gradient(ellipse 123.4px 10.7px at 422.5px 11.2px,rgba(242,222,236,.413),rgba(242,222,236,.33) 35%,rgba(242,222,236,.124) 70%,rgba(242,222,236,0)),radial-gradient(ellipse 91.6px 8.1px at 417.8px 8.6px,rgba(242,222,236,.414),rgba(242,222,236,.331) 35%,rgba(242,222,236,.124) 70%,rgba(242,222,236,0)),radial-gradient(ellipse 77.7px 13px at 422.7px 13.5px,rgba(242,222,236,.384),rgba(242,222,236,.307) 35%,rgba(242,222,236,.115) 70%,rgba(242,222,236,0)),radial-gradient(ellipse 10px 6px at 350px 6px,#fff4,#0000),radial-gradient(ellipse 8.5px 3.7px at 368.4px 3.7px,#fff3,#0000),radial-gradient(ellipse 6.9px 4.2px at 385.4px 4.2px,#fff3,#0000),radial-gradient(ellipse 3.7px 1.3px at 344.8px 1.3px,rgba(213,182,212,.11),#0000),radial-gradient(ellipse 25px 6px at 371px 6px,rgba(213,182,212,.34),#0000),radial-gradient(ellipse 24.2px 4px at 367.9px 4px,#f3dae6 20%,#0000),radial-gradient(circle 12px at 352px 12px,#f3dae6 34%,#0000),radial-gradient(ellipse 15px 14px at 352px 14px,#f3dae6 43%,#0000),radial-gradient(circle 3.7px at 360.6px 3.7px,#f3dae6 20%,#0000),radial-gradient(circle 4.6px at 344.5px 4.6px,#f3dae6 23%,#0000),radial-gradient(circle 3.5px at 340.6px 3.5px,#f3dae6 20%,#0000),radial-gradient(ellipse 10px 7px at 370px 7px,#f3dae6 20%,#0000),radial-gradient(circle 8px at 387px 8px,#f3dae6 20%,#0000),radial-gradient(ellipse 10px 9px at 387px 9px,#f3dae6 20%,#0000),radial-gradient(circle 2.5px at 395px 2.5px,#f3dae6 20%,#0000),radial-gradient(circle 2.2px at 393.3px 2.2px,#f3dae6 20%,#0000),radial-gradient(circle 2.6px at 381.8px 2.6px,#f3dae6 20%,#0000),radial-gradient(ellipse 7.6px 3.5px at 355.6px 3.5px,#fff4,#0000),radial-gradient(ellipse 8.6px 3.5px at 358.7px 3.5px,rgba(211,181,213,.34),#0000),radial-gradient(ellipse 8.4px 4px at 357.4px 4px,#f1d9e7 20%,#0000),radial-gradient(ellipse 9px 7px at 357px 7px,#f1d9e7 20%,#0000),radial-gradient(ellipse 9.2px 3.4px at 443.5px 3.4px,#fff3,#0000),radial-gradient(ellipse 11px 7px at 459px 7px,#fff4,#0000),radial-gradient(ellipse 3.6px 1.3px at 452.2px 1.3px,rgba(206,175,210,.1),#0000),radial-gradient(ellipse 32px 6px at 472px 6px,rgba(206,175,210,.34),#0000),radial-gradient(ellipse 31.2px 4px at 469px 4px,#efd8e7 20%,#0000),radial-gradient(ellipse 11px 7px at 446px 7px,#efd8e7 20%,#0000),radial-gradient(circle 13px at 462px 13px,#efd8e7 34%,#0000),radial-gradient(ellipse 16px 15px at 462px 15px,#efd8e7 43%,#0000),radial-gradient(circle 4px at 474px 4px,#efd8e7 20%,#0000),radial-gradient(circle 5px at 471px 5px,#efd8e7 26%,#0000),radial-gradient(circle 4.5px at 452px 4.5px,#efd8e7 20%,#0000),radial-gradient(ellipse 10px 5px at 474px 5px,#efd8e7 20%,#0000),radial-gradient(ellipse 11px 5px at 492px 5px,#efd8e7 20%,#0000),radial-gradient(ellipse 21px 13px at 415px 13px,#fff5,#0000),radial-gradient(ellipse 12px 7px at 440px 7px,#fff4,#0000),radial-gradient(ellipse 11px 7px at 425px 7px,#fff4,#0000),radial-gradient(ellipse 10.5px 3.7px at 427.7px 3.7px,rgba(209,179,213,.2),#0000),radial-gradient(ellipse 9.7px 3.4px at 412.1px 3.4px,rgba(209,179,213,.2),#0000),radial-gradient(ellipse 20px 13px at 425px 13px,rgba(209,179,213,.17),#0000),radial-gradient(ellipse 55px 20px at 432px 20px,rgba(209,179,213,.34),#0000),radial-gradient(ellipse 54px 12px at 426px 12px,#ecd5e8 20%,#0000),radial-gradient(circle 25px at 420px 25px,#ecd5e8 68%,#0000),radial-gradient(circle 28px at 420px 28px,#ecd5e8 71%,#0000),radial-gradient(circle 29px at 421px 29px,#ecd5e8 72%,#0000),radial-gradient(circle 12px at 437px 12px,#ecd5e8 46%,#0000),radial-gradient(circle 13px at 427px 13px,#ecd5e8 72%,#0000),radial-gradient(circle 12px at 411px 12px,#ecd5e8 70%,#0000),radial-gradient(circle 10px at 404px 10px,#ecd5e8 64%,#0000),radial-gradient(circle 15px at 443px 15px,#ecd5e8 45%,#0000),radial-gradient(ellipse 16px 15px at 443px 15px,#ecd5e8 48%,#0000),radial-gradient(circle 17px at 443px 17px,#ecd5e8 53%,#0000),radial-gradient(ellipse 22px 13px at 391px 13px,#ecd5e8 37%,#0000),radial-gradient(ellipse 18px 14px at 466px 14px,#ecd5e8 44%,#0000),radial-gradient(ellipse 13px 8px at 452px 8px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 472px 5px,#fff5,#0000),radial-gradient(ellipse 7px 4.1px at 453.7px 4.1px,#fff7,#0000),radial-gradient(ellipse 6.5px 2.3px at 455.5px 2.3px,rgba(210,179,211,.21),#0000),radial-gradient(ellipse 30px 9px at 457px 9px,rgba(210,179,211,.34),#0000),radial-gradient(ellipse 29.2px 4.3px at 453.6px 4.3px,#f1d9e6 20%,#0000),radial-gradient(circle 16px at 455px 16px,#f1d9e6 40%,#0000),radial-gradient(ellipse 19px 18px at 455px 18px,#f1d9e6 44%,#0000),radial-gradient(circle 8px at 455px 8px,#f1d9e6 45%,#0000),radial-gradient(circle 4.7px at 467.6px 4.7px,#f1d9e6 20%,#0000),radial-gradient(circle 6px at 445px 6px,#f1d9e6 21%,#0000),radial-gradient(circle 11px at 474px 11px,#f1d9e6 20%,#0000),radial-gradient(ellipse 13px 11px at 474px 11px,#f1d9e6 20%,#0000),radial-gradient(circle 3.6px at 483.9px 3.6px,#f1d9e6 20%,#0000),radial-gradient(ellipse 11px 7px at 434px 7px,#f1d9e6 20%,#0000),radial-gradient(ellipse 22px 13px at 426px 13px,#fff5,#0000),radial-gradient(ellipse 17px 10px at 402px 10px,#fff4,#0000),radial-gradient(ellipse 12px 7px at 437px 7px,#fff5,#0000),radial-gradient(ellipse 7.7px 4.5px at 404.4px 4.5px,#fff3,#0000),radial-gradient(ellipse 11.4px 4px at 440px 4px,rgba(206,176,210,.18),#0000),radial-gradient(ellipse 9px 3.2px at 419.8px 3.2px,rgba(206,176,210,.16),#0000),radial-gradient(ellipse 21px 14px at 436px 14px,rgba(206,176,210,.17),#0000),radial-gradient(ellipse 34px 15px at 424px 15px,rgba(206,176,210,.34),#0000),radial-gradient(ellipse 34px 10px at 420px 10px,#efd8e7 20%,#0000),radial-gradient(circle 27px at 431px 27px,#efd8e7 69%,#0000),radial-gradient(ellipse 31px 28px at 433px 28px,#efd8e7 71%,#0000),radial-gradient(circle 14px at 439px 14px,#efd8e7 74%,#0000),radial-gradient(circle 11px at 419px 11px,#efd8e7 67%,#0000),radial-gradient(circle 7px at 458px 7px,#efd8e7 20%,#0000),radial-gradient(circle 9px at 450px 9px,#efd8e7 56%,#0000),radial-gradient(circle 21px at 406px 21px,#efd8e7 61%,#0000),radial-gradient(ellipse 24px 23px at 405px 23px,#efd8e7 65%,#0000),radial-gradient(circle 9px at 406px 9px,#efd8e7 58%,#0000),radial-gradient(circle 8px at 391px 8px,#efd8e7 54%,#0000),radial-gradient(circle 9px at 390px 9px,#efd8e7 20%,#0000),radial-gradient(ellipse 10px 9px at 391px 9px,#efd8e7 20%,#0000),radial-gradient(circle 3.3px at 384.6px 3.3px,#efd8e7 20%,#0000),radial-gradient(ellipse 23.8px 4.1px at 468.3px 4.1px,rgba(239,216,231,.6),rgba(239,216,231,.48) 35%,rgba(239,216,231,.18) 70%,#0000),radial-gradient(ellipse 20px 12px at 416px 12px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 423px 6px,#fff5,#0000),radial-gradient(ellipse 9.5px 3.3px at 425.3px 3.3px,rgba(212,182,213,.25),#0000),radial-gradient(ellipse 7.6px 2.7px at 406.7px 2.7px,rgba(212,182,213,.17),#0000),radial-gradient(ellipse 20px 13px at 426px 13px,rgba(212,182,213,.17),#0000),radial-gradient(ellipse 44px 14px at 426px 14px,rgba(212,182,213,.34),#0000),radial-gradient(ellipse 43px 8px at 422px 8px,#f1d9e7 20%,#0000),radial-gradient(circle 25px at 421px 25px,#f1d9e7 68%,#0000),radial-gradient(ellipse 29px 28px at 421px 28px,#f1d9e7 72%,#0000),radial-gradient(circle 11px at 437px 11px,#f1d9e7 56%,#0000),radial-gradient(circle 12px at 425px 12px,#f1d9e7 70%,#0000),radial-gradient(circle 9px at 406px 9px,#f1d9e7 62%,#0000),radial-gradient(circle 9px at 405px 9px,#f1d9e7 61%,#0000),radial-gradient(ellipse 19px 14px at 395px 14px,#f1d9e7 44%,#0000),radial-gradient(circle 6px at 381px 6px,#f1d9e7 44%,#0000),radial-gradient(ellipse 18px 13px at 450px 13px,#f1d9e7 39%,#0000),radial-gradient(circle 8px at 461px 8px,#f1d9e7 47%,#0000),radial-gradient(ellipse 30px 12px at 414px 12px,#fff3,#0000),radial-gradient(ellipse 44px 13px at 414px 13px,rgba(210,180,212,.34),#0000),radial-gradient(ellipse 44px 8px at 408px 8px,#f0d9e7 20%,#0000),radial-gradient(ellipse 37px 24px at 422px 24px,#f0d9e7 20%,#0000),radial-gradient(ellipse 27px 13px at 386px 13px,#f0d9e7 20%,#0000),radial-gradient(ellipse 22.6px 3.4px at 355.4px 3.4px,rgba(240,217,231,.48),rgba(240,217,231,.38) 35%,rgba(240,217,231,.14) 70%,#0000),radial-gradient(ellipse 14px 9px at 383px 9px,#fff6,#0000),radial-gradient(ellipse 9px 6px at 366px 6px,#fff4,#0000),radial-gradient(ellipse 6.4px 3.7px at 387.6px 3.7px,#fff4,#0000),radial-gradient(ellipse 6px 2.1px at 389.3px 2.1px,rgba(209,179,214,.25),#0000),radial-gradient(ellipse 6px 2.1px at 377.8px 2.1px,rgba(209,179,214,.21),#0000),radial-gradient(ellipse 14px 9px at 390px 9px,rgba(209,179,214,.17),#0000),radial-gradient(ellipse 28px 9px at 391px 9px,rgba(209,179,214,.34),#0000),radial-gradient(ellipse 27px 5px at 388px 5px,#ecd5e8 20%,#0000),radial-gradient(circle 17px at 387px 17px,#ecd5e8 46%,#0000),radial-gradient(ellipse 20px 18px at 387px 18px,#ecd5e8 49%,#0000),radial-gradient(circle 7px at 389px 7px,#ecd5e8 44%,#0000),radial-gradient(circle 4.8px at 401.5px 4.8px,#ecd5e8 20%,#0000),radial-gradient(circle 7px at 377px 7px,#ecd5e8 44%,#0000),radial-gradient(circle 11px at 368px 11px,#ecd5e8 20%,#0000),radial-gradient(ellipse 14px 12px at 368px 12px,#ecd5e8 24%,#0000),radial-gradient(circle 3.5px at 359.9px 3.5px,#ecd5e8 20%,#0000),radial-gradient(circle 4.1px at 357.7px 4.1px,#ecd5e8 20%,#0000),radial-gradient(ellipse 11px 6px at 408px 6px,#ecd5e8 20%,#0000),radial-gradient(ellipse 16.7px 4.3px at 340.8px 4.3px,rgba(236,213,232,.43),rgba(236,213,232,.35) 35%,rgba(236,213,232,.13) 70%,#0000),radial-gradient(ellipse 12px 8px at 372px 8px,#fff5,#0000),radial-gradient(ellipse 4px 1.4px at 365.1px 1.4px,rgba(211,182,213,.21),#0000),radial-gradient(ellipse 21px 10px at 387px 10px,rgba(211,182,213,.34),#0000),radial-gradient(ellipse 21px 6px at 384px 6px,#efd8e7 20%,#0000),radial-gradient(circle 15px at 375px 15px,#efd8e7 34%,#0000),radial-gradient(circle 17px at 375px 17px,#efd8e7 39%,#0000),radial-gradient(circle 5px at 365px 5px,#efd8e7 20%,#0000),radial-gradient(circle 3.4px at 360.4px 3.4px,#efd8e7 20%,#0000),radial-gradient(ellipse 13px 10px at 391px 10px,#efd8e7 20%,#0000),radial-gradient(circle 6px at 402px 6px,#efd8e7 20%,#0000),radial-gradient(circle 7px at 402px 7px,#efd8e7 20%,#0000),radial-gradient(circle 2.1px at 407.5px 2.1px,#efd8e7 20%,#0000),radial-gradient(ellipse 16px 10px at 479px 10px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 501px 6px,#fff4,#0000),radial-gradient(ellipse 5.5px 1.9px at 474.5px 1.9px,rgba(212,183,214,.22),#0000),radial-gradient(ellipse 30px 9px at 487px 9px,rgba(212,183,214,.34),#0000),radial-gradient(ellipse 29.5px 4.9px at 483.4px 4.9px,#edd6e7 20%,#0000),radial-gradient(circle 20px at 483px 20px,#edd6e7 66%,#0000),radial-gradient(ellipse 23px 22px at 484px 22px,#edd6e7 69%,#0000),radial-gradient(circle 7px at 474px 7px,#edd6e7 56%,#0000),radial-gradient(circle 6px at 497px 6px,#edd6e7 48%,#0000),radial-gradient(circle 7px at 471px 7px,#edd6e7 55%,#0000),radial-gradient(circle 13px at 504px 13px,#edd6e7 47%,#0000),radial-gradient(ellipse 16px 15px at 504px 15px,#edd6e7 55%,#0000),radial-gradient(circle 6px at 502px 6px,#edd6e7 48%,#0000),radial-gradient(circle 3.9px at 516.1px 3.9px,#edd6e7 20%,#0000),radial-gradient(circle 4px at 514.2px 4px,#edd6e7 24%,#0000),radial-gradient(ellipse 15px 10px at 465px 10px,#edd6e7 29%,#0000),radial-gradient(ellipse 13px 8px at 464px 8px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 485px 6px,#fff4,#0000),radial-gradient(ellipse 6.6px 3.9px at 466.7px 3.9px,#fff4,#0000),radial-gradient(ellipse 6.2px 2.2px at 468.4px 2.2px,rgba(208,179,212,.24),#0000),radial-gradient(ellipse 24px 11px at 481px 11px,rgba(208,179,212,.34),#0000),radial-gradient(ellipse 23px 6px at 477px 6px,#ecd6e7 20%,#0000),radial-gradient(circle 16px at 468px 16px,#ecd6e7 46%,#0000),radial-gradient(circle 19px at 467px 19px,#ecd6e7 53%,#0000),radial-gradient(circle 8px at 468px 8px,#ecd6e7 48%,#0000),radial-gradient(circle 6px at 457px 6px,#ecd6e7 36%,#0000),radial-gradient(circle 12px at 488px 12px,#ecd6e7 26%,#0000),radial-gradient(ellipse 14px 13px at 487px 13px,#ecd6e7 32%,#0000),radial-gradient(circle 3.5px at 498.4px 3.5px,#ecd6e7 20%,#0000),radial-gradient(circle 4.6px at 496.5px 4.6px,#ecd6e7 20%,#0000),radial-gradient(ellipse 9px 5px at 495px 5px,#ecd6e7 20%,#0000),radial-gradient(ellipse 5.1px 3.1px at 379px 3.1px,#fff5,#0000),radial-gradient(ellipse 7.1px 3.7px at 379.7px 3.7px,rgba(210,180,214,.34),#0000),radial-gradient(ellipse 6.9px 4px at 378.8px 4px,#ebd5e9 20%,#0000),radial-gradient(circle 6px at 380px 6px,#ebd5e9 20%,#0000),radial-gradient(ellipse 7px 6px at 380px 6px,#ebd5e9 20%,#0000),radial-gradient(circle 1.4px at 385.4px 1.4px,#ebd5e9 20%,#0000),radial-gradient(circle 1.5px at 383.9px 1.5px,#ebd5e9 20%,#0000),radial-gradient(circle 1.8px at 376.2px 1.8px,#ebd5e9 20%,#0000),radial-gradient(circle 3.3px at 374.5px 3.3px,#ebd5e9 20%,#0000),radial-gradient(ellipse 3.7px 3.4px at 374.4px 3.4px,#ebd5e9 20%,#0000),radial-gradient(circle 3.9px at 374.1px 3.9px,#ebd5e9 20%,#0000),radial-gradient(circle 1.1px at 372.3px 1.1px,#ebd5e9 19%,#0000),radial-gradient(circle .8px at 371.9px .8px,#ebd5e9 -15%,#0000),radial-gradient(circle .8px at 370.8px .8px,#ebd5e9 -10%,#0000),radial-gradient(ellipse 17px 10px at 414px 10px,#fff4,#0000),radial-gradient(ellipse 13px 8px at 435px 8px,#fff3,#0000),radial-gradient(ellipse 9px 5px at 417px 5px,#fff4,#0000),radial-gradient(ellipse 8.1px 2.8px at 419px 2.8px,rgba(205,174,209,.16),#0000),radial-gradient(ellipse 16px 11px at 422px 11px,rgba(205,174,209,.17),#0000),radial-gradient(ellipse 33px 11px at 421px 11px,rgba(205,174,209,.34),#0000),radial-gradient(ellipse 33px 7px at 417px 7px,#efd8e7 20%,#0000),radial-gradient(circle 21px at 418px 21px,#efd8e7 50%,#0000),radial-gradient(ellipse 23px 21px at 420px 21px,#efd8e7 51%,#0000),radial-gradient(circle 10px at 418px 10px,#efd8e7 54%,#0000),radial-gradient(circle 7px at 407px 7px,#efd8e7 33%,#0000),radial-gradient(circle 15px at 438px 15px,#efd8e7 33%,#0000),radial-gradient(circle 18px at 437px 18px,#efd8e7 42%,#0000),radial-gradient(circle 4.6px at 451.4px 4.6px,#efd8e7 20%,#0000),radial-gradient(ellipse 15px 8px at 396px 8px,#efd8e7 20%,#0000),radial-gradient(ellipse 6.5px 3.7px at 379px 3.7px,rgba(239,216,231,.88),rgba(239,216,231,.71) 35%,rgba(239,216,231,.26) 70%,#0000),radial-gradient(ellipse 4.6px 2.7px at 381.8px 2.7px,rgba(239,216,231,.73),rgba(239,216,231,.59) 35%,rgba(239,216,231,.22) 70%,#0000),radial-gradient(ellipse 4.5px 3px at 375.4px 3px,rgba(239,216,231,.92),rgba(239,216,231,.73) 35%,rgba(239,216,231,.27) 70%,#0000),radial-gradient(ellipse 5.9px 4.1px at 386.4px 4.1px,rgba(239,216,231,.8),rgba(239,216,231,.64) 35%,rgba(239,216,231,.24) 70%,#0000),radial-gradient(ellipse 19.1px 4.8px at 392.9px 4.8px,rgba(239,216,231,.51),rgba(239,216,231,.41) 35%,rgba(239,216,231,.15) 70%,#0000),radial-gradient(ellipse 33px 13px at 413px 13px,#fff3,#0000),radial-gradient(ellipse 22px 8px at 459px 8px,#fff2,#0000),radial-gradient(ellipse 32px 13px at 428px 13px,rgba(209,179,213,.17),#0000),radial-gradient(ellipse 62px 12px at 430px 12px,rgba(209,179,213,.34),#0000),radial-gradient(ellipse 61px 7px at 423px 7px,#ecd5e8 20%,#0000),radial-gradient(ellipse 40px 25px at 421px 25px,#ecd5e8 20%,#0000),radial-gradient(ellipse 27px 17px at 465px 17px,#ecd5e8 20%,#0000),radial-gradient(ellipse 29px 8px at 383px 8px,#ecd5e8 20%,#0000),radial-gradient(ellipse 16px 10px at 406px 10px,#fff5,#0000),radial-gradient(ellipse 11px 7px at 426px 7px,#fff5,#0000),radial-gradient(ellipse 9px 5px at 404px 5px,#fff6,#0000),radial-gradient(ellipse 6.1px 3.5px at 423.9px 3.5px,#fff4,#0000),radial-gradient(ellipse 8.3px 2.9px at 406.5px 2.9px,rgba(207,176,210,.24),#0000),radial-gradient(ellipse 5.3px 1.9px at 395.9px 1.9px,rgba(207,176,210,.25),#0000),radial-gradient(ellipse 15px 10px at 413px 10px,rgba(207,176,210,.17),#0000),radial-gradient(ellipse 28px 11px at 412px 11px,rgba(207,176,210,.34),#0000),radial-gradient(ellipse 27px 5px at 409px 5px,#efd8e7 20%,#0000),radial-gradient(circle 19px at 410px 19px,#efd8e7 52%,#0000),radial-gradient(ellipse 24px 23px at 409px 23px,#efd8e7 60%,#0000),radial-gradient(circle 10px at 406px 10px,#efd8e7 59%,#0000),radial-gradient(circle 7px at 396px 7px,#efd8e7 36%,#0000),radial-gradient(circle 13px at 428px 13px,#efd8e7 29%,#0000),radial-gradient(circle 15px at 428px 15px,#efd8e7 37%,#0000),radial-gradient(circle 7px at 425px 7px,#efd8e7 40%,#0000),radial-gradient(circle 3.9px at 440.4px 3.9px,#efd8e7 20%,#0000),radial-gradient(circle 6px at 436px 6px,#efd8e7 26%,#0000),radial-gradient(circle 13px at 390px 13px,#efd8e7 30%,#0000),radial-gradient(ellipse 16px 14px at 389px 14px,#efd8e7 34%,#0000),radial-gradient(circle 4.3px at 380.7px 4.3px,#efd8e7 20%,#0000),radial-gradient(circle 3.1px at 375.8px 3.1px,#efd8e7 20%,#0000),radial-gradient(ellipse 18px 4.9px at 377.2px 4.9px,#fff4,#0000),radial-gradient(ellipse 13px 5px at 405px 5px,#fff5,#0000),radial-gradient(ellipse 16px 7px at 426px 7px,#fff5,#0000),radial-gradient(ellipse 14.4px 4.4px at 447.5px 4.4px,#fff4,#0000),radial-gradient(ellipse 7.7px 4.5px at 376.1px 4.5px,#fff6,#0000),radial-gradient(ellipse 6.2px 3.6px at 420.8px 3.6px,#fff5,#0000),radial-gradient(ellipse 5.7px 2px at 422.4px 2px,rgba(207,176,210,.1),#0000),radial-gradient(ellipse 15px 8px at 433px 8px,rgba(207,176,210,.17),#0000),radial-gradient(ellipse 48px 7px at 419px 7px,rgba(207,176,210,.34),#0000),radial-gradient(ellipse 47px 4px at 414.1px 4px,#f0d8e7 20%,#0000),radial-gradient(ellipse 22px 10px at 382px 10px,#f0d8e7 20%,#0000),radial-gradient(circle 9px at 378px 9px,#f0d8e7 59%,#0000),radial-gradient(ellipse 16px 11px at 408px 11px,#f0d8e7 25%,#0000),radial-gradient(ellipse 19px 15px at 429px 15px,#f0d8e7 45%,#0000),radial-gradient(circle 7px at 443px 7px,#f0d8e7 43%,#0000),radial-gradient(circle 7px at 422px 7px,#f0d8e7 49%,#0000),radial-gradient(ellipse 18px 9px at 451px 9px,#f0d8e7 20%,#0000),radial-gradient(ellipse 23px 3.3px at 370.3px 3.3px,rgba(240,216,231,.42),rgba(240,216,231,.33) 35%,rgba(240,216,231,.12) 70%,#0000),radial-gradient(ellipse 21.5px 4.2px at 340.2px 4.2px,#fff4,#0000),radial-gradient(ellipse 18px 7px at 404px 7px,#fff5,#0000),radial-gradient(ellipse 16.8px 4.8px at 444.8px 4.8px,#fff4,#0000),radial-gradient(ellipse 7.8px 4.5px at 391.4px 4.5px,#fff3,#0000),radial-gradient(ellipse 7.3px 2.5px at 393.4px 2.5px,rgba(210,179,211,.1),#0000),radial-gradient(ellipse 18px 7px at 412px 7px,rgba(210,179,211,.17),#0000),radial-gradient(ellipse 91px 6px at 427px 6px,rgba(210,179,211,.34),#0000),radial-gradient(ellipse 89.4px 4px at 419.1px 4px,#f1d9e6 20%,#0000),radial-gradient(ellipse 26px 8px at 345px 8px,#f1d9e6 20%,#0000),radial-gradient(ellipse 25px 5px at 382px 5px,#f1d9e6 20%,#0000),radial-gradient(ellipse 22px 13px at 408px 13px,#f1d9e6 20%,#0000),radial-gradient(circle 9px at 393px 9px,#f1d9e6 46%,#0000),radial-gradient(ellipse 20px 10px at 449px 10px,#f1d9e6 20%,#0000),radial-gradient(ellipse 19px 5px at 500px 5px,#f1d9e6 20%,#0000),radial-gradient(ellipse 11px 7px at 379px 7px,#fff5,#0000),radial-gradient(ellipse 7.2px 4.4px at 395.7px 4.4px,#fff4,#0000),radial-gradient(ellipse 6.1px 3.5px at 376.1px 3.5px,#fff4,#0000),radial-gradient(ellipse 5.6px 2px at 377.7px 2px,rgba(209,179,211,.23),#0000),radial-gradient(ellipse 22px 9px at 384px 9px,rgba(209,179,211,.34),#0000),radial-gradient(ellipse 21px 5px at 381px 5px,#eed7e7 20%,#0000),radial-gradient(circle 14px at 382px 14px,#eed7e7 37%,#0000),radial-gradient(ellipse 16px 15px at 382px 15px,#eed7e7 43%,#0000),radial-gradient(circle 7px at 377px 7px,#eed7e7 43%,#0000),radial-gradient(circle 6px at 373px 6px,#eed7e7 37%,#0000),radial-gradient(circle 9px at 397px 9px,#eed7e7 20%,#0000),radial-gradient(circle 10px at 397px 10px,#eed7e7 20%,#0000),radial-gradient(ellipse 10px 9px at 397px 9px,#eed7e7 20%,#0000),radial-gradient(circle 2.1px at 405.1px 2.1px,#eed7e7 20%,#0000),radial-gradient(circle 2.4px at 404px 2.4px,#eed7e7 20%,#0000),radial-gradient(circle 2.7px at 404.4px 2.7px,#eed7e7 20%,#0000),radial-gradient(circle 11px at 367px 11px,#eed7e7 20%,#0000),radial-gradient(ellipse 13px 12px at 367px 12px,#eed7e7 25%,#0000),radial-gradient(circle 3.3px at 358.5px 3.3px,#eed7e7 20%,#0000),radial-gradient(circle 3.5px at 356.3px 3.5px,#eed7e7 20%,#0000),radial-gradient(ellipse 20.3px 4.6px at 378.4px 4.6px,#fff3,#0000),radial-gradient(ellipse 27px 7px at 402px 7px,#fff4,#0000),radial-gradient(ellipse 7.6px 4.4px at 372.8px 4.4px,#fff4,#0000),radial-gradient(ellipse 9px 5px at 387px 5px,#fff5,#0000),radial-gradient(ellipse 8.7px 3px at 389.5px 3px,rgba(213,183,214,.11),#0000),radial-gradient(ellipse 26px 7px at 415px 7px,rgba(213,183,214,.17),#0000),radial-gradient(ellipse 99px 7px at 430px 7px,rgba(213,183,214,.34),#0000),radial-gradient(ellipse 97.4px 4.3px at 420.6px 4.3px,#f1d9e7 20%,#0000),radial-gradient(ellipse 34px 6px at 346px 6px,#f1d9e7 20%,#0000),radial-gradient(ellipse 25px 9px at 383px 9px,#f1d9e7 20%,#0000),radial-gradient(circle 9px at 374px 9px,#f1d9e7 55%,#0000),radial-gradient(ellipse 33px 13px at 409px 13px,#f1d9e7 34%,#0000),radial-gradient(circle 10px at 433px 10px,#f1d9e7 62%,#0000),radial-gradient(circle 11px at 389px 11px,#f1d9e7 63%,#0000),radial-gradient(ellipse 26px 7px at 475px 7px,#f1d9e7 20%,#0000),radial-gradient(ellipse 22px 6px at 508px 6px,#f1d9e7 20%,#0000),radial-gradient(ellipse 48.7px 3.7px at 324.4px 3.7px,rgba(241,217,231,.58),rgba(241,217,231,.47) 35%,rgba(241,217,231,.17) 70%,#0000),radial-gradient(ellipse 11px 6px at 390px 6px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 378px 5px,#fff5,#0000),radial-gradient(ellipse 22px 11px at 393px 11px,rgba(212,183,214,.34),#0000),radial-gradient(ellipse 22px 6px at 391px 6px,#f0d8e7 20%,#0000),radial-gradient(circle 13px at 393px 13px,#f0d8e7 21%,#0000),radial-gradient(ellipse 14px 13px at 392px 13px,#f0d8e7 20%,#0000),radial-gradient(ellipse 15px 14px at 391px 14px,#f0d8e7 26%,#0000),radial-gradient(circle 11px at 380px 11px,#f0d8e7 20%,#0000),radial-gradient(circle 12px at 380px 12px,#f0d8e7 20%,#0000),radial-gradient(ellipse 12px 11px at 380px 11px,#f0d8e7 20%,#0000),radial-gradient(circle 3.4px at 372.6px 3.4px,#f0d8e7 20%,#0000),radial-gradient(circle 10px at 407px 10px,#f0d8e7 20%,#0000),radial-gradient(circle 10px at 406px 10px,#f0d8e7 20%,#0000),radial-gradient(circle 2.1px at 414.6px 2.1px,#f0d8e7 20%,#0000),radial-gradient(circle 3.2px at 412.9px 3.2px,#f0d8e7 20%,#0000),radial-gradient(circle 4.4px at 369.9px 4.4px,#f0d8e7 20%,#0000),radial-gradient(ellipse 4.9px 4.6px at 369.7px 4.6px,#f0d8e7 20%,#0000),radial-gradient(ellipse 5.1px 4.8px at 369.8px 4.8px,#f0d8e7 20%,#0000),radial-gradient(circle 1.3px at 366.9px 1.3px,#f0d8e7 20%,#0000),radial-gradient(circle 1.5px at 366.9px 1.5px,#f0d8e7 20%,#0000),radial-gradient(ellipse 13px 8px at 363px 8px,#fff5,#0000),radial-gradient(ellipse 9px 6px at 379px 6px,#fff4,#0000),radial-gradient(ellipse 4.3px 1.5px at 355.9px 1.5px,rgba(209,179,213,.23),#0000),radial-gradient(ellipse 25px 11px at 369px 11px,rgba(209,179,213,.34),#0000),radial-gradient(ellipse 24px 7px at 367px 7px,#ecd5e8 20%,#0000),radial-gradient(circle 16px at 367px 16px,#ecd5e8 46%,#0000),radial-gradient(ellipse 19px 17px at 367px 17px,#ecd5e8 48%,#0000),radial-gradient(circle 5px at 356px 5px,#ecd5e8 24%,#0000),radial-gradient(circle 11px at 382px 11px,#ecd5e8 21%,#0000),radial-gradient(ellipse 12px 11px at 382px 11px,#ecd5e8 20%,#0000),radial-gradient(circle 3.3px at 391.2px 3.3px,#ecd5e8 20%,#0000),radial-gradient(circle 10px at 351px 10px,#ecd5e8 20%,#0000),radial-gradient(circle 12px at 351px 12px,#ecd5e8 27%,#0000),radial-gradient(circle 3.4px at 343.9px 3.4px,#ecd5e8 20%,#0000),radial-gradient(circle 2.6px at 340.6px 2.6px,#ecd5e8 20%,#0000),radial-gradient(ellipse 13px 3.7px at 337.4px 3.7px,rgba(236,213,232,.43),rgba(236,213,232,.34) 35%,rgba(236,213,232,.13) 70%,#0000),radial-gradient(ellipse 18px 8px at 465px 8px,rgba(210,182,215,.34),#0000),radial-gradient(ellipse 17.4px 4.8px at 463.3px 4.8px,#ead4e8 20%,#0000),radial-gradient(ellipse 13px 8px at 464px 8px,#ead4e8 20%,#0000),radial-gradient(ellipse 10px 6px at 453px 6px,#ead4e8 20%,#0000),radial-gradient(ellipse 8px 5px at 475px 5px,#ead4e8 20%,#0000),radial-gradient(ellipse 9px 3px at 345.5px 3px,#fff4,#0000),radial-gradient(ellipse 12.3px 3.2px at 351.6px 3.2px,rgba(211,183,215,.34),#0000),radial-gradient(ellipse 12.1px 4px at 350px 4px,#ead4e8 20%,#0000),radial-gradient(ellipse 11px 6px at 348px 6px,#ead4e8 20%,#0000),radial-gradient(ellipse 6.9px 4.5px at 356.5px 4.5px,#ead4e8 20%,#0000),linear-gradient(180deg,rgba(238,216,234,0) 0,rgba(238,216,234,.45) 60%),radial-gradient(ellipse 28px 9px at 409px 9px,rgba(200,185,223,.26),#0000),radial-gradient(ellipse 27px 6px at 406px 6px,#d9ccea 20%,#0000),radial-gradient(ellipse 23px 15px at 398px 15px,#d9ccea 36%,#0000),radial-gradient(circle 9px at 415px 9px,#d9ccea 50%,#0000),radial-gradient(circle 10px at 389px 10px,#d9ccea 58%,#0000),radial-gradient(ellipse 14px 10px at 422px 10px,#d9ccea 20%,#0000),radial-gradient(ellipse 17.6px 3.2px at 346.3px 3.2px,rgba(217,204,234,.46),rgba(217,204,234,.37) 35%,rgba(217,204,234,.14) 70%,#0000),radial-gradient(ellipse 24px 10px at 458px 10px,rgba(202,185,223,.26),#0000),radial-gradient(ellipse 23px 6px at 454px 6px,#ddceea 20%,#0000),radial-gradient(ellipse 22px 15px at 459px 15px,#ddceea 33%,#0000),radial-gradient(circle 11px at 458px 11px,#ddceea 58%,#0000),radial-gradient(ellipse 13px 8px at 440px 8px,#ddceea 20%,#0000),radial-gradient(ellipse 30px 12px at 402px 12px,#fff1,#0000),radial-gradient(ellipse 65px 12px at 411px 12px,rgba(199,183,222,.26),#0000),radial-gradient(ellipse 64px 8px at 405px 8px,#dbceea 20%,#0000),radial-gradient(ellipse 36px 24px at 409px 24px,#dbceea 20%,#0000),radial-gradient(ellipse 28px 18px at 365px 18px,#dbceea 20%,#0000),radial-gradient(ellipse 30px 14px at 443px 14px,#dbceea 20%,#0000),radial-gradient(ellipse 22px 8px at 385px 8px,rgba(200,185,224,.26),#0000),radial-gradient(ellipse 21.8px 4px at 381.9px 4px,#d8cbea 20%,#0000),radial-gradient(ellipse 16px 9px at 392px 9px,#d8cbea 20%,#0000),radial-gradient(circle 8px at 385px 8px,#d8cbea 42%,#0000),radial-gradient(ellipse 10px 6px at 376px 6px,#d8cbea 20%,#0000),radial-gradient(ellipse 10px 6px at 366px 6px,#d8cbea 20%,#0000),radial-gradient(ellipse 13px 3.3px at 423px 3.3px,rgba(216,203,234,.52),rgba(216,203,234,.41) 35%,rgba(216,203,234,.16) 70%,#0000),radial-gradient(ellipse 25.7px 3.7px at 376px 3.7px,rgba(199,183,221,.26),#0000),radial-gradient(ellipse 25.2px 4px at 373.5px 4px,#dccdea 20%,#0000),radial-gradient(ellipse 11px 6px at 357px 6px,#dccdea 20%,#0000),radial-gradient(ellipse 10px 7px at 370px 7px,#dccdea 20%,#0000),radial-gradient(ellipse 10px 4.3px at 378.9px 4.3px,#dccdea 20%,#0000),radial-gradient(ellipse 9.2px 4.8px at 392px 4.8px,#dccdea 20%,#0000),radial-gradient(ellipse 29px 5px at 476px 5px,rgba(204,189,225,.26),#0000),radial-gradient(ellipse 28.7px 4px at 473.2px 4px,#ddd0ec 20%,#0000),radial-gradient(ellipse 11px 7px at 451px 7px,#ddd0ec 20%,#0000),radial-gradient(ellipse 10px 7px at 475px 7px,#ddd0ec 20%,#0000),radial-gradient(ellipse 10px 6px at 496px 6px,#ddd0ec 20%,#0000),radial-gradient(ellipse 35px 13px at 422px 13px,#fff1,#0000),radial-gradient(ellipse 68px 14px at 442px 14px,rgba(200,185,223,.26),#0000),radial-gradient(ellipse 67px 7px at 435px 7px,#d8cbea 20%,#0000),radial-gradient(ellipse 43px 25px at 430px 25px,#d8cbea 20%,#0000),radial-gradient(ellipse 35px 17px at 476px 17px,#d8cbea 20%,#0000),radial-gradient(ellipse 32px 19px at 390px 19px,#d8cbea 20%,#0000),radial-gradient(ellipse 47px 13px at 421px 13px,rgba(202,185,223,.26),#0000),radial-gradient(ellipse 46px 7px at 416px 7px,#deceea 20%,#0000),radial-gradient(ellipse 30px 19px at 415px 19px,#deceea 25%,#0000),radial-gradient(circle 14px at 436px 14px,#deceea 40%,#0000),radial-gradient(circle 11px at 405px 11px,#deceea 42%,#0000),radial-gradient(ellipse 22px 12px at 387px 12px,#deceea 20%,#0000),radial-gradient(ellipse 20px 10px at 447px 10px,#deceea 20%,#0000),radial-gradient(ellipse 23.2px 3.9px at 470.8px 3.9px,rgba(222,206,234,.5),rgba(222,206,234,.4) 35%,rgba(222,206,234,.15) 70%,#0000),radial-gradient(ellipse 28px 10px at 416px 10px,#fff1,#0000),radial-gradient(ellipse 54px 10px at 421px 10px,rgba(200,185,223,.26),#0000),radial-gradient(ellipse 53px 7px at 415px 7px,#d8ccea 20%,#0000),radial-gradient(ellipse 34px 20px at 422px 20px,#d8ccea 20%,#0000),radial-gradient(ellipse 19px 11px at 390px 11px,#d8ccea 20%,#0000),radial-gradient(ellipse 20px 9px at 455px 9px,#d8ccea 20%,#0000),radial-gradient(ellipse 19.2px 4.8px at 374.4px 4.8px,#d8ccea 20%,#0000),radial-gradient(ellipse 40px 11px at 414px 11px,rgba(200,184,223,.26),#0000),radial-gradient(ellipse 39px 5px at 410px 5px,#d9ccea 20%,#0000),radial-gradient(ellipse 22px 15px at 417px 15px,#d9ccea 38%,#0000),radial-gradient(circle 11px at 431px 11px,#d9ccea 62%,#0000),radial-gradient(circle 9px at 404px 9px,#d9ccea 52%,#0000),radial-gradient(ellipse 15px 9px at 393px 9px,#d9ccea 20%,#0000),radial-gradient(ellipse 16px 10px at 438px 10px,#d9ccea 20%,#0000),radial-gradient(ellipse 14px 8px at 381px 8px,#d9ccea 20%,#0000),radial-gradient(ellipse 15.1px 3px at 380.4px 3px,rgba(217,204,234,.41),rgba(217,204,234,.32) 35%,rgba(217,204,234,.12) 70%,#0000),radial-gradient(ellipse 32px 8px at 441px 8px,#fff2,#0000),radial-gradient(ellipse 119px 7px at 432px 7px,rgba(198,183,221,.26),#0000),radial-gradient(ellipse 117.1px 4px at 421.4px 4px,#dbcdea 20%,#0000),radial-gradient(ellipse 39px 7px at 323px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 39px 6px at 392px 6px,#dbcdea 20%,#0000),radial-gradient(ellipse 39px 15px at 448px 15px,#dbcdea 20%,#0000),radial-gradient(circle 13px at 422px 13px,#dbcdea 54%,#0000),radial-gradient(ellipse 39px 6px at 520px 6px,#dbcdea 20%,#0000),radial-gradient(ellipse 51px 14px at 419px 14px,rgba(198,182,221,.26),#0000),radial-gradient(ellipse 50px 9px at 414px 9px,#dbcdea 20%,#0000),radial-gradient(ellipse 30px 20px at 415px 20px,#dbcdea 37%,#0000),radial-gradient(circle 12px at 435px 12px,#dbcdea 43%,#0000),radial-gradient(circle 14px at 407px 14px,#dbcdea 60%,#0000),radial-gradient(ellipse 25px 14px at 384px 14px,#dbcdea 20%,#0000),radial-gradient(ellipse 23px 16px at 446px 16px,#dbcdea 20%,#0000),radial-gradient(ellipse 28.5px 3.7px at 360.5px 3.7px,rgba(219,205,234,.51),rgba(219,205,234,.41) 35%,rgba(219,205,234,.15) 70%,#0000),radial-gradient(ellipse 16px 6px at 424px 6px,#fff2,#0000),radial-gradient(ellipse 50px 7px at 425px 7px,rgba(198,182,221,.26),#0000),radial-gradient(ellipse 48.9px 4px at 419.9px 4px,#dbcdea 20%,#0000),radial-gradient(ellipse 22px 7px at 388px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 23px 7px at 408px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 20px 12px at 428px 12px,#dbcdea 20%,#0000),radial-gradient(ellipse 18px 7px at 455px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 22px 11px at 370px 11px,rgba(203,188,225,.26),#0000),radial-gradient(ellipse 21px 6px at 367px 6px,#dccfeb 20%,#0000),radial-gradient(ellipse 16px 11px at 376px 11px,#dccfeb 20%,#0000),radial-gradient(ellipse 13px 8px at 356px 8px,#dccfeb 20%,#0000),radial-gradient(ellipse 15.3px 4.3px at 350.2px 4.3px,rgba(220,207,235,.42),rgba(220,207,235,.34) 35%,rgba(220,207,235,.13) 70%,#0000),radial-gradient(ellipse 27px 6px at 445px 6px,#fff2,#0000),radial-gradient(ellipse 118px 6px at 431px 6px,rgba(199,183,222,.26),#0000),radial-gradient(ellipse 115.2px 4px at 422.5px 4px,#dcceea 20%,#0000),radial-gradient(ellipse 33px 9px at 333px 9px,#dcceea 20%,#0000),radial-gradient(ellipse 33px 8px at 386px 8px,#dcceea 20%,#0000),radial-gradient(ellipse 33px 11px at 452px 11px,#dcceea 20%,#0000),radial-gradient(ellipse 33px 6px at 512px 6px,#dcceea 20%,#0000),radial-gradient(ellipse 30px 7px at 457px 7px,rgba(200,184,222,.26),#0000),radial-gradient(ellipse 29.2px 4px at 454.1px 4px,#daccea 20%,#0000),radial-gradient(ellipse 16px 10px at 455px 10px,#daccea 20%,#0000),radial-gradient(ellipse 14px 8px at 439px 8px,#daccea 20%,#0000),radial-gradient(ellipse 13px 6px at 476px 6px,#daccea 20%,#0000),radial-gradient(ellipse 11px 5px at 430px 5px,#daccea 20%,#0000),radial-gradient(ellipse 34px 10px at 368px 10px,rgba(202,186,224,.26),#0000),radial-gradient(ellipse 33px 6px at 365px 6px,#d9cbe9 20%,#0000),radial-gradient(ellipse 18px 11px at 366px 11px,#d9cbe9 20%,#0000),radial-gradient(ellipse 16px 11px at 346px 11px,#d9cbe9 20%,#0000),radial-gradient(ellipse 14px 7px at 387px 7px,#d9cbe9 20%,#0000),radial-gradient(ellipse 12px 6px at 340px 6px,#d9cbe9 20%,#0000),radial-gradient(ellipse 6.9px 3.7px at 310.9px 3.7px,rgba(203,188,224,.26),#0000),radial-gradient(ellipse 6.7px 4px at 309.7px 4px,#dccfeb 20%,#0000),radial-gradient(ellipse 7.4px 4.6px at 309.7px 4.6px,#dccfeb 20%,#0000),radial-gradient(ellipse 21px 10px at 465px 10px,rgba(201,185,222,.26),#0000),radial-gradient(ellipse 20px 5px at 462px 5px,#dbcdea 20%,#0000),radial-gradient(ellipse 18px 12px at 468px 12px,#dbcdea 20%,#0000),radial-gradient(ellipse 11px 7px at 449px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 10.7px 3.3px at 501.4px 3.3px,#fff2,#0000),radial-gradient(ellipse 11.6px 3.5px at 505.7px 3.5px,rgba(202,187,224,.26),#0000),radial-gradient(ellipse 11.4px 4px at 504px 4px,#dbcdea 20%,#0000),radial-gradient(ellipse 13px 7px at 504px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 26px 11px at 469px 11px,rgba(201,185,223,.26),#0000),radial-gradient(ellipse 25px 7px at 466px 7px,#daccea 20%,#0000),radial-gradient(ellipse 21px 13px at 474px 13px,#daccea 26%,#0000),radial-gradient(circle 8px at 489px 8px,#daccea 48%,#0000),radial-gradient(circle 8px at 469px 8px,#daccea 43%,#0000),radial-gradient(ellipse 17px 11px at 454px 11px,#daccea 20%,#0000),linear-gradient(180deg,rgba(226,210,236,0) 0,rgba(226,210,236,.3) 60%),radial-gradient(ellipse 18px 8px at 404px 8px,#fff2,#0000),radial-gradient(ellipse 13.5px 4.3px at 356.7px 4.3px,#fff3,#0000),radial-gradient(ellipse 112px 9px at 297px 9px,rgba(222,206,234,.68),rgba(222,206,234,.54) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(ellipse 87px 12px at 437px 12px,rgba(222,206,234,.71),rgba(222,206,234,.57) 35%,rgba(222,206,234,.21) 70%,#0000),radial-gradient(ellipse 113px 8px at 536px 8px,rgba(222,206,234,.66),rgba(222,206,234,.53) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(ellipse 25px 17px at 408px 17px,rgba(222,206,234,.83),rgba(222,206,234,.66) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(ellipse 19px 9px at 360px 9px,rgba(222,206,234,.83),rgba(222,206,234,.67) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(ellipse 43px 18px at 388px 18px,rgba(222,206,234,.9),rgba(222,206,234,.72) 35%,rgba(222,206,234,.27) 70%,#0000),radial-gradient(ellipse 43px 18px at 361px 18px,rgba(222,206,234,.87),rgba(222,206,234,.69) 35%,rgba(222,206,234,.26) 70%,#0000),radial-gradient(ellipse 24px 6px at 417px 6px,#fff3,#0000),radial-gradient(ellipse 11px 7px at 351px 7px,#fff2,#0000),radial-gradient(ellipse 96px 8px at 330px 8px,rgba(217,204,234,.74),rgba(217,204,234,.59) 35%,rgba(217,204,234,.22) 70%,#0000),radial-gradient(ellipse 95px 8px at 373px 8px,rgba(217,204,234,.67),rgba(217,204,234,.54) 35%,rgba(217,204,234,.2) 70%,#0000),radial-gradient(ellipse 95px 5px at 457px 5px,rgba(217,204,234,.76),rgba(217,204,234,.61) 35%,rgba(217,204,234,.23) 70%,#0000),radial-gradient(ellipse 90px 4.5px at 504.5px 4.5px,rgba(217,204,234,.71),rgba(217,204,234,.57) 35%,rgba(217,204,234,.21) 70%,#0000),radial-gradient(ellipse 34px 11px at 422px 11px,rgba(217,204,234,.81),rgba(217,204,234,.65) 35%,rgba(217,204,234,.24) 70%,#0000),radial-gradient(ellipse 15px 13px at 354px 13px,rgba(217,204,234,.84),rgba(217,204,234,.67) 35%,rgba(217,204,234,.25) 70%,#0000),radial-gradient(ellipse 38px 12px at 525px 12px,rgba(217,204,234,.79),rgba(217,204,234,.63) 35%,rgba(217,204,234,.24) 70%,#0000),radial-gradient(ellipse 28px 3.8px at 448.1px 3.8px,#fff3,#0000),radial-gradient(ellipse 22.9px 4.5px at 452.3px 4.5px,#fff2,#0000),radial-gradient(ellipse 67px 7px at 340px 7px,rgba(218,204,234,.71),rgba(218,204,234,.57) 35%,rgba(218,204,234,.21) 70%,#0000),radial-gradient(ellipse 59px 7px at 381px 7px,rgba(218,204,234,.73),rgba(218,204,234,.58) 35%,rgba(218,204,234,.22) 70%,#0000),radial-gradient(ellipse 60px 5px at 470px 5px,rgba(218,204,234,.73),rgba(218,204,234,.58) 35%,rgba(218,204,234,.22) 70%,#0000),radial-gradient(ellipse 55px 9px at 519px 9px,rgba(218,204,234,.66),rgba(218,204,234,.53) 35%,rgba(218,204,234,.2) 70%,#0000),radial-gradient(ellipse 40px 8px at 454px 8px,rgba(218,204,234,.91),rgba(218,204,234,.73) 35%,rgba(218,204,234,.27) 70%,#0000),radial-gradient(ellipse 33px 9px at 457px 9px,rgba(218,204,234,.81),rgba(218,204,234,.65) 35%,rgba(218,204,234,.24) 70%,#0000),radial-gradient(ellipse 22px 7px at 397px 7px,rgba(218,204,234,.93),rgba(218,204,234,.74) 35%,rgba(218,204,234,.28) 70%,#0000),radial-gradient(ellipse 41px 11px at 329px 11px,rgba(218,204,234,.89),rgba(218,204,234,.71) 35%,rgba(218,204,234,.27) 70%,#0000),radial-gradient(ellipse 13px 7px at 342px 7px,#fff2,#0000),radial-gradient(ellipse 15.8px 3.9px at 401.9px 3.9px,#fff2,#0000),radial-gradient(ellipse 74px 9px at 303px 9px,rgba(220,205,234,.7),rgba(220,205,234,.56) 35%,rgba(220,205,234,.21) 70%,#0000),radial-gradient(ellipse 73px 10px at 424px 10px,rgba(220,205,234,.7),rgba(220,205,234,.56) 35%,rgba(220,205,234,.21) 70%,#0000),radial-gradient(ellipse 69px 10px at 538px 10px,rgba(220,205,234,.8),rgba(220,205,234,.64) 35%,rgba(220,205,234,.24) 70%,#0000),radial-gradient(ellipse 18px 14px at 345px 14px,rgba(220,205,234,.84),rgba(220,205,234,.67) 35%,rgba(220,205,234,.25) 70%,#0000),radial-gradient(ellipse 23px 8px at 405px 8px,rgba(220,205,234,.79),rgba(220,205,234,.63) 35%,rgba(220,205,234,.24) 70%,#0000),radial-gradient(ellipse 18px 6px at 423px 6px,rgba(220,205,234,.79),rgba(220,205,234,.63) 35%,rgba(220,205,234,.24) 70%,#0000),radial-gradient(ellipse 18px 12px at 367px 12px,rgba(220,205,234,.84),rgba(220,205,234,.67) 35%,rgba(220,205,234,.25) 70%,#0000),radial-gradient(ellipse 29.8px 4.9px at 360.1px 4.9px,#fff3,#0000),radial-gradient(ellipse 22.5px 4.9px at 332.4px 4.9px,#fff2,#0000),radial-gradient(ellipse 99px 8px at 292px 8px,rgba(224,207,235,.74),rgba(224,207,235,.59) 35%,rgba(224,207,235,.22) 70%,#0000),radial-gradient(ellipse 122px 7px at 426px 7px,rgba(224,207,235,.82),rgba(224,207,235,.65) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(ellipse 119.1px 4.3px at 559.9px 4.3px,rgba(224,207,235,.82),rgba(224,207,235,.66) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(ellipse 43px 10px at 367px 10px,rgba(224,207,235,.84),rgba(224,207,235,.67) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(ellipse 32px 10px at 337px 10px,rgba(224,207,235,.81),rgba(224,207,235,.64) 35%,rgba(224,207,235,.24) 70%,#0000),radial-gradient(ellipse 24px 6px at 522px 6px,#fff2,#0000),radial-gradient(ellipse 12.2px 3.9px at 500.5px 3.9px,#fff3,#0000),radial-gradient(ellipse 85px 6px at 319px 6px,rgba(222,206,234,.7),rgba(222,206,234,.56) 35%,rgba(222,206,234,.21) 70%,#0000),radial-gradient(ellipse 70px 7px at 416px 7px,rgba(222,206,234,.81),rgba(222,206,234,.65) 35%,rgba(222,206,234,.24) 70%,#0000),radial-gradient(ellipse 97px 7px at 534px 7px,rgba(222,206,234,.68),rgba(222,206,234,.54) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(ellipse 35px 11px at 528px 11px,rgba(222,206,234,.8),rgba(222,206,234,.64) 35%,rgba(222,206,234,.24) 70%,#0000),radial-gradient(ellipse 17px 8px at 503px 8px,rgba(222,206,234,.84),rgba(222,206,234,.67) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(ellipse 26.9px 4.6px at 497.8px 4.6px,#fff3,#0000),radial-gradient(ellipse 18.3px 4.2px at 389.4px 4.2px,#fff3,#0000),radial-gradient(ellipse 62px 7px at 312px 7px,rgba(219,205,234,.67),rgba(219,205,234,.53) 35%,rgba(219,205,234,.2) 70%,#0000),radial-gradient(ellipse 59px 5px at 401px 5px,rgba(219,205,234,.86),rgba(219,205,234,.69) 35%,rgba(219,205,234,.26) 70%,#0000),radial-gradient(ellipse 70px 8px at 457px 8px,rgba(219,205,234,.74),rgba(219,205,234,.59) 35%,rgba(219,205,234,.22) 70%,#0000),radial-gradient(ellipse 59px 4.9px at 515.7px 4.9px,rgba(219,205,234,.67),rgba(219,205,234,.54) 35%,rgba(219,205,234,.2) 70%,#0000),radial-gradient(ellipse 38px 9px at 504px 9px,rgba(219,205,234,.84),rgba(219,205,234,.67) 35%,rgba(219,205,234,.25) 70%,#0000),radial-gradient(ellipse 26px 8px at 393px 8px,rgba(219,205,234,.92),rgba(219,205,234,.74) 35%,rgba(219,205,234,.28) 70%,#0000),radial-gradient(ellipse 24px 13px at 536px 13px,rgba(219,205,234,.79),rgba(219,205,234,.63) 35%,rgba(219,205,234,.24) 70%,#0000),linear-gradient(180deg,rgba(212,197,230,0) 0,#d4c5e6 36px);
  background-size: 100% 42px,99.4em 19.1px,151.2em 26.9px,107.9em 19.8px,101.1em 22.3px,160em 26px,160em 18px,160em 12px,160em 10px,160em 10px,160em 7.6px,160em 5.4px,160em 6.6px,160em 5.6px,160em 6px,160em 28px,160em 18px,160em 28px,160em 16px,160em 54px,160em 58px,160em 20px,160em 24px,160em 20px,160em 22px,160em 14px,160em 18px,160em 18px,160em 34px,160em 42px,160em 16px,160em 16px,160em 10px,160em 12px,160em 12px,137.4em 14px,137.4em 18px,137.4em 14px,137.4em 10px,137.4em 6.4px,137.4em 5.4px,137.4em 3.4px,137.4em 16px,137.4em 18px,137.4em 14px,137.4em 18px,137.4em 30px,137.4em 32px,137.4em 12px,137.4em 9.4px,137.4em 36px,137.4em 40px,137.4em 10px,137.4em 12px,137.4em 28px,137.4em 30px,137.4em 9px,137.4em 22px,166em 42px,166em 22px,166em 26px,166em 20px,166em 18px,166em 14px,166em 18px,166em 14px,166em 8.6px,166em 10px,166em 10px,166em 8.2px,166em 44px,166em 22px,166em 26px,166em 42px,166em 28px,166em 82px,166em 96px,166em 40px,166em 38px,166em 24px,166em 38px,166em 30px,166em 30px,166em 44px,166em 20px,166em 34px,166em 52px,166em 30px,166em 24px,166em 28px,166em 18px,137.4em 40px,137.4em 26px,137.4em 20px,137.4em 20px,137.4em 16px,137.4em 16px,137.4em 12px,137.4em 12px,137.4em 6.4px,137.4em 10px,137.4em 9.4px,137.4em 8.4px,137.4em 40px,137.4em 26px,137.4em 44px,137.4em 28px,137.4em 78px,137.4em 84px,137.4em 30px,137.4em 34px,137.4em 38px,137.4em 34px,137.4em 26px,137.4em 30px,137.4em 50px,137.4em 54px,137.4em 24px,137.4em 22px,137.4em 12px,137.4em 42px,137.4em 24px,137.4em 24px,137.4em 12px,160em 36px,160em 22px,160em 18px,160em 18px,160em 14px,160em 14px,160em 10px,160em 36px,160em 22px,160em 38px,160em 20px,160em 70px,160em 26px,160em 26px,160em 38px,160em 26px,160em 42px,160em 38px,160em 22px,160em 20px,160em 6.4px,85.3em 10px,85.3em 8.4px,85.3em 14px,85.3em 5.8px,85.3em 6.4px,85.3em 3.6px,85.3em 2.4px,85.3em 10px,85.3em 14px,85.3em 12px,85.3em 20px,85.3em 12px,85.3em 16px,85.3em 28px,85.3em 32px,85.3em 12px,85.3em 6.8px,85.3em 7.2px,85.3em 7.2px,85.3em 8.2px,85.3em 8.6px,82.3em 5.8px,82.3em 5px,82.3em 6.8px,82.3em 12px,82.3em 2.4px,82.3em 10px,82.3em 8px,82.3em 12px,82.3em 10px,82.3em 14px,82.3em 24px,82.3em 26px,82.3em 5.4px,82.3em 6.4px,82.3em 7.8px,82.3em 8.4px,82.3em 5.2px,82.3em 6.4px,85.3em 32px,85.3em 22px,85.3em 20px,85.3em 14px,85.3em 14px,85.3em 16px,85.3em 10px,85.3em 9.6px,85.3em 8px,85.3em 8.2px,85.3em 8.8px,85.3em 32px,85.3em 22px,85.3em 20px,85.3em 38px,85.3em 20px,85.3em 62px,85.3em 70px,85.3em 32px,85.3em 28px,85.3em 30px,85.3em 24px,85.3em 18px,85.3em 20px,85.3em 42px,85.3em 48px,85.3em 22px,85.3em 14px,85.3em 12px,85.3em 38px,85.3em 44px,85.3em 20px,85.3em 10px,85.3em 12px,85.3em 14px,85.3em 24px,85.3em 24px,85.3em 9.8px,85.3em 7.2px,166em 28px,166em 20px,166em 14px,166em 10px,166em 12px,166em 12px,166em 9.6px,166em 6.8px,166em 7.6px,166em 6.2px,166em 7.2px,166em 6.8px,166em 28px,166em 20px,166em 28px,166em 16px,166em 56px,166em 62px,166em 24px,166em 22px,166em 26px,166em 24px,166em 22px,166em 14px,166em 40px,166em 44px,166em 16px,166em 20px,166em 12px,166em 10px,166em 14px,166em 26px,166em 16px,156.6em 7.2px,156.6em 9.6px,156.6em 8px,156.6em 14px,156.6em 18px,156.6em 3.8px,156.6em 3.8px,156.6em 3px,156.6em 10px,156.6em 12px,156.6em 2.8px,156.6em 2.8px,85.9em 10px,85.9em 12px,85.9em 20px,85.9em 12px,85.9em 6.2px,85.9em 12px,85.9em 18px,85.9em 12px,85.9em 18px,85.9em 5.8px,85.9em 10px,85.9em 10px,85.9em 14px,85.9em 20px,85.9em 12px,85.9em 20px,85.9em 12px,85.9em 14px,85.9em 20px,85.9em 12px,85.9em 10px,85.9em 26px,85.9em 22px,85.9em 40px,85.9em 28px,85.9em 36px,85.9em 24px,85.9em 36px,85.9em 30px,85.9em 22px,85.9em 12px,137.4em 30px,137.4em 20px,137.4em 18px,137.4em 12px,137.4em 9.8px,137.4em 10px,137.4em 9.6px,137.4em 6.8px,137.4em 5.4px,137.4em 32px,137.4em 22px,137.4em 30px,137.4em 16px,137.4em 62px,137.4em 70px,137.4em 30px,137.4em 34px,137.4em 24px,137.4em 20px,137.4em 24px,137.4em 42px,137.4em 46px,137.4em 16px,137.4em 22px,137.4em 10px,137.4em 14px,137.4em 16px,156.6em 30px,156.6em 16px,156.6em 20px,156.6em 14px,156.6em 14px,156.6em 7.6px,156.6em 6px,156.6em 6.6px,156.6em 7.8px,156.6em 7.8px,156.6em 32px,156.6em 18px,156.6em 22px,156.6em 32px,156.6em 20px,156.6em 60px,156.6em 62px,156.6em 18px,156.6em 28px,156.6em 28px,156.6em 18px,156.6em 22px,156.6em 16px,156.6em 34px,156.6em 36px,156.6em 12px,156.6em 9.6px,156.6em 12px,156.6em 40px,156.6em 42px,156.6em 9px,156.6em 9px,156.6em 14px,156.6em 14px,156.6em 7.4px,156.6em 10px,156.6em 9.8px,156.6em 12px,156.6em 7.2px,127.8em 12px,127.8em 8.8px,127.8em 18px,127.8em 12px,127.8em 9px,127.8em 7.6px,127.8em 12px,127.8em 12px,127.8em 14px,127.8em 12px,127.8em 10px,127.8em 8px,127.8em 6.4px,127.8em 12px,127.8em 9.2px,127.8em 20px,127.8em 14px,127.8em 16px,127.8em 10px,127.8em 22px,127.8em 18px,127.8em 18px,127.8em 18px,127.8em 18px,127.8em 9.2px,127.8em 16px,127.8em 36px,127.8em 26px,127.8em 22px,127.8em 26px,127.8em 26px,127.8em 26px,127.8em 16px,127.8em 22px,127.8em 20px,85.9em 24px,85.9em 16px,85.9em 14px,85.9em 8.8px,85.9em 8.8px,85.9em 10px,85.9em 8.2px,85.9em 4.8px,85.9em 5px,85.9em 6px,85.9em 24px,85.9em 18px,85.9em 32px,85.9em 20px,85.9em 46px,85.9em 48px,85.9em 22px,85.9em 18px,85.9em 18px,85.9em 22px,85.9em 18px,85.9em 34px,85.9em 40px,85.9em 16px,85.9em 12px,85.9em 8.8px,85.9em 14px,85.9em 28px,85.9em 32px,85.9em 9.2px,85.9em 8.8px,85.9em 9.4px,85.3em 22px,85.3em 16px,85.3em 12px,85.3em 9.6px,85.3em 9px,85.3em 10px,85.3em 9px,85.3em 6.2px,85.3em 6.6px,85.3em 5.4px,85.3em 5px,85.3em 5.8px,85.3em 24px,85.3em 18px,85.3em 26px,85.3em 12px,85.3em 44px,85.3em 54px,85.3em 20px,85.3em 20px,85.3em 18px,85.3em 12px,85.3em 14px,85.3em 34px,85.3em 36px,85.3em 18px,85.3em 12px,85.3em 12px,85.3em 22px,85.3em 14px,85.3em 18px,85.3em 18px,85.3em 6.8px,85.3em 4.6px,85.3em 6.2px,82.3em 24px,82.3em 20px,82.3em 12px,82.3em 9.8px,82.3em 8.8px,82.3em 12px,82.3em 10px,82.3em 6.2px,82.3em 5.6px,82.3em 5px,82.3em 24px,82.3em 20px,82.3em 34px,82.3em 16px,82.3em 48px,82.3em 58px,82.3em 20px,82.3em 18px,82.3em 22px,82.3em 20px,82.3em 16px,82.3em 16px,82.3em 22px,82.3em 40px,82.3em 42px,82.3em 22px,82.3em 20px,82.3em 10px,82.3em 8.6px,127.8em 16px,127.8em 14px,127.8em 10px,127.8em 7.4px,127.8em 4.2px,127.8em 28px,127.8em 16px,127.8em 34px,127.8em 34px,127.8em 36px,127.8em 12px,127.8em 14px,127.8em 14px,127.8em 9px,127.8em 10px,127.8em 8.6px,127.8em 28px,127.8em 28px,127.8em 14px,127.8em 6.6px,127.8em 8.6px,127.8em 9.6px,127.8em 22px,127.8em 22px,127.8em 7.2px,127.8em 6.4px,127.8em 5px,127.8em 7.2px,82.1em 18px,82.1em 16px,82.1em 20px,82.1em 8.6px,82.1em 5.4px,82.1em 9.6px,82.1em 6.4px,82.1em 6.6px,82.1em 6.8px,82.1em 7.4px,82.1em 3.6px,82.1em 3.8px,82.1em 20px,82.1em 16px,82.1em 22px,82.1em 20px,82.1em 10px,82.1em 38px,82.1em 42px,82.1em 12px,82.1em 10px,82.1em 10px,82.1em 10px,82.1em 30px,82.1em 20px,82.1em 40px,82.1em 44px,82.1em 14px,82.1em 12px,82.1em 14px,82.1em 14px,82.1em 14px,82.1em 18px,82.1em 14px,82.3em 18px,82.3em 14px,82.3em 10px,82.3em 9.4px,82.3em 9px,82.3em 6px,82.3em 7px,82.3em 5.2px,82.3em 5px,82.3em 3.4px,82.3em 18px,82.3em 14px,82.3em 24px,82.3em 12px,82.3em 36px,82.3em 38px,82.3em 12px,82.3em 18px,82.3em 18px,82.3em 12px,82.3em 12px,82.3em 26px,82.3em 30px,82.3em 14px,82.3em 7px,82.3em 9px,82.3em 20px,82.3em 22px,82.3em 8.6px,82.3em 6.8px,82.3em 12px,82.3em 14px,82.3em 3.2px,82.3em 3.4px,82.3em 4.8px,82.3em 5.6px,82.1em 12px,82.1em 10px,82.1em 7.8px,82.1em 7.4px,82.1em 4px,82.1em 14px,82.1em 8.6px,82.1em 26px,82.1em 30px,82.1em 14px,82.1em 7.8px,82.1em 10px,82.1em 20px,82.1em 26px,82.1em 9px,82.1em 5px,82.1em 7.4px,82.1em 8.4px,82.1em 16px,82.1em 18px,82.1em 6.2px,82.1em 4.8px,156.6em 14px,156.6em 9.8px,156.6em 16px,156.6em 20px,156.6em 9.8px,156.6em 30px,156.6em 20px,100% 64px,104.8em 17.7px,76.9em 22.4px,92.6em 17.3px,104.4em 27.1px,109.1em 12px,109.1em 7.4px,109.1em 8.4px,109.1em 2.6px,109.1em 12px,109.1em 8px,109.1em 24px,109.1em 28px,109.1em 7.4px,109.1em 9.2px,109.1em 7px,109.1em 14px,109.1em 16px,109.1em 18px,109.1em 5px,109.1em 4.4px,109.1em 5.2px,163em 7px,163em 7px,163em 8px,163em 14px,161.8em 6.8px,161.8em 14px,161.8em 2.6px,161.8em 12px,161.8em 8px,161.8em 14px,161.8em 26px,161.8em 30px,161.8em 8px,161.8em 10px,161.8em 9px,161.8em 10px,161.8em 10px,163em 26px,163em 14px,163em 14px,163em 7.4px,163em 6.8px,163em 26px,163em 40px,163em 24px,163em 50px,163em 56px,163em 58px,163em 24px,163em 26px,163em 24px,163em 20px,163em 30px,163em 30px,163em 34px,163em 26px,163em 28px,88.8em 16px,88.8em 10px,88.8em 8.2px,88.8em 4.6px,88.8em 18px,88.8em 8.6px,88.8em 32px,88.8em 36px,88.8em 16px,88.8em 9.4px,88.8em 12px,88.8em 22px,88.8em 22px,88.8em 7.2px,88.8em 14px,109.1em 26px,109.1em 20px,109.1em 14px,109.1em 9px,109.1em 8px,109.1em 6.4px,109.1em 28px,109.1em 30px,109.1em 20px,109.1em 54px,109.1em 56px,109.1em 28px,109.1em 22px,109.1em 14px,109.1em 18px,109.1em 42px,109.1em 46px,109.1em 18px,109.1em 16px,109.1em 18px,109.1em 18px,109.1em 6.6px,109.1em 8.2px,161.8em 24px,161.8em 12px,161.8em 6.6px,161.8em 5.4px,161.8em 26px,161.8em 28px,161.8em 16px,161.8em 50px,161.8em 56px,161.8em 22px,161.8em 24px,161.8em 18px,161.8em 18px,161.8em 28px,161.8em 12px,161.8em 26px,161.8em 16px,88.8em 24px,88.8em 26px,88.8em 16px,88.8em 48px,88.8em 26px,88.8em 6.8px,98.7em 18px,98.7em 12px,98.7em 7.4px,98.7em 4.2px,98.7em 4.2px,98.7em 18px,98.7em 18px,98.7em 10px,98.7em 34px,98.7em 36px,98.7em 14px,98.7em 9.6px,98.7em 14px,98.7em 22px,98.7em 24px,98.7em 7px,98.7em 8.2px,98.7em 12px,98.7em 8.6px,161.8em 16px,161.8em 2.8px,161.8em 20px,161.8em 12px,161.8em 30px,161.8em 34px,161.8em 10px,161.8em 6.8px,161.8em 20px,161.8em 12px,161.8em 14px,161.8em 4.2px,163em 20px,163em 12px,163em 3.8px,163em 18px,163em 9.8px,163em 40px,163em 44px,163em 14px,163em 12px,163em 14px,163em 26px,163em 30px,163em 12px,163em 7.8px,163em 8px,163em 20px,109.1em 16px,109.1em 12px,109.1em 7.8px,109.1em 4.4px,109.1em 22px,109.1em 12px,109.1em 32px,109.1em 38px,109.1em 16px,109.1em 12px,109.1em 24px,109.1em 26px,109.1em 7px,109.1em 9.2px,109.1em 10px,81.2em 6.2px,81.2em 7.4px,81.2em 8px,81.2em 12px,81.2em 12px,81.2em 2.8px,81.2em 3px,81.2em 3.6px,81.2em 6.6px,81.2em 6.8px,81.2em 7.8px,81.2em 2.2px,81.2em 1.6px,81.2em 1.6px,81.2em 20px,81.2em 16px,81.2em 10px,81.2em 5.6px,81.2em 22px,81.2em 22px,81.2em 14px,81.2em 42px,81.2em 42px,81.2em 20px,81.2em 14px,81.2em 30px,81.2em 36px,81.2em 9.2px,81.2em 16px,81.2em 7.4px,81.2em 5.4px,81.2em 6px,81.2em 8.2px,81.2em 9.6px,98.7em 26px,98.7em 16px,98.7em 26px,98.7em 24px,98.7em 14px,98.7em 50px,98.7em 34px,98.7em 16px,117.1em 20px,117.1em 14px,117.1em 10px,117.1em 7px,117.1em 5.8px,117.1em 3.8px,117.1em 20px,117.1em 22px,117.1em 10px,117.1em 38px,117.1em 46px,117.1em 20px,117.1em 14px,117.1em 26px,117.1em 30px,117.1em 14px,117.1em 7.8px,117.1em 12px,117.1em 26px,117.1em 28px,117.1em 8.6px,117.1em 6.2px,113.6em 9.8px,113.6em 10px,113.6em 14px,113.6em 8.8px,113.6em 9px,113.6em 7.2px,113.6em 4px,113.6em 16px,113.6em 14px,113.6em 8px,113.6em 20px,113.6em 18px,113.6em 22px,113.6em 30px,113.6em 14px,113.6em 14px,113.6em 18px,113.6em 6.6px,112em 8.4px,112em 14px,112em 9.6px,112em 9px,112em 5px,112em 14px,112em 12px,112em 8px,112em 16px,112em 10px,112em 26px,112em 18px,112em 20px,112em 10px,117.1em 14px,117.1em 8.8px,117.1em 7px,117.1em 4px,117.1em 18px,117.1em 10px,117.1em 28px,117.1em 30px,117.1em 14px,117.1em 12px,117.1em 18px,117.1em 20px,117.1em 18px,117.1em 4.2px,117.1em 4.8px,117.1em 5.4px,117.1em 22px,117.1em 24px,117.1em 6.6px,117.1em 7px,83.6em 9.2px,83.6em 14px,83.6em 8.8px,83.6em 10px,83.6em 6px,83.6em 14px,83.6em 14px,83.6em 8.6px,83.6em 12px,83.6em 18px,83.6em 18px,83.6em 26px,83.6em 20px,83.6em 22px,83.6em 14px,83.6em 12px,83.6em 7.4px,112em 12px,112em 10px,112em 22px,112em 12px,112em 26px,112em 26px,112em 28px,112em 22px,112em 24px,112em 22px,112em 6.8px,112em 20px,112em 20px,112em 4.2px,112em 6.4px,112em 8.8px,112em 9.2px,112em 9.6px,112em 2.6px,112em 3px,83.6em 16px,83.6em 12px,83.6em 3px,83.6em 22px,83.6em 14px,83.6em 32px,83.6em 34px,83.6em 10px,83.6em 22px,83.6em 22px,83.6em 6.6px,83.6em 20px,83.6em 24px,83.6em 6.8px,83.6em 5.2px,83.6em 7.4px,81.2em 16px,81.2em 9.6px,81.2em 16px,81.2em 12px,81.2em 10px,113.6em 6px,113.6em 6.4px,113.6em 8px,113.6em 12px,113.6em 9px,100% 100px,127.4em 18px,127.4em 12px,127.4em 30px,127.4em 18px,127.4em 20px,127.4em 20px,127.4em 6.4px,91.5em 20px,91.5em 12px,91.5em 30px,91.5em 22px,91.5em 16px,127.4em 24px,127.4em 24px,127.4em 16px,127.4em 48px,127.4em 36px,127.4em 28px,86.5em 16px,86.5em 8px,86.5em 18px,86.5em 16px,86.5em 12px,86.5em 12px,86.5em 6.6px,103.5em 7.4px,103.5em 8px,103.5em 12px,103.5em 14px,103.5em 8.6px,103.5em 9.6px,101.8em 10px,101.8em 8px,101.8em 14px,101.8em 14px,101.8em 12px,91.5em 26px,91.5em 28px,91.5em 14px,91.5em 50px,91.5em 34px,91.5em 38px,101.8em 26px,101.8em 14px,101.8em 38px,101.8em 28px,101.8em 22px,101.8em 24px,101.8em 20px,101.8em 7.8px,86.5em 20px,86.5em 20px,86.5em 14px,86.5em 40px,86.5em 22px,86.5em 18px,86.5em 9.6px,103.5em 22px,103.5em 10px,103.5em 30px,103.5em 22px,103.5em 18px,103.5em 18px,103.5em 20px,103.5em 16px,103.5em 6px,93.9em 16px,93.9em 14px,93.9em 8px,93.9em 14px,93.9em 12px,93.9em 30px,93.9em 26px,93.9em 12px,91.8em 28px,91.8em 18px,91.8em 40px,91.8em 24px,91.8em 28px,91.8em 28px,91.8em 32px,91.8em 7.4px,159.3em 12px,159.3em 14px,159.3em 8px,159.3em 14px,159.3em 14px,159.3em 24px,159.3em 14px,93.9em 22px,93.9em 12px,93.9em 22px,93.9em 16px,93.9em 8.6px,148.2em 12px,148.2em 12px,148.2em 8px,148.2em 18px,148.2em 16px,148.2em 22px,148.2em 12px,103.5em 14px,103.5em 8px,103.5em 20px,103.5em 16px,103.5em 12px,103.5em 10px,101.8em 20px,101.8em 12px,101.8em 22px,101.8em 22px,101.8em 14px,101.8em 12px,148.2em 7.4px,148.2em 8px,148.2em 9.2px,148.2em 20px,148.2em 10px,148.2em 24px,148.2em 14px,159.3em 6.6px,159.3em 7px,159.3em 8px,159.3em 14px,91.8em 22px,91.8em 14px,91.8em 26px,91.8em 16px,91.8em 16px,91.8em 22px,100% 60px,97.1em 16px,97.1em 8.6px,97.1em 18px,97.1em 24px,97.1em 16px,97.1em 34px,97.1em 18px,97.1em 36px,97.1em 36px,140.1em 12px,140.1em 14px,140.1em 16px,140.1em 16px,140.1em 10px,140.1em 9px,140.1em 22px,140.1em 26px,140.1em 24px,111.4em 7.6px,111.4em 9px,111.4em 14px,111.4em 14px,111.4em 10px,111.4em 18px,111.4em 16px,111.4em 18px,111.4em 14px,111.4em 22px,101.6em 14px,101.6em 7.8px,101.6em 18px,101.6em 20px,101.6em 20px,101.6em 28px,101.6em 16px,101.6em 12px,101.6em 24px,84.1em 9.8px,84.1em 9.8px,84.1em 16px,84.1em 14px,84.1em 8.6px,84.1em 20px,84.1em 20px,86.4em 12px,86.4em 7.8px,86.4em 12px,86.4em 14px,86.4em 14px,86.4em 22px,86.4em 16px,82.8em 9.2px,82.8em 8.4px,82.8em 14px,82.8em 10px,82.8em 16px,82.8em 9.8px,82.8em 18px,82.8em 16px,82.8em 26px,100% 92px;
  background-position: 0 128px,15em 127.1px,97em 124.5px,26.5em 124.7px,6em 136.1px,67.5em 113px,67.5em 124px,67.5em 109px,67.5em 109.2px,67.5em 116px,67.5em 124.4px,67.5em 131.1px,67.5em 126.3px,67.5em 123.5px,67.5em 131.5px,67.5em 131px,67.5em 136px,67.5em 135px,67.5em 148px,67.5em 112px,67.5em 115px,67.5em 118px,67.5em 108px,67.5em 108px,67.5em 115px,67.5em 142px,67.5em 129px,67.5em 119px,67.5em 125px,67.5em 128px,67.5em 120px,67.5em 123px,67.5em 131px,67.5em 137px,67.5em 145px,29.5em 130px,29.5em 134px,29.5em 137px,29.5em 144px,29.5em 131.3px,29.5em 131.5px,29.5em 144.5px,29.5em 140px,29.5em 147px,29.5em 147px,29.5em 144px,29.5em 130px,29.5em 135px,29.5em 135px,29.5em 145.4px,29.5em 134px,29.5em 129px,29.5em 132px,29.5em 131px,29.5em 137px,29.5em 136px,29.5em 139px,29.5em 143px,-7.5em 88px,-7.5em 120px,-7.5em 117px,-7.5em 79px,-7.5em 88px,-7.5em 90px,-7.5em 115px,-7.5em 111px,-7.5em 139.8px,-7.5em 108px,-7.5em 114px,-7.5em 111.1px,-7.5em 117px,-7.5em 135px,-7.5em 135px,-7.5em 121px,-7.5em 137px,-7.5em 89px,-7.5em 84px,-7.5em 77px,-7.5em 85px,-7.5em 111px,-7.5em 90px,-7.5em 88px,-7.5em 105px,-7.5em 120px,-7.5em 126px,-7.5em 114px,-7.5em 117px,-7.5em 109px,-7.5em 117px,-7.5em 136px,-7.5em 139px,29.5em 83px,29.5em 109px,29.5em 121px,29.5em 77px,29.5em 81px,29.5em 92px,29.5em 105px,29.5em 127px,29.5em 140.5px,29.5em 105px,29.5em 105px,29.5em 114.2px,29.5em 111px,29.5em 127px,29.5em 118px,29.5em 136px,29.5em 84px,29.5em 91px,29.5em 91px,29.5em 79px,29.5em 76px,29.5em 95px,29.5em 112px,29.5em 94px,29.5em 110px,29.5em 115px,29.5em 104px,29.5em 116px,29.5em 136px,29.5em 120px,29.5em 126px,29.5em 138px,29.5em 140px,67.5em 103px,67.5em 120px,67.5em 128px,67.5em 95px,67.5em 99px,67.5em 105px,67.5em 125px,67.5em 129px,67.5em 136px,67.5em 124px,67.5em 142px,67.5em 104px,67.5em 104px,67.5em 99px,67.5em 93px,67.5em 108px,67.5em 121px,67.5em 127px,67.5em 123px,67.5em 142px,67.5em 136.2px,44em 141px,44em 143.5px,44em 135px,44em 143.1px,44em 133.6px,44em 143px,44em 141.6px,44em 148px,44em 145px,44em 146px,44em 141px,44em 142px,44em 144px,44em 135px,44em 133px,44em 134px,44em 147.7px,44em 142.1px,44em 136.7px,44em 135.4px,44em 141.6px,-3em 144.7px,-3em 146.5px,-3em 142.2px,-3em 137px,-3em 142.2px,-3em 145px,-3em 148.1px,-3em 144px,-3em 147px,-3em 142px,-3em 138px,-3em 134px,-3em 145.7px,-3em 141.2px,-3em 136.1px,-3em 135.8px,-3em 142.5px,-3em 147.5px,44em 90px,44em 114px,44em 119px,44em 84px,44em 86px,44em 95px,44em 111px,44em 122.8px,44em 104.7px,44em 106.9px,44em 117.3px,44em 112px,44em 129px,44em 133px,44em 120px,44em 139px,44em 91px,44em 99px,44em 93px,44em 83px,44em 84px,44em 100px,44em 119px,44em 106px,44em 115px,44em 117px,44em 109px,44em 119px,44em 130px,44em 120px,44em 120px,44em 122px,44em 141px,44em 132px,44em 124px,44em 134px,44em 135px,44em 135.6px,44em 142.2px,-7.5em 108px,-7.5em 120px,-7.5em 133px,-7.5em 104px,-7.5em 105px,-7.5em 109px,-7.5em 116.9px,-7.5em 124.4px,-7.5em 136.7px,-7.5em 119.6px,-7.5em 123px,-7.5em 126.8px,-7.5em 128px,-7.5em 135px,-7.5em 129px,-7.5em 142px,-7.5em 108px,-7.5em 106px,-7.5em 108px,-7.5em 103px,-7.5em 103px,-7.5em 113px,-7.5em 109px,-7.5em 123px,-7.5em 121px,-7.5em 120px,-7.5em 125px,-7.5em 116px,-7.5em 141px,-7.5em 132px,-7.5em 124px,-7.5em 134px,-7.5em 136px,8.5em 138.1px,8.5em 145.5px,8.5em 148px,8.5em 138px,8.5em 141px,8.5em 142.5px,8.5em 144.9px,8.5em 149px,8.5em 144px,8.5em 145px,8.5em 148.5px,8.5em 145.6px,49em 135.9px,49em 134px,49em 121px,49em 134px,49em 139.7px,49em 129px,49em 115px,49em 118px,49em 119px,49em 139.4px,49em 141.2px,49em 143px,49em 142px,49em 136px,49em 142px,49em 136px,49em 144px,49em 141px,49em 136px,49em 139px,49em 140px,49em 134px,49em 129px,49em 121px,49em 125px,49em 117px,49em 117px,49em 114px,49em 125px,49em 135px,49em 139px,29.5em 103px,29.5em 118px,29.5em 96px,29.5em 102px,29.5em 103.9px,29.5em 115px,29.5em 121.4px,29.5em 119.8px,29.5em 118px,29.5em 124px,29.5em 132px,29.5em 126px,29.5em 141px,29.5em 102px,29.5em 99px,29.5em 106px,29.5em 95px,29.5em 101px,29.5em 103px,29.5em 115px,29.5em 118px,29.5em 117px,29.5em 122px,29.5em 113px,29.5em 138px,29.5em 129px,29.5em 119px,8.5em 100px,8.5em 119px,8.5em 123px,8.5em 95px,8.5em 100px,8.5em 108.8px,8.5em 117px,8.5em 124.9px,8.5em 115.3px,8.5em 120.3px,8.5em 121px,8.5em 130px,8.5em 137px,8.5em 124px,8.5em 137px,8.5em 100px,8.5em 103px,8.5em 110px,8.5em 99px,8.5em 94px,8.5em 109px,8.5em 107px,8.5em 108px,8.5em 119px,8.5em 124px,8.5em 116px,8.5em 127.2px,8.5em 132px,8.5em 124px,8.5em 119px,8.5em 138.8px,8.5em 132px,8.5em 124px,8.5em 140px,8.5em 127.1px,8.5em 142px,8.5em 140.2px,8.5em 133px,8.5em 140.3px,-17em 134px,-17em 137.9px,-17em 124px,-17em 132px,-17em 130.4px,-17em 136.2px,-17em 119px,-17em 121px,-17em 125px,-17em 127px,-17em 132px,-17em 135.4px,-17em 136.1px,-17em 142px,-17em 144px,-17em 137px,-17em 140px,-17em 137px,-17em 144px,-17em 134px,-17em 135px,-17em 130px,-17em 135px,-17em 138px,-17em 140.9px,-17em 135px,-17em 124px,-17em 125px,-17em 119px,-17em 119px,-17em 124px,-17em 131px,-17em 135px,-17em 126px,-17em 131px,49em 97px,49em 124px,49em 124px,49em 94px,49em 94.7px,49em 97px,49em 120.1px,49em 106.6px,49em 107.3px,49em 112.6px,49em 113px,49em 135px,49em 123px,49em 137px,49em 97px,49em 113px,49em 101px,49em 94px,49em 93px,49em 96px,49em 114px,49em 124px,49em 121px,49em 120px,49em 140px,49em 130.9px,49em 124px,49em 124px,49em 127px,49em 129.4px,49em 135px,49em 141.8px,44em 107px,44em 120px,44em 133px,44em 102.7px,44em 108.9px,44em 110px,44em 115.5px,44em 124px,44em 135.5px,44em 116.4px,44em 122px,44em 125px,44em 122px,44em 131px,44em 127px,44em 141px,44em 107px,44em 110px,44em 110px,44em 102px,44em 108px,44em 126px,44em 117px,44em 119px,44em 122px,44em 115px,44em 124px,44em 131px,44em 134px,44em 135px,44em 135px,44em 136px,44em 136.9px,44em 142.1px,44em 144.4px,-3em 95px,-3em 105px,-3em 89px,-3em 95.5px,-3em 95.4px,-3em 100px,-3em 107px,-3em 105.5px,-3em 109.6px,-3em 108.2px,-3em 112px,-3em 120px,-3em 120px,-3em 138px,-3em 95px,-3em 107px,-3em 101px,-3em 95px,-3em 89px,-3em 94px,-3em 135px,-3em 122px,-3em 109px,-3em 105px,-3em 117px,-3em 100px,-3em 107px,-3em 133px,-3em 137.5px,-17em 105px,-17em 122px,-17em 124px,-17em 103.3px,-17em 113.9px,-17em 125px,-17em 137px,-17em 105px,-17em 114px,-17em 122px,-17em 110px,-17em 103px,-17em 104px,-17em 121.6px,-17em 115px,-17em 121.5px,-17em 122px,-17em 127px,-17em 124px,-17em 140.5px,-17em 135px,-17em 128.8px,-17em 123px,-17em 132px,-17em 133.7px,-17em 137.6px,-17em 142.7px,-17em 134.1px,10.5em 121px,10.5em 125px,10.5em 115px,10.5em 134.5px,10.5em 118.5px,10.5em 120.9px,10.5em 113.5px,10.5em 114.2px,10.5em 118.1px,10.5em 136px,10.5em 122.8px,10.5em 123.7px,10.5em 134px,10.5em 136px,10.5em 129px,10.5em 131px,10.5em 141px,10.5em 121px,10.5em 116px,10.5em 126px,10.5em 118px,10.5em 126px,10.5em 136px,10.5em 125px,10.5em 120px,10.5em 115px,10.5em 115px,10.5em 113px,10.5em 113px,10.5em 120px,10.5em 123px,10.5em 117px,10.5em 134px,10.5em 136px,-3em 108px,-3em 119px,-3em 128px,-3em 104.3px,-3em 108.4px,-3em 113.7px,-3em 117.2px,-3em 117.9px,-3em 121.5px,-3em 122.2px,-3em 121px,-3em 129px,-3em 126px,-3em 138px,-3em 108px,-3em 117px,-3em 113px,-3em 104px,-3em 108px,-3em 119px,-3em 127px,-3em 120px,-3em 124px,-3em 117px,-3em 132.7px,-3em 126.8px,-3em 128px,-3em 130px,-3em 130.6px,-3em 136.9px,-3em 137px,-3em 136px,-3em 142.8px,-3em 140.2px,-3em 137.3px,-3em 137.4px,10.5em 126px,10.5em 131px,10.5em 135.7px,10.5em 122.5px,10.5em 133.1px,10.5em 135px,10.5em 140.5px,10.5em 125px,10.5em 124px,10.5em 122px,10.5em 126.6px,10.5em 125px,10.5em 131px,10.5em 128px,10.5em 128.7px,10.5em 140.2px,10.5em 135.4px,10.5em 129.5px,10.5em 136px,10.5em 133px,10.5em 134.5px,10.5em 139.4px,8.5em 124px,8.5em 130.4px,8.5em 134px,8.5em 128px,8.5em 138.7px,8.5em 123px,8.5em 130px,0 96px,37em 107.8px,-17.5em 104.9px,48.5em 115.5px,-21.5em 99.6px,14em 110px,14em 117.6px,14em 116px,14em 115.6px,14em 119px,14em 123px,14em 110px,14em 108px,14em 109.8px,14em 108.6px,14em 121px,14em 118px,14em 116px,14em 115px,14em 123.4px,14em 115.9px,14em 115.9px,40em 116.4px,40em 121.7px,40em 121.8px,40em 116px,100.5em 115.7px,100.5em 108px,100.5em 112.8px,100.5em 117px,100.5em 120.8px,100.5em 115px,100.5em 108px,100.5em 104px,100.5em 117.6px,100.5em 106px,100.5em 106px,100.5em 119px,100.5em 119px,40em 60px,40em 86px,40em 55px,40em 73.9px,40em 76px,40em 78px,40em 90px,40em 107px,40em 60px,40em 69px,40em 81px,40em 67px,40em 54px,40em 58px,40em 71px,40em 85px,40em 93px,40em 99px,40em 103px,40em 104px,52.5em 96px,52.5em 102px,52.5em 92.2px,52.5em 104px,52.5em 110px,52.5em 119.2px,52.5em 96px,52.5em 98px,52.5em 92px,52.5em 102.3px,52.5em 100px,52.5em 102px,52.5em 108px,52.5em 117.3px,52.5em 115px,14em 76px,14em 85px,14em 70px,14em 81.3px,14em 90.6px,14em 91.8px,14em 94px,14em 98px,14em 110px,14em 75px,14em 81px,14em 69px,14em 75px,14em 107px,14em 83px,14em 85px,14em 89px,14em 81px,14em 91px,14em 109px,14em 111px,14em 111.3px,14em 110.7px,100.5em 79px,100.5em 74px,100.5em 91.4px,100.5em 96.5px,100.5em 96px,100.5em 99px,100.5em 112px,100.5em 78px,100.5em 81px,100.5em 84px,100.5em 73px,100.5em 83px,100.5em 84px,100.5em 100px,100.5em 103px,100.5em 104px,100.5em 107px,52.5em 83px,52.5em 98px,52.5em 110px,52.5em 83px,52.5em 99px,52.5em 109px,-1.5em 91px,-1.5em 103px,-1.5em 88.9px,-1.5em 99.6px,-1.5em 104.7px,-1.5em 104px,-1.5em 106px,-1.5em 114px,-1.5em 92px,-1.5em 93px,-1.5em 89px,-1.5em 98px,-1.5em 94px,-1.5em 103px,-1.5em 103px,-1.5em 104.6px,-1.5em 113.2px,-1.5em 111px,-1.5em 112.3px,100.5em 87px,100.5em 105.5px,100.5em 103px,100.5em 112px,100.5em 88px,100.5em 95px,100.5em 98px,100.5em 112.9px,100.5em 105px,100.5em 112px,100.5em 111px,100.5em 116.4px,40em 89px,40em 98px,40em 99.4px,40em 104px,40em 112.7px,40em 89px,40em 87px,40em 89px,40em 90px,40em 89px,40em 97px,40em 97px,40em 95px,40em 111.2px,40em 100.2px,40em 103px,14em 82px,14em 91px,14em 79.4px,14em 90.5px,14em 99px,14em 110px,14em 82px,14em 90px,14em 78px,14em 92px,14em 91px,14em 99px,14em 111.6px,14em 102px,14em 112px,2em 106.4px,2em 111.9px,2em 112.4px,2em 107px,2em 109px,2em 114.4px,2em 109.5px,2em 109.3px,2em 109.6px,2em 111.3px,2em 112.6px,2em 111.9px,2em 113.1px,2em 116px,2em 82px,2em 96px,2em 79px,2em 93.5px,2em 96px,2em 99px,2em 107px,2em 82px,2em 84px,2em 78px,2em 86px,2em 97px,2em 90px,2em 107.2px,2em 106px,2em 100.3px,2em 100.5px,2em 102.8px,2em 105.4px,2em 108.8px,-1.5em 78px,-1.5em 90px,-1.5em 96px,-1.5em 97px,-1.5em 107px,-1.5em 79px,-1.5em 90px,-1.5em 104px,-6em 80px,-6em 87px,-6em 77px,-6em 86.1px,-6em 91.6px,-6em 95.8px,-6em 93px,-6em 98px,-6em 110px,-6em 80px,-6em 83px,-6em 76px,-6em 85px,-6em 88px,-6em 95px,-6em 86px,-6em 108.1px,-6em 95px,-6em 97px,-6em 95px,-6em 96.7px,-6em 108.6px,39em 98.5px,39em 98px,39em 92px,39em 100.9px,39em 95.4px,39em 90.6px,39em 101px,39em 102px,39em 103px,39em 109.6px,39em 98px,39em 95px,39em 97px,39em 92px,39em 95px,39em 90px,39em 101px,39em 108.7px,24em 101px,24em 95px,24em 101.1px,24em 97.5px,24em 110.6px,24em 105px,24em 105px,24em 109.4px,24em 101px,24em 107px,24em 96px,24em 97px,24em 101px,24em 108px,-6em 85px,-6em 91.1px,-6em 82.8px,-6em 92.9px,-6em 99px,-6em 107px,-6em 85px,-6em 91px,-6em 82px,-6em 91px,-6em 91px,-6em 95px,-6em 100px,-6em 104.9px,-6em 98.2px,-6em 108.6px,-6em 99px,-6em 96px,-6em 98.1px,-6em 106.6px,-15.5em 98.1px,-15.5em 92px,-15.5em 96.3px,-15.5em 93px,-15.5em 107.9px,-15.5em 102px,-15.5em 102px,-15.5em 108px,-15.5em 105px,-15.5em 98px,-15.5em 95px,-15.5em 93px,-15.5em 94px,-15.5em 91px,-15.5em 104px,-15.5em 105px,-15.5em 107px,24em 78px,24em 87px,24em 94px,24em 104px,24em 78px,24em 85px,24em 91px,24em 86px,24em 90px,24em 96px,24em 92.1px,24em 93px,24em 98px,24em 107.4px,24em 100.6px,24em 102.4px,24em 104.2px,24em 106px,24em 104.9px,24em 106.6px,-15.5em 76px,-15.5em 89px,-15.5em 96.2px,-15.5em 93px,-15.5em 103px,-15.5em 77px,-15.5em 86px,-15.5em 88px,-15.5em 90px,-15.5em 95px,-15.5em 104.8px,-15.5em 98px,-15.5em 95px,-15.5em 95.7px,-15.5em 106px,-15.5em 102.7px,2em 99px,2em 105.1px,2em 99px,2em 102px,2em 104px,39em 96.8px,39em 101.6px,39em 101.2px,39em 97px,39em 100px,0 60px,18em 94px,18em 101px,18em 86px,18em 88px,18em 83px,18em 95px,18em 99.5px,29em 91px,29em 99px,29em 85px,29em 80px,29em 94px,18em 70px,18em 86px,18em 95px,18em 70px,18em 78px,18em 84px,44.5em 92px,44.5em 99.6px,44.5em 90px,44.5em 87px,44.5em 96px,44.5em 97px,44.5em 95.1px,69em 98.5px,69em 98.9px,69em 96px,69em 94px,69em 98.4px,69em 97.7px,3.5em 95px,3.5em 98.4px,3.5em 93px,3.5em 94px,3.5em 96px,29em 59px,29em 79px,29em 93px,29em 59px,29em 74px,29em 74px,3.5em 80px,3.5em 93px,3.5em 72px,3.5em 75px,3.5em 68px,3.5em 83px,3.5em 88px,3.5em 94.4px,44.5em 69px,44.5em 85px,44.5em 92px,44.5em 69px,44.5em 83px,44.5em 88px,44.5em 95.4px,69em 82px,69em 94px,69em 78px,69em 78px,69em 78px,69em 86px,69em 85px,69em 89px,69em 92.4px,-14em 77px,-14em 89px,-14em 95.3px,-14em 89px,-14em 91px,-14em 78px,-14em 76px,-14em 91px,.5em 76px,.5em 88px,.5em 70px,.5em 75px,.5em 66px,.5em 76px,.5em 77px,.5em 83.4px,13.5em 80px,13.5em 89px,13.5em 94.7px,13.5em 90px,13.5em 90px,13.5em 80px,13.5em 89px,-14em 80px,-14em 90px,-14em 82px,-14em 85px,-14em 88.8px,56.5em 79px,56.5em 88px,56.5em 92.7px,56.5em 84px,56.5em 85px,56.5em 79px,56.5em 89px,69em 85px,69em 91.5px,69em 81px,69em 84px,69em 88px,69em 89px,3.5em 79px,3.5em 88px,3.5em 78px,3.5em 80px,3.5em 86px,3.5em 87px,56.5em 90.2px,56.5em 90.7px,56.5em 89px,56.5em 78px,56.5em 88px,56.5em 77px,56.5em 84px,13.5em 83.8px,13.5em 89.1px,13.5em 89.2px,13.5em 83px,.5em 75px,.5em 84px,.5em 73px,.5em 75px,.5em 68px,.5em 77px,0 70px,43em 63px,43em 76.6px,43em 76px,43em 71px,43em 79px,43em 61px,43em 76px,43em 59px,43em 59px,104em 75px,104em 71px,104em 80px,104em 82px,104em 87px,104em 88.3px,104em 75px,104em 71px,104em 73px,15em 74.9px,15em 72.5px,15em 77px,15em 76px,15em 79px,15em 74px,15em 74px,15em 72px,15em 75px,15em 68px,-18.5em 75px,-18.5em 85.9px,-18.5em 85px,-18.5em 84px,-18.5em 84px,-18.5em 74px,-18.5em 85px,-18.5em 88px,-18.5em 78px,4.5em 80.5px,4.5em 80.5px,4.5em 86px,4.5em 84px,4.5em 90.2px,4.5em 80px,4.5em 80px,29em 70px,29em 76.8px,29em 80px,29em 78px,29em 80px,29em 70px,29em 76px,-20em 73.4px,-20em 74.7px,-20em 76px,-20em 82px,-20em 77px,-20em 81px,-20em 73px,-20em 75px,-20em 66px,0 68px;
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
  background-image: radial-gradient(circle 1.44px at 1.44px 1.44px,rgba(255,255,255,.95) 0,rgba(255,255,255,.855) 35%,rgba(255,246,220,.475) 70%,rgba(255,246,220,0) 100%),radial-gradient(ellipse 9px .67px at 9px .67px,rgba(255,246,220,.902) 0,rgba(255,246,220,.427) 22%,rgba(255,246,220,.114) 55%,rgba(255,246,220,0) 100%),radial-gradient(ellipse .67px 10.35px at .67px 10.35px,rgba(255,246,220,.902) 0,rgba(255,246,220,.427) 22%,rgba(255,246,220,.114) 55%,rgba(255,246,220,0) 100%),radial-gradient(circle 4.95px at 4.95px 4.95px,rgba(255,246,220,.361) 0,rgba(255,246,220,.133) 40%,rgba(255,246,220,0) 100%),radial-gradient(circle 1.68px at 1.68px 1.68px,rgba(255,255,255,.95) 0,rgba(255,255,255,.855) 35%,rgba(236,238,255,.475) 70%,rgba(236,238,255,0) 100%),radial-gradient(ellipse 10.5px .79px at 10.5px .79px,rgba(236,238,255,.902) 0,rgba(236,238,255,.427) 22%,rgba(236,238,255,.114) 55%,rgba(236,238,255,0) 100%),radial-gradient(ellipse .79px 12.07px at .79px 12.07px,rgba(236,238,255,.902) 0,rgba(236,238,255,.427) 22%,rgba(236,238,255,.114) 55%,rgba(236,238,255,0) 100%),radial-gradient(circle 5.78px at 5.78px 5.78px,rgba(236,238,255,.361) 0,rgba(236,238,255,.133) 40%,rgba(236,238,255,0) 100%),radial-gradient(circle 1.04px at 1.04px 1.04px,rgba(255,255,255,.95) 0,rgba(255,255,255,.855) 35%,rgba(255,244,226,.475) 70%,rgba(255,244,226,0) 100%),radial-gradient(ellipse 6.5px .55px at 6.5px .55px,rgba(255,244,226,.902) 0,rgba(255,244,226,.427) 22%,rgba(255,244,226,.114) 55%,rgba(255,244,226,0) 100%),radial-gradient(ellipse .55px 7.47px at .55px 7.47px,rgba(255,244,226,.902) 0,rgba(255,244,226,.427) 22%,rgba(255,244,226,.114) 55%,rgba(255,244,226,0) 100%),radial-gradient(circle 3.58px at 3.58px 3.58px,rgba(255,244,226,.361) 0,rgba(255,244,226,.133) 40%,rgba(255,244,226,0) 100%),radial-gradient(circle 1.2px at 1.2px 1.2px,rgba(255,255,255,.95) 0,rgba(255,255,255,.855) 35%,rgba(255,248,232,.475) 70%,rgba(255,248,232,0) 100%),radial-gradient(ellipse 7.5px .56px at 7.5px .56px,rgba(255,248,232,.902) 0,rgba(255,248,232,.427) 22%,rgba(255,248,232,.114) 55%,rgba(255,248,232,0) 100%),radial-gradient(ellipse .56px 8.62px at .56px 8.62px,rgba(255,248,232,.902) 0,rgba(255,248,232,.427) 22%,rgba(255,248,232,.114) 55%,rgba(255,248,232,0) 100%),radial-gradient(circle 4.12px at 4.12px 4.12px,rgba(255,248,232,.361) 0,rgba(255,248,232,.133) 40%,rgba(255,248,232,0) 100%),radial-gradient(circle .88px at .88px .88px,rgba(255,255,255,.95) 0,rgba(255,255,255,.855) 35%,rgba(232,236,255,.475) 70%,rgba(232,236,255,0) 100%),radial-gradient(ellipse 5.5px .55px at 5.5px .55px,rgba(232,236,255,.902) 0,rgba(232,236,255,.427) 22%,rgba(232,236,255,.114) 55%,rgba(232,236,255,0) 100%),radial-gradient(ellipse .55px 6.32px at .55px 6.32px,rgba(232,236,255,.902) 0,rgba(232,236,255,.427) 22%,rgba(232,236,255,.114) 55%,rgba(232,236,255,0) 100%),radial-gradient(circle 3.03px at 3.03px 3.03px,rgba(232,236,255,.361) 0,rgba(232,236,255,.133) 40%,rgba(232,236,255,0) 100%),radial-gradient(circle .88px at .88px .88px,rgba(255,255,255,.95) 0,rgba(255,255,255,.855) 35%,rgba(255,246,226,.475) 70%,rgba(255,246,226,0) 100%),radial-gradient(ellipse 5.5px .55px at 5.5px .55px,rgba(255,246,226,.902) 0,rgba(255,246,226,.427) 22%,rgba(255,246,226,.114) 55%,rgba(255,246,226,0) 100%),radial-gradient(ellipse .55px 6.32px at .55px 6.32px,rgba(255,246,226,.902) 0,rgba(255,246,226,.427) 22%,rgba(255,246,226,.114) 55%,rgba(255,246,226,0) 100%),radial-gradient(circle 3.03px at 3.03px 3.03px,rgba(255,246,226,.361) 0,rgba(255,246,226,.133) 40%,rgba(255,246,226,0) 100%);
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
  background-image: radial-gradient(ellipse 3.36px 1.02px at 3.36px 1.02px,rgba(255,244,220,.44) 0,rgba(255,244,220,.22) 50%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 3.04px 1.92px at 3.04px 1.92px,rgba(60,46,60,.275) 0,rgba(60,46,60,.151) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.58px .5px at 1.58px .5px,rgba(255,244,220,.385) 0,rgba(255,244,220,.193) 50%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.42px .9px at 1.42px .9px,rgba(60,46,60,.25) 0,rgba(60,46,60,.138) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.68px .51px at 1.68px .51px,rgba(255,244,220,.358) 0,rgba(255,244,220,.179) 50%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.52px .96px at 1.52px .96px,rgba(60,46,60,.225) 0,rgba(60,46,60,.124) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 2.52px .77px at 2.52px .77px,rgba(255,244,220,.385) 0,rgba(255,244,220,.193) 50%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 2.28px 1.44px at 2.28px 1.44px,rgba(60,46,60,.25) 0,rgba(60,46,60,.138) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.78px .54px at 1.78px .54px,rgba(255,244,220,.275) 0,rgba(255,244,220,.138) 50%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.37px .5px at 1.37px .5px,rgba(255,244,220,.187) 0,rgba(255,244,220,.094) 50%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.16px .5px at 1.16px .5px,rgba(255,244,220,.275) 0,rgba(255,244,220,.138) 50%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.04px .66px at 1.04px .66px,rgba(60,46,60,.175) 0,rgba(60,46,60,.096) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.58px .5px at 1.58px .5px,rgba(255,244,220,.33) 0,rgba(255,244,220,.165) 50%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.42px .9px at 1.42px .9px,rgba(60,46,60,.21) 0,rgba(60,46,60,.116) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.37px .5px at 1.37px .5px,rgba(255,244,220,.385) 0,rgba(255,244,220,.193) 50%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.23px .78px at 1.23px .78px,rgba(60,46,60,.225) 0,rgba(60,46,60,.124) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.68px .51px at 1.68px .51px,rgba(255,244,220,.33) 0,rgba(255,244,220,.165) 50%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.52px .96px at 1.52px .96px,rgba(60,46,60,.21) 0,rgba(60,46,60,.116) 55%,rgba(60,46,60,0) 100%),radial-gradient(circle .63px at .63px .63px,rgba(255,244,220,.275) 0,rgba(255,244,220,.165) 30%,rgba(255,244,220,0) 100%),radial-gradient(circle .54px at .54px .54px,rgba(255,244,220,.225) 0,rgba(255,244,220,.135) 30%,rgba(255,244,220,0) 100%),radial-gradient(circle .59px at .59px .59px,rgba(255,244,220,.25) 0,rgba(255,244,220,.15) 30%,rgba(255,244,220,0) 100%),radial-gradient(circle .63px at .63px .63px,rgba(255,244,220,.25) 0,rgba(255,244,220,.15) 30%,rgba(255,244,220,0) 100%),radial-gradient(circle .63px at .63px .63px,rgba(255,244,220,.25) 0,rgba(255,244,220,.15) 30%,rgba(255,244,220,0) 100%),radial-gradient(circle .54px at .54px .54px,rgba(255,244,220,.225) 0,rgba(255,244,220,.135) 30%,rgba(255,244,220,0) 100%),radial-gradient(circle .94px at .94px .94px,rgba(60,46,60,.18) 0,rgba(60,46,60,.108) 30%,rgba(60,46,60,0) 100%),radial-gradient(circle .88px at .88px .88px,rgba(60,46,60,.162) 0,rgba(60,46,60,.097) 30%,rgba(60,46,60,0) 100%),radial-gradient(circle .83px at .83px .83px,rgba(60,46,60,.144) 0,rgba(60,46,60,.086) 30%,rgba(60,46,60,0) 100%),radial-gradient(circle .88px at .88px .88px,rgba(60,46,60,.153) 0,rgba(60,46,60,.092) 30%,rgba(60,46,60,0) 100%),radial-gradient(circle .88px at .88px .88px,rgba(60,46,60,.153) 0,rgba(60,46,60,.092) 30%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .65px .44px at .65px .44px,rgba(60,46,60,.073) 0,rgba(60,46,60,.037) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .65px .27px at .65px .27px,rgba(255,244,220,.095) 0,rgba(255,244,220,.044) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.31px .9px at 1.31px .9px,rgba(60,46,60,.105) 0,rgba(60,46,60,.053) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.31px .54px at 1.31px .54px,rgba(255,244,220,.137) 0,rgba(255,244,220,.063) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.22px .83px at 1.22px .83px,rgba(60,46,60,.169) 0,rgba(60,46,60,.085) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.22px .5px at 1.22px .5px,rgba(255,244,220,.22) 0,rgba(255,244,220,.102) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .64px .44px at .64px .44px,rgba(60,46,60,.141) 0,rgba(60,46,60,.07) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .64px .26px at .64px .26px,rgba(255,244,220,.183) 0,rgba(255,244,220,.084) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .97px .66px at .97px .66px,rgba(60,46,60,.111) 0,rgba(60,46,60,.056) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .97px .4px at .97px .4px,rgba(255,244,220,.145) 0,rgba(255,244,220,.067) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .77px .52px at .77px .52px,rgba(60,46,60,.069) 0,rgba(60,46,60,.035) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .77px .31px at .77px .31px,rgba(255,244,220,.09) 0,rgba(255,244,220,.042) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.1px .75px at 1.1px .75px,rgba(60,46,60,.125) 0,rgba(60,46,60,.063) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.1px .45px at 1.1px .45px,rgba(255,244,220,.163) 0,rgba(255,244,220,.075) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.02px .69px at 1.02px .69px,rgba(60,46,60,.091) 0,rgba(60,46,60,.045) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.02px .42px at 1.02px .42px,rgba(255,244,220,.118) 0,rgba(255,244,220,.054) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .69px .47px at .69px .47px,rgba(60,46,60,.117) 0,rgba(60,46,60,.058) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .69px .28px at .69px .28px,rgba(255,244,220,.152) 0,rgba(255,244,220,.07) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .99px .68px at .99px .68px,rgba(60,46,60,.102) 0,rgba(60,46,60,.051) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .99px .41px at .99px .41px,rgba(255,244,220,.133) 0,rgba(255,244,220,.061) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .52px .36px at .52px .36px,rgba(60,46,60,.06) 0,rgba(60,46,60,.03) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .52px .21px at .52px .21px,rgba(255,244,220,.077) 0,rgba(255,244,220,.036) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .99px .68px at .99px .68px,rgba(60,46,60,.09) 0,rgba(60,46,60,.045) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .99px .41px at .99px .41px,rgba(255,244,220,.117) 0,rgba(255,244,220,.054) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .94px .64px at .94px .64px,rgba(60,46,60,.137) 0,rgba(60,46,60,.068) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .94px .38px at .94px .38px,rgba(255,244,220,.178) 0,rgba(255,244,220,.082) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.22px .83px at 1.22px .83px,rgba(60,46,60,.131) 0,rgba(60,46,60,.065) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.22px .5px at 1.22px .5px,rgba(255,244,220,.17) 0,rgba(255,244,220,.078) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .57px .39px at .57px .39px,rgba(60,46,60,.121) 0,rgba(60,46,60,.061) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .57px .23px at .57px .23px,rgba(255,244,220,.158) 0,rgba(255,244,220,.073) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.28px .87px at 1.28px .87px,rgba(60,46,60,.124) 0,rgba(60,46,60,.062) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.28px .52px at 1.28px .52px,rgba(255,244,220,.162) 0,rgba(255,244,220,.075) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.1px .75px at 1.1px .75px,rgba(60,46,60,.1) 0,rgba(60,46,60,.05) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.1px .45px at 1.1px .45px,rgba(255,244,220,.13) 0,rgba(255,244,220,.06) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .81px .56px at .81px .56px,rgba(60,46,60,.142) 0,rgba(60,46,60,.071) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .81px .33px at .81px .33px,rgba(255,244,220,.184) 0,rgba(255,244,220,.085) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .75px .51px at .75px .51px,rgba(60,46,60,.081) 0,rgba(60,46,60,.04) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .75px .31px at .75px .31px,rgba(255,244,220,.105) 0,rgba(255,244,220,.049) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .68px .46px at .68px .46px,rgba(60,46,60,.162) 0,rgba(60,46,60,.081) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .68px .28px at .68px .28px,rgba(255,244,220,.211) 0,rgba(255,244,220,.097) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse .81px .55px at .81px .55px,rgba(60,46,60,.119) 0,rgba(60,46,60,.059) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse .81px .33px at .81px .33px,rgba(255,244,220,.154) 0,rgba(255,244,220,.071) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.33px .91px at 1.33px .91px,rgba(60,46,60,.175) 0,rgba(60,46,60,.087) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.33px .55px at 1.33px .55px,rgba(255,244,220,.227) 0,rgba(255,244,220,.105) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 1.05px .72px at 1.05px .72px,rgba(60,46,60,.117) 0,rgba(60,46,60,.058) 55%,rgba(60,46,60,0) 100%),radial-gradient(ellipse 1.05px .43px at 1.05px .43px,rgba(255,244,220,.152) 0,rgba(255,244,220,.07) 55%,rgba(255,244,220,0) 100%),radial-gradient(ellipse 18.24px 34.1px at 18.24px 34.1px,rgba(54,52,112,.138) 0,rgba(54,52,112,.103) 40%,rgba(54,52,112,.041) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 18.24px 24.41px at 18.24px 24.41px,rgba(54,52,112,.138) 0,rgba(54,52,112,.103) 40%,rgba(54,52,112,.041) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 13.68px 12.82px at 13.68px 12.82px,rgba(54,52,112,.138) 0,rgba(54,52,112,.103) 40%,rgba(54,52,112,.041) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 32.99px 14.86px at 32.99px 14.86px,rgba(54,52,112,.115) 0,rgba(54,52,112,.086) 40%,rgba(54,52,112,.035) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 11.34px 8.42px at 11.34px 8.42px,rgba(54,52,112,.115) 0,rgba(54,52,112,.086) 40%,rgba(54,52,112,.035) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 8.17px 8.42px at 8.17px 8.42px,rgba(54,52,112,.115) 0,rgba(54,52,112,.086) 40%,rgba(54,52,112,.035) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 16px 14.86px at 16px 14.86px,rgba(54,52,112,.115) 0,rgba(54,52,112,.086) 40%,rgba(54,52,112,.035) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 13.44px 15.2px at 13.44px 15.2px,rgba(54,52,112,.102) 0,rgba(54,52,112,.077) 40%,rgba(54,52,112,.031) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 8.64px 12.48px at 8.64px 12.48px,rgba(54,52,112,.096) 0,rgba(54,52,112,.072) 40%,rgba(54,52,112,.029) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 5.83px 9.88px at 5.83px 9.88px,rgba(54,52,112,.096) 0,rgba(54,52,112,.072) 40%,rgba(54,52,112,.029) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 14.25px 16px at 14.25px 16px,rgba(54,52,112,.099) 0,rgba(54,52,112,.074) 40%,rgba(54,52,112,.03) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 8.68px 9.43px at 8.68px 9.43px,rgba(54,52,112,.099) 0,rgba(54,52,112,.074) 40%,rgba(54,52,112,.03) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 8.93px 8.36px at 8.93px 8.36px,rgba(54,52,112,.141) 0,rgba(54,52,112,.106) 40%,rgba(54,52,112,.042) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 4.95px 6.86px at 4.95px 6.86px,rgba(54,52,112,.141) 0,rgba(54,52,112,.106) 40%,rgba(54,52,112,.042) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 5.18px 14.48px at 5.18px 14.48px,rgba(54,52,112,.106) 0,rgba(54,52,112,.079) 40%,rgba(54,52,112,.032) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 3.85px 10.44px at 3.85px 10.44px,rgba(54,52,112,.106) 0,rgba(54,52,112,.079) 40%,rgba(54,52,112,.032) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 15.06px 15.33px at 15.06px 15.33px,rgba(54,52,112,.134) 0,rgba(54,52,112,.101) 40%,rgba(54,52,112,.04) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 11.6px 11.78px at 11.6px 11.78px,rgba(54,52,112,.134) 0,rgba(54,52,112,.101) 40%,rgba(54,52,112,.04) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 11.6px 11.78px at 11.6px 11.78px,rgba(54,52,112,.134) 0,rgba(54,52,112,.101) 40%,rgba(54,52,112,.04) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 6.38px 8.16px at 6.38px 8.16px,rgba(54,52,112,.118) 0,rgba(54,52,112,.089) 40%,rgba(54,52,112,.036) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 3.43px 5.6px at 3.43px 5.6px,rgba(54,52,112,.118) 0,rgba(54,52,112,.089) 40%,rgba(54,52,112,.036) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 6.31px 8.25px at 6.31px 8.25px,rgba(54,52,112,.064) 0,rgba(54,52,112,.048) 40%,rgba(54,52,112,.019) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 3.41px 3.49px at 3.41px 3.49px,rgba(54,52,112,.064) 0,rgba(54,52,112,.048) 40%,rgba(54,52,112,.019) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 6.31px 8.25px at 6.31px 8.25px,rgba(54,52,112,.096) 0,rgba(54,52,112,.072) 40%,rgba(54,52,112,.029) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 3.02px 6.8px at 3.02px 6.8px,rgba(54,52,112,.096) 0,rgba(54,52,112,.072) 40%,rgba(54,52,112,.029) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 3.98px 4.24px at 3.98px 4.24px,rgba(54,52,112,.08) 0,rgba(54,52,112,.06) 40%,rgba(54,52,112,.024) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 6.59px 3.5px at 6.59px 3.5px,rgba(54,52,112,.154) 0,rgba(54,52,112,.115) 40%,rgba(54,52,112,.046) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 4.13px 2.63px at 4.13px 2.63px,rgba(54,52,112,.096) 0,rgba(54,52,112,.072) 40%,rgba(54,52,112,.029) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 3.11px 4.05px at 3.11px 4.05px,rgba(54,52,112,.136) 0,rgba(54,52,112,.102) 40%,rgba(54,52,112,.041) 72%,rgba(54,52,112,0) 100%),radial-gradient(ellipse 4.92px 3.89px at 4.92px 3.89px,rgba(54,52,112,.061) 0,rgba(54,52,112,.046) 40%,rgba(54,52,112,.018) 72%,rgba(54,52,112,0) 100%),linear-gradient(180deg,#3b3d7f 0,#4b4d8e 64px),radial-gradient(ellipse 66.5px 39.7px at 64px 0,#4b4d8e 0,#4b4d8e 93.45%,rgba(75,77,142,0) 100%),radial-gradient(ellipse 66.5px 39.7px at 64px 0,rgba(78,56,60,0) 0,rgba(78,56,60,0) 97%,rgba(78,56,60,.42) 100%,rgba(78,56,60,.2) 108%,rgba(78,56,60,.07) 122%,rgba(78,56,60,0) 145%),radial-gradient(circle 64px at 64px 0,rgba(255,251,238,0) 0,rgba(255,251,238,0) 84%,rgba(255,251,238,.3) 97%,rgba(255,251,238,0) 100%),radial-gradient(circle 1.28px at 1.28px 1.28px,rgba(255,253,244,.95) 0,rgba(255,253,244,.55) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 5.12px at 5.12px 5.12px,rgba(255,253,244,.4) 0,rgba(255,253,244,.15) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle 1.28px at 1.28px 1.28px,rgba(255,253,244,.807) 0,rgba(255,253,244,.468) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 4.48px at 4.48px 4.48px,rgba(255,253,244,.34) 0,rgba(255,253,244,.128) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .77px at .77px .77px,rgba(255,253,244,.712) 0,rgba(255,253,244,.413) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 2.88px at 2.88px 2.88px,rgba(255,253,244,.3) 0,rgba(255,253,244,.112) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .83px at .83px .83px,rgba(255,253,244,.95) 0,rgba(255,253,244,.55) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 2.24px at 2.24px 2.24px,rgba(255,253,244,.4) 0,rgba(255,253,244,.15) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .7px at .7px .7px,rgba(255,253,244,.76) 0,rgba(255,253,244,.44) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 1.92px at 1.92px 1.92px,rgba(255,253,244,.32) 0,rgba(255,253,244,.12) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .64px at .64px .64px,rgba(255,253,244,.57) 0,rgba(255,253,244,.33) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 1.6px at 1.6px 1.6px,rgba(255,253,244,.24) 0,rgba(255,253,244,.09) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .6px at .6px .6px,rgba(255,253,244,.522) 0,rgba(255,253,244,.303) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 1.41px at 1.41px 1.41px,rgba(255,253,244,.22) 0,rgba(255,253,244,.083) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .64px at .64px .64px,rgba(255,253,244,.475) 0,rgba(255,253,244,.275) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 1.6px at 1.6px 1.6px,rgba(255,253,244,.2) 0,rgba(255,253,244,.075) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .64px at .64px .64px,rgba(255,253,244,.522) 0,rgba(255,253,244,.303) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 1.92px at 1.92px 1.92px,rgba(255,253,244,.22) 0,rgba(255,253,244,.083) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .64px at .64px .64px,rgba(255,253,244,.475) 0,rgba(255,253,244,.275) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 1.92px at 1.92px 1.92px,rgba(255,253,244,.2) 0,rgba(255,253,244,.075) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .77px at .77px .77px,rgba(255,253,244,.665) 0,rgba(255,253,244,.385) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 2.24px at 2.24px 2.24px,rgba(255,253,244,.28) 0,rgba(255,253,244,.105) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .77px at .77px .77px,rgba(255,253,244,.57) 0,rgba(255,253,244,.33) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 2.05px at 2.05px 2.05px,rgba(255,253,244,.24) 0,rgba(255,253,244,.09) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle .6px at .6px .6px,rgba(255,253,244,.475) 0,rgba(255,253,244,.275) 55%,rgba(255,253,244,0) 100%),radial-gradient(circle 1.28px at 1.28px 1.28px,rgba(255,253,244,.2) 0,rgba(255,253,244,.075) 45%,rgba(255,253,244,0) 100%),radial-gradient(circle 64px at 64px 64px,rgba(150,128,118,0) 0,rgba(150,128,118,0) 50%,rgba(150,128,118,.04) 80%,rgba(150,128,118,.1) 99%,rgba(150,128,118,0) 100%),radial-gradient(ellipse 4.8px 5.44px at 4.8px 5.44px,rgba(255,253,244,.42) 0,rgba(255,253,244,.294) 35%,rgba(255,253,244,.105) 70%,rgba(255,253,244,0) 100%),radial-gradient(ellipse 7.68px 8.32px at 7.68px 8.32px,rgba(255,253,244,.4) 0,rgba(255,253,244,.28) 35%,rgba(255,253,244,.1) 70%,rgba(255,253,244,0) 100%),radial-gradient(ellipse 5.12px 5.12px at 5.12px 5.12px,rgba(255,253,244,.36) 0,rgba(255,253,244,.252) 35%,rgba(255,253,244,.09) 70%,rgba(255,253,244,0) 100%),radial-gradient(ellipse 3.84px 4.48px at 3.84px 4.48px,rgba(255,253,244,.34) 0,rgba(255,253,244,.238) 35%,rgba(255,253,244,.085) 70%,rgba(255,253,244,0) 100%),radial-gradient(ellipse 12.8px 15.36px at 12.8px 15.36px,rgba(255,253,244,.42) 0,rgba(255,253,244,.294) 35%,rgba(255,253,244,.105) 70%,rgba(255,253,244,0) 100%),radial-gradient(ellipse 3.2px 3.2px at 3.2px 3.2px,rgba(255,253,244,.32) 0,rgba(255,253,244,.224) 35%,rgba(255,253,244,.08) 70%,rgba(255,253,244,0) 100%),radial-gradient(ellipse 6.4px 7.68px at 6.4px 7.68px,rgba(255,253,244,.16) 0,rgba(255,253,244,.112) 35%,rgba(255,253,244,.04) 70%,rgba(255,253,244,0) 100%),radial-gradient(ellipse 5.26px 3.54px at 5.26px 3.54px,rgba(154,142,143,.75) 0,rgba(154,142,143,.4) 50%,rgba(154,142,143,0) 100%),radial-gradient(ellipse 4.16px 2.91px at 4.16px 2.91px,rgba(154,142,143,.75) 0,rgba(154,142,143,.4) 50%,rgba(154,142,143,0) 100%),radial-gradient(ellipse 9.55px 9.77px at 9.55px 9.77px,rgba(156,144,145,.75) 0,rgba(156,144,145,.4) 50%,rgba(156,144,145,0) 100%),radial-gradient(ellipse 7.15px 7.3px at 7.15px 7.3px,rgba(156,144,145,.75) 0,rgba(156,144,145,.4) 50%,rgba(156,144,145,0) 100%),radial-gradient(ellipse 7.15px 5.49px at 7.15px 5.49px,rgba(156,144,145,.75) 0,rgba(156,144,145,.4) 50%,rgba(156,144,145,0) 100%),radial-gradient(ellipse 4.78px 4.46px at 4.78px 4.46px,rgba(162,150,150,.75) 0,rgba(162,150,150,.4) 50%,rgba(162,150,150,0) 100%),radial-gradient(ellipse 2.55px 3.62px at 2.55px 3.62px,rgba(162,150,150,.75) 0,rgba(162,150,150,.4) 50%,rgba(162,150,150,0) 100%),radial-gradient(ellipse 9.99px 18.87px at 9.99px 18.87px,rgba(164,152,152,.75) 0,rgba(164,152,152,.4) 50%,rgba(164,152,152,0) 100%),radial-gradient(ellipse 9.99px 13.45px at 9.99px 13.45px,rgba(164,152,152,.75) 0,rgba(164,152,152,.4) 50%,rgba(164,152,152,0) 100%),radial-gradient(ellipse 7.44px 6.96px at 7.44px 6.96px,rgba(164,152,152,.75) 0,rgba(164,152,152,.4) 50%,rgba(164,152,152,0) 100%),radial-gradient(ellipse 8.21px 8.36px at 8.21px 8.36px,rgba(165,154,153,.75) 0,rgba(165,154,153,.4) 50%,rgba(165,154,153,0) 100%),radial-gradient(ellipse 6.27px 6.37px at 6.27px 6.37px,rgba(165,154,153,.75) 0,rgba(165,154,153,.4) 50%,rgba(165,154,153,0) 100%),radial-gradient(ellipse 6.27px 6.37px at 6.27px 6.37px,rgba(165,154,153,.75) 0,rgba(165,154,153,.4) 50%,rgba(165,154,153,0) 100%),radial-gradient(ellipse 4.51px 3.42px at 4.51px 3.42px,rgba(169,157,156,.75) 0,rgba(169,157,156,.4) 50%,rgba(169,157,156,0) 100%),radial-gradient(ellipse 3.65px 2.83px at 3.65px 2.83px,rgba(169,157,156,.75) 0,rgba(169,157,156,.4) 50%,rgba(169,157,156,0) 100%),radial-gradient(ellipse 9.77px 4.56px at 9.77px 4.56px,rgba(172,161,159,.75) 0,rgba(172,161,159,.4) 50%,rgba(172,161,159,0) 100%),radial-gradient(ellipse 5.49px 3.69px at 5.49px 3.69px,rgba(172,161,159,.75) 0,rgba(172,161,159,.4) 50%,rgba(172,161,159,0) 100%),radial-gradient(ellipse 3.35px 4.34px at 3.35px 4.34px,rgba(174,163,160,.75) 0,rgba(174,163,160,.4) 50%,rgba(174,163,160,0) 100%),radial-gradient(ellipse 18.25px 8.1px at 18.25px 8.1px,rgba(175,164,161,.75) 0,rgba(175,164,161,.4) 50%,rgba(175,164,161,0) 100%),radial-gradient(ellipse 6.13px 4.49px at 6.13px 4.49px,rgba(175,164,161,.75) 0,rgba(175,164,161,.4) 50%,rgba(175,164,161,0) 100%),radial-gradient(ellipse 4.35px 4.49px at 4.35px 4.49px,rgba(175,164,161,.75) 0,rgba(175,164,161,.4) 50%,rgba(175,164,161,0) 100%),radial-gradient(ellipse 8.73px 8.1px at 8.73px 8.1px,rgba(175,164,161,.75) 0,rgba(175,164,161,.4) 50%,rgba(175,164,161,0) 100%),radial-gradient(ellipse 3.42px 2.56px at 3.42px 2.56px,rgba(177,166,163,.75) 0,rgba(177,166,163,.4) 50%,rgba(177,166,163,0) 100%),radial-gradient(ellipse 2.83px 2.19px at 2.83px 2.19px,rgba(177,166,163,.75) 0,rgba(177,166,163,.4) 50%,rgba(177,166,163,0) 100%),radial-gradient(ellipse 2.68px 7.88px at 2.68px 7.88px,rgba(180,169,166,.75) 0,rgba(180,169,166,.4) 50%,rgba(180,169,166,0) 100%),radial-gradient(ellipse 1.93px 5.62px at 1.93px 5.62px,rgba(180,169,166,.75) 0,rgba(180,169,166,.4) 50%,rgba(180,169,166,0) 100%),radial-gradient(ellipse 1.93px 5.62px at 1.93px 5.62px,rgba(180,169,166,.75) 0,rgba(180,169,166,.4) 50%,rgba(180,169,166,0) 100%),radial-gradient(ellipse 1.93px 5.62px at 1.93px 5.62px,rgba(180,169,166,.75) 0,rgba(180,169,166,.4) 50%,rgba(180,169,166,0) 100%),radial-gradient(ellipse 7.3px 8.29px at 7.3px 8.29px,rgba(182,171,167,.75) 0,rgba(182,171,167,.4) 50%,rgba(182,171,167,0) 100%),radial-gradient(ellipse 7.76px 8.73px at 7.76px 8.73px,rgba(183,173,168,.75) 0,rgba(183,173,168,.4) 50%,rgba(183,173,168,0) 100%),radial-gradient(ellipse 4.63px 5.06px at 4.63px 5.06px,rgba(183,173,168,.75) 0,rgba(183,173,168,.4) 50%,rgba(183,173,168,0) 100%),radial-gradient(ellipse 4.62px 6.77px at 4.62px 6.77px,rgba(185,175,170,.75) 0,rgba(185,175,170,.4) 50%,rgba(185,175,170,0) 100%),radial-gradient(ellipse 3.04px 5.31px at 3.04px 5.31px,rgba(185,175,170,.75) 0,rgba(185,175,170,.4) 50%,rgba(185,175,170,0) 100%),radial-gradient(ellipse 3.31px 4.4px at 3.31px 4.4px,rgba(185,175,170,.75) 0,rgba(185,175,170,.4) 50%,rgba(185,175,170,0) 100%),radial-gradient(ellipse 2px 2.15px at 2px 2.15px,rgba(193,183,177,.75) 0,rgba(193,183,177,.4) 50%,rgba(193,183,177,0) 100%),radial-gradient(ellipse 2.65px 2.81px at 2.65px 2.81px,rgba(197,187,180,.75) 0,rgba(197,187,180,.4) 50%,rgba(197,187,180,0) 100%),radial-gradient(ellipse 2.24px 2.81px at 2.24px 2.81px,rgba(197,187,180,.75) 0,rgba(197,187,180,.4) 50%,rgba(197,187,180,0) 100%),radial-gradient(ellipse 3.31px 4.4px at 3.31px 4.4px,rgba(201,192,184,.75) 0,rgba(201,192,184,.4) 50%,rgba(201,192,184,0) 100%),radial-gradient(ellipse 2.53px 1.96px at 2.53px 1.96px,rgba(203,194,185,.75) 0,rgba(203,194,185,.4) 50%,rgba(203,194,185,0) 100%),radial-gradient(ellipse 7.51px 5.06px at 7.51px 5.06px,#aa9f9d 0,#aa9f9d 56.51%,rgba(170,159,157,0) 100%),radial-gradient(ellipse 5.94px 4.16px at 5.94px 4.16px,#aa9f9d 0,#aa9f9d 47.16%,rgba(170,159,157,0) 100%),radial-gradient(ellipse 4.95px 2.48px at 4.95px 2.48px,#aba09e 0,#aba09e 40%,rgba(171,160,158,0) 100%),radial-gradient(ellipse 13.64px 13.96px at 13.64px 13.96px,#aca19f 0,#aca19f 83.87%,rgba(172,161,159,0) 100%),radial-gradient(ellipse 10.22px 10.42px at 10.22px 10.42px,#aca19f 0,#aca19f 78.47%,rgba(172,161,159,0) 100%),radial-gradient(ellipse 10.22px 7.84px at 10.22px 7.84px,#aca19f 0,#aca19f 71.95%,rgba(172,161,159,0) 100%),radial-gradient(ellipse 6.83px 6.36px at 6.83px 6.36px,#b2a7a4 0,#b2a7a4 65.43%,rgba(178,167,164,0) 100%),radial-gradient(ellipse 3.64px 5.17px at 3.64px 5.17px,#b2a7a4 0,#b2a7a4 40%,rgba(178,167,164,0) 100%),radial-gradient(ellipse 14.28px 26.96px at 14.28px 26.96px,#b4a9a5 0,#b4a9a5 84.59%,rgba(180,169,165,0) 100%),radial-gradient(ellipse 14.28px 19.21px at 14.28px 19.21px,#b4a9a5 0,#b4a9a5 84.59%,rgba(180,169,165,0) 100%),radial-gradient(ellipse 10.63px 9.94px at 10.63px 9.94px,#b4a9a5 0,#b4a9a5 77.86%,rgba(180,169,165,0) 100%),radial-gradient(ellipse 2.17px 2.92px at 2.17px 2.92px,#b4aaa6 0,#b4aaa6 40%,rgba(180,170,166,0) 100%),radial-gradient(ellipse 11.73px 11.95px at 11.73px 11.95px,#b5aba7 0,#b5aba7 81.24%,rgba(181,171,167,0) 100%),radial-gradient(ellipse 8.96px 9.1px at 8.96px 9.1px,#b5aba7 0,#b5aba7 75.46%,rgba(181,171,167,0) 100%),radial-gradient(ellipse 8.96px 9.1px at 8.96px 9.1px,#b5aba7 0,#b5aba7 75.46%,rgba(181,171,167,0) 100%),radial-gradient(ellipse 6.44px 4.89px at 6.44px 4.89px,#b9aea9 0,#b9aea9 55.04%,rgba(185,174,169,0) 100%),radial-gradient(ellipse 5.22px 4.05px at 5.22px 4.05px,#b9aea9 0,#b9aea9 45.65%,rgba(185,174,169,0) 100%),radial-gradient(ellipse 13.96px 6.52px at 13.96px 6.52px,#bcb2ac 0,#bcb2ac 66.25%,rgba(188,178,172,0) 100%),radial-gradient(ellipse 7.84px 5.28px at 7.84px 5.28px,#bcb2ac 0,#bcb2ac 58.31%,rgba(188,178,172,0) 100%),radial-gradient(ellipse 4.78px 6.2px at 4.78px 6.2px,#bdb3ae 0,#bdb3ae 54.01%,rgba(189,179,174,0) 100%),radial-gradient(ellipse 2.42px 4.16px at 2.42px 4.16px,#bdb3ae 0,#bdb3ae 40%,rgba(189,179,174,0) 100%),radial-gradient(ellipse 26.07px 11.57px at 26.07px 11.57px,#bfb5af 0,#bfb5af 80.98%,rgba(191,181,175,0) 100%),radial-gradient(ellipse 8.75px 6.42px at 8.75px 6.42px,#bfb5af 0,#bfb5af 65.71%,rgba(191,181,175,0) 100%),radial-gradient(ellipse 6.22px 6.42px at 6.22px 6.42px,#bfb5af 0,#bfb5af 64.62%,rgba(191,181,175,0) 100%),radial-gradient(ellipse 12.48px 11.57px at 12.48px 11.57px,#bfb5af 0,#bfb5af 80.98%,rgba(191,181,175,0) 100%),radial-gradient(ellipse 4.89px 3.66px at 4.89px 3.66px,#c1b7b1 0,#c1b7b1 40%,rgba(193,183,177,0) 100%),radial-gradient(ellipse 4.05px 3.13px at 4.05px 3.13px,#c1b7b1 0,#c1b7b1 40%,rgba(193,183,177,0) 100%),radial-gradient(ellipse 3.82px 11.26px at 3.82px 11.26px,#c4bab3 0,#c4bab3 42.47%,rgba(196,186,179,0) 100%),radial-gradient(ellipse 2.76px 8.04px at 2.76px 8.04px,#c4bab3 0,#c4bab3 40%,rgba(196,186,179,0) 100%),radial-gradient(ellipse 2.76px 8.04px at 2.76px 8.04px,#c4bab3 0,#c4bab3 40%,rgba(196,186,179,0) 100%),radial-gradient(ellipse 2.76px 8.04px at 2.76px 8.04px,#c4bab3 0,#c4bab3 40%,rgba(196,186,179,0) 100%),radial-gradient(ellipse 10.44px 11.84px at 10.44px 11.84px,#c6bcb5 0,#c6bcb5 78.92%,rgba(198,188,181,0) 100%),radial-gradient(ellipse 11.08px 12.48px at 11.08px 12.48px,#c7beb6 0,#c7beb6 80.15%,rgba(199,190,182,0) 100%),radial-gradient(ellipse 6.62px 7.22px at 6.62px 7.22px,#c7beb6 0,#c7beb6 66.77%,rgba(199,190,182,0) 100%),radial-gradient(ellipse 4.33px 2.2px at 4.33px 2.2px,#c7beb6 0,#c7beb6 40%,rgba(199,190,182,0) 100%),radial-gradient(ellipse 4.44px 2.21px at 4.44px 2.21px,#c7beb6 0,#c7beb6 40%,rgba(199,190,182,0) 100%),radial-gradient(ellipse 6.6px 9.67px at 6.6px 9.67px,#c9bfb8 0,#c9bfb8 66.64%,rgba(201,191,184,0) 100%),radial-gradient(ellipse 4.34px 7.58px at 4.34px 7.58px,#c9bfb8 0,#c9bfb8 49.34%,rgba(201,191,184,0) 100%),radial-gradient(ellipse 4.73px 6.28px at 4.73px 6.28px,#c9bfb8 0,#c9bfb8 53.45%,rgba(201,191,184,0) 100%),radial-gradient(ellipse 2.1px 5.12px at 2.1px 5.12px,#c9bfb8 0,#c9bfb8 40%,rgba(201,191,184,0) 100%),radial-gradient(ellipse 3.71px 1.65px at 3.71px 1.65px,#c9bfb8 0,#c9bfb8 40%,rgba(201,191,184,0) 100%),radial-gradient(ellipse 2.99px 1.78px at 2.99px 1.78px,#c9bfb8 0,#c9bfb8 40%,rgba(201,191,184,0) 100%),radial-gradient(ellipse 1.87px 1.65px at 1.87px 1.65px,#cbc1b9 0,#cbc1b9 40%,rgba(203,193,185,0) 100%),radial-gradient(ellipse 1.98px 2.34px at 1.98px 2.34px,#cdc4bb 0,#cdc4bb 40%,rgba(205,196,187,0) 100%),radial-gradient(ellipse 2.86px 3.07px at 2.86px 3.07px,#d1c8bf 0,#d1c8bf 40%,rgba(209,200,191,0) 100%),radial-gradient(ellipse 3.78px 4.02px at 3.78px 4.02px,#d4cbc1 0,#d4cbc1 41.79%,rgba(212,203,193,0) 100%),radial-gradient(ellipse 3.2px 4.02px at 3.2px 4.02px,#d4cbc1 0,#d4cbc1 40%,rgba(212,203,193,0) 100%),radial-gradient(ellipse 4.73px 6.28px at 4.73px 6.28px,#d9d1c6 0,#d9d1c6 53.45%,rgba(217,209,198,0) 100%),radial-gradient(ellipse 2.41px 2.47px at 2.41px 2.47px,#d9d1c6 0,#d9d1c6 40%,rgba(217,209,198,0) 100%),radial-gradient(ellipse 3.62px 2.79px at 3.62px 2.79px,#dbd2c7 0,#dbd2c7 40%,rgba(219,210,199,0) 100%),radial-gradient(circle 64px at 64px 64px,#faf3e2 0,#f7eedb 60%,#f0e4cc 99%,rgba(240,228,204,0) 100%);
  background-size: 6.72px 2.05px,6.08px 3.84px,3.15px 1px,2.85px 1.8px,3.36px 1.02px,3.04px 1.92px,5.04px 1.54px,4.56px 2.88px,3.57px 1.09px,2.73px 1px,2.31px 1px,2.09px 1.32px,3.15px 1px,2.85px 1.8px,2.73px 1px,2.47px 1.56px,3.36px 1.02px,3.04px 1.92px,1.26px 1.26px,1.08px 1.08px,1.17px 1.17px,1.26px 1.26px,1.26px 1.26px,1.08px 1.08px,1.87px 1.87px,1.76px 1.76px,1.65px 1.65px,1.76px 1.76px,1.76px 1.76px,1.3px .88px,1.3px .53px,2.63px 1.79px,2.63px 1.08px,2.45px 1.67px,2.45px 1px,1.29px .88px,1.29px .53px,1.95px 1.33px,1.95px .8px,1.54px 1.05px,1.54px .63px,2.2px 1.5px,2.2px .9px,2.03px 1.39px,2.03px .83px,1.37px .94px,1.37px .56px,1.99px 1.35px,1.99px .81px,1.05px .71px,1.05px .43px,1.99px 1.35px,1.99px .81px,1.87px 1.28px,1.87px .77px,2.44px 1.66px,2.44px 1px,1.13px .77px,1.13px .46px,2.56px 1.75px,2.56px 1.05px,2.21px 1.51px,2.21px .9px,1.63px 1.11px,1.63px .67px,1.49px 1.02px,1.49px .61px,1.36px .93px,1.36px .56px,1.61px 1.1px,1.61px .66px,2.67px 1.82px,2.67px 1.09px,2.1px 1.43px,2.1px .86px,36.49px 68.2px,36.49px 48.82px,27.37px 25.64px,65.98px 29.72px,22.68px 16.84px,16.34px 16.84px,31.99px 29.72px,26.89px 30.39px,17.29px 24.97px,11.66px 19.75px,28.5px 31.99px,17.35px 18.86px,17.86px 16.71px,9.9px 13.72px,10.36px 28.95px,7.7px 20.89px,30.12px 30.66px,23.21px 23.56px,23.21px 23.56px,12.76px 16.31px,6.86px 11.21px,12.62px 16.5px,6.82px 6.98px,12.62px 16.5px,6.04px 13.59px,7.96px 8.47px,13.18px 7px,8.26px 5.26px,6.22px 8.1px,9.85px 7.78px,128px 65px,128px 64px,128px 64px,128px 64px,2.56px 2.56px,10.24px 10.24px,2.56px 2.56px,8.96px 8.96px,1.54px 1.54px,5.76px 5.76px,1.66px 1.66px,4.48px 4.48px,1.41px 1.41px,3.84px 3.84px,1.28px 1.28px,3.2px 3.2px,1.2px 1.2px,2.82px 2.82px,1.28px 1.28px,3.2px 3.2px,1.28px 1.28px,3.84px 3.84px,1.28px 1.28px,3.84px 3.84px,1.54px 1.54px,4.48px 4.48px,1.54px 1.54px,4.1px 4.1px,1.2px 1.2px,2.56px 2.56px,128px 128px,9.6px 10.88px,15.36px 16.64px,10.24px 10.24px,7.68px 8.96px,25.6px 30.72px,6.4px 6.4px,12.8px 15.36px,10.51px 7.08px,8.32px 5.83px,19.1px 19.54px,14.3px 14.59px,14.3px 10.98px,9.56px 8.91px,5.09px 7.24px,19.99px 37.74px,19.99px 26.89px,14.88px 13.91px,16.42px 16.72px,12.55px 12.75px,12.55px 12.75px,9.02px 6.85px,7.31px 5.67px,19.54px 9.13px,10.98px 7.39px,6.7px 8.69px,36.5px 16.2px,12.25px 8.98px,8.7px 8.98px,17.47px 16.2px,6.85px 5.13px,5.67px 4.38px,5.35px 15.77px,3.87px 11.25px,3.87px 11.25px,3.87px 11.25px,14.61px 16.57px,15.51px 17.47px,9.27px 10.11px,9.23px 13.53px,6.08px 10.61px,6.62px 8.79px,4.01px 4.3px,5.29px 5.62px,4.48px 5.62px,6.62px 8.79px,5.07px 3.91px,15.02px 10.12px,11.88px 8.33px,9.9px 4.96px,27.28px 27.91px,20.44px 20.84px,20.44px 15.69px,13.65px 12.73px,7.28px 10.34px,28.55px 53.92px,28.55px 38.42px,21.25px 19.87px,4.33px 5.84px,23.46px 23.89px,17.93px 18.21px,17.93px 18.21px,12.88px 9.79px,10.44px 8.1px,27.91px 13.04px,15.69px 10.55px,9.57px 12.41px,4.84px 8.33px,52.14px 23.14px,17.5px 12.83px,12.44px 12.83px,24.95px 23.14px,9.79px 7.33px,8.1px 6.25px,7.65px 22.52px,5.52px 16.07px,5.52px 16.07px,5.52px 16.07px,20.87px 23.67px,22.16px 24.95px,13.24px 14.44px,8.66px 4.4px,8.89px 4.42px,13.19px 19.33px,8.68px 15.16px,9.45px 12.56px,4.19px 10.23px,7.42px 3.3px,5.97px 3.56px,3.74px 3.3px,3.96px 4.68px,5.73px 6.14px,7.56px 8.03px,6.41px 8.03px,9.45px 12.56px,4.82px 4.95px,7.24px 5.59px,128px 128px;
  background-position: 15.44px 89.82px,15.76px 91px,19.03px 94.08px,19.18px 94.65px,21.02px 96.21px,21.18px 96.8px,22.88px 99.51px,23.12px 100.4px,53.82px 100.02px,53.63px 98.08px,65.55px 102.3px,65.66px 102.85px,85.62px 105.67px,85.78px 106.25px,109.23px 90.38px,109.36px 90.95px,109.62px 93.61px,109.78px 94.2px,90.57px 98.01px,94.66px 96.32px,12.91px 86px,30.87px 95.97px,102.87px 92.91px,117.66px 82.57px,14.26px 90.75px,28.62px 98.26px,91.77px 100.89px,100.52px 97.14px,115.12px 88.66px,44.75px 113.44px,44.75px 113.11px,93.08px 100.02px,93.08px 99.36px,17.96px 94.68px,17.96px 94.07px,59.67px 107.04px,59.67px 106.72px,52.62px 105.8px,52.62px 105.31px,93.4px 111.94px,93.4px 111.55px,64.59px 109.04px,64.59px 108.49px,40.41px 106.65px,40.41px 106.14px,61.43px 115.62px,61.43px 115.27px,59.03px 111.09px,59.03px 110.59px,69.59px 123.46px,69.59px 123.2px,102.38px 104.8px,102.38px 104.3px,70px 113.8px,70px 113.33px,21.2px 96.99px,21.2px 96.38px,80.48px 113.87px,80.48px 113.58px,76.78px 109.87px,76.78px 109.23px,88.73px 107.28px,88.73px 106.72px,79.84px 110.68px,79.84px 110.27px,57.27px 116.54px,57.27px 116.16px,62px 110.06px,62px 109.72px,41.34px 113.25px,41.34px 112.85px,33.56px 101.58px,33.56px 100.92px,73.34px 112.63px,73.34px 112.11px,78.88px 11.18px,75.68px 19.27px,87.6px 48.14px,43.97px 1.62px,91.22px 15.42px,103.67px 22.78px,46.56px 2.58px,57.76px 19.52px,44.96px 28.64px,50.65px 29.64px,28.47px 30.88px,37.56px 44.17px,29.63px 19px,30.41px 21.46px,109.86px 29.52px,112.79px 50.2px,78.54px 64.83px,85.84px 65.5px,79.76px 71.9px,71.86px 59.52px,71.61px 61.44px,60.09px 56.87px,65.87px 58.11px,69.37px 46.63px,75.54px 47.12px,104.98px 80.72px,51.49px 1.46px,56.19px -.23px,110.97px 53.39px,15.08px 22.19px,0 0,0 64px,0 64px,0 64px,18.82px 53.7px,14.98px 49.86px,73.41px 41.02px,70.21px 37.82px,72.26px 24.19px,70.14px 22.08px,88.9px 20.03px,87.49px 18.62px,81.02px 108.1px,79.81px 106.88px,81.28px 80px,80.32px 79.04px,62.95px 97.96px,62.14px 97.15px,124.67px 60.16px,123.71px 59.2px,18.56px 108.16px,17.28px 106.88px,37.76px 8.96px,36.48px 7.68px,53.25px 118.53px,51.78px 117.06px,36.16px 113.79px,34.88px 112.51px,82.6px 121.32px,81.92px 120.64px,0 0,88.32px 74.88px,67.2px 33.92px,67.84px 20.48px,85.76px 17.28px,7.68px 40.32px,78.72px 105.6px,89.6px 43.52px,77.14px 112.78px,81.44px 111.17px,62.29px 86.71px,61.17px 94.3px,69.81px 85.87px,33.78px 22.9px,32.81px 24.7px,87.13px 26.41px,83.93px 30.23px,93.84px 54px,85.39px 71.8px,91.17px 70.91px,85.09px 77.31px,42.69px 95.94px,44.19px 98.13px,45.75px 107.6px,42.03px 106.55px,74.89px 63.34px,58.71px 8.38px,96.43px 19.35px,107.49px 26.71px,53.83px 9.34px,54.02px 93.92px,52.69px 94.93px,112.36px 36.12px,115.67px 69.74px,114.71px 55.02px,115.99px 75.5px,63.9px 26.43px,34.96px 38.15px,41.61px 48.54px,48.98px 34.35px,53.44px 34.21px,72.37px 50.48px,106.96px 82.81px,100.87px 85.67px,100px 86.95px,63.09px 60.72px,17.47px 24.12px,74.89px 111.26px,79.66px 109.92px,53.13px 2.48px,58.2px 82.52px,58.1px 91.18px,66.74px 83.52px,31.73px 21px,31.72px 23.15px,82.84px 18.32px,79.64px 24.47px,90.65px 51.02px,111.91px 54.52px,81.87px 68.21px,88.48px 68.18px,82.4px 74.58px,40.76px 94.47px,42.62px 96.91px,41.56px 105.64px,39.68px 104.96px,73.46px 61.48px,72.62px 62.88px,50.89px 4.91px,93.81px 17.42px,105.62px 24.78px,50.08px 5.87px,52.55px 92.82px,51.47px 93.99px,111.22px 32.74px,114.84px 67.32px,113.88px 52.6px,115.16px 73.08px,60.76px 22.88px,31.64px 34.4px,39.62px 46.38px,60.79px 119.56px,66.76px 120.83px,47px 31.45px,52.14px 31.94px,70.95px 48.6px,76.46px 48.8px,63.97px 126.19px,57.33px .62px,77.97px 123.95px,113.38px 93.5px,106.1px 81.89px,99.74px 84.46px,99.04px 85.74px,61.67px 58.84px,66.87px 59.13px,16.38px 23.29px,0 0;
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
  background-image: radial-gradient(circle 2px at 2px 2px,#ffffff 0,rgba(255,255,255,.9) 40%,rgba(255,246,224,0) 100%),radial-gradient(ellipse 6px 4px at 6px 4px,rgba(255,248,230,.75) 0,rgba(255,248,230,.3) 40%,rgba(255,248,230,0) 100%),radial-gradient(ellipse 150px 1.5px at 0 1.5px,rgba(255,255,255,.95) 0,rgba(255,242,214,.6) 10%,rgba(246,222,255,.22) 45%,rgba(246,222,255,0) 100%),radial-gradient(ellipse 120px 3.5px at 0 3.5px,rgba(255,230,240,.26) 0,rgba(255,230,240,.08) 50%,rgba(255,230,240,0) 100%);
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
  background-image: radial-gradient(circle 3.02px at 3.02px 3.02px,#ffffff 0,rgba(255,255,255,.9) 35%,rgba(255,246,220,.5) 70%,rgba(255,246,220,0) 100%),radial-gradient(ellipse 18.9px 1.42px at 18.9px 1.42px,rgba(255,246,220,.95) 0,rgba(255,246,220,.45) 22%,rgba(255,246,220,.12) 55%,rgba(255,246,220,0) 100%),radial-gradient(ellipse 1.42px 21.73px at 1.42px 21.73px,rgba(255,246,220,.95) 0,rgba(255,246,220,.45) 22%,rgba(255,246,220,.12) 55%,rgba(255,246,220,0) 100%),radial-gradient(circle 10.4px at 10.4px 10.4px,rgba(255,246,220,.38) 0,rgba(255,246,220,.14) 40%,rgba(255,246,220,0) 100%),radial-gradient(circle 3.53px at 3.53px 3.53px,#ffffff 0,rgba(255,255,255,.9) 35%,rgba(236,238,255,.5) 70%,rgba(236,238,255,0) 100%),radial-gradient(ellipse 22.05px 1.65px at 22.05px 1.65px,rgba(236,238,255,.95) 0,rgba(236,238,255,.45) 22%,rgba(236,238,255,.12) 55%,rgba(236,238,255,0) 100%),radial-gradient(ellipse 1.65px 25.36px at 1.65px 25.36px,rgba(236,238,255,.95) 0,rgba(236,238,255,.45) 22%,rgba(236,238,255,.12) 55%,rgba(236,238,255,0) 100%),radial-gradient(circle 12.13px at 12.13px 12.13px,rgba(236,238,255,.38) 0,rgba(236,238,255,.14) 40%,rgba(236,238,255,0) 100%),radial-gradient(circle 2.18px at 2.18px 2.18px,#ffffff 0,rgba(255,255,255,.9) 35%,rgba(255,244,226,.5) 70%,rgba(255,244,226,0) 100%),radial-gradient(ellipse 13.65px 1.02px at 13.65px 1.02px,rgba(255,244,226,.95) 0,rgba(255,244,226,.45) 22%,rgba(255,244,226,.12) 55%,rgba(255,244,226,0) 100%),radial-gradient(ellipse 1.02px 15.7px at 1.02px 15.7px,rgba(255,244,226,.95) 0,rgba(255,244,226,.45) 22%,rgba(255,244,226,.12) 55%,rgba(255,244,226,0) 100%),radial-gradient(circle 7.51px at 7.51px 7.51px,rgba(255,244,226,.38) 0,rgba(255,244,226,.14) 40%,rgba(255,244,226,0) 100%),radial-gradient(circle 2.52px at 2.52px 2.52px,#ffffff 0,rgba(255,255,255,.9) 35%,rgba(255,248,232,.5) 70%,rgba(255,248,232,0) 100%),radial-gradient(ellipse 15.75px 1.18px at 15.75px 1.18px,rgba(255,248,232,.95) 0,rgba(255,248,232,.45) 22%,rgba(255,248,232,.12) 55%,rgba(255,248,232,0) 100%),radial-gradient(ellipse 1.18px 18.11px at 1.18px 18.11px,rgba(255,248,232,.95) 0,rgba(255,248,232,.45) 22%,rgba(255,248,232,.12) 55%,rgba(255,248,232,0) 100%),radial-gradient(circle 8.66px at 8.66px 8.66px,rgba(255,248,232,.38) 0,rgba(255,248,232,.14) 40%,rgba(255,248,232,0) 100%),radial-gradient(circle 1.85px at 1.85px 1.85px,#ffffff 0,rgba(255,255,255,.9) 35%,rgba(232,236,255,.5) 70%,rgba(232,236,255,0) 100%),radial-gradient(ellipse 11.55px .87px at 11.55px .87px,rgba(232,236,255,.95) 0,rgba(232,236,255,.45) 22%,rgba(232,236,255,.12) 55%,rgba(232,236,255,0) 100%),radial-gradient(ellipse .87px 13.28px at .87px 13.28px,rgba(232,236,255,.95) 0,rgba(232,236,255,.45) 22%,rgba(232,236,255,.12) 55%,rgba(232,236,255,0) 100%),radial-gradient(circle 6.35px at 6.35px 6.35px,rgba(232,236,255,.38) 0,rgba(232,236,255,.14) 40%,rgba(232,236,255,0) 100%),radial-gradient(circle 1.85px at 1.85px 1.85px,#ffffff 0,rgba(255,255,255,.9) 35%,rgba(255,246,226,.5) 70%,rgba(255,246,226,0) 100%),radial-gradient(ellipse 11.55px .87px at 11.55px .87px,rgba(255,246,226,.95) 0,rgba(255,246,226,.45) 22%,rgba(255,246,226,.12) 55%,rgba(255,246,226,0) 100%),radial-gradient(ellipse .87px 13.28px at .87px 13.28px,rgba(255,246,226,.95) 0,rgba(255,246,226,.45) 22%,rgba(255,246,226,.12) 55%,rgba(255,246,226,0) 100%),radial-gradient(circle 6.35px at 6.35px 6.35px,rgba(255,246,226,.38) 0,rgba(255,246,226,.14) 40%,rgba(255,246,226,0) 100%);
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
  background-image: linear-gradient(90deg,rgba(255,243,207,0),#fff3cf 50%,rgba(255,243,207,0));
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
  color: #ffffff;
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
  color: #ffffff;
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
  color: #ffffff;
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  font-family: "Savoye LET","Snell Roundhand","Edwardian Script ITC","Apple Chancery","Segoe Script",cursive;
  font-style: normal;
  font-size: 58px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.2;
  overflow-wrap: break-word;
  color: #463b78;
  text-transform: none;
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
  background-image: radial-gradient(circle closest-side,#d0c8e7 0,#d0c8e7 77.14%,#bdb4da 91.43%,rgba(189,180,218,0) 100%),radial-gradient(ellipse closest-side,#d0c8e7 0,#d0c8e7 88.54%,rgba(208,200,231,0) 100%),radial-gradient(circle 8px at 0 50%,#f4e2b2 0,#f4e2b2 82.5%,#e2c98a 93.75%,rgba(226,201,138,0) 100%),radial-gradient(circle closest-side,#d0c8e7 0,#d0c8e7 80%,#bdb4da 92.5%,rgba(189,180,218,0) 100%),radial-gradient(circle 8px at 0 50%,#f4e2b2 0,#f4e2b2 82.5%,#e2c98a 93.75%,rgba(226,201,138,0) 100%),radial-gradient(circle closest-side,#d0c8e7 0,#d0c8e7 80%,#bdb4da 92.5%,rgba(189,180,218,0) 100%),radial-gradient(ellipse closest-side,#f4e2b2 0,#f4e2b2 88.54%,rgba(244,226,178,0) 100%),radial-gradient(circle 8px at 0 50%,#f4e2b2 0,#f4e2b2 82.5%,#e2c98a 93.75%,rgba(226,201,138,0) 100%),radial-gradient(circle closest-side,#d0c8e7 0,#d0c8e7 80%,#bdb4da 92.5%,rgba(189,180,218,0) 100%),radial-gradient(circle closest-side,#fbf0d2 0,#f4e2b2 62%,#e2c98a 90%,rgba(226,201,138,0) 100%),radial-gradient(circle closest-side,rgba(244,226,178,.5) 0,rgba(244,226,178,0) 100%),radial-gradient(ellipse closest-side,#f4e2b2 0,#f4e2b2 88.54%,rgba(244,226,178,0) 100%),radial-gradient(circle 8px at 100% 50%,#f4e2b2 0,#f4e2b2 82.5%,#e2c98a 93.75%,rgba(226,201,138,0) 100%),radial-gradient(circle closest-side,#d0c8e7 0,#d0c8e7 80%,#bdb4da 92.5%,rgba(189,180,218,0) 100%),radial-gradient(circle 8px at 100% 50%,#f4e2b2 0,#f4e2b2 82.5%,#e2c98a 93.75%,rgba(226,201,138,0) 100%),radial-gradient(circle closest-side,#d0c8e7 0,#d0c8e7 80%,#bdb4da 92.5%,rgba(189,180,218,0) 100%),radial-gradient(ellipse closest-side,#d0c8e7 0,#d0c8e7 88.54%,rgba(208,200,231,0) 100%),radial-gradient(circle 8px at 100% 50%,#f4e2b2 0,#f4e2b2 82.5%,#e2c98a 93.75%,rgba(226,201,138,0) 100%),radial-gradient(circle closest-side,#d0c8e7 0,#d0c8e7 80%,#bdb4da 92.5%,rgba(189,180,218,0) 100%),radial-gradient(circle closest-side,#d0c8e7 0,#d0c8e7 77.14%,#bdb4da 91.43%,rgba(189,180,218,0) 100%);
  background-size: 14px 14px,9.6px 16px,8px 16px,16px 16px,8px 16px,16px 16px,9.6px 16px,8px 16px,16px 16px,16px 16px,24px 24px,9.6px 16px,8px 16px,16px 16px,8px 16px,16px 16px,9.6px 16px,8px 16px,16px 16px,14px 14px;
  background-position: 7px 4px,35.2px 3px,40px 3px,32px 3px,66px 3px,58px 3px,87.2px 3px,92px 3px,84px 3px,110px 3px,106px -1px,139.2px 3px,136px 3px,136px 3px,162px 3px,162px 3px,191.2px 3px,188px 3px,188px 3px,215px 4px;
  background-repeat: no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat;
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
  background-image: radial-gradient(circle closest-side,#ffffff 0,#fff6d8 35%,rgba(240,213,140,0) 100%),radial-gradient(closest-side,rgba(255,240,200,.95),rgba(240,213,140,0)),radial-gradient(closest-side,rgba(255,240,200,.95),rgba(240,213,140,0)),radial-gradient(circle closest-side,rgba(255,246,216,.9) 0,rgba(240,213,140,.55) 35%,rgba(240,213,140,0) 100%),linear-gradient(180deg,#26215e 0,#352d78 45%,#55489a 100%);
  background-size: 5.75px 5.75px,2.3px 17px,17px 2.3px,22px 22px,100% 100%;
  background-position: 21.12px 50%,22.85px 50%,15.5px 50%,13px 50%,0 0;
  background-repeat: no-repeat,no-repeat,no-repeat,no-repeat,no-repeat;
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
  padding: 30px 30px 24px;
  border-radius: 14px;
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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

.kudos_notice,
.comment_notice,
.kudos_error,
.comment_error {
  border-radius: 14px;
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  background-image: radial-gradient(circle .81px at .81px .81px,rgba(255,255,255,.9) 0,rgba(255,252,236,.45) 45%,rgba(255,252,236,0) 100%),conic-gradient(from 154.44deg at 1.35px 0,#0000 1.5deg,#d6ac56 4.5deg 25.26deg,#fff4ce 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 244.44deg at 3.75px 1.35px,#0000 1.5deg,#805a26 4.5deg 25.26deg,#f0d384 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 334.44deg at 1.35px 3.75px,#0000 1.5deg,#f0d384 4.5deg 25.26deg,#a67a34 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 64.44deg at 0 1.35px,#0000 1.5deg,#fff4ce 4.5deg 25.26deg,#d6ac56 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 0deg at 1.35px 1.35px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(circle 27.4px at 27.4px 27.4px,rgba(159,153,194,0) 24.4px,rgba(159,153,194,.7) 25px,rgba(159,153,194,.7) 25.7px,rgba(159,153,194,0) 26.4px),radial-gradient(circle 24px at 24px 24px,rgba(159,153,194,0) 21.8px,rgba(159,153,194,.45) 22.4px,rgba(159,153,194,.45) 22.3px,rgba(159,153,194,0) 23px),radial-gradient(ellipse 22px 22px at 23px 23px,#ffffff 0%,#f6f1fc 96.36%,rgba(246,241,252,0) 100%);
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
  background: radial-gradient(circle at 50% 40%,#c8c3df 0,#c8c3df 7px,rgba(200,195,223,0) 7.6px),radial-gradient(ellipse 13px 10px at 50% 100%,#c8c3df 0,#c8c3df 96%,rgba(200,195,223,0) 100%),#f6f1fc;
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
  background: linear-gradient(180deg,#fdfbff 0,#f7f2fd 100%);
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  background-image: radial-gradient(circle .81px at .81px .81px,rgba(255,255,255,.9) 0,rgba(255,252,236,.45) 45%,rgba(255,252,236,0) 100%),conic-gradient(from 154.44deg at 1.35px 0,#0000 1.5deg,#d6ac56 4.5deg 25.26deg,#fff4ce 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 244.44deg at 3.75px 1.35px,#0000 1.5deg,#805a26 4.5deg 25.26deg,#f0d384 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 334.44deg at 1.35px 3.75px,#0000 1.5deg,#f0d384 4.5deg 25.26deg,#a67a34 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 64.44deg at 0 1.35px,#0000 1.5deg,#fff4ce 4.5deg 25.26deg,#d6ac56 25.86deg 46.61deg,#0000 49.61deg),conic-gradient(from 0deg at 1.35px 1.35px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(circle 27.4px at 27.4px 27.4px,rgba(159,153,194,0) 24.4px,rgba(159,153,194,.7) 25px,rgba(159,153,194,.7) 25.7px,rgba(159,153,194,0) 26.4px),radial-gradient(circle 24px at 24px 24px,rgba(159,153,194,0) 21.8px,rgba(159,153,194,.45) 22.4px,rgba(159,153,194,.45) 22.3px,rgba(159,153,194,0) 23px),radial-gradient(ellipse 22px 22px at 23px 23px,#ffffff 0%,#f6f1fc 96.36%,rgba(246,241,252,0) 100%);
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
  position: relative;
  z-index: 1;
  clear: both;
  float: none;
  width: auto;
  box-sizing: border-box;
  margin-top: 60px;
  border: 0;
  font-size: 100%;
  text-align: center;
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
  color: #ffffff;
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
  color: #ffffff;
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
  background: linear-gradient(180deg,#fdfbff 0,#f7f2fd 100%);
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
  background: linear-gradient(180deg,#f4effb 0,#ffffff 100%);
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
  background: linear-gradient(180deg,#f4effb 0,#ffffff 100%);
  box-shadow: inset 0 0 0 1px #b35488,0 0 0 3px rgba(200,190,240,.55);
}

#bookmark-form ul.autocomplete {
  margin: 0;
  padding: 4px 10px;
  border: 0;
  border-radius: 16px;
  background: linear-gradient(180deg,#f4effb 0,#ffffff 100%);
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
  background: radial-gradient(circle 9px at 20px 50%,#fff6d8 0,#f0d58c 30%,rgba(240,213,140,0) 100%),linear-gradient(180deg,#3b3484 0,#2b2766 100%);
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
  background: radial-gradient(circle 9px at 20px 50%,#fff6d8 0,#f0d58c 30%,rgba(240,213,140,0) 100%),linear-gradient(180deg,#3b3484 0,#2b2766 100%);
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
  background: linear-gradient(180deg,#fdfbff 0,#f7f2fd 100%);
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
  background: linear-gradient(180deg,#fffdf6 0,#fdf6e6 100%);
  box-shadow: inset 4px 0 0 #e2b84f,inset 0 0 0 1px rgba(201,168,94,.5),0 10px 20px -14px rgba(70,59,120,.45);
  color: #3b3360;
}

div.error,
p.error,
div.flash.error,
.alert.flash,
.comment_error,
.kudos_error {
  background: linear-gradient(180deg,#fffbfc 0,#fcf0f4 100%);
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  background: linear-gradient(180deg,#6f68b0 0,#46418a 60%,#33306c 100%);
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  background: linear-gradient(135deg,#d9d3f0 0,#ffffff 50%,#e9d3a6 100%);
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
  overflow: hidden;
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  background-image: linear-gradient(180deg,#fdfbff 0,#f6f1fc 100%);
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
  border: 5px solid rgba(255,252,244,0);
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
  background-image: radial-gradient(circle at 0 0,rgba(255,252,244,0) 0,rgba(255,252,244,0) 6.6px,#fffcf4 7.3px),radial-gradient(circle at 100% 0,rgba(255,252,244,0) 0,rgba(255,252,244,0) 6.6px,#fffcf4 7.3px),radial-gradient(circle at 0 100%,rgba(255,252,244,0) 0,rgba(255,252,244,0) 6.6px,#fffcf4 7.3px),radial-gradient(circle at 100% 100%,rgba(255,252,244,0) 0,rgba(255,252,244,0) 6.6px,#fffcf4 7.3px);
  background-size: 51% 51%,51% 51%,51% 51%,51% 51%;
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
  background-image: radial-gradient(circle at -5px -5px,#fffcf4 0,#fffcf4 11.9px,rgba(201,168,94,.8) 12.1px,rgba(201,168,94,.8) 13px,rgba(201,168,94,0) 13.4px),radial-gradient(circle at 14px -5px,#fffcf4 0,#fffcf4 11.9px,rgba(201,168,94,.8) 12.1px,rgba(201,168,94,.8) 13px,rgba(201,168,94,0) 13.4px),radial-gradient(circle at -5px 14px,#fffcf4 0,#fffcf4 11.9px,rgba(201,168,94,.8) 12.1px,rgba(201,168,94,.8) 13px,rgba(201,168,94,0) 13.4px),radial-gradient(circle at 14px 14px,#fffcf4 0,#fffcf4 11.9px,rgba(201,168,94,.8) 12.1px,rgba(201,168,94,.8) 13px,rgba(201,168,94,0) 13.4px),linear-gradient(rgba(201,168,94,.8),rgba(201,168,94,.8)),linear-gradient(rgba(201,168,94,.8),rgba(201,168,94,.8)),linear-gradient(rgba(201,168,94,.8),rgba(201,168,94,.8)),linear-gradient(rgba(201,168,94,.8),rgba(201,168,94,.8));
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
  background-image: radial-gradient(circle,rgba(255,255,255,0.77) 0,rgba(255,255,255,0.35) 35%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.8) 0,rgba(255,255,255,0.36) 35%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.55) 0,rgba(255,255,255,0.25) 35%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.9) 0,rgba(255,255,255,0.4) 35%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.66) 0,rgba(255,255,255,0.3) 35%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.88) 0,rgba(255,255,255,0.4) 35%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.72) 0,rgba(255,255,255,0.32) 35%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.58) 0,rgba(255,255,255,0.26) 35%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.79) 0,rgba(255,255,255,0.36) 35%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.63) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.65) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.54) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.57) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.67) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.7) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.54) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.63) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.68) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.52) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.63) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.59) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.66) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(circle,rgba(255,255,255,0.52) 0,rgba(255,255,255,.4) 50%,rgba(255,255,255,0) 70%),radial-gradient(ellipse 50% 60% at 0 100%,rgba(255,214,200,.55) 0,rgba(255,214,200,0) 100%),linear-gradient(180deg,rgba(255,255,255,0) 0,rgba(255,255,255,.55) 100%),linear-gradient(180deg,#a996dc 0,#c7b0e2 35%,#e9cfe4 75%,#f6e3ec 100%);
  background-size: 1.59px 1.59px,1.43px 1.43px,1.86px 1.86px,1.61px 1.61px,2.14px 2.14px,1.56px 1.56px,1.78px 1.78px,1.56px 1.56px,1.23px 1.23px,86.21px 86.21px,83.05px 83.05px,76.2px 76.2px,62.78px 62.78px,76.46px 76.46px,90.96px 90.96px,61.48px 61.48px,72.02px 72.02px,56.48px 56.48px,78.6px 78.6px,88.04px 88.04px,56.66px 56.66px,67.57px 67.57px,53.19px 53.19px,100% 100%,100% 60px,100% 100%;
  background-position: 40.69% 7.6%,47.77% 7.6%,48.25% 27.7%,70% 18.33%,45.21% 4.65%,51.12% 14.57%,51.78% 10.94%,93.41% 30.84%,86.84% 35.65%,-4% 100%,2.87% 100%,9.65% 100%,15.81% 100%,23.4% 100%,33.24% 100%,42.4% 100%,50.9% 100%,57.27% 100%,65.68% 100%,73.28% 100%,83.24% 100%,92.44% 100%,100.69% 100%,0 0,0 100%,0 0;
  background-repeat: no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat,no-repeat;
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),inset 0 0 0 5px #fbf8ff,inset 0 0 0 6px rgba(159,153,194,.42),0 18px 34px -22px rgba(70,59,120,.5),0 2px 6px rgba(70,59,120,.08);
}

#outer .splash .readings:before {
  content: "";
  position: absolute;
  top: 10px;
  right: 18px;
  width: 56px;
  height: 56px;
  background-image: radial-gradient(ellipse closest-side,#c7b4e6 0,#c7b4e6 93.8%,rgba(199,180,230,0) 100%),radial-gradient(circle 13px at 0 50%,#fffaf0 0,#fff3d6 88.46%,#f3dfae 96.15%,rgba(243,223,174,0) 100%),radial-gradient(circle closest-side,#c7b4e6 0,#c7b4e6 92.31%,rgba(199,180,230,0) 100%),radial-gradient(circle closest-side,rgba(255,246,220,.55) 0,rgba(255,246,220,0) 100%);
  background-size: 16.12px 26px,13px 26px,26px 26px,52px 52px;
  background-position: 19.94px 15px,28px 15px,15px 15px,2px 2px;
  background-repeat: no-repeat,no-repeat,no-repeat,no-repeat;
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
  color: #ffffff;
  text-shadow: 0 0 14px rgba(110,80,170,.45);
}

#outer .splash .readings span.link a {
  display: inline-block;
  padding: 5px 12px 4px;
  border-radius: 999px;
  background: rgba(255,255,255,.22);
  color: #ffffff;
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
  margin: 0 0 8px;
  padding: 10px 16px 9px;
  border: 0;
  border-radius: 14px;
  background: rgba(255,255,255,.76);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),0 8px 16px -12px rgba(70,59,120,.6);
  transition: background-color .4s ease;
}

#outer .splash .readings li.blurb:hover {
  background: rgba(255,255,255,.9);
  box-shadow: inset 0 0 0 1px rgba(255,255,255,.9),0 8px 16px -12px rgba(70,59,120,.6);
}

#outer .splash .readings li.blurb .header {
  margin: 0;
}

#outer .splash .readings li.blurb ul.required-tags,
#outer .splash .readings li.blurb .header .datetime,
#outer .splash .readings li.blurb ul.tags,
#outer .splash .readings li.blurb blockquote.summary,
#outer .splash .readings li.blurb dl.stats,
#outer .splash .readings li.blurb ul.series {
  display: none;
}

#outer .splash .readings li.blurb .header h4.heading a:first-child {
  margin: 0 0 1px;
  font-size: 18px;
  line-height: 1.3;
}

#outer .splash .readings li.blurb .header h4.heading a[rel="author"] {
  font-size: 13.5px;
}

#outer .splash .readings li.blurb .header h4.heading a[rel="author"]:before {
  font-size: 15px;
}

#outer .splash .readings li.blurb .header h5.fandoms {
  margin: 1px 0 0;
  font-size: 13px;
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
  background: radial-gradient(ellipse 80% 60% at 50% 0,#ffffff 0,rgba(255,255,255,0) 100%),linear-gradient(180deg,#fdfbff 0,#f7f2fd 100%);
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
  background-image: radial-gradient(ellipse 60% 50% at 50% 0,rgba(255,255,255,.55) 0,rgba(255,255,255,0) 100%),linear-gradient(180deg,#b9a6e2 0,#d7bfe6 45%,#f1d9e8 80%,#f8eaf1 100%);
  background-size: 100% 100%,100% 100%;
  background-position: 0 0,0 0;
  background-repeat: no-repeat,no-repeat;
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
  background-image: linear-gradient(180deg,rgba(250,245,251,0) 0,#faf5fb 10px),radial-gradient(ellipse 15px 9px at 391px 9px,#fff5,#0000),radial-gradient(ellipse 13px 5px at 372px 5px,#fff4,#0000),radial-gradient(ellipse 5.5px 1.9px at 382.3px 1.9px,rgba(209,200,232,.17),#0000),radial-gradient(ellipse 4.7px 1.6px at 406.8px 1.6px,rgba(209,200,232,.24),#0000),radial-gradient(ellipse 15px 9px at 398px 9px,rgba(209,200,232,.18),#0000),radial-gradient(ellipse 23px 8px at 389px 8px,rgba(209,200,232,.36),#0000),radial-gradient(circle 18px at 394px 18px,#eee9f7 69%,#0000),radial-gradient(ellipse 21px 20px at 394px 20px,#eee9f7 72%,#0000),radial-gradient(circle 4.5px at 410.6px 4.5px,#eee9f7 20%,#0000),radial-gradient(circle 6px at 406px 6px,#eee9f7 56%,#0000),radial-gradient(circle 7px at 382px 7px,#eee9f7 63%,#0000),radial-gradient(ellipse 15px 10px at 375px 10px,#eee9f7 45%,#0000),radial-gradient(ellipse 14px 8px at 394px 8px,#fff6,#0000),radial-gradient(ellipse 8px 4.7px at 394.9px 4.7px,#fff5,#0000),radial-gradient(ellipse 7.4px 2.6px at 397px 2.6px,rgba(203,193,228,.19),#0000),radial-gradient(ellipse 24px 8px at 392px 8px,rgba(203,193,228,.36),#0000),radial-gradient(circle 17px at 398px 17px,#ede8f6 65%,#0000),radial-gradient(ellipse 20px 18px at 398px 18px,#ede8f6 66%,#0000),radial-gradient(circle 7px at 409px 7px,#ede8f6 50%,#0000),radial-gradient(circle 9px at 396px 9px,#ede8f6 71%,#0000),radial-gradient(circle 6px at 413px 6px,#ede8f6 20%,#0000),radial-gradient(circle 5px at 385px 5px,#ede8f6 46%,#0000),radial-gradient(ellipse 12px 9px at 379px 9px,#ede8f6 32%,#0000),radial-gradient(circle 7px at 369px 7px,#ede8f6 20%,#0000),radial-gradient(ellipse 10.9px 4.1px at 424.5px 4.1px,rgba(237,232,246,.5),rgba(237,232,246,.4) 35%,rgba(237,232,246,.15) 70%,#0000),radial-gradient(ellipse 33px 12px at 411px 12px,#fff3,#0000),radial-gradient(ellipse 25px 9px at 375px 9px,#fff3,#0000),radial-gradient(ellipse 20px 7px at 451px 7px,#fff2,#0000),radial-gradient(ellipse 13px 8px at 395px 8px,#fff4,#0000),radial-gradient(ellipse 32px 13px at 427px 13px,rgba(208,198,232,.18),#0000),radial-gradient(ellipse 59px 12px at 421px 12px,rgba(208,198,232,.36),#0000),radial-gradient(ellipse 58px 6px at 415px 6px,#e9e5f6 20%,#0000),radial-gradient(ellipse 40px 24px at 419px 24px,#e9e5f6 40%,#0000),radial-gradient(circle 14px at 448px 14px,#e9e5f6 52%,#0000),radial-gradient(circle 15px at 398px 15px,#e9e5f6 57%,#0000),radial-gradient(ellipse 31px 18px at 381px 18px,#e9e5f6 22%,#0000),radial-gradient(ellipse 24px 14px at 456px 14px,#e9e5f6 20%,#0000),radial-gradient(ellipse 12px 7px at 319px 7px,#fff6,#0000),radial-gradient(ellipse 15px 4.6px at 378.9px 4.6px,#fff4,#0000),radial-gradient(ellipse 4.9px 1.7px at 320.2px 1.7px,rgba(206,195,229,.16),#0000),radial-gradient(ellipse 12px 8px at 325px 8px,rgba(206,195,229,.18),#0000),radial-gradient(ellipse 42px 7px at 358px 7px,rgba(206,195,229,.36),#0000),radial-gradient(circle 15px at 322px 15px,#eee7f5 51%,#0000),radial-gradient(ellipse 17px 16px at 322px 16px,#eee7f5 54%,#0000),radial-gradient(circle 6px at 320px 6px,#eee7f5 46%,#0000),radial-gradient(circle 3px at 336.3px 3px,#eee7f5 20%,#0000),radial-gradient(circle 4.8px at 333px 4.8px,#eee7f5 32%,#0000),radial-gradient(circle 4.5px at 312.3px 4.5px,#eee7f5 27%,#0000),radial-gradient(ellipse 19px 8px at 355px 8px,#eee7f5 20%,#0000),radial-gradient(circle 7px at 370px 7px,#eee7f5 52%,#0000),radial-gradient(ellipse 18px 9px at 383px 9px,#eee7f5 21%,#0000),radial-gradient(circle 7px at 396px 7px,#eee7f5 50%,#0000),radial-gradient(ellipse 10.6px 5px at 447.9px 5px,#fff5,#0000),radial-gradient(ellipse 14px 6px at 476px 6px,#fff6,#0000),radial-gradient(ellipse 11.6px 3.3px at 507.1px 3.3px,#fff4,#0000),radial-gradient(ellipse 6.5px 3.8px at 469.9px 3.8px,#fff5,#0000),radial-gradient(ellipse 6px 2.1px at 471.6px 2.1px,rgba(211,201,233,.18),#0000),radial-gradient(ellipse 14px 6px at 483px 6px,rgba(211,201,233,.18),#0000),radial-gradient(ellipse 40px 6px at 484px 6px,rgba(211,201,233,.36),#0000),radial-gradient(ellipse 13px 10px at 450px 10px,#eee9f7 49%,#0000),radial-gradient(circle 4.9px at 459.5px 4.9px,#eee9f7 43%,#0000),radial-gradient(circle 6px at 445px 6px,#eee9f7 59%,#0000),radial-gradient(ellipse 17px 12px at 479px 12px,#eee9f7 57%,#0000),radial-gradient(circle 8px at 490px 8px,#eee9f7 70%,#0000),radial-gradient(circle 8px at 471px 8px,#eee9f7 69%,#0000),radial-gradient(ellipse 14px 7px at 510px 7px,#eee9f7 24%,#0000),radial-gradient(circle 5px at 520px 5px,#eee9f7 57%,#0000),radial-gradient(ellipse 15.2px 3px at 446.1px 3px,rgba(238,233,247,.47),rgba(238,233,247,.37) 35%,rgba(238,233,247,.14) 70%,#0000),radial-gradient(ellipse 28px 17px at 406px 17px,#fff6,#0000),radial-gradient(ellipse 14px 8px at 417px 8px,#fff6,#0000),radial-gradient(ellipse 13.4px 4.7px at 420.7px 4.7px,rgba(206,195,230,.23),#0000),radial-gradient(ellipse 13.1px 4.6px at 399.6px 4.6px,rgba(206,195,230,.16),#0000),radial-gradient(ellipse 27px 17px at 418px 17px,rgba(206,195,230,.18),#0000),radial-gradient(ellipse 48px 17px at 413px 17px,rgba(206,195,230,.36),#0000),radial-gradient(ellipse 48px 11px at 408px 11px,#ede8f6 21%,#0000),radial-gradient(circle 34px at 412px 34px,#ede8f6 84%,#0000),radial-gradient(ellipse 38px 35px at 411px 35px,#ede8f6 85%,#0000),radial-gradient(circle 12px at 435px 12px,#ede8f6 78%,#0000),radial-gradient(circle 17px at 420px 17px,#ede8f6 86%,#0000),radial-gradient(circle 16px at 399px 16px,#ede8f6 85%,#0000),radial-gradient(circle 10px at 391px 10px,#ede8f6 77%,#0000),radial-gradient(ellipse 24px 17px at 379px 17px,#ede8f6 69%,#0000),radial-gradient(circle 17px at 447px 17px,#ede8f6 69%,#0000),radial-gradient(ellipse 20px 19px at 448px 19px,#ede8f6 72%,#0000),radial-gradient(circle 6px at 458px 6px,#ede8f6 55%,#0000),radial-gradient(circle 4.9px at 463.5px 4.9px,#ede8f6 20%,#0000),radial-gradient(circle 7px at 459px 7px,#ede8f6 65%,#0000),radial-gradient(circle 11px at 363px 11px,#ede8f6 52%,#0000),radial-gradient(ellipse 13px 11px at 363px 11px,#ede8f6 53%,#0000),radial-gradient(circle 4.7px at 356px 4.7px,#ede8f6 49%,#0000),radial-gradient(ellipse 26px 9px at 425px 9px,#fff3,#0000),radial-gradient(ellipse 25px 10px at 437px 10px,rgba(207,197,230,.18),#0000),radial-gradient(ellipse 47px 11px at 438px 11px,rgba(207,197,230,.36),#0000),radial-gradient(ellipse 46px 7px at 432px 7px,#eee9f7 20%,#0000),radial-gradient(ellipse 32px 19px at 431px 19px,#eee9f7 30%,#0000),radial-gradient(ellipse 21px 13px at 400px 13px,#eee9f7 20%,#0000),radial-gradient(ellipse 23px 12px at 463px 12px,#eee9f7 20%,#0000),radial-gradient(ellipse 19px 8px at 380px 8px,#fff5,#0000),radial-gradient(ellipse 21.8px 5px at 424.5px 5px,#fff4,#0000),radial-gradient(ellipse 17px 5px at 466px 5px,#fff4,#0000),radial-gradient(ellipse 6.3px 3.7px at 381.3px 3.7px,#fff4,#0000),radial-gradient(ellipse 5.9px 2.1px at 382.9px 2.1px,rgba(203,192,228,.11),#0000),radial-gradient(ellipse 19px 8px at 389px 8px,rgba(203,192,228,.18),#0000),radial-gradient(ellipse 111px 7px at 442px 7px,rgba(203,192,228,.36),#0000),radial-gradient(ellipse 108.8px 4px at 432px 4px,#ede8f6 20%,#0000),radial-gradient(ellipse 28px 6px at 339px 6px,#ede8f6 20%,#0000),radial-gradient(ellipse 23px 16px at 385px 16px,#ede8f6 42%,#0000),radial-gradient(circle 7px at 382px 7px,#ede8f6 45%,#0000),radial-gradient(ellipse 27px 10px at 430px 10px,#ede8f6 20%,#0000),radial-gradient(circle 7px at 452px 7px,#ede8f6 41%,#0000),radial-gradient(ellipse 20px 11px at 470px 11px,#ede8f6 20%,#0000),radial-gradient(ellipse 28px 7px at 525px 7px,#ede8f6 20%,#0000),radial-gradient(ellipse 21px 13px at 425px 13px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 436px 5px,#fff7,#0000),radial-gradient(ellipse 8.8px 3.1px at 438.2px 3.1px,rgba(204,194,229,.19),#0000),radial-gradient(ellipse 9.8px 3.4px at 420px 3.4px,rgba(204,194,229,.16),#0000),radial-gradient(ellipse 20px 13px at 435px 13px,rgba(204,194,229,.18),#0000),radial-gradient(ellipse 37px 14px at 434px 14px,rgba(204,194,229,.36),#0000),radial-gradient(ellipse 36px 7px at 429px 7px,#ece7f6 20%,#0000),radial-gradient(circle 25px at 430px 25px,#ece7f6 77%,#0000),radial-gradient(ellipse 29px 26px at 429px 26px,#ece7f6 78%,#0000),radial-gradient(circle 8px at 447px 8px,#ece7f6 65%,#0000),radial-gradient(circle 11px at 438px 11px,#ece7f6 76%,#0000),radial-gradient(circle 12px at 419px 12px,#ece7f6 79%,#0000),radial-gradient(circle 8px at 413px 8px,#ece7f6 66%,#0000),radial-gradient(circle 17px at 454px 17px,#ece7f6 67%,#0000),radial-gradient(ellipse 21px 20px at 453px 20px,#ece7f6 71%,#0000),radial-gradient(circle 5px at 471px 5px,#ece7f6 20%,#0000),radial-gradient(circle 19px at 406px 19px,#ece7f6 69%,#0000),radial-gradient(ellipse 20px 19px at 405px 19px,#ece7f6 70%,#0000),radial-gradient(circle 6px at 394px 6px,#ece7f6 59%,#0000),radial-gradient(ellipse 22px 13px at 424px 13px,#fff5,#0000),radial-gradient(ellipse 16px 10px at 396px 10px,#fff4,#0000),radial-gradient(ellipse 11px 6px at 427px 6px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 398px 5px,#fff5,#0000),radial-gradient(ellipse 10.1px 3.5px at 430.3px 3.5px,rgba(210,197,230,.23),#0000),radial-gradient(ellipse 7.1px 2.5px at 441.1px 2.5px,rgba(210,197,230,.26),#0000),radial-gradient(ellipse 21px 14px at 434px 14px,rgba(210,197,230,.18),#0000),radial-gradient(ellipse 33px 15px at 423px 15px,rgba(210,197,230,.36),#0000),radial-gradient(ellipse 32px 8px at 418px 8px,#efe6f4 20%,#0000),radial-gradient(circle 26px at 429px 26px,#efe6f4 77%,#0000),radial-gradient(ellipse 32px 28px at 431px 28px,#efe6f4 79%,#0000),radial-gradient(circle 9px at 449px 9px,#efe6f4 49%,#0000),radial-gradient(circle 9px at 441px 9px,#efe6f4 69%,#0000),radial-gradient(circle 13px at 429px 13px,#efe6f4 78%,#0000),radial-gradient(circle 11px at 416px 11px,#efe6f4 75%,#0000),radial-gradient(circle 7px at 458px 7px,#efe6f4 20%,#0000),radial-gradient(circle 9px at 452px 9px,#efe6f4 70%,#0000),radial-gradient(circle 20px at 400px 20px,#efe6f4 69%,#0000),radial-gradient(ellipse 23px 22px at 401px 22px,#efe6f4 72%,#0000),radial-gradient(circle 11px at 400px 11px,#efe6f4 75%,#0000),radial-gradient(circle 7px at 388px 7px,#efe6f4 62%,#0000),radial-gradient(ellipse 20px 8px at 410px 8px,#fff4,#0000),radial-gradient(ellipse 7px 4px at 420.2px 4px,#fff5,#0000),radial-gradient(ellipse 6.5px 2.3px at 422px 2.3px,rgba(206,196,230,.13),#0000),radial-gradient(ellipse 20px 9px at 419px 9px,rgba(206,196,230,.18),#0000),radial-gradient(ellipse 49px 8px at 421px 8px,rgba(206,196,230,.36),#0000),radial-gradient(ellipse 48.3px 4px at 415.6px 4px,#ebe6f6 20%,#0000),radial-gradient(ellipse 18px 10px at 378px 10px,#ebe6f6 43%,#0000),radial-gradient(ellipse 25px 17px at 415px 17px,#ebe6f6 65%,#0000),radial-gradient(circle 8px at 432px 8px,#ebe6f6 66%,#0000),radial-gradient(circle 8px at 421px 8px,#ebe6f6 68%,#0000),radial-gradient(circle 9px at 407px 9px,#ebe6f6 71%,#0000),radial-gradient(circle 10px at 397px 10px,#ebe6f6 75%,#0000),radial-gradient(ellipse 18px 9px at 454px 9px,#ebe6f6 34%,#0000),radial-gradient(circle 5px at 468px 5px,#ebe6f6 46%,#0000),radial-gradient(ellipse 12px 7px at 354px 7px,#fff6,#0000),radial-gradient(ellipse 8.1px 5px at 340.9px 5px,#fff4,#0000),radial-gradient(ellipse 6.7px 4.1px at 370.9px 4.1px,#fff4,#0000),radial-gradient(ellipse 6.1px 3.5px at 356.1px 3.5px,#fff7,#0000),radial-gradient(ellipse 5.7px 2px at 357.7px 2px,rgba(211,199,230,.2),#0000),radial-gradient(ellipse 23px 13px at 358px 13px,rgba(211,199,230,.36),#0000),radial-gradient(ellipse 22px 8px at 356px 8px,#efe5f4 20%,#0000),radial-gradient(circle 15px at 357px 15px,#efe5f4 57%,#0000),radial-gradient(ellipse 16px 15px at 357px 15px,#efe5f4 59%,#0000),radial-gradient(ellipse 17px 15px at 357px 15px,#efe5f4 59%,#0000),radial-gradient(circle 7px at 357px 7px,#efe5f4 60%,#0000),radial-gradient(circle 6px at 349px 6px,#efe5f4 50%,#0000),radial-gradient(circle 10px at 343px 10px,#efe5f4 37%,#0000),radial-gradient(ellipse 11px 10px at 343px 10px,#efe5f4 40%,#0000),radial-gradient(ellipse 12px 11px at 343px 11px,#efe5f4 42%,#0000),radial-gradient(circle 3.6px at 333.9px 3.6px,#efe5f4 20%,#0000),radial-gradient(circle 8px at 373px 8px,#efe5f4 24%,#0000),radial-gradient(ellipse 9px 8px at 372px 8px,#efe5f4 20%,#0000),radial-gradient(ellipse 10px 9px at 372px 9px,#efe5f4 34%,#0000),radial-gradient(circle 2.3px at 379px 2.3px,#efe5f4 20%,#0000),radial-gradient(circle 2.8px at 377.2px 2.8px,#efe5f4 20%,#0000),radial-gradient(circle 2.2px at 380.4px 2.2px,#efe5f4 20%,#0000),radial-gradient(circle 3.1px at 379px 3.1px,#efe5f4 20%,#0000),radial-gradient(circle 5px at 336px 5px,#efe5f4 20%,#0000),radial-gradient(circle 6px at 336px 6px,#efe5f4 20%,#0000),radial-gradient(circle 6px at 336px 6px,#efe5f4 20%,#0000),radial-gradient(circle 1.9px at 333.1px 1.9px,#efe5f4 20%,#0000),radial-gradient(circle 1.8px at 332.6px 1.8px,#efe5f4 20%,#0000),radial-gradient(ellipse 18px 11px at 467px 11px,#fff7,#0000),radial-gradient(ellipse 10px 6px at 475px 6px,#fff6,#0000),radial-gradient(ellipse 8.9px 3.1px at 477.6px 3.1px,rgba(210,199,231,.26),#0000),radial-gradient(ellipse 8.1px 2.9px at 460.8px 2.9px,rgba(210,199,231,.17),#0000),radial-gradient(ellipse 17px 11px at 476px 11px,rgba(210,199,231,.18),#0000),radial-gradient(ellipse 34px 13px at 476px 13px,rgba(210,199,231,.36),#0000),radial-gradient(ellipse 33px 7px at 472px 7px,#ede5f5 20%,#0000),radial-gradient(circle 21px at 472px 21px,#ede5f5 68%,#0000),radial-gradient(ellipse 24px 22px at 471px 22px,#ede5f5 69%,#0000),radial-gradient(circle 8px at 486px 8px,#ede5f5 49%,#0000),radial-gradient(circle 11px at 477px 11px,#ede5f5 72%,#0000),radial-gradient(circle 10px at 460px 10px,#ede5f5 69%,#0000),radial-gradient(circle 7px at 488px 7px,#ede5f5 34%,#0000),radial-gradient(circle 15px at 494px 15px,#ede5f5 54%,#0000),radial-gradient(ellipse 17px 16px at 493px 16px,#ede5f5 56%,#0000),radial-gradient(circle 4.6px at 506.1px 4.6px,#ede5f5 20%,#0000),radial-gradient(circle 6px at 504px 6px,#ede5f5 47%,#0000),radial-gradient(circle 14px at 449px 14px,#ede5f5 49%,#0000),radial-gradient(ellipse 16px 15px at 450px 15px,#ede5f5 53%,#0000),radial-gradient(circle 6px at 441px 6px,#ede5f5 44%,#0000),radial-gradient(ellipse 6px 2.5px at 315.4px 2.5px,#fff5,#0000),radial-gradient(ellipse 9.2px 2.6px at 315.5px 2.6px,rgba(209,196,230,.36),#0000),radial-gradient(ellipse 9px 4px at 314.6px 4px,#eee5f4 20%,#0000),radial-gradient(ellipse 7px 5px at 317px 5px,#eee5f4 20%,#0000),radial-gradient(ellipse 4.8px 3.5px at 309.6px 3.5px,#eee5f4 20%,#0000),radial-gradient(ellipse 18px 11px at 465px 11px,#fff6,#0000),radial-gradient(ellipse 12px 8px at 486px 8px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 475px 6px,#fff6,#0000),radial-gradient(ellipse 9px 3.2px at 477.8px 3.2px,rgba(210,199,231,.2),#0000),radial-gradient(ellipse 8px 2.8px at 459.3px 2.8px,rgba(210,199,231,.27),#0000),radial-gradient(ellipse 18px 12px at 473px 12px,rgba(210,199,231,.18),#0000),radial-gradient(ellipse 27px 10px at 479px 10px,rgba(210,199,231,.36),#0000),radial-gradient(ellipse 26px 5px at 476px 5px,#eae2f4 20%,#0000),radial-gradient(circle 22px at 469px 22px,#eae2f4 79%,#0000),radial-gradient(ellipse 26px 24px at 469px 24px,#eae2f4 81%,#0000),radial-gradient(circle 11px at 477px 11px,#eae2f4 81%,#0000),radial-gradient(circle 10px at 459px 10px,#eae2f4 79%,#0000),radial-gradient(circle 7px at 485px 7px,#eae2f4 71%,#0000),radial-gradient(circle 10px at 456px 10px,#eae2f4 79%,#0000),radial-gradient(circle 15px at 489px 15px,#eae2f4 69%,#0000),radial-gradient(ellipse 18px 17px at 489px 17px,#eae2f4 74%,#0000),radial-gradient(circle 4.2px at 503.9px 4.2px,#eae2f4 20%,#0000),radial-gradient(circle 7px at 499px 7px,#eae2f4 69%,#0000),radial-gradient(ellipse 16px 10px at 379px 10px,#fff6,#0000),radial-gradient(ellipse 11px 6px at 400px 6px,#fff5,#0000),radial-gradient(ellipse 8.5px 4.9px at 379.3px 4.9px,#fff5,#0000),radial-gradient(ellipse 7.9px 2.8px at 381.5px 2.8px,rgba(210,198,230,.24),#0000),radial-gradient(ellipse 6.1px 2.1px at 396px 2.1px,rgba(210,198,230,.22),#0000),radial-gradient(ellipse 15px 10px at 386px 10px,rgba(210,198,230,.18),#0000),radial-gradient(ellipse 29px 10px at 390px 10px,rgba(210,198,230,.36),#0000),radial-gradient(ellipse 29px 5px at 387px 5px,#ede3f3 20%,#0000),radial-gradient(circle 19px at 382px 19px,#ede3f3 70%,#0000),radial-gradient(ellipse 23px 21px at 382px 21px,#ede3f3 73%,#0000),radial-gradient(circle 8px at 396px 8px,#ede3f3 61%,#0000),radial-gradient(circle 10px at 381px 10px,#ede3f3 74%,#0000),radial-gradient(circle 6px at 368px 6px,#ede3f3 55%,#0000),radial-gradient(circle 13px at 403px 13px,#ede3f3 56%,#0000),radial-gradient(ellipse 15px 13px at 402px 13px,#ede3f3 57%,#0000),radial-gradient(circle 5px at 411px 5px,#ede3f3 42%,#0000),radial-gradient(circle 4.2px at 410.8px 4.2px,#ede3f3 38%,#0000),radial-gradient(circle 11px at 364px 11px,#ede3f3 48%,#0000),radial-gradient(ellipse 14px 12px at 364px 12px,#ede3f3 53%,#0000),radial-gradient(circle 3.7px at 355.5px 3.7px,#ede3f3 29%,#0000),radial-gradient(ellipse 9px 6px at 412px 6px,#ede3f3 20%,#0000),radial-gradient(ellipse 12px 6px at 515px 6px,#fff6,#0000),radial-gradient(ellipse 6.8px 3.9px at 515.8px 3.9px,#fff6,#0000),radial-gradient(ellipse 6.3px 2.2px at 517.5px 2.2px,rgba(208,196,230,.2),#0000),radial-gradient(ellipse 19px 6px at 515px 6px,rgba(208,196,230,.36),#0000),radial-gradient(ellipse 18.5px 4px at 512.7px 4px,#ece3f3 20%,#0000),radial-gradient(ellipse 15px 12px at 518px 12px,#ece3f3 52%,#0000),radial-gradient(circle 6px at 529px 6px,#ece3f3 56%,#0000),radial-gradient(circle 8px at 517px 8px,#ece3f3 67%,#0000),radial-gradient(ellipse 11px 6px at 503px 6px,#ece3f3 20%,#0000),radial-gradient(circle 4.5px at 496.4px 4.5px,#ece3f3 20%,#0000),radial-gradient(ellipse 5.2px 4.9px at 496.6px 4.9px,#ece3f3 20%,#0000),radial-gradient(circle 1.5px at 493.7px 1.5px,#ece3f3 20%,#0000),linear-gradient(180deg,rgba(241,220,236,0) 0,rgba(241,220,236,.35) 60%),radial-gradient(ellipse 20.8px 2.9px at 387.9px 2.9px,rgba(206,176,210,.34),#0000),radial-gradient(ellipse 20.4px 4px at 385.8px 4px,#eed7e7 20%,#0000),radial-gradient(ellipse 8px 5px at 370px 5px,#eed7e7 20%,#0000),radial-gradient(ellipse 8px 2.8px at 388.4px 2.8px,#eed7e7 20%,#0000),radial-gradient(ellipse 8.1px 4.2px at 401.3px 4.2px,#eed7e7 20%,#0000),radial-gradient(ellipse 19px 6px at 402px 6px,rgba(207,176,211,.34),#0000),radial-gradient(ellipse 18.4px 4px at 399.8px 4px,#eed7e8 20%,#0000),radial-gradient(ellipse 16px 10px at 396px 10px,#eed7e8 20%,#0000),radial-gradient(ellipse 10px 7px at 409px 7px,#eed7e8 20%,#0000),radial-gradient(ellipse 39px 11px at 431px 11px,rgba(210,180,212,.34),#0000),radial-gradient(ellipse 38px 7px at 427px 7px,#f0d9e7 20%,#0000),radial-gradient(ellipse 19px 13px at 420px 13px,#f0d9e7 31%,#0000),radial-gradient(circle 9px at 434px 9px,#f0d9e7 41%,#0000),radial-gradient(circle 9px at 414px 9px,#f0d9e7 54%,#0000),radial-gradient(ellipse 16px 11px at 444px 11px,#f0d9e7 20%,#0000),radial-gradient(ellipse 16px 11px at 401px 11px,#f0d9e7 20%,#0000),radial-gradient(ellipse 13px 7px at 456px 7px,#f0d9e7 20%,#0000),radial-gradient(ellipse 25px 8px at 402px 8px,#fff3,#0000),radial-gradient(ellipse 37px 8px at 414px 8px,rgba(212,182,212,.34),#0000),radial-gradient(ellipse 36.3px 4.2px at 409.7px 4.2px,#f2dae6 20%,#0000),radial-gradient(ellipse 30px 17px at 408px 17px,#f2dae6 20%,#0000),radial-gradient(ellipse 18px 12px at 434px 12px,#f2dae6 20%,#0000),radial-gradient(ellipse 17px 8px at 385px 8px,#f2dae6 20%,#0000),radial-gradient(ellipse 30px 10px at 429px 10px,rgba(208,178,212,.34),#0000),radial-gradient(ellipse 29px 6px at 426px 6px,#edd6e8 20%,#0000),radial-gradient(ellipse 18px 12px at 424px 12px,#edd6e8 20%,#0000),radial-gradient(circle 9px at 420px 9px,#edd6e8 49%,#0000),radial-gradient(ellipse 12px 8px at 404px 8px,#edd6e8 20%,#0000),radial-gradient(ellipse 13px 9px at 446px 9px,#edd6e8 20%,#0000),radial-gradient(ellipse 25.8px 4.6px at 442.6px 4.6px,#fff4,#0000),radial-gradient(ellipse 88.1px 4.8px at 428.8px 4.8px,rgba(214,183,212,.34),#0000),radial-gradient(ellipse 86.4px 4px at 421.6px 4px,#f3dae5 20%,#0000),radial-gradient(ellipse 27px 3.2px at 352.4px 3.2px,#f3dae5 20%,#0000),radial-gradient(ellipse 27px 8px at 374px 8px,#f3dae5 20%,#0000),radial-gradient(ellipse 27px 7px at 423px 7px,#f3dae5 20%,#0000),radial-gradient(ellipse 32px 9px at 449px 9px,#f3dae5 20%,#0000),radial-gradient(ellipse 27px 5px at 491px 5px,#f3dae5 20%,#0000),radial-gradient(ellipse 23px 8px at 392px 8px,rgba(210,181,215,.34),#0000),radial-gradient(ellipse 22px 5px at 389px 5px,#ebd4e8 20%,#0000),radial-gradient(ellipse 18px 12px at 380px 12px,#ebd4e8 21%,#0000),radial-gradient(circle 8px at 392px 8px,#ebd4e8 45%,#0000),radial-gradient(circle 8px at 373px 8px,#ebd4e8 48%,#0000),radial-gradient(ellipse 12px 8px at 398px 8px,#ebd4e8 20%,#0000),radial-gradient(ellipse 10.2px 3.7px at 405.5px 3.7px,#ebd4e8 20%,#0000),radial-gradient(ellipse 20px 7px at 456px 7px,rgba(210,182,215,.34),#0000),radial-gradient(ellipse 19.9px 4.7px at 454px 4.7px,#ebd4e8 20%,#0000),radial-gradient(ellipse 15px 10px at 462px 10px,#ebd4e8 20%,#0000),radial-gradient(ellipse 10px 6px at 447px 6px,#ebd4e8 20%,#0000),radial-gradient(ellipse 8.9px 4.2px at 440.1px 4.2px,#ebd4e8 20%,#0000),radial-gradient(ellipse 11.6px 2.9px at 427.5px 2.9px,rgba(235,212,232,.56),rgba(235,212,232,.45) 35%,rgba(235,212,232,.17) 70%,#0000),radial-gradient(ellipse 20px 8px at 371px 8px,rgba(208,178,212,.34),#0000),radial-gradient(ellipse 20.1px 4.1px at 369.2px 4.1px,#edd6e8 20%,#0000),radial-gradient(ellipse 12px 8px at 371px 8px,#edd6e8 20%,#0000),radial-gradient(ellipse 8px 5px at 359px 5px,#edd6e8 20%,#0000),radial-gradient(ellipse 7.4px 4.8px at 385.5px 4.8px,#edd6e8 20%,#0000),radial-gradient(ellipse 7.4px 3.7px at 353px 3.7px,#edd6e8 20%,#0000),radial-gradient(ellipse 8.9px 3.3px at 508.8px 3.3px,rgba(208,179,212,.34),#0000),radial-gradient(ellipse 8.8px 4px at 507.8px 4px,#ecd6e7 20%,#0000),radial-gradient(ellipse 8.1px 4.8px at 506.4px 4.8px,#ecd6e7 20%,#0000),radial-gradient(ellipse 4.2px 2.8px at 513px 2.8px,#ecd6e7 20%,#0000);
  background-size: 100% 12px,71.3em 18px,71.3em 10px,71.3em 3.8px,71.3em 3.2px,71.3em 18px,71.3em 16px,71.3em 36px,71.3em 40px,71.3em 9px,71.3em 12px,71.3em 14px,71.3em 20px,70.4em 16px,70.4em 9.4px,70.4em 5.2px,70.4em 16px,70.4em 34px,70.4em 36px,70.4em 14px,70.4em 18px,70.4em 12px,70.4em 10px,70.4em 18px,70.4em 14px,70.4em 8.2px,71.3em 24px,71.3em 18px,71.3em 14px,71.3em 16px,71.3em 26px,71.3em 24px,71.3em 12px,71.3em 48px,71.3em 28px,71.3em 30px,71.3em 36px,71.3em 28px,64.6em 14px,64.6em 9.2px,64.6em 3.4px,64.6em 16px,64.6em 14px,64.6em 30px,64.6em 32px,64.6em 12px,64.6em 6px,64.6em 9.6px,64.6em 9px,64.6em 16px,64.6em 14px,64.6em 18px,64.6em 14px,61.2em 10px,61.2em 12px,61.2em 6.6px,61.2em 7.6px,61.2em 4.2px,61.2em 12px,61.2em 12px,61.2em 20px,61.2em 9.8px,61.2em 12px,61.2em 24px,61.2em 16px,61.2em 16px,61.2em 14px,61.2em 10px,61.2em 6px,64.6em 34px,64.6em 16px,64.6em 9.4px,64.6em 9.2px,64.6em 34px,64.6em 34px,64.6em 22px,64.6em 68px,64.6em 70px,64.6em 24px,64.6em 34px,64.6em 32px,64.6em 20px,64.6em 34px,64.6em 34px,64.6em 38px,64.6em 12px,64.6em 9.8px,64.6em 14px,64.6em 22px,64.6em 22px,64.6em 9.4px,70.4em 18px,70.4em 20px,70.4em 22px,70.4em 14px,70.4em 38px,70.4em 26px,70.4em 24px,65.8em 16px,65.8em 10px,65.8em 10px,65.8em 7.4px,65.8em 4.2px,65.8em 16px,65.8em 14px,65.8em 8px,65.8em 12px,65.8em 32px,65.8em 14px,65.8em 20px,65.8em 14px,65.8em 22px,65.8em 14px,61.2em 26px,61.2em 10px,61.2em 6.2px,61.2em 6.8px,61.2em 26px,61.2em 28px,61.2em 14px,61.2em 50px,61.2em 52px,61.2em 16px,61.2em 22px,61.2em 24px,61.2em 16px,61.2em 34px,61.2em 40px,61.2em 10px,61.2em 38px,61.2em 38px,61.2em 12px,70.6em 26px,70.6em 20px,70.6em 12px,70.6em 10px,70.6em 7px,70.6em 5px,70.6em 28px,70.6em 30px,70.6em 16px,70.6em 52px,70.6em 56px,70.6em 18px,70.6em 18px,70.6em 26px,70.6em 22px,70.6em 14px,70.6em 18px,70.6em 40px,70.6em 44px,70.6em 22px,70.6em 14px,67.8em 16px,67.8em 8px,67.8em 4.6px,67.8em 18px,67.8em 16px,67.8em 8px,67.8em 20px,67.8em 34px,67.8em 16px,67.8em 16px,67.8em 18px,67.8em 20px,67.8em 18px,67.8em 10px,65.8em 14px,65.8em 10px,65.8em 8.2px,65.8em 7px,65.8em 4px,65.8em 26px,65.8em 16px,65.8em 30px,65.8em 30px,65.8em 30px,65.8em 14px,65.8em 12px,65.8em 20px,65.8em 20px,65.8em 22px,65.8em 7.2px,65.8em 16px,65.8em 16px,65.8em 18px,65.8em 4.6px,65.8em 5.6px,65.8em 4.4px,65.8em 6.2px,65.8em 10px,65.8em 12px,65.8em 12px,65.8em 3.8px,65.8em 3.6px,64.6em 22px,64.6em 12px,64.6em 6.2px,64.6em 5.8px,64.6em 22px,64.6em 26px,64.6em 14px,64.6em 42px,64.6em 44px,64.6em 16px,64.6em 22px,64.6em 20px,64.6em 14px,64.6em 30px,64.6em 32px,64.6em 9.2px,64.6em 12px,64.6em 28px,64.6em 30px,64.6em 12px,67.8em 5px,67.8em 5.2px,67.8em 8px,67.8em 10px,67.8em 7px,70.6em 22px,70.6em 16px,70.6em 12px,70.6em 6.4px,70.6em 5.6px,70.6em 24px,70.6em 20px,70.6em 10px,70.6em 44px,70.6em 48px,70.6em 22px,70.6em 20px,70.6em 14px,70.6em 20px,70.6em 30px,70.6em 34px,70.6em 8.4px,70.6em 14px,61.2em 20px,61.2em 12px,61.2em 9.8px,61.2em 5.6px,61.2em 4.2px,61.2em 20px,61.2em 20px,61.2em 10px,61.2em 38px,61.2em 42px,61.2em 16px,61.2em 20px,61.2em 12px,61.2em 26px,61.2em 26px,61.2em 10px,61.2em 8.4px,61.2em 22px,61.2em 24px,61.2em 7.4px,61.2em 12px,67.8em 12px,67.8em 7.8px,67.8em 4.4px,67.8em 12px,67.8em 8px,67.8em 24px,67.8em 12px,67.8em 16px,67.8em 12px,67.8em 9px,67.8em 9.8px,67.8em 3px,100% 50px,56.2em 5.8px,56.2em 8px,56.2em 10px,56.2em 5.6px,56.2em 8.4px,57.8em 12px,57.8em 8px,57.8em 20px,57.8em 14px,57.3em 22px,57.3em 14px,57.3em 26px,57.3em 18px,57.3em 18px,57.3em 22px,57.3em 22px,57.3em 14px,57.8em 16px,57.8em 16px,57.8em 8.4px,57.8em 34px,57.8em 24px,57.8em 16px,56.2em 20px,56.2em 12px,56.2em 24px,56.2em 18px,56.2em 16px,56.2em 18px,57.3em 9.2px,57.3em 9.6px,57.3em 8px,57.3em 6.4px,57.3em 16px,57.3em 14px,57.3em 18px,57.3em 10px,57.3em 16px,57.3em 10px,57.3em 24px,57.3em 16px,57.3em 16px,57.3em 16px,57.3em 7.4px,56.2em 14px,56.2em 9.4px,56.2em 20px,56.2em 12px,56.2em 8.4px,56.2em 5.8px,57.3em 16px,57.3em 8.2px,57.3em 16px,57.3em 10px,57.3em 9.6px,57.3em 7.4px,57.3em 6.6px,57.3em 8px,57.3em 9.6px,57.3em 5.6px;
  background-position: 0 72px,31.5em 58px,31.5em 68px,31.5em 65.2px,31.5em 66.4px,31.5em 71px,31.5em 70px,31.5em 58px,31.5em 53px,31.5em 72.7px,31.5em 57px,31.5em 55px,31.5em 68px,9.5em 58px,9.5em 54.1px,9.5em 67.5px,9.5em 69px,9.5em 57px,9.5em 55px,9.5em 61px,9.5em 54px,9.5em 70px,9.5em 58px,9.5em 68px,9.5em 73px,9.5em 75.4px,31.5em 42px,31.5em 50px,31.5em 57px,31.5em 40px,31.5em 58px,31.5em 60px,31.5em 72px,31.5em 42px,31.5em 47px,31.5em 39px,31.5em 50px,31.5em 57px,7em 59px,7em 66.1px,7em 64.4px,7em 68px,7em 69px,7em 58px,7em 56px,7em 55px,7em 72px,7em 59.9px,7em 58.5px,7em 68px,7em 69px,7em 66px,7em 67px,-15em 64.9px,-15em 62px,-15em 69.2px,-15em 61.7px,-15em 72.6px,-15em 70px,-15em 70px,-15em 65px,-15em 67.2px,-15em 63px,-15em 62px,-15em 63px,-15em 61px,-15em 69px,-15em 70px,-15em 74.6px,7em 23px,7em 18px,7em 41.5px,7em 45.3px,7em 48px,7em 49px,7em 62px,7em 23px,7em 23px,7em 30px,7em 16px,7em 21px,7em 27px,7em 52px,7em 47px,7em 49px,7em 51px,7em 68px,7em 52px,7em 59px,7em 62px,7em 61.6px,9.5em 46px,9.5em 59px,9.5em 60px,9.5em 69px,9.5em 46px,9.5em 59px,9.5em 61px,-5em 55px,-5em 62.7px,-5em 63px,-5em 52.6px,-5em 63.2px,-5em 66px,-5em 66px,-5em 72.7px,-5em 69px,-5em 54px,-5em 52px,-5em 63px,-5em 65px,-5em 62px,-5em 68px,-15em 30px,-15em 27px,-15em 42.3px,-15em 47.1px,-15em 48px,-15em 53px,-15em 68px,-15em 31px,-15em 37px,-15em 37px,-15em 26px,-15em 29px,-15em 39px,-15em 53px,-15em 48px,-15em 66px,-15em 51px,-15em 48px,-15em 51px,-22.5em 28px,-22.5em 41px,-22.5em 24px,-22.5em 39px,-22.5em 41.9px,-22.5em 41.7px,-22.5em 47px,-22.5em 51px,-22.5em 66px,-22.5em 29px,-22.5em 34px,-22.5em 37px,-22.5em 28px,-22.5em 22px,-22.5em 30px,-22.5em 59px,-22.5em 40px,-22.5em 41px,-22.5em 44px,-22.5em 37px,-22.5em 47px,21.5em 52px,21.5em 48.7px,21.5em 60.3px,21.5em 63px,21.5em 63px,21.5em 71.3px,21.5em 62px,21.5em 51px,21.5em 55px,21.5em 48px,21.5em 49px,21.5em 54px,21.5em 64px,21.5em 67px,-5em 35px,-5em 49.3px,-5em 49.6px,-5em 31.6px,-5em 41.7px,-5em 54px,-5em 65px,-5em 35px,-5em 44px,-5em 53px,-5em 31px,-5em 45px,-5em 49px,-5em 55px,-5em 60px,-5em 69px,-5em 50px,-5em 57px,-5em 63px,-5em 63.7px,-5em 57.9px,-5em 72.3px,-5em 65.8px,-5em 62px,-5em 64px,-5em 68px,-5em 65.1px,-5em 69px,7em 29px,7em 25px,7em 41.7px,7em 45.2px,7em 45px,7em 51px,7em 64px,7em 30px,7em 39px,7em 35px,7em 25px,7em 30px,7em 48px,7em 49px,7em 49px,7em 63.4px,7em 51px,7em 53px,7em 51px,7em 51px,21.5em 65.9px,21.5em 69.9px,21.5em 68.4px,21.5em 66px,21.5em 68.8px,-22.5em 39px,-22.5em 51px,-22.5em 36px,-22.5em 52.3px,-22.5em 51.5px,-22.5em 54px,-22.5em 55px,-22.5em 65px,-22.5em 39px,-22.5em 35px,-22.5em 35px,-22.5em 36px,-22.5em 38px,-22.5em 36px,-22.5em 51px,-22.5em 46px,-22.5em 62.1px,-22.5em 46px,-15em 37px,-15em 52px,-15em 33.8px,-15em 47.9px,-15em 52.6px,-15em 51px,-15em 54px,-15em 64px,-15em 38px,-15em 39px,-15em 41px,-15em 33px,-15em 42px,-15em 51px,-15em 51px,-15em 54px,-15em 53px,-15em 53px,-15em 53px,-15em 54.8px,-15em 61px,21.5em 50px,21.5em 46.5px,21.5em 57.8px,21.5em 58px,21.5em 62.2px,21.5em 50px,21.5em 52px,21.5em 46px,21.5em 58px,21.5em 61.6px,21.5em 60.8px,21.5em 61.3px,0 34px,-22em 66.8px,-22em 65.8px,-22em 64px,-22em 67.6px,-22em 64.5px,3em 61px,3em 65.2px,3em 55px,3em 60px,-10em 49px,-10em 58px,-10em 48px,-10em 50px,-10em 46px,-10em 51px,-10em 51px,-10em 57px,3em 41px,3em 53px,3em 61.7px,3em 40px,3em 49px,3em 55px,-22em 50px,-22em 59px,-22em 49px,-22em 46px,-22em 56px,-22em 54px,19em 49.2px,19em 56.6px,19em 59px,19em 59.6px,19em 53px,19em 54px,19em 49px,19em 57px,-10em 50px,-10em 57px,-10em 46px,-10em 47px,-10em 43px,-10em 52px,-10em 58.9px,-22em 51px,-22em 57px,-22em 49px,-22em 54px,-22em 57.7px,-22em 57.6px,19em 49px,19em 57.5px,19em 52px,19em 55px,19em 56.2px,19em 58.1px,19em 54.6px,19em 54.4px,19em 52.1px,19em 56.2px;
  background-repeat: repeat-x;
}

#stat_chart svg rect[fill="#ffffff"] {
  fill: #0000;
}

#stat_chart svg rect[fill="#cccccc"] {
  fill: rgba(255,255,255,.6);
}

#stat_chart svg rect[fill="#333333"] {
  fill: rgba(70,59,120,.45);
}

#stat_chart svg rect[fill="#993333"] {
  fill: #463b78;
  stroke: rgba(255,255,255,.4);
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
  background: linear-gradient(180deg,#fdfbff 0,#f7f2fd 100%);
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
  background-image: radial-gradient(circle 1.32px at 1.32px 1.32px,rgba(255,255,255,.9) 0,rgba(255,252,236,.45) 45%,rgba(255,252,236,0) 100%),conic-gradient(from 154.83deg at 2.2px 0,#0000 1.5deg,#d6ac56 4.5deg 24.87deg,#fff4ce 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 244.83deg at 5.9px 2.2px,#0000 1.5deg,#805a26 4.5deg 24.87deg,#f0d384 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 334.83deg at 2.2px 5.9px,#0000 1.5deg,#f0d384 4.5deg 24.87deg,#a67a34 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 64.83deg at 0 2.2px,#0000 1.5deg,#fff4ce 4.5deg 24.87deg,#d6ac56 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 0deg at 2.2px 2.2px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(circle .87px at .87px .87px,rgba(255,255,255,.9) 0,rgba(255,252,236,.45) 45%,rgba(255,252,236,0) 100%),conic-gradient(from 154.78deg at 1.45px 0,#0000 1.5deg,#d6ac56 4.5deg 24.92deg,#fff4ce 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 244.78deg at 4.05px 1.45px,#0000 1.5deg,#805a26 4.5deg 24.92deg,#f0d384 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 334.78deg at 1.45px 4.05px,#0000 1.5deg,#f0d384 4.5deg 24.92deg,#a67a34 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 64.78deg at 0 1.45px,#0000 1.5deg,#fff4ce 4.5deg 24.92deg,#d6ac56 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 0deg at 1.45px 1.45px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(circle .87px at .87px .87px,rgba(255,255,255,.9) 0,rgba(255,252,236,.45) 45%,rgba(255,252,236,0) 100%),conic-gradient(from 154.78deg at 1.45px 0,#0000 1.5deg,#d6ac56 4.5deg 24.92deg,#fff4ce 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 244.78deg at 4.05px 1.45px,#0000 1.5deg,#805a26 4.5deg 24.92deg,#f0d384 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 334.78deg at 1.45px 4.05px,#0000 1.5deg,#f0d384 4.5deg 24.92deg,#a67a34 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 64.78deg at 0 1.45px,#0000 1.5deg,#fff4ce 4.5deg 24.92deg,#d6ac56 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 0deg at 1.45px 1.45px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg);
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
  background-image: radial-gradient(circle .78px at .78px .78px,rgba(255,255,255,.9) 0,rgba(255,252,236,.45) 45%,rgba(255,252,236,0) 100%),conic-gradient(from 154.25deg at 1.3px 0,#0000 1.5deg,#d6ac56 4.5deg 25.45deg,#fff4ce 26.05deg 47deg,#0000 50deg),conic-gradient(from 244.25deg at 3.6px 1.3px,#0000 1.5deg,#805a26 4.5deg 25.45deg,#f0d384 26.05deg 47deg,#0000 50deg),conic-gradient(from 334.25deg at 1.3px 3.6px,#0000 1.5deg,#f0d384 4.5deg 25.45deg,#a67a34 26.05deg 47deg,#0000 50deg),conic-gradient(from 64.25deg at 0 1.3px,#0000 1.5deg,#fff4ce 4.5deg 25.45deg,#d6ac56 26.05deg 47deg,#0000 50deg),conic-gradient(from 0deg at 1.3px 1.3px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),conic-gradient(from 154.38deg at 1px 0,#0000 1.5deg,#d6ac56 4.5deg 25.32deg,#fff4ce 25.92deg 46.74deg,#0000 49.74deg),conic-gradient(from 244.38deg at 2.9px 1px,#0000 1.5deg,#805a26 4.5deg 25.32deg,#f0d384 25.92deg 46.74deg,#0000 49.74deg),conic-gradient(from 334.38deg at 1px 2.9px,#0000 1.5deg,#f0d384 4.5deg 25.32deg,#a67a34 25.92deg 46.74deg,#0000 49.74deg),conic-gradient(from 64.38deg at 0 1px,#0000 1.5deg,#fff4ce 4.5deg 25.32deg,#d6ac56 25.92deg 46.74deg,#0000 49.74deg),conic-gradient(from 0deg at 1px 1px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(circle 18px at 18px 18px,rgba(150,128,120,0) 0,rgba(150,128,120,0) 50%,rgba(150,128,120,.08) 80%,rgba(150,128,120,.2) 96%,rgba(150,128,120,0) 100%),radial-gradient(ellipse 2.34px 2.16px at 2.34px 2.16px,rgba(255,253,244,.4) 0,rgba(255,253,244,.28) 35%,rgba(255,253,244,.1) 70%,rgba(255,253,244,0) 100%),radial-gradient(ellipse 4.32px 3.6px at 4.32px 3.6px,rgba(255,253,244,.42) 0,rgba(255,253,244,.294) 35%,rgba(255,253,244,.105) 70%,rgba(255,253,244,0) 100%),radial-gradient(ellipse 2.16px 1.8px at 2.16px 1.8px,rgba(255,253,244,.16) 0,rgba(255,253,244,.112) 35%,rgba(255,253,244,.04) 70%,rgba(255,253,244,0) 100%),radial-gradient(ellipse .92px 1.42px at .92px 1.42px,#a99e9c 0,#a99e9c 55%,rgba(169,158,156,0) 100%),radial-gradient(ellipse 3.68px 3.59px at 3.68px 3.59px,#aca09e 0,#aca09e 79.1%,rgba(172,160,158,0) 100%),radial-gradient(ellipse 2.68px 2.63px at 2.68px 2.63px,#aca09e 0,#aca09e 71.44%,rgba(172,160,158,0) 100%),radial-gradient(ellipse 1.96px 2.63px at 1.96px 2.63px,#aca09e 0,#aca09e 61.7%,rgba(172,160,158,0) 100%),radial-gradient(ellipse 1.54px 1.67px at 1.54px 1.67px,#b1a6a3 0,#b1a6a3 55%,rgba(177,166,163,0) 100%),radial-gradient(ellipse 5.16px 3.77px at 5.16px 3.77px,#b3a8a4 0,#b3a8a4 80.09%,rgba(179,168,164,0) 100%),radial-gradient(ellipse 2.55px 2.74px at 2.55px 2.74px,#b3a8a4 0,#b3a8a4 70.55%,rgba(179,168,164,0) 100%),radial-gradient(ellipse 3.11px 3.05px at 3.11px 3.05px,#b4a9a5 0,#b4a9a5 75.42%,rgba(180,169,165,0) 100%),radial-gradient(ellipse 2.31px 2.27px at 2.31px 2.27px,#b4a9a5 0,#b4a9a5 67.01%,rgba(180,169,165,0) 100%),radial-gradient(ellipse 2.31px 2.27px at 2.31px 2.27px,#b4a9a5 0,#b4a9a5 67.01%,rgba(180,169,165,0) 100%),radial-gradient(ellipse 1.13px 1.56px at 1.13px 1.56px,#b8ada8 0,#b8ada8 55%,rgba(184,173,168,0) 100%),radial-gradient(ellipse 1.59px 3.68px at 1.59px 3.68px,#bbb0aa 0,#bbb0aa 55%,rgba(187,176,170,0) 100%),radial-gradient(ellipse 1.24px 1.96px at 1.24px 1.96px,#bbb0aa 0,#bbb0aa 55%,rgba(187,176,170,0) 100%),radial-gradient(ellipse 1.5px 1.1px at 1.5px 1.1px,#bcb1ac 0,#bcb1ac 55%,rgba(188,177,172,0) 100%),radial-gradient(ellipse 3.01px 3.26px at 3.01px 3.26px,#beb3ad 0,#beb3ad 75.05%,rgba(190,179,173,0) 100%),radial-gradient(ellipse 2.01px .53px at 2.01px .53px,#c2b8b1 0,#c2b8b1 55%,rgba(194,184,177,0) 100%),radial-gradient(ellipse 2.01px .53px at 2.01px .53px,#c2b8b1 0,#c2b8b1 55%,rgba(194,184,177,0) 100%),radial-gradient(ellipse 3.08px 2.69px at 3.08px 2.69px,#c4bab2 0,#c4bab2 72.09%,rgba(196,186,178,0) 100%),radial-gradient(ellipse 3.26px 2.87px at 3.26px 2.87px,#c6bbb3 0,#c6bbb3 73.86%,rgba(198,187,179,0) 100%),radial-gradient(ellipse 1.78px 1.61px at 1.78px 1.61px,#c6bbb3 0,#c6bbb3 55%,rgba(198,187,179,0) 100%),radial-gradient(ellipse 2.47px 1.61px at 2.47px 1.61px,#c7bdb5 0,#c7bdb5 55%,rgba(199,189,181,0) 100%),radial-gradient(ellipse 1.88px .97px at 1.88px .97px,#c7bdb5 0,#c7bdb5 55%,rgba(199,189,181,0) 100%),radial-gradient(ellipse 1.52px 1.08px at 1.52px 1.08px,#c7bdb5 0,#c7bdb5 55%,rgba(199,189,181,0) 100%),radial-gradient(ellipse 1.52px 1.08px at 1.52px 1.08px,#d7cdc1 0,#d7cdc1 55%,rgba(215,205,193,0) 100%),radial-gradient(circle 18px at 18px 18px,#f6eedb 0,#f3ead5 60%,#ece0c8 96%,rgba(236,224,200,0) 100%),radial-gradient(ellipse 42px 28px at 42px 28px,rgba(255,243,214,.55) 0,rgba(255,243,214,.22) 40%,rgba(255,243,214,.066) 70%,rgba(255,243,214,0) 100%);
  background-size: 1.56px 1.56px,2.6px 3.6px,3.6px 2.6px,2.6px 3.6px,3.6px 2.6px,2.6px 2.6px,2px 2.9px,2.9px 2px,2px 2.9px,2.9px 2px,2px 2px,36px 36px,4.68px 4.32px,8.64px 7.2px,4.32px 3.6px,1.85px 2.85px,7.35px 7.18px,5.37px 5.25px,3.92px 5.25px,3.09px 3.34px,10.31px 7.53px,5.09px 5.48px,6.22px 6.1px,4.63px 4.55px,4.63px 4.55px,2.26px 3.13px,3.17px 7.35px,2.47px 3.92px,3px 2.2px,6.01px 6.52px,4.02px 1.06px,4.02px 1.06px,6.16px 5.37px,6.52px 5.74px,3.57px 3.23px,4.94px 3.21px,3.77px 1.95px,3.04px 2.16px,3.04px 2.16px,36px 36px,84px 56px;
  background-position: 22.77px 34.77px,22.7px 31.6px,24.8px 34.7px,22.7px 36.8px,19.6px 34.7px,22.7px 34.7px,96px 17.6px,97.5px 20px,96px 21.5px,93.6px 20px,96px 20px,42px 12px,51.54px 24.78px,53.34px 38.64px,54.24px 19.2px,73.16px 22.5px,65.46px 24.21px,67.89px 26.16px,65.74px 23.73px,48.15px 35.48px,49.13px 17.82px,56.6px 16.77px,61.43px 18.62px,61.42px 18.32px,63.22px 20.03px,68.82px 33.16px,71.96px 28.71px,71.77px 32.68px,59.54px 24.9px,43.9px 27.14px,61.18px 14.4px,57.04px 14.67px,48.68px 25.29px,51.92px 33.12px,55.29px 33.38px,51.09px 31.32px,51.23px 31.14px,55.92px 25.63px,58.8px 28.24px,42px 12px,18px 2px;
  background-repeat: no-repeat;
}

#chapters .userstuff blockquote {
  position: relative;
  margin: 2em .4em;
  padding: 1.3em 1.6em 1.2em 3.6em;
  border: 0;
  border-radius: 16px;
  background: linear-gradient(180deg,#f1ecfb 0,#ebe4f8 100%);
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
  top: -13px;
  left: 50%;
  width: 90px;
  height: 24px;
  margin-left: -45px;
  background-image: radial-gradient(circle 1.32px at 1.32px 1.32px,rgba(255,255,255,.9) 0,rgba(255,252,236,.45) 45%,rgba(255,252,236,0) 100%),conic-gradient(from 154.83deg at 2.2px 0,#0000 1.5deg,#d6ac56 4.5deg 24.87deg,#fff4ce 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 244.83deg at 5.9px 2.2px,#0000 1.5deg,#805a26 4.5deg 24.87deg,#f0d384 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 334.83deg at 2.2px 5.9px,#0000 1.5deg,#f0d384 4.5deg 24.87deg,#a67a34 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 64.83deg at 0 2.2px,#0000 1.5deg,#fff4ce 4.5deg 24.87deg,#d6ac56 25.47deg 45.83deg,#0000 48.83deg),conic-gradient(from 0deg at 2.2px 2.2px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(circle .87px at .87px .87px,rgba(255,255,255,.9) 0,rgba(255,252,236,.45) 45%,rgba(255,252,236,0) 100%),conic-gradient(from 154.78deg at 1.45px 0,#0000 1.5deg,#d6ac56 4.5deg 24.92deg,#fff4ce 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 244.78deg at 4.05px 1.45px,#0000 1.5deg,#805a26 4.5deg 24.92deg,#f0d384 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 334.78deg at 1.45px 4.05px,#0000 1.5deg,#f0d384 4.5deg 24.92deg,#a67a34 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 64.78deg at 0 1.45px,#0000 1.5deg,#fff4ce 4.5deg 24.92deg,#d6ac56 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 0deg at 1.45px 1.45px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg),radial-gradient(circle .87px at .87px .87px,rgba(255,255,255,.9) 0,rgba(255,252,236,.45) 45%,rgba(255,252,236,0) 100%),conic-gradient(from 154.78deg at 1.45px 0,#0000 1.5deg,#d6ac56 4.5deg 24.92deg,#fff4ce 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 244.78deg at 4.05px 1.45px,#0000 1.5deg,#805a26 4.5deg 24.92deg,#f0d384 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 334.78deg at 1.45px 4.05px,#0000 1.5deg,#f0d384 4.5deg 24.92deg,#a67a34 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 64.78deg at 0 1.45px,#0000 1.5deg,#fff4ce 4.5deg 24.92deg,#d6ac56 25.52deg 45.94deg,#0000 48.94deg),conic-gradient(from 0deg at 1.45px 1.45px,#d6ac56 0 45deg,#f0d384 45deg 90deg,#805a26 90deg 135deg,#a67a34 135deg 180deg,#f0d384 180deg 225deg,#d6ac56 225deg 270deg,#fff4ce 270deg 315deg,#fff4ce 315deg 360deg);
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
  background-image: linear-gradient(180deg,#f7e9f1 0,#f7e9f1 10px,rgba(247,233,241,0) 40px),radial-gradient(ellipse 170px 5.5px at 140px 166px,rgba(255,226,238,.1) 0,rgba(255,226,238,.05) 45%,rgba(255,226,238,0) 100%),radial-gradient(ellipse 110px 3.6px at 360px 150px,rgba(255,226,238,.085) 0,rgba(255,226,238,.043) 45%,rgba(255,226,238,0) 100%),radial-gradient(ellipse 190px 6.5px at 430px 182px,rgba(255,226,238,.07) 0,rgba(255,226,238,.035) 45%,rgba(255,226,238,0) 100%),radial-gradient(ellipse 120px 3px at 90px 151px,rgba(255,226,238,.07) 0,rgba(255,226,238,.035) 45%,rgba(255,226,238,0) 100%),radial-gradient(circle 1.5px at 40px 400px,rgba(255,255,255,.95) 0,rgba(255,255,255,.57) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 1.2px at 120px 372px,rgba(236,240,255,.8) 0,rgba(236,240,255,.48) 32%,rgba(236,240,255,0) 100%),radial-gradient(circle 1.4px at 22px 343px,rgba(255,246,226,.85) 0,rgba(255,246,226,.51) 32%,rgba(255,246,226,0) 100%),radial-gradient(circle 1px at 150px 391px,rgba(255,255,255,.7) 0,rgba(255,255,255,.42) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 1.1px at 80px 328px,rgba(232,238,255,.7) 0,rgba(232,238,255,.42) 32%,rgba(232,238,255,0) 100%),radial-gradient(circle 1.7px at 200px 356px,rgba(255,250,236,.9) 0,rgba(255,250,236,.54) 32%,rgba(255,250,236,0) 100%),radial-gradient(circle .9px at 60px 380px,rgba(255,255,255,.6) 0,rgba(255,255,255,.36) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 1px at 240px 337px,rgba(255,244,230,.65) 0,rgba(255,244,230,.39) 32%,rgba(255,244,230,0) 100%),radial-gradient(circle 1px at 90px 302px,rgba(255,255,255,.55) 0,rgba(255,255,255,.33) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 1.1px at 30px 276px,rgba(240,242,255,.5) 0,rgba(240,242,255,.3) 32%,rgba(240,242,255,0) 100%),radial-gradient(circle .9px at 160px 285px,rgba(255,248,236,.45) 0,rgba(255,248,236,.27) 32%,rgba(255,248,236,0) 100%),radial-gradient(circle 1px at 70px 256px,rgba(255,255,255,.42) 0,rgba(255,255,255,.252) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 1.2px at 200px 312px,rgba(236,240,255,.55) 0,rgba(236,240,255,.33) 32%,rgba(236,240,255,0) 100%),radial-gradient(circle .9px at 100px 217px,rgba(255,255,255,.32) 0,rgba(255,255,255,.192) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle .9px at 40px 197px,rgba(255,246,236,.28) 0,rgba(255,246,236,.168) 32%,rgba(255,246,236,0) 100%),radial-gradient(circle 1px at 210px 230px,rgba(255,255,255,.34) 0,rgba(255,255,255,.204) 32%,rgba(255,255,255,0) 100%),radial-gradient(circle 6.08px at 250px 388px,#fffcf0 0,rgba(255,252,240,.85) 12%,rgba(255,252,240,.22) 30%,rgba(255,252,240,0) 100%),radial-gradient(circle 5.76px at 90px 354px,rgba(236,242,255,.95) 0,rgba(236,242,255,.807) 12%,rgba(236,242,255,.209) 30%,rgba(236,242,255,0) 100%),linear-gradient(104deg,rgba(236,230,255,0) 30%,rgba(236,230,255,.06) 40%,rgba(244,238,255,.12) 49%,rgba(236,230,255,.06) 58%,rgba(236,230,255,0) 70%),linear-gradient(180deg,#efd2e2 0,#e2bdd6 63px,#ad97cb 148px,#7470b2 253px,#44478f 340px,#2b2c69 430px);
  background-size: 100% 40px,523px 190px,523px 190px,607px 200px,467px 195px,157px 408px,173px 380px,191px 351px,211px 399px,229px 336px,251px 364px,269px 388px,283px 345px,167px 310px,197px 284px,223px 293px,241px 264px,263px 320px,181px 225px,233px 205px,307px 238px,331px 398px,419px 364px,auto,auto;
  background-position: 0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0,0 0;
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
  background-image: linear-gradient(180deg,#f7e9f1 0,#f7e9f1 14px,rgba(247,233,241,.72) 28px,rgba(247,233,241,.32) 42px,rgba(247,233,241,0) 56px),radial-gradient(ellipse 76px 9px at 420.3px 9.5px,rgba(244,239,250,.374),rgba(244,239,250,.299) 35%,rgba(244,239,250,.112) 70%,rgba(244,239,250,0)),radial-gradient(ellipse 90.4px 13px at 416.2px 13.5px,rgba(244,239,250,.343),rgba(244,239,250,.274) 35%,rgba(244,239,250,.103) 70%,rgba(244,239,250,0)),radial-gradient(ellipse 87.4px 9.4px at 418.4px 9.9px,rgba(244,239,250,.305),rgba(244,239,250,.244) 35%,rgba(244,239,250,.091) 70%,rgba(244,239,250,0)),radial-gradient(ellipse 86.8px 10.7px at 422px 11.2px,rgba(244,239,250,.489),rgba(244,239,250,.391) 35%,rgba(244,239,250,.147) 70%,rgba(244,239,250,0)),radial-gradient(ellipse 22px 13px at 371px 13px,#fff5,#0000),radial-gradient(ellipse 14px 9px at 350px 9px,#fff4,#0000),radial-gradient(ellipse 10px 6px at 384px 6px,#fff6,#0000),radial-gradient(ellipse 8.5px 5px at 369.4px 5px,#fff5,#0000),radial-gradient(ellipse 9px 5px at 360px 5px,#fff4,#0000),radial-gradient(ellipse 6.6px 3.8px at 345.5px 3.8px,#fff5,#0000),radial-gradient(ellipse 4.7px 2.7px at 339.4px 2.7px,#fff3,#0000),radial-gradient(ellipse 9.5px 3.3px at 386.6px 3.3px,rgba(206,195,230,.21),#0000),radial-gradient(ellipse 7.9px 2.8px at 371.6px 2.8px,rgba(206,195,230,.25),#0000),radial-gradient(ellipse 8.7px 3px at 362.1px 3px,rgba(206,195,230,.18),#0000),radial-gradient(ellipse 21px 14px at 381px 14px,rgba(206,195,230,.18),#0000),radial-gradient(ellipse 14px 9px at 357px 9px,rgba(206,195,230,.18),#0000),radial-gradient(ellipse 29px 14px at 374px 14px,rgba(206,195,230,.36),#0000),radial-gradient(ellipse 29px 8px at 370px 8px,#ebe6f6 20%,#0000),radial-gradient(circle 27px at 376px 27px,#ebe6f6 81%,#0000),radial-gradient(ellipse 30px 29px at 376px 29px,#ebe6f6 82%,#0000),radial-gradient(circle 10px at 393px 10px,#ebe6f6 75%,#0000),radial-gradient(circle 12px at 386px 12px,#ebe6f6 80%,#0000),radial-gradient(circle 10px at 371px 10px,#ebe6f6 76%,#0000),radial-gradient(circle 11px at 361px 11px,#ebe6f6 78%,#0000),radial-gradient(circle 7px at 399px 7px,#ebe6f6 20%,#0000),radial-gradient(circle 9px at 399px 9px,#ebe6f6 48%,#0000),radial-gradient(circle 9px at 359px 9px,#ebe6f6 74%,#0000),radial-gradient(circle 17px at 354px 17px,#ebe6f6 70%,#0000),radial-gradient(ellipse 22px 21px at 353px 21px,#ebe6f6 75%,#0000),radial-gradient(circle 8px at 357px 8px,#ebe6f6 69%,#0000),radial-gradient(circle 8px at 347px 8px,#ebe6f6 69%,#0000),radial-gradient(circle 5px at 340px 5px,#ebe6f6 56%,#0000),radial-gradient(circle 6px at 336px 6px,#ebe6f6 32%,#0000),radial-gradient(circle 6px at 336px 6px,#ebe6f6 20%,#0000),radial-gradient(ellipse 12px 7px at 305px 7px,#fff5,#0000),radial-gradient(ellipse 15px 9px at 330px 9px,#fff4,#0000),radial-gradient(ellipse 12px 7px at 351px 7px,#fff4,#0000),radial-gradient(ellipse 13px 5px at 364px 5px,#fff3,#0000),radial-gradient(ellipse 5.5px 3.2px at 322.1px 3.2px,#fff4,#0000),radial-gradient(ellipse 4.7px 2.7px at 345.7px 2.7px,#fff5,#0000),radial-gradient(ellipse 4.8px 1.7px at 299.4px 1.7px,rgba(203,192,228,.15),#0000),radial-gradient(ellipse 12px 8px at 311px 8px,rgba(203,192,228,.18),#0000),radial-gradient(ellipse 14px 9px at 336px 9px,rgba(203,192,228,.18),#0000),radial-gradient(ellipse 12px 7px at 356px 7px,rgba(203,192,228,.18),#0000),radial-gradient(ellipse 41px 9px at 342px 9px,rgba(203,192,228,.36),#0000),radial-gradient(circle 15px at 308px 15px,#ede8f6 51%,#0000),radial-gradient(ellipse 18px 16px at 308px 16px,#ede8f6 55%,#0000),radial-gradient(circle 6px at 299px 6px,#ede8f6 45%,#0000),radial-gradient(circle 4.7px at 294.1px 4.7px,#ede8f6 20%,#0000),radial-gradient(circle 18px at 333px 18px,#ede8f6 59%,#0000),radial-gradient(ellipse 21px 20px at 334px 20px,#ede8f6 63%,#0000),radial-gradient(circle 5px at 347px 5px,#ede8f6 39%,#0000),radial-gradient(circle 6px at 323px 6px,#ede8f6 48%,#0000),radial-gradient(circle 14px at 354px 14px,#ede8f6 49%,#0000),radial-gradient(ellipse 17px 15px at 354px 15px,#ede8f6 52%,#0000),radial-gradient(circle 4.5px at 364.5px 4.5px,#ede8f6 26%,#0000),radial-gradient(ellipse 16px 11px at 367px 11px,#ede8f6 32%,#0000),radial-gradient(ellipse 34px 21px at 407px 21px,#fff5,#0000),radial-gradient(ellipse 27px 11px at 451px 11px,#fff3,#0000),radial-gradient(ellipse 27px 13px at 355px 13px,#fff3,#0000),radial-gradient(ellipse 17px 10px at 419px 10px,#fff4,#0000),radial-gradient(ellipse 16px 9px at 394px 9px,#fff5,#0000),radial-gradient(ellipse 13px 7px at 384px 7px,#fff4,#0000),radial-gradient(ellipse 15px 9px at 462px 9px,#fff3,#0000),radial-gradient(ellipse 13px 7px at 364px 7px,#fff3,#0000),radial-gradient(ellipse 7.4px 4.3px at 507.9px 4.3px,#fff2,#0000),radial-gradient(ellipse 16px 5px at 423px 5px,rgba(210,200,232,.22),#0000),radial-gradient(ellipse 15px 5px at 398px 5px,rgba(210,200,232,.18),#0000),radial-gradient(ellipse 11.7px 4.1px at 387.1px 4.1px,rgba(210,200,232,.26),#0000),radial-gradient(ellipse 33px 22px at 423px 22px,rgba(210,200,232,.18),#0000),radial-gradient(ellipse 27px 11px at 464px 11px,rgba(210,200,232,.18),#0000),radial-gradient(ellipse 26px 13px at 367px 13px,rgba(210,200,232,.18),#0000),radial-gradient(ellipse 89px 21px at 430px 21px,rgba(210,200,232,.36),#0000),radial-gradient(ellipse 87px 14px at 422px 14px,#eee9f7 48%,#0000),radial-gradient(circle 41px at 415px 41px,#eee9f7 89%,#0000),radial-gradient(ellipse 52px 48px at 415px 48px,#eee9f7 91%,#0000),radial-gradient(circle 20px at 422px 20px,#eee9f7 90%,#0000),radial-gradient(circle 19px at 397px 19px,#eee9f7 89%,#0000),radial-gradient(circle 12px at 458px 12px,#eee9f7 66%,#0000),radial-gradient(circle 19px at 447px 19px,#eee9f7 90%,#0000),radial-gradient(circle 15px at 386px 15px,#eee9f7 86%,#0000),radial-gradient(circle 15px at 374px 15px,#eee9f7 76%,#0000),radial-gradient(ellipse 34px 22px at 458px 22px,#eee9f7 80%,#0000),radial-gradient(circle 10px at 481px 10px,#eee9f7 81%,#0000),radial-gradient(circle 17px at 464px 17px,#eee9f7 88%,#0000),radial-gradient(ellipse 33px 26px at 362px 26px,#eee9f7 83%,#0000),radial-gradient(circle 15px at 366px 15px,#eee9f7 87%,#0000),radial-gradient(circle 12px at 341px 12px,#eee9f7 84%,#0000),radial-gradient(ellipse 20px 14px at 496px 14px,#eee9f7 68%,#0000),radial-gradient(circle 9px at 509px 9px,#eee9f7 69%,#0000),radial-gradient(ellipse 32px 20px at 424px 20px,#fff6,#0000),radial-gradient(ellipse 21px 13px at 387px 13px,#fff4,#0000),radial-gradient(ellipse 24px 10px at 463px 10px,#fff4,#0000),radial-gradient(ellipse 17px 10px at 415px 10px,#fff6,#0000),radial-gradient(ellipse 15px 8px at 438px 8px,#fff6,#0000),radial-gradient(ellipse 13px 8px at 454px 8px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 383px 6px,#fff4,#0000),radial-gradient(ellipse 10px 6px at 487px 6px,#fff3,#0000),radial-gradient(ellipse 5.5px 3.2px at 360.4px 3.2px,#fff2,#0000),radial-gradient(ellipse 15px 5px at 419px 5px,rgba(208,198,231,.2),#0000),radial-gradient(ellipse 13.5px 4.7px at 441.3px 4.7px,rgba(208,198,231,.26),#0000),radial-gradient(ellipse 12.1px 4.2px at 457.7px 4.2px,rgba(208,198,231,.19),#0000),radial-gradient(ellipse 31px 20px at 439px 20px,rgba(208,198,231,.18),#0000),radial-gradient(ellipse 20px 13px at 396px 13px,rgba(208,198,231,.18),#0000),radial-gradient(ellipse 62px 22px at 434px 22px,rgba(208,198,231,.36),#0000),radial-gradient(ellipse 61px 14px at 427px 14px,#eee9f7 23%,#0000),radial-gradient(circle 39px at 432px 39px,#eee9f7 83%,#0000),radial-gradient(ellipse 45px 42px at 434px 42px,#eee9f7 84%,#0000),radial-gradient(circle 15px at 457px 15px,#eee9f7 77%,#0000),radial-gradient(circle 17px at 440px 17px,#eee9f7 82%,#0000),radial-gradient(circle 19px at 418px 19px,#eee9f7 84%,#0000),radial-gradient(circle 17px at 404px 17px,#eee9f7 71%,#0000),radial-gradient(circle 13px at 470px 13px,#eee9f7 55%,#0000),radial-gradient(circle 15px at 457px 15px,#eee9f7 80%,#0000),radial-gradient(circle 25px at 392px 25px,#eee9f7 73%,#0000),radial-gradient(ellipse 29px 27px at 391px 27px,#eee9f7 75%,#0000),radial-gradient(circle 12px at 385px 12px,#eee9f7 74%,#0000),radial-gradient(circle 11px at 375px 11px,#eee9f7 71%,#0000),radial-gradient(circle 6px at 367px 6px,#eee9f7 20%,#0000),radial-gradient(ellipse 29px 21px at 469px 21px,#eee9f7 68%,#0000),radial-gradient(circle 12px at 489px 12px,#eee9f7 65%,#0000),radial-gradient(ellipse 17px 12px at 373px 12px,#eee9f7 45%,#0000),radial-gradient(circle 6px at 361px 6px,#eee9f7 52%,#0000),radial-gradient(ellipse 42px 18px at 419px 18px,#fff3,#0000),radial-gradient(ellipse 30px 11px at 463px 11px,#fff2,#0000),radial-gradient(ellipse 24px 9px at 374px 9px,#fff2,#0000),radial-gradient(ellipse 16px 9px at 419px 9px,#fff2,#0000),radial-gradient(ellipse 11px 7px at 440px 7px,#fff3,#0000),radial-gradient(ellipse 12px 7px at 457px 7px,#fff3,#0000),radial-gradient(ellipse 9px 5px at 367px 5px,#fff2,#0000),radial-gradient(ellipse 41px 18px at 439px 18px,rgba(206,197,231,.18),#0000),radial-gradient(ellipse 29px 11px at 477px 11px,rgba(206,197,231,.18),#0000),radial-gradient(ellipse 76px 19px at 447px 19px,rgba(206,197,231,.36),#0000),radial-gradient(ellipse 74px 10px at 440px 10px,#eae5f6 20%,#0000),radial-gradient(ellipse 52px 35px at 429px 35px,#eae5f6 65%,#0000),radial-gradient(circle 13px at 459px 13px,#eae5f6 58%,#0000),radial-gradient(circle 13px at 442px 13px,#eae5f6 57%,#0000),radial-gradient(circle 19px at 422px 19px,#eae5f6 71%,#0000),radial-gradient(circle 13px at 398px 13px,#eae5f6 58%,#0000),radial-gradient(ellipse 36px 21px at 470px 21px,#eae5f6 42%,#0000),radial-gradient(ellipse 29px 19px at 380px 19px,#eae5f6 35%,#0000),radial-gradient(circle 11px at 368px 11px,#eae5f6 48%,#0000),radial-gradient(ellipse 29px 10px at 500px 10px,#eae5f6 20%,#0000),radial-gradient(ellipse 34.8px 3.2px at 495.5px 3.2px,rgba(234,229,246,.58),rgba(234,229,246,.46) 35%,rgba(234,229,246,.17) 70%,#0000),radial-gradient(ellipse 13px 5px at 461px 5px,#fff4,#0000),radial-gradient(ellipse 13.6px 4.2px at 487.7px 4.2px,#fff3,#0000),radial-gradient(ellipse 11px 7px at 512px 7px,#fff4,#0000),radial-gradient(ellipse 5px 2.9px at 475px 2.9px,#fff4,#0000),radial-gradient(ellipse 5.6px 3.2px at 512.2px 3.2px,#fff4,#0000),radial-gradient(ellipse 5.2px 1.8px at 513.7px 1.8px,rgba(207,197,230,.15),#0000),radial-gradient(ellipse 3.3px 1.2px at 506.1px 1.2px,rgba(207,197,230,.14),#0000),radial-gradient(ellipse 13px 5px at 467px 5px,rgba(207,197,230,.18),#0000),radial-gradient(ellipse 11px 7px at 517px 7px,rgba(207,197,230,.18),#0000),radial-gradient(ellipse 37px 6px at 492px 6px,rgba(207,197,230,.36),#0000),radial-gradient(ellipse 16px 10px at 464px 10px,#eee9f7 30%,#0000),radial-gradient(circle 6px at 476px 6px,#eee9f7 44%,#0000),radial-gradient(ellipse 17px 8px at 491px 8px,#eee9f7 20%,#0000),radial-gradient(circle 14px at 515px 14px,#eee9f7 48%,#0000),radial-gradient(circle 16px at 515px 16px,#eee9f7 54%,#0000),radial-gradient(circle 6px at 513px 6px,#eee9f7 50%,#0000),radial-gradient(circle 3.4px at 527.9px 3.4px,#eee9f7 20%,#0000),radial-gradient(circle 3.6px at 527.9px 3.6px,#eee9f7 20%,#0000),radial-gradient(circle 3.6px at 525px 3.6px,#eee9f7 20%,#0000),radial-gradient(circle 4.1px at 505.8px 4.1px,#eee9f7 21%,#0000),radial-gradient(circle 4.3px at 502.4px 4.3px,#eee9f7 20%,#0000),radial-gradient(ellipse 10px 2.9px at 342.6px 2.9px,#fff4,#0000),radial-gradient(ellipse 10.3px 2.5px at 356.7px 2.5px,#fff4,#0000),radial-gradient(ellipse 7.9px 3.4px at 375.8px 3.4px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 388px 6px,#fff6,#0000),radial-gradient(ellipse 3.3px 1.2px at 382.4px 1.2px,rgba(204,193,229,.14),#0000),radial-gradient(ellipse 32px 5px at 370px 5px,rgba(204,193,229,.36),#0000),radial-gradient(ellipse 31.5px 4px at 367.6px 4px,#ece7f6 20%,#0000),radial-gradient(ellipse 12px 6px at 345px 6px,#ece7f6 20%,#0000),radial-gradient(ellipse 13px 5px at 359px 5px,#ece7f6 20%,#0000),radial-gradient(ellipse 10px 7px at 378px 7px,#ece7f6 20%,#0000),radial-gradient(circle 12px at 390px 12px,#ece7f6 42%,#0000),radial-gradient(ellipse 14px 13px at 390px 13px,#ece7f6 43%,#0000),radial-gradient(circle 2.7px at 401.5px 2.7px,#ece7f6 20%,#0000),radial-gradient(circle 3.2px at 401.5px 3.2px,#ece7f6 20%,#0000),radial-gradient(circle 3.9px at 398.5px 3.9px,#ece7f6 20%,#0000),radial-gradient(circle 4.2px at 382.2px 4.2px,#ece7f6 22%,#0000),radial-gradient(circle 2.6px at 378.2px 2.6px,#ece7f6 20%,#0000),radial-gradient(ellipse 16px 3.2px at 341px 3.2px,rgba(236,231,246,.48),rgba(236,231,246,.38) 35%,rgba(236,231,246,.14) 70%,#0000),radial-gradient(ellipse 26px 16px at 417px 16px,#fff6,#0000),radial-gradient(ellipse 17px 11px at 388px 11px,#fff4,#0000),radial-gradient(ellipse 16px 10px at 451px 10px,#fff4,#0000),radial-gradient(ellipse 12px 7px at 426px 7px,#fff5,#0000),radial-gradient(ellipse 13px 7px at 410px 7px,#fff4,#0000),radial-gradient(ellipse 13px 8px at 440px 8px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 390px 5px,#fff4,#0000),radial-gradient(ellipse 8.3px 4.8px at 464.1px 4.8px,#fff2,#0000),radial-gradient(ellipse 11.4px 4px at 429.5px 4px,rgba(208,196,229,.18),#0000),radial-gradient(ellipse 11.7px 4.1px at 413.4px 4.1px,rgba(208,196,229,.22),#0000),radial-gradient(ellipse 12.5px 4.4px at 443.3px 4.4px,rgba(208,196,229,.19),#0000),radial-gradient(ellipse 25px 16px at 429px 16px,rgba(208,196,229,.18),#0000),radial-gradient(ellipse 17px 11px at 396px 11px,rgba(208,196,229,.18),#0000),radial-gradient(ellipse 16px 10px at 458px 10px,rgba(208,196,229,.18),#0000),radial-gradient(ellipse 51px 19px at 424px 19px,rgba(208,196,229,.36),#0000),radial-gradient(ellipse 50px 10px at 419px 10px,#efe7f5 20%,#0000),radial-gradient(circle 31px at 424px 31px,#efe7f5 82%,#0000),radial-gradient(ellipse 38px 35px at 424px 35px,#efe7f5 84%,#0000),radial-gradient(circle 16px at 442px 16px,#efe7f5 81%,#0000),radial-gradient(circle 14px at 429px 14px,#efe7f5 82%,#0000),radial-gradient(circle 15px at 413px 15px,#efe7f5 82%,#0000),radial-gradient(circle 12px at 400px 12px,#efe7f5 64%,#0000),radial-gradient(circle 9px at 455px 9px,#efe7f5 44%,#0000),radial-gradient(circle 10px at 448px 10px,#efe7f5 73%,#0000),radial-gradient(circle 21px at 392px 21px,#efe7f5 73%,#0000),radial-gradient(ellipse 25px 24px at 393px 24px,#efe7f5 76%,#0000),radial-gradient(circle 11px at 392px 11px,#efe7f5 76%,#0000),radial-gradient(circle 7px at 379px 7px,#efe7f5 60%,#0000),radial-gradient(circle 6px at 374px 6px,#efe7f5 20%,#0000),radial-gradient(circle 19px at 455px 19px,#efe7f5 71%,#0000),radial-gradient(circle 22px at 455px 22px,#efe7f5 73%,#0000),radial-gradient(circle 10px at 466px 10px,#efe7f5 69%,#0000),radial-gradient(circle 5px at 473px 5px,#efe7f5 20%,#0000),radial-gradient(circle 6px at 473px 6px,#efe7f5 20%,#0000),radial-gradient(circle 7px at 467px 7px,#efe7f5 62%,#0000),radial-gradient(circle 12px at 375px 12px,#efe7f5 51%,#0000),radial-gradient(ellipse 13px 12px at 374px 12px,#efe7f5 54%,#0000),radial-gradient(circle 4.9px at 367.1px 4.9px,#efe7f5 47%,#0000),radial-gradient(circle 3.6px at 364.1px 3.6px,#efe7f5 20%,#0000),radial-gradient(ellipse 23px 14px at 490px 14px,#fff5,#0000),radial-gradient(ellipse 16px 10px at 523px 10px,#fff4,#0000),radial-gradient(ellipse 13px 7px at 460px 7px,#fff3,#0000),radial-gradient(ellipse 9px 5px at 496px 5px,#fff5,#0000),radial-gradient(ellipse 11px 6px at 484px 6px,#fff6,#0000),radial-gradient(ellipse 11px 6px at 506px 6px,#fff4,#0000),radial-gradient(ellipse 8.3px 4.8px at 530.1px 4.8px,#fff5,#0000),radial-gradient(ellipse 5.8px 3.4px at 538.5px 3.4px,#fff4,#0000),radial-gradient(ellipse 6.6px 3.8px at 451.6px 3.8px,#fff3,#0000),radial-gradient(ellipse 8.8px 3.1px at 498px 3.1px,rgba(212,201,232,.25),#0000),radial-gradient(ellipse 10.3px 3.6px at 487.2px 3.6px,rgba(212,201,232,.22),#0000),radial-gradient(ellipse 9.9px 3.4px at 509px 3.4px,rgba(212,201,232,.21),#0000),radial-gradient(ellipse 22px 14px at 500px 14px,rgba(212,201,232,.18),#0000),radial-gradient(ellipse 16px 10px at 531px 10px,rgba(212,201,232,.18),#0000),radial-gradient(ellipse 46px 14px at 502px 14px,rgba(212,201,232,.36),#0000),radial-gradient(ellipse 45px 8px at 497px 8px,#ede6f5 20%,#0000),radial-gradient(circle 28px at 495px 28px,#ede6f5 82%,#0000),radial-gradient(ellipse 32px 31px at 496px 31px,#ede6f5 84%,#0000),radial-gradient(circle 12px at 508px 12px,#ede6f5 81%,#0000),radial-gradient(circle 11px at 497px 11px,#ede6f5 79%,#0000),radial-gradient(circle 13px at 486px 13px,#ede6f5 82%,#0000),radial-gradient(circle 12px at 517px 12px,#ede6f5 78%,#0000),radial-gradient(circle 11px at 481px 11px,#ede6f5 79%,#0000),radial-gradient(circle 7px at 471px 7px,#ede6f5 36%,#0000),radial-gradient(circle 20px at 527px 20px,#ede6f5 75%,#0000),radial-gradient(circle 22px at 527px 22px,#ede6f5 77%,#0000),radial-gradient(circle 8px at 541px 8px,#ede6f5 63%,#0000),radial-gradient(circle 10px at 532px 10px,#ede6f5 76%,#0000),radial-gradient(circle 6px at 544px 6px,#ede6f5 20%,#0000),radial-gradient(circle 5px at 545px 5px,#ede6f5 20%,#0000),radial-gradient(circle 7px at 540px 7px,#ede6f5 66%,#0000),radial-gradient(ellipse 16px 13px at 463px 13px,#ede6f5 62%,#0000),radial-gradient(circle 8px at 453px 8px,#ede6f5 63%,#0000),radial-gradient(ellipse 5.9px 3.6px at 475.7px 3.6px,#fff5,#0000),radial-gradient(ellipse 8.3px 4.8px at 480.7px 4.8px,rgba(204,193,229,.36),#0000),radial-gradient(ellipse 8.1px 4px at 479.5px 4px,#ece7f6 20%,#0000),radial-gradient(circle 7px at 477px 7px,#ece7f6 20%,#0000),radial-gradient(circle 9px at 477px 9px,#ece7f6 20%,#0000),radial-gradient(circle 1.9px at 483px 1.9px,#ece7f6 20%,#0000),radial-gradient(circle 1.9px at 470.9px 1.9px,#ece7f6 20%,#0000),radial-gradient(circle 1.5px at 470.1px 1.5px,#ece7f6 20%,#0000),radial-gradient(circle 5px at 484px 5px,#ece7f6 20%,#0000),radial-gradient(circle 6px at 484px 6px,#ece7f6 20%,#0000),radial-gradient(circle 1.4px at 489px 1.4px,#ece7f6 20%,#0000),radial-gradient(circle 1.4px at 487.3px 1.4px,#ece7f6 20%,#0000),radial-gradient(ellipse 27.9px 5px at 354px 5px,#fff3,#0000),radial-gradient(ellipse 28px 6px at 413px 6px,#fff4,#0000),radial-gradient(ellipse 48px 10px at 487px 10px,#fff5,#0000),radial-gradient(ellipse 25px 6px at 533px 6px,#fff4,#0000),radial-gradient(ellipse 5.3px 3.1px at 389.5px 3.1px,#fff2,#0000),radial-gradient(ellipse 10px 6px at 409px 6px,#fff3,#0000),radial-gradient(ellipse 15px 9px at 469px 9px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 491px 6px,#fff5,#0000),radial-gradient(ellipse 15px 9px at 518px 9px,#fff4,#0000),radial-gradient(ellipse 4.9px 2.9px at 564.9px 2.9px,#fff2,#0000),radial-gradient(ellipse 14.2px 5px at 473.3px 5px,rgba(205,195,230,.11),#0000),radial-gradient(ellipse 27px 5px at 367px 5px,rgba(205,195,230,.18),#0000),radial-gradient(ellipse 27px 7px at 426px 7px,rgba(205,195,230,.18),#0000),radial-gradient(ellipse 47px 10px at 509px 10px,rgba(205,195,230,.18),#0000),radial-gradient(ellipse 25px 6px at 545px 6px,rgba(205,195,230,.18),#0000),radial-gradient(ellipse 141px 10px at 432px 10px,rgba(205,195,230,.36),#0000),radial-gradient(ellipse 139px 6px at 418px 6px,#ebe6f6 20%,#0000),radial-gradient(ellipse 34px 7px at 301px 7px,#ebe6f6 20%,#0000),radial-gradient(ellipse 34px 10px at 361px 10px,#ebe6f6 41%,#0000),radial-gradient(circle 6px at 390px 6px,#ebe6f6 57%,#0000),radial-gradient(circle 5px at 331px 5px,#ebe6f6 50%,#0000),radial-gradient(ellipse 34px 13px at 420px 13px,#ebe6f6 54%,#0000),radial-gradient(circle 11px at 411px 11px,#ebe6f6 76%,#0000),radial-gradient(ellipse 58px 20px at 499px 20px,#ebe6f6 71%,#0000),radial-gradient(circle 14px at 544px 14px,#ebe6f6 81%,#0000),radial-gradient(circle 18px at 521px 18px,#ebe6f6 85%,#0000),radial-gradient(circle 12px at 493px 12px,#ebe6f6 78%,#0000),radial-gradient(circle 18px at 472px 18px,#ebe6f6 85%,#0000),radial-gradient(circle 15px at 451px 15px,#ebe6f6 82%,#0000),radial-gradient(ellipse 31px 11px at 539px 11px,#ebe6f6 47%,#0000),radial-gradient(circle 6px at 566px 6px,#ebe6f6 53%,#0000),radial-gradient(ellipse 25px 15px at 481px 15px,#fff6,#0000),radial-gradient(ellipse 17px 10px at 515px 10px,#fff4,#0000),radial-gradient(ellipse 15px 9px at 489px 9px,#fff4,#0000),radial-gradient(ellipse 11px 6px at 473px 6px,#fff5,#0000),radial-gradient(ellipse 8.4px 4.9px at 464.6px 4.9px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 519px 5px,#fff4,#0000),radial-gradient(ellipse 13.8px 4.8px at 492.4px 4.8px,rgba(210,197,230,.2),#0000),radial-gradient(ellipse 9.8px 3.4px at 475.7px 3.4px,rgba(210,197,230,.22),#0000),radial-gradient(ellipse 7.8px 2.7px at 466.8px 2.7px,rgba(210,197,230,.23),#0000),radial-gradient(ellipse 25px 16px at 493px 16px,rgba(210,197,230,.18),#0000),radial-gradient(ellipse 17px 11px at 523px 11px,rgba(210,197,230,.18),#0000),radial-gradient(ellipse 37px 15px at 503px 15px,rgba(210,197,230,.36),#0000),radial-gradient(ellipse 36px 8px at 498px 8px,#ede4f3 20%,#0000),radial-gradient(circle 31px at 487px 31px,#ede4f3 79%,#0000),radial-gradient(ellipse 36px 35px at 486px 35px,#ede4f3 81%,#0000),radial-gradient(circle 15px at 506px 15px,#ede4f3 77%,#0000),radial-gradient(circle 17px at 491px 17px,#ede4f3 83%,#0000),radial-gradient(circle 12px at 475px 12px,#ede4f3 76%,#0000),radial-gradient(circle 10px at 466px 10px,#ede4f3 70%,#0000),radial-gradient(circle 12px at 458px 12px,#ede4f3 51%,#0000),radial-gradient(circle 21px at 519px 21px,#ede4f3 68%,#0000),radial-gradient(ellipse 25px 23px at 519px 23px,#ede4f3 71%,#0000),radial-gradient(circle 8px at 532px 8px,#ede4f3 57%,#0000),radial-gradient(circle 11px at 520px 11px,#ede4f3 72%,#0000),radial-gradient(circle 5px at 538.9px 5px,#ede4f3 20%,#0000),radial-gradient(circle 7px at 538px 7px,#ede4f3 20%,#0000),radial-gradient(circle 8px at 531px 8px,#ede4f3 64%,#0000),radial-gradient(ellipse 25px 15px at 423px 15px,#fff5,#0000),radial-gradient(ellipse 14px 8px at 392px 8px,#fff3,#0000),radial-gradient(ellipse 17px 10px at 450px 10px,#fff3,#0000),radial-gradient(ellipse 12px 7px at 422px 7px,#fff4,#0000),radial-gradient(ellipse 12px 7px at 440px 7px,#fff4,#0000),radial-gradient(ellipse 6.5px 3.8px at 405.8px 3.8px,#fff3,#0000),radial-gradient(ellipse 5.2px 3px at 397.1px 3px,#fff2,#0000),radial-gradient(ellipse 5.7px 3.3px at 469.1px 3.3px,#fff3,#0000),radial-gradient(ellipse 11.3px 3.9px at 425.3px 3.9px,rgba(207,197,231,.15),#0000),radial-gradient(ellipse 11.3px 3.9px at 443px 3.9px,rgba(207,197,231,.12),#0000),radial-gradient(ellipse 24px 16px at 434px 16px,rgba(207,197,231,.18),#0000),radial-gradient(ellipse 13px 9px at 398px 9px,rgba(207,197,231,.18),#0000),radial-gradient(ellipse 16px 11px at 458px 11px,rgba(207,197,231,.18),#0000),radial-gradient(ellipse 51px 16px at 426px 16px,rgba(207,197,231,.36),#0000),radial-gradient(ellipse 50px 10px at 421px 10px,#eae5f6 20%,#0000),radial-gradient(circle 30px at 429px 30px,#eae5f6 74%,#0000),radial-gradient(ellipse 34px 31px at 428px 31px,#eae5f6 75%,#0000),radial-gradient(circle 9px at 451px 9px,#eae5f6 42%,#0000),radial-gradient(circle 14px at 442px 14px,#eae5f6 75%,#0000),radial-gradient(circle 14px at 424px 14px,#eae5f6 75%,#0000),radial-gradient(circle 9px at 407px 9px,#eae5f6 49%,#0000),radial-gradient(circle 11px at 447px 11px,#eae5f6 67%,#0000),radial-gradient(circle 8px at 407px 8px,#eae5f6 53%,#0000),radial-gradient(circle 17px at 395px 17px,#eae5f6 53%,#0000),radial-gradient(ellipse 20px 18px at 396px 18px,#eae5f6 56%,#0000),radial-gradient(circle 6px at 398px 6px,#eae5f6 41%,#0000),radial-gradient(circle 4.8px at 383px 4.8px,#eae5f6 26%,#0000),radial-gradient(circle 6px at 380px 6px,#eae5f6 20%,#0000),radial-gradient(circle 20px at 454px 20px,#eae5f6 62%,#0000),radial-gradient(ellipse 23px 21px at 454px 21px,#eae5f6 62%,#0000),radial-gradient(circle 4.5px at 473.7px 4.5px,#eae5f6 20%,#0000),radial-gradient(circle 4.5px at 473.8px 4.5px,#eae5f6 20%,#0000),radial-gradient(circle 7px at 470px 7px,#eae5f6 47%,#0000),radial-gradient(ellipse 13px 7px at 380px 7px,#eae5f6 20%,#0000),radial-gradient(ellipse 7px 3.7px at 484.3px 3.7px,rgba(234,229,246,.71),rgba(234,229,246,.57) 35%,rgba(234,229,246,.21) 70%,#0000),radial-gradient(ellipse 10px 5px at 483px 5px,rgba(234,229,246,.86),rgba(234,229,246,.69) 35%,rgba(234,229,246,.26) 70%,#0000),radial-gradient(ellipse 6.9px 4.9px at 478.1px 4.9px,rgba(234,229,246,.88),rgba(234,229,246,.71) 35%,rgba(234,229,246,.27) 70%,#0000),radial-gradient(ellipse 11px 6px at 473px 6px,rgba(234,229,246,.77),rgba(234,229,246,.62) 35%,rgba(234,229,246,.23) 70%,#0000),radial-gradient(ellipse 21.3px 3.6px at 470.1px 3.6px,rgba(234,229,246,.47),rgba(234,229,246,.37) 35%,rgba(234,229,246,.14) 70%,#0000),radial-gradient(ellipse 29px 6px at 309px 6px,#fff3,#0000),radial-gradient(ellipse 25px 4.4px at 370.8px 4.4px,#fff3,#0000),radial-gradient(ellipse 26px 9px at 439px 9px,#fff4,#0000),radial-gradient(ellipse 27px 6px at 511px 6px,#fff3,#0000),radial-gradient(ellipse 7.7px 4.5px at 305.4px 4.5px,#fff4,#0000),radial-gradient(ellipse 6.6px 3.8px at 357.5px 3.8px,#fff2,#0000),radial-gradient(ellipse 10px 6px at 450px 6px,#fff3,#0000),radial-gradient(ellipse 11px 6px at 436px 6px,#fff3,#0000),radial-gradient(ellipse 11px 7px at 422px 7px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 519px 6px,#fff3,#0000),radial-gradient(ellipse 9px 5px at 493px 5px,#fff3,#0000),radial-gradient(ellipse 6.8px 4px at 543.6px 4px,#fff2,#0000),radial-gradient(ellipse 9.1px 3.2px at 452.5px 3.2px,rgba(205,194,229,.1),#0000),radial-gradient(ellipse 29px 6px at 322px 6px,rgba(205,194,229,.18),#0000),radial-gradient(ellipse 24.4px 4.6px at 382.4px 4.6px,rgba(205,194,229,.18),#0000),radial-gradient(ellipse 26px 10px at 451px 10px,rgba(205,194,229,.18),#0000),radial-gradient(ellipse 26px 7px at 523px 7px,rgba(205,194,229,.18),#0000),radial-gradient(ellipse 125px 8px at 425px 8px,rgba(205,194,229,.36),#0000),radial-gradient(ellipse 123px 5px at 415px 5px,#ece7f6 20%,#0000),radial-gradient(ellipse 36px 11px at 316px 11px,#ece7f6 49%,#0000),radial-gradient(circle 9px at 344px 9px,#ece7f6 70%,#0000),radial-gradient(circle 9px at 307px 9px,#ece7f6 71%,#0000),radial-gradient(circle 9px at 288px 9px,#ece7f6 71%,#0000),radial-gradient(ellipse 31px 9px at 377px 9px,#ece7f6 35%,#0000),radial-gradient(circle 4.6px at 403.8px 4.6px,#ece7f6 44%,#0000),radial-gradient(circle 8px at 359px 8px,#ece7f6 66%,#0000),radial-gradient(ellipse 32px 18px at 445px 18px,#ece7f6 69%,#0000),radial-gradient(circle 13px at 468px 13px,#ece7f6 81%,#0000),radial-gradient(circle 11px at 452px 11px,#ece7f6 77%,#0000),radial-gradient(circle 13px at 438px 13px,#ece7f6 80%,#0000),radial-gradient(circle 13px at 424px 13px,#ece7f6 81%,#0000),radial-gradient(ellipse 33px 13px at 517px 13px,#ece7f6 55%,#0000),radial-gradient(circle 8px at 545px 8px,#ece7f6 67%,#0000),radial-gradient(circle 11px at 521px 11px,#ece7f6 77%,#0000),radial-gradient(circle 10px at 495px 10px,#ece7f6 75%,#0000),radial-gradient(ellipse 19px 12px at 318px 12px,#fff7,#0000),radial-gradient(ellipse 14px 8px at 347px 8px,#fff4,#0000),radial-gradient(ellipse 11px 7px at 289px 7px,#fff4,#0000),radial-gradient(ellipse 7.5px 4.4px at 317.5px 4.4px,#fff7,#0000),radial-gradient(ellipse 7.6px 4.4px at 327.7px 4.4px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 310px 5px,#fff7,#0000),radial-gradient(ellipse 7px 4.1px at 346.8px 4.1px,#fff4,#0000),radial-gradient(ellipse 7px 2.4px at 319.5px 2.4px,rgba(208,196,230,.2),#0000),radial-gradient(ellipse 7px 2.5px at 329.7px 2.5px,rgba(208,196,230,.22),#0000),radial-gradient(ellipse 8.6px 3px at 312.3px 3px,rgba(208,196,230,.26),#0000),radial-gradient(ellipse 19px 12px at 327px 12px,rgba(208,196,230,.18),#0000),radial-gradient(ellipse 14px 9px at 353px 9px,rgba(208,196,230,.18),#0000),radial-gradient(ellipse 39px 16px at 327px 16px,rgba(208,196,230,.36),#0000),radial-gradient(ellipse 39px 10px at 323px 10px,#eee6f4 20%,#0000),radial-gradient(circle 23px at 323px 23px,#eee6f4 73%,#0000),radial-gradient(ellipse 27px 24px at 323px 24px,#eee6f4 74%,#0000),radial-gradient(circle 11px at 337px 11px,#eee6f4 65%,#0000),radial-gradient(circle 9px at 329px 9px,#eee6f4 67%,#0000),radial-gradient(circle 9px at 319px 9px,#eee6f4 67%,#0000),radial-gradient(circle 11px at 312px 11px,#eee6f4 73%,#0000),radial-gradient(circle 9px at 309px 9px,#eee6f4 68%,#0000),radial-gradient(circle 17px at 350px 17px,#eee6f4 63%,#0000),radial-gradient(circle 20px at 351px 20px,#eee6f4 68%,#0000),radial-gradient(circle 8px at 348px 8px,#eee6f4 64%,#0000),radial-gradient(circle 6px at 366px 6px,#eee6f4 20%,#0000),radial-gradient(circle 4.4px at 366.8px 4.4px,#eee6f4 20%,#0000),radial-gradient(circle 7px at 362px 7px,#eee6f4 60%,#0000),radial-gradient(circle 14px at 292px 14px,#eee6f4 54%,#0000),radial-gradient(circle 16px at 293px 16px,#eee6f4 60%,#0000),radial-gradient(circle 4.6px at 284.4px 4.6px,#eee6f4 38%,#0000),radial-gradient(circle 4.4px at 280.7px 4.4px,#eee6f4 20%,#0000),radial-gradient(circle 4.7px at 281.3px 4.7px,#eee6f4 20%,#0000),radial-gradient(ellipse 18px 11px at 366px 11px,#fff5,#0000),radial-gradient(ellipse 14px 8px at 345px 8px,#fff4,#0000),radial-gradient(ellipse 14px 6px at 394px 6px,#fff3,#0000),radial-gradient(ellipse 8.2px 4.8px at 371.2px 4.8px,#fff4,#0000),radial-gradient(ellipse 7.8px 4.5px at 356.2px 4.5px,#fff3,#0000),radial-gradient(ellipse 9px 5px at 383px 5px,#fff4,#0000),radial-gradient(ellipse 7.8px 4.5px at 347px 4.5px,#fff5,#0000),radial-gradient(ellipse 5.4px 3.1px at 337.7px 3.1px,#fff3,#0000),radial-gradient(ellipse 5.6px 3.3px at 408.4px 3.3px,#fff3,#0000),radial-gradient(ellipse 7.6px 2.7px at 373.3px 2.7px,rgba(207,195,229,.18),#0000),radial-gradient(ellipse 7.2px 2.5px at 358.2px 2.5px,rgba(207,195,229,.23),#0000),radial-gradient(ellipse 8.3px 2.9px at 385.5px 2.9px,rgba(207,195,229,.18),#0000),radial-gradient(ellipse 18px 12px at 375px 12px,rgba(207,195,229,.18),#0000),radial-gradient(ellipse 13px 9px at 351px 9px,rgba(207,195,229,.18),#0000),radial-gradient(ellipse 41px 13px at 374px 13px,rgba(207,195,229,.36),#0000),radial-gradient(ellipse 40px 6px at 370px 6px,#ede5f4 20%,#0000),radial-gradient(circle 22px at 371px 22px,#ede5f4 71%,#0000),radial-gradient(ellipse 28px 27px at 370px 27px,#ede5f4 76%,#0000),radial-gradient(circle 10px at 385px 10px,#ede5f4 69%,#0000),radial-gradient(circle 10px at 373px 10px,#ede5f4 69%,#0000),radial-gradient(circle 9px at 358px 9px,#ede5f4 67%,#0000),radial-gradient(circle 6px at 393px 6px,#ede5f4 20%,#0000),radial-gradient(circle 7px at 390px 7px,#ede5f4 56%,#0000),radial-gradient(circle 17px at 348px 17px,#ede5f4 61%,#0000),radial-gradient(ellipse 20px 18px at 349px 18px,#ede5f4 64%,#0000),radial-gradient(circle 9px at 348px 9px,#ede5f4 67%,#0000),radial-gradient(circle 6px at 339px 6px,#ede5f4 53%,#0000),radial-gradient(circle 6px at 334px 6px,#ede5f4 20%,#0000),radial-gradient(ellipse 17px 11px at 398px 11px,#ede5f4 43%,#0000),radial-gradient(circle 7px at 409px 7px,#ede5f4 55%,#0000),radial-gradient(circle 9px at 334px 9px,#ede5f4 24%,#0000),radial-gradient(ellipse 10px 9px at 334px 9px,#ede5f4 29%,#0000),radial-gradient(circle 3.4px at 328.3px 3.4px,#ede5f4 20%,#0000),radial-gradient(circle 2.3px at 325.5px 2.3px,#ede5f4 20%,#0000),radial-gradient(circle 3.1px at 326.3px 3.1px,#ede5f4 20%,#0000),radial-gradient(ellipse 20px 12px at 407px 12px,#fff6,#0000),radial-gradient(ellipse 17px 10px at 382px 10px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 410px 6px,#fff5,#0000),radial-gradient(ellipse 8.5px 4.9px at 397.4px 4.9px,#fff5,#0000),radial-gradient(ellipse 7.6px 4.4px at 421.2px 4.4px,#fff6,#0000),radial-gradient(ellipse 10px 6px at 388px 6px,#fff7,#0000),radial-gradient(ellipse 9px 5px at 374px 5px,#fff4,#0000),radial-gradient(ellipse 8.9px 3.1px at 412.7px 3.1px,rgba(210,197,230,.26),#0000),radial-gradient(ellipse 7.9px 2.8px at 399.6px 2.8px,rgba(210,197,230,.21),#0000),radial-gradient(ellipse 7.1px 2.5px at 423.1px 2.5px,rgba(210,197,230,.22),#0000),radial-gradient(ellipse 19px 12px at 416px 12px,rgba(210,197,230,.18),#0000),radial-gradient(ellipse 16px 10px at 389px 10px,rgba(210,197,230,.18),#0000),radial-gradient(ellipse 33px 17px at 405px 17px,rgba(210,197,230,.36),#0000),radial-gradient(ellipse 32px 8px at 401px 8px,#efe6f4 20%,#0000),radial-gradient(circle 24px at 412px 24px,#efe6f4 73%,#0000),radial-gradient(circle 29px at 410px 29px,#efe6f4 78%,#0000),radial-gradient(circle 10px at 428px 10px,#efe6f4 52%,#0000),radial-gradient(circle 9px at 423px 9px,#efe6f4 67%,#0000),radial-gradient(circle 11px at 412px 11px,#efe6f4 74%,#0000),radial-gradient(circle 10px at 399px 10px,#efe6f4 71%,#0000),radial-gradient(circle 8px at 432px 8px,#efe6f4 20%,#0000),radial-gradient(circle 8px at 433px 8px,#efe6f4 27%,#0000),radial-gradient(circle 11px at 426px 11px,#efe6f4 74%,#0000),radial-gradient(circle 20px at 386px 20px,#efe6f4 68%,#0000),radial-gradient(ellipse 22px 21px at 386px 21px,#efe6f4 70%,#0000),radial-gradient(circle 11px at 390px 11px,#efe6f4 74%,#0000),radial-gradient(circle 10px at 375px 10px,#efe6f4 72%,#0000),radial-gradient(circle 5px at 368px 5px,#efe6f4 20%,#0000),radial-gradient(ellipse 24.3px 4.3px at 371.8px 4.3px,rgba(239,230,244,.6),rgba(239,230,244,.48) 35%,rgba(239,230,244,.18) 70%,#0000),radial-gradient(ellipse 14px 8px at 355px 8px,#fff6,#0000),radial-gradient(ellipse 12px 7px at 376px 7px,#fff5,#0000),radial-gradient(ellipse 9px 5px at 340px 5px,#fff4,#0000),radial-gradient(ellipse 6.4px 3.7px at 362.9px 3.7px,#fff5,#0000),radial-gradient(ellipse 5.9px 2.1px at 364.6px 2.1px,rgba(212,199,230,.26),#0000),radial-gradient(ellipse 27px 14px at 365px 14px,rgba(212,199,230,.36),#0000),radial-gradient(ellipse 26px 8px at 362px 8px,#efe5f4 20%,#0000),radial-gradient(circle 17px at 358px 17px,#efe5f4 74%,#0000),radial-gradient(ellipse 19px 17px at 358px 17px,#efe5f4 75%,#0000),radial-gradient(ellipse 20px 18px at 359px 18px,#efe5f4 76%,#0000),radial-gradient(circle 6px at 370px 6px,#efe5f4 52%,#0000),radial-gradient(circle 7px at 364px 7px,#efe5f4 73%,#0000),radial-gradient(circle 7px at 351px 7px,#efe5f4 69%,#0000),radial-gradient(circle 4.5px at 372.3px 4.5px,#efe5f4 24%,#0000),radial-gradient(circle 5px at 347px 5px,#efe5f4 63%,#0000),radial-gradient(circle 4.3px at 343px 4.3px,#efe5f4 22%,#0000),radial-gradient(circle 14px at 379px 14px,#efe5f4 69%,#0000),radial-gradient(ellipse 15px 14px at 380px 14px,#efe5f4 69%,#0000),radial-gradient(circle 7px at 387px 7px,#efe5f4 60%,#0000),radial-gradient(circle 3.3px at 392.4px 3.3px,#efe5f4 20%,#0000),radial-gradient(circle 4.3px at 392px 4.3px,#efe5f4 20%,#0000),radial-gradient(circle 4.8px at 388.5px 4.8px,#efe5f4 59%,#0000),radial-gradient(circle 11px at 342px 11px,#efe5f4 59%,#0000),radial-gradient(ellipse 12px 11px at 342px 11px,#efe5f4 60%,#0000),radial-gradient(circle 3.6px at 335.9px 3.6px,#efe5f4 44%,#0000),radial-gradient(circle 3.2px at 333.1px 3.2px,#efe5f4 20%,#0000),radial-gradient(circle 2.5px at 332.8px 2.5px,#efe5f4 20%,#0000),radial-gradient(ellipse 11.6px 3.6px at 393.2px 3.6px,rgba(239,229,244,.59),rgba(239,229,244,.47) 35%,rgba(239,229,244,.18) 70%,#0000),radial-gradient(ellipse 15px 9px at 368px 9px,#fff5,#0000),radial-gradient(ellipse 16px 8px at 400px 8px,#fff4,#0000),radial-gradient(ellipse 17px 10px at 426px 10px,#fff5,#0000),radial-gradient(ellipse 22.1px 4.3px at 460.9px 4.3px,#fff3,#0000),radial-gradient(ellipse 4.6px 2.7px at 359px 2.7px,#fff5,#0000),radial-gradient(ellipse 8.3px 4.8px at 398.4px 4.8px,#fff3,#0000),radial-gradient(ellipse 5.6px 3.2px at 425.4px 3.2px,#fff4,#0000),radial-gradient(ellipse 5.7px 3.3px at 437.4px 3.3px,#fff5,#0000),radial-gradient(ellipse 5.9px 3.4px at 416.7px 3.4px,#fff5,#0000),radial-gradient(ellipse 6.4px 3.7px at 487.2px 3.7px,#fff2,#0000),radial-gradient(ellipse 5.2px 1.8px at 426.8px 1.8px,rgba(209,197,230,.15),#0000),radial-gradient(ellipse 5.3px 1.9px at 438.8px 1.9px,rgba(209,197,230,.12),#0000),radial-gradient(ellipse 15px 10px at 376px 10px,rgba(209,197,230,.18),#0000),radial-gradient(ellipse 15px 8px at 407px 8px,rgba(209,197,230,.18),#0000),radial-gradient(ellipse 16px 11px at 434px 11px,rgba(209,197,230,.18),#0000),radial-gradient(ellipse 61px 10px at 429px 10px,rgba(209,197,230,.36),#0000),radial-gradient(ellipse 60px 5px at 423px 5px,#efe6f4 20%,#0000),radial-gradient(circle 19px at 372px 19px,#efe6f4 68%,#0000),radial-gradient(ellipse 22px 21px at 372px 21px,#efe6f4 72%,#0000),radial-gradient(circle 6px at 390px 6px,#efe6f4 20%,#0000),radial-gradient(circle 5px at 360px 5px,#efe6f4 49%,#0000),radial-gradient(circle 5px at 355px 5px,#efe6f4 20%,#0000),radial-gradient(circle 5px at 354.3px 5px,#efe6f4 20%,#0000),radial-gradient(ellipse 19px 15px at 404px 15px,#efe6f4 61%,#0000),radial-gradient(circle 10px at 400px 10px,#efe6f4 72%,#0000),radial-gradient(circle 20px at 430px 20px,#efe6f4 70%,#0000),radial-gradient(ellipse 23px 22px at 430px 22px,#efe6f4 73%,#0000),radial-gradient(circle 7px at 438px 7px,#efe6f4 59%,#0000),radial-gradient(circle 6px at 426px 6px,#efe6f4 58%,#0000),radial-gradient(circle 7px at 416px 7px,#efe6f4 50%,#0000),radial-gradient(circle 7px at 447px 7px,#efe6f4 32%,#0000),radial-gradient(circle 7px at 418px 7px,#efe6f4 60%,#0000),radial-gradient(ellipse 27px 9px at 466px 9px,#efe6f4 31%,#0000),radial-gradient(circle 7px at 488px 7px,#efe6f4 63%,#0000),radial-gradient(ellipse 14px 9px at 468px 9px,#fff6,#0000),radial-gradient(ellipse 11px 7px at 488px 7px,#fff5,#0000),radial-gradient(ellipse 8px 5px at 449px 5px,#fff4,#0000),radial-gradient(ellipse 8px 4.7px at 474.7px 4.7px,#fff6,#0000),radial-gradient(ellipse 7.8px 4.5px at 462.5px 4.5px,#fff6,#0000),radial-gradient(ellipse 5.1px 3px at 482.7px 3px,#fff7,#0000),radial-gradient(ellipse 6px 3.5px at 487.8px 3.5px,#fff4,#0000),radial-gradient(ellipse 7.5px 2.6px at 476.7px 2.6px,rgba(211,201,232,.25),#0000),radial-gradient(ellipse 7.3px 2.5px at 464.5px 2.5px,rgba(211,201,232,.23),#0000),radial-gradient(ellipse 4.8px 1.7px at 484px 1.7px,rgba(211,201,232,.21),#0000),radial-gradient(ellipse 14px 9px at 474px 9px,rgba(211,201,232,.18),#0000),radial-gradient(ellipse 11px 7px at 493px 7px,rgba(211,201,232,.18),#0000),radial-gradient(ellipse 30px 12px at 478px 12px,rgba(211,201,232,.36),#0000),radial-gradient(ellipse 29px 6px at 475px 6px,#ede7f6 20%,#0000),radial-gradient(circle 18px at 471px 18px,#ede7f6 72%,#0000),radial-gradient(ellipse 20px 19px at 471px 19px,#ede7f6 74%,#0000),radial-gradient(circle 6px at 484px 6px,#ede7f6 48%,#0000),radial-gradient(circle 9px at 476px 9px,#ede7f6 76%,#0000),radial-gradient(circle 9px at 464px 9px,#ede7f6 75%,#0000),radial-gradient(circle 6px at 460px 6px,#ede7f6 61%,#0000),radial-gradient(circle 6px at 456px 6px,#ede7f6 26%,#0000),radial-gradient(circle 13px at 491px 13px,#ede7f6 63%,#0000),radial-gradient(circle 15px at 490px 15px,#ede7f6 67%,#0000),radial-gradient(circle 7px at 489px 7px,#ede7f6 68%,#0000),radial-gradient(circle 3.5px at 503.1px 3.5px,#ede7f6 20%,#0000),radial-gradient(circle 4.5px at 499.5px 4.5px,#ede7f6 50%,#0000),radial-gradient(circle 10px at 451px 10px,#ede7f6 51%,#0000),radial-gradient(ellipse 12px 11px at 451px 11px,#ede7f6 53%,#0000),radial-gradient(circle 4.3px at 444.9px 4.3px,#ede7f6 48%,#0000),radial-gradient(circle 3.4px at 441.6px 3.4px,#ede7f6 20%,#0000),radial-gradient(circle 6px at 502px 6px,#ede7f6 24%,#0000),radial-gradient(ellipse 8px 7px at 502px 7px,#ede7f6 30%,#0000),radial-gradient(circle 1.6px at 508.9px 1.6px,#ede7f6 20%,#0000),radial-gradient(circle 1.7px at 508.7px 1.7px,#ede7f6 20%,#0000),radial-gradient(circle 2.4px at 507.2px 2.4px,#ede7f6 20%,#0000),radial-gradient(ellipse 12.7px 2.8px at 436.4px 2.8px,rgba(237,231,246,.49),rgba(237,231,246,.39) 35%,rgba(237,231,246,.15) 70%,#0000),radial-gradient(ellipse 11px 6px at 310px 6px,#fff6,#0000),radial-gradient(ellipse 8px 5px at 325px 5px,#fff5,#0000),radial-gradient(ellipse 6.5px 3.9px at 296.1px 3.9px,#fff4,#0000),radial-gradient(ellipse 6.3px 3.7px at 314.3px 3.7px,#fff5,#0000),radial-gradient(ellipse 5.9px 2px at 315.9px 2px,rgba(208,197,231,.24),#0000),radial-gradient(ellipse 21px 7px at 316px 7px,rgba(208,197,231,.36),#0000),radial-gradient(ellipse 21px 4.3px at 313.5px 4.3px,#eae4f5 20%,#0000),radial-gradient(circle 13px at 313px 13px,#eae4f5 58%,#0000),radial-gradient(circle 15px at 313px 15px,#eae4f5 63%,#0000),radial-gradient(circle 7px at 315px 7px,#eae4f5 66%,#0000),radial-gradient(circle 3.9px at 321.9px 3.9px,#eae4f5 37%,#0000),radial-gradient(circle 5px at 305px 5px,#eae4f5 53%,#0000),radial-gradient(circle 10px at 327px 10px,#eae4f5 48%,#0000),radial-gradient(circle 13px at 326px 13px,#eae4f5 57%,#0000),radial-gradient(circle 4.5px at 328.9px 4.5px,#eae4f5 46%,#0000),radial-gradient(circle 2.5px at 336.9px 2.5px,#eae4f5 20%,#0000),radial-gradient(circle 3.7px at 336.3px 3.7px,#eae4f5 20%,#0000),radial-gradient(circle 4.2px at 333.2px 4.2px,#eae4f5 42%,#0000),radial-gradient(circle 8px at 298px 8px,#eae4f5 31%,#0000),radial-gradient(circle 9px at 298px 9px,#eae4f5 42%,#0000),radial-gradient(circle 3.1px at 292.8px 3.1px,#eae4f5 22%,#0000),radial-gradient(circle 2.4px at 290.4px 2.4px,#eae4f5 20%,#0000),radial-gradient(ellipse 18px 7px at 369px 7px,#fff2,#0000),radial-gradient(ellipse 12.5px 4.9px at 346.8px 4.9px,#fff2,#0000),radial-gradient(ellipse 17px 8px at 377px 8px,rgba(208,196,230,.18),#0000),radial-gradient(ellipse 26px 10px at 368px 10px,rgba(208,196,230,.36),#0000),radial-gradient(ellipse 25.2px 4.9px at 364.5px 4.9px,#ebe3f4 20%,#0000),radial-gradient(ellipse 21px 15px at 373px 15px,#ebe3f4 20%,#0000),radial-gradient(ellipse 15px 10px at 350px 10px,#ebe3f4 20%,#0000),linear-gradient(0deg,rgba(241,220,236,0) 0,rgba(241,220,236,.4) 60%),radial-gradient(ellipse 156.5px 8.3px at 422.2px 8.8px,rgba(242,222,236,.356),rgba(242,222,236,.285) 35%,rgba(242,222,236,.107) 70%,rgba(242,222,236,0)),radial-gradient(ellipse 123.4px 10.7px at 422.5px 11.2px,rgba(242,222,236,.413),rgba(242,222,236,.33) 35%,rgba(242,222,236,.124) 70%,rgba(242,222,236,0)),radial-gradient(ellipse 91.6px 8.1px at 417.8px 8.6px,rgba(242,222,236,.414),rgba(242,222,236,.331) 35%,rgba(242,222,236,.124) 70%,rgba(242,222,236,0)),radial-gradient(ellipse 77.7px 13px at 422.7px 13.5px,rgba(242,222,236,.384),rgba(242,222,236,.307) 35%,rgba(242,222,236,.115) 70%,rgba(242,222,236,0)),radial-gradient(ellipse 10px 6px at 350px 6px,#fff4,#0000),radial-gradient(ellipse 8.5px 3.7px at 368.4px 3.7px,#fff3,#0000),radial-gradient(ellipse 6.9px 4.2px at 385.4px 4.2px,#fff3,#0000),radial-gradient(ellipse 3.7px 1.3px at 344.8px 1.3px,rgba(213,182,212,.11),#0000),radial-gradient(ellipse 25px 6px at 371px 6px,rgba(213,182,212,.34),#0000),radial-gradient(ellipse 24.2px 4px at 367.9px 4px,#f3dae6 20%,#0000),radial-gradient(circle 12px at 352px 12px,#f3dae6 34%,#0000),radial-gradient(ellipse 15px 14px at 352px 14px,#f3dae6 43%,#0000),radial-gradient(circle 3.7px at 360.6px 3.7px,#f3dae6 20%,#0000),radial-gradient(circle 4.6px at 344.5px 4.6px,#f3dae6 23%,#0000),radial-gradient(circle 3.5px at 340.6px 3.5px,#f3dae6 20%,#0000),radial-gradient(ellipse 10px 7px at 370px 7px,#f3dae6 20%,#0000),radial-gradient(circle 8px at 387px 8px,#f3dae6 20%,#0000),radial-gradient(ellipse 10px 9px at 387px 9px,#f3dae6 20%,#0000),radial-gradient(circle 2.5px at 395px 2.5px,#f3dae6 20%,#0000),radial-gradient(circle 2.2px at 393.3px 2.2px,#f3dae6 20%,#0000),radial-gradient(circle 2.6px at 381.8px 2.6px,#f3dae6 20%,#0000),radial-gradient(ellipse 7.6px 3.5px at 355.6px 3.5px,#fff4,#0000),radial-gradient(ellipse 8.6px 3.5px at 358.7px 3.5px,rgba(211,181,213,.34),#0000),radial-gradient(ellipse 8.4px 4px at 357.4px 4px,#f1d9e7 20%,#0000),radial-gradient(ellipse 9px 7px at 357px 7px,#f1d9e7 20%,#0000),radial-gradient(ellipse 9.2px 3.4px at 443.5px 3.4px,#fff3,#0000),radial-gradient(ellipse 11px 7px at 459px 7px,#fff4,#0000),radial-gradient(ellipse 3.6px 1.3px at 452.2px 1.3px,rgba(206,175,210,.1),#0000),radial-gradient(ellipse 32px 6px at 472px 6px,rgba(206,175,210,.34),#0000),radial-gradient(ellipse 31.2px 4px at 469px 4px,#efd8e7 20%,#0000),radial-gradient(ellipse 11px 7px at 446px 7px,#efd8e7 20%,#0000),radial-gradient(circle 13px at 462px 13px,#efd8e7 34%,#0000),radial-gradient(ellipse 16px 15px at 462px 15px,#efd8e7 43%,#0000),radial-gradient(circle 4px at 474px 4px,#efd8e7 20%,#0000),radial-gradient(circle 5px at 471px 5px,#efd8e7 26%,#0000),radial-gradient(circle 4.5px at 452px 4.5px,#efd8e7 20%,#0000),radial-gradient(ellipse 10px 5px at 474px 5px,#efd8e7 20%,#0000),radial-gradient(ellipse 11px 5px at 492px 5px,#efd8e7 20%,#0000),radial-gradient(ellipse 21px 13px at 415px 13px,#fff5,#0000),radial-gradient(ellipse 12px 7px at 440px 7px,#fff4,#0000),radial-gradient(ellipse 11px 7px at 425px 7px,#fff4,#0000),radial-gradient(ellipse 10.5px 3.7px at 427.7px 3.7px,rgba(209,179,213,.2),#0000),radial-gradient(ellipse 9.7px 3.4px at 412.1px 3.4px,rgba(209,179,213,.2),#0000),radial-gradient(ellipse 20px 13px at 425px 13px,rgba(209,179,213,.17),#0000),radial-gradient(ellipse 55px 20px at 432px 20px,rgba(209,179,213,.34),#0000),radial-gradient(ellipse 54px 12px at 426px 12px,#ecd5e8 20%,#0000),radial-gradient(circle 25px at 420px 25px,#ecd5e8 68%,#0000),radial-gradient(circle 28px at 420px 28px,#ecd5e8 71%,#0000),radial-gradient(circle 29px at 421px 29px,#ecd5e8 72%,#0000),radial-gradient(circle 12px at 437px 12px,#ecd5e8 46%,#0000),radial-gradient(circle 13px at 427px 13px,#ecd5e8 72%,#0000),radial-gradient(circle 12px at 411px 12px,#ecd5e8 70%,#0000),radial-gradient(circle 10px at 404px 10px,#ecd5e8 64%,#0000),radial-gradient(circle 15px at 443px 15px,#ecd5e8 45%,#0000),radial-gradient(ellipse 16px 15px at 443px 15px,#ecd5e8 48%,#0000),radial-gradient(circle 17px at 443px 17px,#ecd5e8 53%,#0000),radial-gradient(ellipse 22px 13px at 391px 13px,#ecd5e8 37%,#0000),radial-gradient(ellipse 18px 14px at 466px 14px,#ecd5e8 44%,#0000),radial-gradient(ellipse 13px 8px at 452px 8px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 472px 5px,#fff5,#0000),radial-gradient(ellipse 7px 4.1px at 453.7px 4.1px,#fff7,#0000),radial-gradient(ellipse 6.5px 2.3px at 455.5px 2.3px,rgba(210,179,211,.21),#0000),radial-gradient(ellipse 30px 9px at 457px 9px,rgba(210,179,211,.34),#0000),radial-gradient(ellipse 29.2px 4.3px at 453.6px 4.3px,#f1d9e6 20%,#0000),radial-gradient(circle 16px at 455px 16px,#f1d9e6 40%,#0000),radial-gradient(ellipse 19px 18px at 455px 18px,#f1d9e6 44%,#0000),radial-gradient(circle 8px at 455px 8px,#f1d9e6 45%,#0000),radial-gradient(circle 4.7px at 467.6px 4.7px,#f1d9e6 20%,#0000),radial-gradient(circle 6px at 445px 6px,#f1d9e6 21%,#0000),radial-gradient(circle 11px at 474px 11px,#f1d9e6 20%,#0000),radial-gradient(ellipse 13px 11px at 474px 11px,#f1d9e6 20%,#0000),radial-gradient(circle 3.6px at 483.9px 3.6px,#f1d9e6 20%,#0000),radial-gradient(ellipse 11px 7px at 434px 7px,#f1d9e6 20%,#0000),radial-gradient(ellipse 22px 13px at 426px 13px,#fff5,#0000),radial-gradient(ellipse 17px 10px at 402px 10px,#fff4,#0000),radial-gradient(ellipse 12px 7px at 437px 7px,#fff5,#0000),radial-gradient(ellipse 7.7px 4.5px at 404.4px 4.5px,#fff3,#0000),radial-gradient(ellipse 11.4px 4px at 440px 4px,rgba(206,176,210,.18),#0000),radial-gradient(ellipse 9px 3.2px at 419.8px 3.2px,rgba(206,176,210,.16),#0000),radial-gradient(ellipse 21px 14px at 436px 14px,rgba(206,176,210,.17),#0000),radial-gradient(ellipse 34px 15px at 424px 15px,rgba(206,176,210,.34),#0000),radial-gradient(ellipse 34px 10px at 420px 10px,#efd8e7 20%,#0000),radial-gradient(circle 27px at 431px 27px,#efd8e7 69%,#0000),radial-gradient(ellipse 31px 28px at 433px 28px,#efd8e7 71%,#0000),radial-gradient(circle 14px at 439px 14px,#efd8e7 74%,#0000),radial-gradient(circle 11px at 419px 11px,#efd8e7 67%,#0000),radial-gradient(circle 7px at 458px 7px,#efd8e7 20%,#0000),radial-gradient(circle 9px at 450px 9px,#efd8e7 56%,#0000),radial-gradient(circle 21px at 406px 21px,#efd8e7 61%,#0000),radial-gradient(ellipse 24px 23px at 405px 23px,#efd8e7 65%,#0000),radial-gradient(circle 9px at 406px 9px,#efd8e7 58%,#0000),radial-gradient(circle 8px at 391px 8px,#efd8e7 54%,#0000),radial-gradient(circle 9px at 390px 9px,#efd8e7 20%,#0000),radial-gradient(ellipse 10px 9px at 391px 9px,#efd8e7 20%,#0000),radial-gradient(circle 3.3px at 384.6px 3.3px,#efd8e7 20%,#0000),radial-gradient(ellipse 23.8px 4.1px at 468.3px 4.1px,rgba(239,216,231,.6),rgba(239,216,231,.48) 35%,rgba(239,216,231,.18) 70%,#0000),radial-gradient(ellipse 20px 12px at 416px 12px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 423px 6px,#fff5,#0000),radial-gradient(ellipse 9.5px 3.3px at 425.3px 3.3px,rgba(212,182,213,.25),#0000),radial-gradient(ellipse 7.6px 2.7px at 406.7px 2.7px,rgba(212,182,213,.17),#0000),radial-gradient(ellipse 20px 13px at 426px 13px,rgba(212,182,213,.17),#0000),radial-gradient(ellipse 44px 14px at 426px 14px,rgba(212,182,213,.34),#0000),radial-gradient(ellipse 43px 8px at 422px 8px,#f1d9e7 20%,#0000),radial-gradient(circle 25px at 421px 25px,#f1d9e7 68%,#0000),radial-gradient(ellipse 29px 28px at 421px 28px,#f1d9e7 72%,#0000),radial-gradient(circle 11px at 437px 11px,#f1d9e7 56%,#0000),radial-gradient(circle 12px at 425px 12px,#f1d9e7 70%,#0000),radial-gradient(circle 9px at 406px 9px,#f1d9e7 62%,#0000),radial-gradient(circle 9px at 405px 9px,#f1d9e7 61%,#0000),radial-gradient(ellipse 19px 14px at 395px 14px,#f1d9e7 44%,#0000),radial-gradient(circle 6px at 381px 6px,#f1d9e7 44%,#0000),radial-gradient(ellipse 18px 13px at 450px 13px,#f1d9e7 39%,#0000),radial-gradient(circle 8px at 461px 8px,#f1d9e7 47%,#0000),radial-gradient(ellipse 30px 12px at 414px 12px,#fff3,#0000),radial-gradient(ellipse 44px 13px at 414px 13px,rgba(210,180,212,.34),#0000),radial-gradient(ellipse 44px 8px at 408px 8px,#f0d9e7 20%,#0000),radial-gradient(ellipse 37px 24px at 422px 24px,#f0d9e7 20%,#0000),radial-gradient(ellipse 27px 13px at 386px 13px,#f0d9e7 20%,#0000),radial-gradient(ellipse 22.6px 3.4px at 355.4px 3.4px,rgba(240,217,231,.48),rgba(240,217,231,.38) 35%,rgba(240,217,231,.14) 70%,#0000),radial-gradient(ellipse 14px 9px at 383px 9px,#fff6,#0000),radial-gradient(ellipse 9px 6px at 366px 6px,#fff4,#0000),radial-gradient(ellipse 6.4px 3.7px at 387.6px 3.7px,#fff4,#0000),radial-gradient(ellipse 6px 2.1px at 389.3px 2.1px,rgba(209,179,214,.25),#0000),radial-gradient(ellipse 6px 2.1px at 377.8px 2.1px,rgba(209,179,214,.21),#0000),radial-gradient(ellipse 14px 9px at 390px 9px,rgba(209,179,214,.17),#0000),radial-gradient(ellipse 28px 9px at 391px 9px,rgba(209,179,214,.34),#0000),radial-gradient(ellipse 27px 5px at 388px 5px,#ecd5e8 20%,#0000),radial-gradient(circle 17px at 387px 17px,#ecd5e8 46%,#0000),radial-gradient(ellipse 20px 18px at 387px 18px,#ecd5e8 49%,#0000),radial-gradient(circle 7px at 389px 7px,#ecd5e8 44%,#0000),radial-gradient(circle 4.8px at 401.5px 4.8px,#ecd5e8 20%,#0000),radial-gradient(circle 7px at 377px 7px,#ecd5e8 44%,#0000),radial-gradient(circle 11px at 368px 11px,#ecd5e8 20%,#0000),radial-gradient(ellipse 14px 12px at 368px 12px,#ecd5e8 24%,#0000),radial-gradient(circle 3.5px at 359.9px 3.5px,#ecd5e8 20%,#0000),radial-gradient(circle 4.1px at 357.7px 4.1px,#ecd5e8 20%,#0000),radial-gradient(ellipse 11px 6px at 408px 6px,#ecd5e8 20%,#0000),radial-gradient(ellipse 16.7px 4.3px at 340.8px 4.3px,rgba(236,213,232,.43),rgba(236,213,232,.35) 35%,rgba(236,213,232,.13) 70%,#0000),radial-gradient(ellipse 12px 8px at 372px 8px,#fff5,#0000),radial-gradient(ellipse 4px 1.4px at 365.1px 1.4px,rgba(211,182,213,.21),#0000),radial-gradient(ellipse 21px 10px at 387px 10px,rgba(211,182,213,.34),#0000),radial-gradient(ellipse 21px 6px at 384px 6px,#efd8e7 20%,#0000),radial-gradient(circle 15px at 375px 15px,#efd8e7 34%,#0000),radial-gradient(circle 17px at 375px 17px,#efd8e7 39%,#0000),radial-gradient(circle 5px at 365px 5px,#efd8e7 20%,#0000),radial-gradient(circle 3.4px at 360.4px 3.4px,#efd8e7 20%,#0000),radial-gradient(ellipse 13px 10px at 391px 10px,#efd8e7 20%,#0000),radial-gradient(circle 6px at 402px 6px,#efd8e7 20%,#0000),radial-gradient(circle 7px at 402px 7px,#efd8e7 20%,#0000),radial-gradient(circle 2.1px at 407.5px 2.1px,#efd8e7 20%,#0000),radial-gradient(ellipse 16px 10px at 479px 10px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 501px 6px,#fff4,#0000),radial-gradient(ellipse 5.5px 1.9px at 474.5px 1.9px,rgba(212,183,214,.22),#0000),radial-gradient(ellipse 30px 9px at 487px 9px,rgba(212,183,214,.34),#0000),radial-gradient(ellipse 29.5px 4.9px at 483.4px 4.9px,#edd6e7 20%,#0000),radial-gradient(circle 20px at 483px 20px,#edd6e7 66%,#0000),radial-gradient(ellipse 23px 22px at 484px 22px,#edd6e7 69%,#0000),radial-gradient(circle 7px at 474px 7px,#edd6e7 56%,#0000),radial-gradient(circle 6px at 497px 6px,#edd6e7 48%,#0000),radial-gradient(circle 7px at 471px 7px,#edd6e7 55%,#0000),radial-gradient(circle 13px at 504px 13px,#edd6e7 47%,#0000),radial-gradient(ellipse 16px 15px at 504px 15px,#edd6e7 55%,#0000),radial-gradient(circle 6px at 502px 6px,#edd6e7 48%,#0000),radial-gradient(circle 3.9px at 516.1px 3.9px,#edd6e7 20%,#0000),radial-gradient(circle 4px at 514.2px 4px,#edd6e7 24%,#0000),radial-gradient(ellipse 15px 10px at 465px 10px,#edd6e7 29%,#0000),radial-gradient(ellipse 13px 8px at 464px 8px,#fff5,#0000),radial-gradient(ellipse 10px 6px at 485px 6px,#fff4,#0000),radial-gradient(ellipse 6.6px 3.9px at 466.7px 3.9px,#fff4,#0000),radial-gradient(ellipse 6.2px 2.2px at 468.4px 2.2px,rgba(208,179,212,.24),#0000),radial-gradient(ellipse 24px 11px at 481px 11px,rgba(208,179,212,.34),#0000),radial-gradient(ellipse 23px 6px at 477px 6px,#ecd6e7 20%,#0000),radial-gradient(circle 16px at 468px 16px,#ecd6e7 46%,#0000),radial-gradient(circle 19px at 467px 19px,#ecd6e7 53%,#0000),radial-gradient(circle 8px at 468px 8px,#ecd6e7 48%,#0000),radial-gradient(circle 6px at 457px 6px,#ecd6e7 36%,#0000),radial-gradient(circle 12px at 488px 12px,#ecd6e7 26%,#0000),radial-gradient(ellipse 14px 13px at 487px 13px,#ecd6e7 32%,#0000),radial-gradient(circle 3.5px at 498.4px 3.5px,#ecd6e7 20%,#0000),radial-gradient(circle 4.6px at 496.5px 4.6px,#ecd6e7 20%,#0000),radial-gradient(ellipse 9px 5px at 495px 5px,#ecd6e7 20%,#0000),radial-gradient(ellipse 5.1px 3.1px at 379px 3.1px,#fff5,#0000),radial-gradient(ellipse 7.1px 3.7px at 379.7px 3.7px,rgba(210,180,214,.34),#0000),radial-gradient(ellipse 6.9px 4px at 378.8px 4px,#ebd5e9 20%,#0000),radial-gradient(circle 6px at 380px 6px,#ebd5e9 20%,#0000),radial-gradient(ellipse 7px 6px at 380px 6px,#ebd5e9 20%,#0000),radial-gradient(circle 1.4px at 385.4px 1.4px,#ebd5e9 20%,#0000),radial-gradient(circle 1.5px at 383.9px 1.5px,#ebd5e9 20%,#0000),radial-gradient(circle 1.8px at 376.2px 1.8px,#ebd5e9 20%,#0000),radial-gradient(circle 3.3px at 374.5px 3.3px,#ebd5e9 20%,#0000),radial-gradient(ellipse 3.7px 3.4px at 374.4px 3.4px,#ebd5e9 20%,#0000),radial-gradient(circle 3.9px at 374.1px 3.9px,#ebd5e9 20%,#0000),radial-gradient(circle 1.1px at 372.3px 1.1px,#ebd5e9 19%,#0000),radial-gradient(circle .8px at 371.9px .8px,#ebd5e9 -15%,#0000),radial-gradient(circle .8px at 370.8px .8px,#ebd5e9 -10%,#0000),radial-gradient(ellipse 17px 10px at 414px 10px,#fff4,#0000),radial-gradient(ellipse 13px 8px at 435px 8px,#fff3,#0000),radial-gradient(ellipse 9px 5px at 417px 5px,#fff4,#0000),radial-gradient(ellipse 8.1px 2.8px at 419px 2.8px,rgba(205,174,209,.16),#0000),radial-gradient(ellipse 16px 11px at 422px 11px,rgba(205,174,209,.17),#0000),radial-gradient(ellipse 33px 11px at 421px 11px,rgba(205,174,209,.34),#0000),radial-gradient(ellipse 33px 7px at 417px 7px,#efd8e7 20%,#0000),radial-gradient(circle 21px at 418px 21px,#efd8e7 50%,#0000),radial-gradient(ellipse 23px 21px at 420px 21px,#efd8e7 51%,#0000),radial-gradient(circle 10px at 418px 10px,#efd8e7 54%,#0000),radial-gradient(circle 7px at 407px 7px,#efd8e7 33%,#0000),radial-gradient(circle 15px at 438px 15px,#efd8e7 33%,#0000),radial-gradient(circle 18px at 437px 18px,#efd8e7 42%,#0000),radial-gradient(circle 4.6px at 451.4px 4.6px,#efd8e7 20%,#0000),radial-gradient(ellipse 15px 8px at 396px 8px,#efd8e7 20%,#0000),radial-gradient(ellipse 6.5px 3.7px at 379px 3.7px,rgba(239,216,231,.88),rgba(239,216,231,.71) 35%,rgba(239,216,231,.26) 70%,#0000),radial-gradient(ellipse 4.6px 2.7px at 381.8px 2.7px,rgba(239,216,231,.73),rgba(239,216,231,.59) 35%,rgba(239,216,231,.22) 70%,#0000),radial-gradient(ellipse 4.5px 3px at 375.4px 3px,rgba(239,216,231,.92),rgba(239,216,231,.73) 35%,rgba(239,216,231,.27) 70%,#0000),radial-gradient(ellipse 5.9px 4.1px at 386.4px 4.1px,rgba(239,216,231,.8),rgba(239,216,231,.64) 35%,rgba(239,216,231,.24) 70%,#0000),radial-gradient(ellipse 19.1px 4.8px at 392.9px 4.8px,rgba(239,216,231,.51),rgba(239,216,231,.41) 35%,rgba(239,216,231,.15) 70%,#0000),radial-gradient(ellipse 33px 13px at 413px 13px,#fff3,#0000),radial-gradient(ellipse 22px 8px at 459px 8px,#fff2,#0000),radial-gradient(ellipse 32px 13px at 428px 13px,rgba(209,179,213,.17),#0000),radial-gradient(ellipse 62px 12px at 430px 12px,rgba(209,179,213,.34),#0000),radial-gradient(ellipse 61px 7px at 423px 7px,#ecd5e8 20%,#0000),radial-gradient(ellipse 40px 25px at 421px 25px,#ecd5e8 20%,#0000),radial-gradient(ellipse 27px 17px at 465px 17px,#ecd5e8 20%,#0000),radial-gradient(ellipse 29px 8px at 383px 8px,#ecd5e8 20%,#0000),radial-gradient(ellipse 16px 10px at 406px 10px,#fff5,#0000),radial-gradient(ellipse 11px 7px at 426px 7px,#fff5,#0000),radial-gradient(ellipse 9px 5px at 404px 5px,#fff6,#0000),radial-gradient(ellipse 6.1px 3.5px at 423.9px 3.5px,#fff4,#0000),radial-gradient(ellipse 8.3px 2.9px at 406.5px 2.9px,rgba(207,176,210,.24),#0000),radial-gradient(ellipse 5.3px 1.9px at 395.9px 1.9px,rgba(207,176,210,.25),#0000),radial-gradient(ellipse 15px 10px at 413px 10px,rgba(207,176,210,.17),#0000),radial-gradient(ellipse 28px 11px at 412px 11px,rgba(207,176,210,.34),#0000),radial-gradient(ellipse 27px 5px at 409px 5px,#efd8e7 20%,#0000),radial-gradient(circle 19px at 410px 19px,#efd8e7 52%,#0000),radial-gradient(ellipse 24px 23px at 409px 23px,#efd8e7 60%,#0000),radial-gradient(circle 10px at 406px 10px,#efd8e7 59%,#0000),radial-gradient(circle 7px at 396px 7px,#efd8e7 36%,#0000),radial-gradient(circle 13px at 428px 13px,#efd8e7 29%,#0000),radial-gradient(circle 15px at 428px 15px,#efd8e7 37%,#0000),radial-gradient(circle 7px at 425px 7px,#efd8e7 40%,#0000),radial-gradient(circle 3.9px at 440.4px 3.9px,#efd8e7 20%,#0000),radial-gradient(circle 6px at 436px 6px,#efd8e7 26%,#0000),radial-gradient(circle 13px at 390px 13px,#efd8e7 30%,#0000),radial-gradient(ellipse 16px 14px at 389px 14px,#efd8e7 34%,#0000),radial-gradient(circle 4.3px at 380.7px 4.3px,#efd8e7 20%,#0000),radial-gradient(circle 3.1px at 375.8px 3.1px,#efd8e7 20%,#0000),radial-gradient(ellipse 18px 4.9px at 377.2px 4.9px,#fff4,#0000),radial-gradient(ellipse 13px 5px at 405px 5px,#fff5,#0000),radial-gradient(ellipse 16px 7px at 426px 7px,#fff5,#0000),radial-gradient(ellipse 14.4px 4.4px at 447.5px 4.4px,#fff4,#0000),radial-gradient(ellipse 7.7px 4.5px at 376.1px 4.5px,#fff6,#0000),radial-gradient(ellipse 6.2px 3.6px at 420.8px 3.6px,#fff5,#0000),radial-gradient(ellipse 5.7px 2px at 422.4px 2px,rgba(207,176,210,.1),#0000),radial-gradient(ellipse 15px 8px at 433px 8px,rgba(207,176,210,.17),#0000),radial-gradient(ellipse 48px 7px at 419px 7px,rgba(207,176,210,.34),#0000),radial-gradient(ellipse 47px 4px at 414.1px 4px,#f0d8e7 20%,#0000),radial-gradient(ellipse 22px 10px at 382px 10px,#f0d8e7 20%,#0000),radial-gradient(circle 9px at 378px 9px,#f0d8e7 59%,#0000),radial-gradient(ellipse 16px 11px at 408px 11px,#f0d8e7 25%,#0000),radial-gradient(ellipse 19px 15px at 429px 15px,#f0d8e7 45%,#0000),radial-gradient(circle 7px at 443px 7px,#f0d8e7 43%,#0000),radial-gradient(circle 7px at 422px 7px,#f0d8e7 49%,#0000),radial-gradient(ellipse 18px 9px at 451px 9px,#f0d8e7 20%,#0000),radial-gradient(ellipse 23px 3.3px at 370.3px 3.3px,rgba(240,216,231,.42),rgba(240,216,231,.33) 35%,rgba(240,216,231,.12) 70%,#0000),radial-gradient(ellipse 21.5px 4.2px at 340.2px 4.2px,#fff4,#0000),radial-gradient(ellipse 18px 7px at 404px 7px,#fff5,#0000),radial-gradient(ellipse 16.8px 4.8px at 444.8px 4.8px,#fff4,#0000),radial-gradient(ellipse 7.8px 4.5px at 391.4px 4.5px,#fff3,#0000),radial-gradient(ellipse 7.3px 2.5px at 393.4px 2.5px,rgba(210,179,211,.1),#0000),radial-gradient(ellipse 18px 7px at 412px 7px,rgba(210,179,211,.17),#0000),radial-gradient(ellipse 91px 6px at 427px 6px,rgba(210,179,211,.34),#0000),radial-gradient(ellipse 89.4px 4px at 419.1px 4px,#f1d9e6 20%,#0000),radial-gradient(ellipse 26px 8px at 345px 8px,#f1d9e6 20%,#0000),radial-gradient(ellipse 25px 5px at 382px 5px,#f1d9e6 20%,#0000),radial-gradient(ellipse 22px 13px at 408px 13px,#f1d9e6 20%,#0000),radial-gradient(circle 9px at 393px 9px,#f1d9e6 46%,#0000),radial-gradient(ellipse 20px 10px at 449px 10px,#f1d9e6 20%,#0000),radial-gradient(ellipse 19px 5px at 500px 5px,#f1d9e6 20%,#0000),radial-gradient(ellipse 11px 7px at 379px 7px,#fff5,#0000),radial-gradient(ellipse 7.2px 4.4px at 395.7px 4.4px,#fff4,#0000),radial-gradient(ellipse 6.1px 3.5px at 376.1px 3.5px,#fff4,#0000),radial-gradient(ellipse 5.6px 2px at 377.7px 2px,rgba(209,179,211,.23),#0000),radial-gradient(ellipse 22px 9px at 384px 9px,rgba(209,179,211,.34),#0000),radial-gradient(ellipse 21px 5px at 381px 5px,#eed7e7 20%,#0000),radial-gradient(circle 14px at 382px 14px,#eed7e7 37%,#0000),radial-gradient(ellipse 16px 15px at 382px 15px,#eed7e7 43%,#0000),radial-gradient(circle 7px at 377px 7px,#eed7e7 43%,#0000),radial-gradient(circle 6px at 373px 6px,#eed7e7 37%,#0000),radial-gradient(circle 9px at 397px 9px,#eed7e7 20%,#0000),radial-gradient(circle 10px at 397px 10px,#eed7e7 20%,#0000),radial-gradient(ellipse 10px 9px at 397px 9px,#eed7e7 20%,#0000),radial-gradient(circle 2.1px at 405.1px 2.1px,#eed7e7 20%,#0000),radial-gradient(circle 2.4px at 404px 2.4px,#eed7e7 20%,#0000),radial-gradient(circle 2.7px at 404.4px 2.7px,#eed7e7 20%,#0000),radial-gradient(circle 11px at 367px 11px,#eed7e7 20%,#0000),radial-gradient(ellipse 13px 12px at 367px 12px,#eed7e7 25%,#0000),radial-gradient(circle 3.3px at 358.5px 3.3px,#eed7e7 20%,#0000),radial-gradient(circle 3.5px at 356.3px 3.5px,#eed7e7 20%,#0000),radial-gradient(ellipse 20.3px 4.6px at 378.4px 4.6px,#fff3,#0000),radial-gradient(ellipse 27px 7px at 402px 7px,#fff4,#0000),radial-gradient(ellipse 7.6px 4.4px at 372.8px 4.4px,#fff4,#0000),radial-gradient(ellipse 9px 5px at 387px 5px,#fff5,#0000),radial-gradient(ellipse 8.7px 3px at 389.5px 3px,rgba(213,183,214,.11),#0000),radial-gradient(ellipse 26px 7px at 415px 7px,rgba(213,183,214,.17),#0000),radial-gradient(ellipse 99px 7px at 430px 7px,rgba(213,183,214,.34),#0000),radial-gradient(ellipse 97.4px 4.3px at 420.6px 4.3px,#f1d9e7 20%,#0000),radial-gradient(ellipse 34px 6px at 346px 6px,#f1d9e7 20%,#0000),radial-gradient(ellipse 25px 9px at 383px 9px,#f1d9e7 20%,#0000),radial-gradient(circle 9px at 374px 9px,#f1d9e7 55%,#0000),radial-gradient(ellipse 33px 13px at 409px 13px,#f1d9e7 34%,#0000),radial-gradient(circle 10px at 433px 10px,#f1d9e7 62%,#0000),radial-gradient(circle 11px at 389px 11px,#f1d9e7 63%,#0000),radial-gradient(ellipse 26px 7px at 475px 7px,#f1d9e7 20%,#0000),radial-gradient(ellipse 22px 6px at 508px 6px,#f1d9e7 20%,#0000),radial-gradient(ellipse 48.7px 3.7px at 324.4px 3.7px,rgba(241,217,231,.58),rgba(241,217,231,.47) 35%,rgba(241,217,231,.17) 70%,#0000),radial-gradient(ellipse 11px 6px at 390px 6px,#fff6,#0000),radial-gradient(ellipse 9px 5px at 378px 5px,#fff5,#0000),radial-gradient(ellipse 22px 11px at 393px 11px,rgba(212,183,214,.34),#0000),radial-gradient(ellipse 22px 6px at 391px 6px,#f0d8e7 20%,#0000),radial-gradient(circle 13px at 393px 13px,#f0d8e7 21%,#0000),radial-gradient(ellipse 14px 13px at 392px 13px,#f0d8e7 20%,#0000),radial-gradient(ellipse 15px 14px at 391px 14px,#f0d8e7 26%,#0000),radial-gradient(circle 11px at 380px 11px,#f0d8e7 20%,#0000),radial-gradient(circle 12px at 380px 12px,#f0d8e7 20%,#0000),radial-gradient(ellipse 12px 11px at 380px 11px,#f0d8e7 20%,#0000),radial-gradient(circle 3.4px at 372.6px 3.4px,#f0d8e7 20%,#0000),radial-gradient(circle 10px at 407px 10px,#f0d8e7 20%,#0000),radial-gradient(circle 10px at 406px 10px,#f0d8e7 20%,#0000),radial-gradient(circle 2.1px at 414.6px 2.1px,#f0d8e7 20%,#0000),radial-gradient(circle 3.2px at 412.9px 3.2px,#f0d8e7 20%,#0000),radial-gradient(circle 4.4px at 369.9px 4.4px,#f0d8e7 20%,#0000),radial-gradient(ellipse 4.9px 4.6px at 369.7px 4.6px,#f0d8e7 20%,#0000),radial-gradient(ellipse 5.1px 4.8px at 369.8px 4.8px,#f0d8e7 20%,#0000),radial-gradient(circle 1.3px at 366.9px 1.3px,#f0d8e7 20%,#0000),radial-gradient(circle 1.5px at 366.9px 1.5px,#f0d8e7 20%,#0000),radial-gradient(ellipse 13px 8px at 363px 8px,#fff5,#0000),radial-gradient(ellipse 9px 6px at 379px 6px,#fff4,#0000),radial-gradient(ellipse 4.3px 1.5px at 355.9px 1.5px,rgba(209,179,213,.23),#0000),radial-gradient(ellipse 25px 11px at 369px 11px,rgba(209,179,213,.34),#0000),radial-gradient(ellipse 24px 7px at 367px 7px,#ecd5e8 20%,#0000),radial-gradient(circle 16px at 367px 16px,#ecd5e8 46%,#0000),radial-gradient(ellipse 19px 17px at 367px 17px,#ecd5e8 48%,#0000),radial-gradient(circle 5px at 356px 5px,#ecd5e8 24%,#0000),radial-gradient(circle 11px at 382px 11px,#ecd5e8 21%,#0000),radial-gradient(ellipse 12px 11px at 382px 11px,#ecd5e8 20%,#0000),radial-gradient(circle 3.3px at 391.2px 3.3px,#ecd5e8 20%,#0000),radial-gradient(circle 10px at 351px 10px,#ecd5e8 20%,#0000),radial-gradient(circle 12px at 351px 12px,#ecd5e8 27%,#0000),radial-gradient(circle 3.4px at 343.9px 3.4px,#ecd5e8 20%,#0000),radial-gradient(circle 2.6px at 340.6px 2.6px,#ecd5e8 20%,#0000),radial-gradient(ellipse 13px 3.7px at 337.4px 3.7px,rgba(236,213,232,.43),rgba(236,213,232,.34) 35%,rgba(236,213,232,.13) 70%,#0000),radial-gradient(ellipse 18px 8px at 465px 8px,rgba(210,182,215,.34),#0000),radial-gradient(ellipse 17.4px 4.8px at 463.3px 4.8px,#ead4e8 20%,#0000),radial-gradient(ellipse 13px 8px at 464px 8px,#ead4e8 20%,#0000),radial-gradient(ellipse 10px 6px at 453px 6px,#ead4e8 20%,#0000),radial-gradient(ellipse 8px 5px at 475px 5px,#ead4e8 20%,#0000),radial-gradient(ellipse 9px 3px at 345.5px 3px,#fff4,#0000),radial-gradient(ellipse 12.3px 3.2px at 351.6px 3.2px,rgba(211,183,215,.34),#0000),radial-gradient(ellipse 12.1px 4px at 350px 4px,#ead4e8 20%,#0000),radial-gradient(ellipse 11px 6px at 348px 6px,#ead4e8 20%,#0000),radial-gradient(ellipse 6.9px 4.5px at 356.5px 4.5px,#ead4e8 20%,#0000),linear-gradient(0deg,rgba(238,216,234,0) 0,rgba(238,216,234,.45) 60%),radial-gradient(ellipse 28px 9px at 409px 9px,rgba(200,185,223,.26),#0000),radial-gradient(ellipse 27px 6px at 406px 6px,#d9ccea 20%,#0000),radial-gradient(ellipse 23px 15px at 398px 15px,#d9ccea 36%,#0000),radial-gradient(circle 9px at 415px 9px,#d9ccea 50%,#0000),radial-gradient(circle 10px at 389px 10px,#d9ccea 58%,#0000),radial-gradient(ellipse 14px 10px at 422px 10px,#d9ccea 20%,#0000),radial-gradient(ellipse 17.6px 3.2px at 346.3px 3.2px,rgba(217,204,234,.46),rgba(217,204,234,.37) 35%,rgba(217,204,234,.14) 70%,#0000),radial-gradient(ellipse 24px 10px at 458px 10px,rgba(202,185,223,.26),#0000),radial-gradient(ellipse 23px 6px at 454px 6px,#ddceea 20%,#0000),radial-gradient(ellipse 22px 15px at 459px 15px,#ddceea 33%,#0000),radial-gradient(circle 11px at 458px 11px,#ddceea 58%,#0000),radial-gradient(ellipse 13px 8px at 440px 8px,#ddceea 20%,#0000),radial-gradient(ellipse 30px 12px at 402px 12px,#fff1,#0000),radial-gradient(ellipse 65px 12px at 411px 12px,rgba(199,183,222,.26),#0000),radial-gradient(ellipse 64px 8px at 405px 8px,#dbceea 20%,#0000),radial-gradient(ellipse 36px 24px at 409px 24px,#dbceea 20%,#0000),radial-gradient(ellipse 28px 18px at 365px 18px,#dbceea 20%,#0000),radial-gradient(ellipse 30px 14px at 443px 14px,#dbceea 20%,#0000),radial-gradient(ellipse 22px 8px at 385px 8px,rgba(200,185,224,.26),#0000),radial-gradient(ellipse 21.8px 4px at 381.9px 4px,#d8cbea 20%,#0000),radial-gradient(ellipse 16px 9px at 392px 9px,#d8cbea 20%,#0000),radial-gradient(circle 8px at 385px 8px,#d8cbea 42%,#0000),radial-gradient(ellipse 10px 6px at 376px 6px,#d8cbea 20%,#0000),radial-gradient(ellipse 10px 6px at 366px 6px,#d8cbea 20%,#0000),radial-gradient(ellipse 13px 3.3px at 423px 3.3px,rgba(216,203,234,.52),rgba(216,203,234,.41) 35%,rgba(216,203,234,.16) 70%,#0000),radial-gradient(ellipse 25.7px 3.7px at 376px 3.7px,rgba(199,183,221,.26),#0000),radial-gradient(ellipse 25.2px 4px at 373.5px 4px,#dccdea 20%,#0000),radial-gradient(ellipse 11px 6px at 357px 6px,#dccdea 20%,#0000),radial-gradient(ellipse 10px 7px at 370px 7px,#dccdea 20%,#0000),radial-gradient(ellipse 10px 4.3px at 378.9px 4.3px,#dccdea 20%,#0000),radial-gradient(ellipse 9.2px 4.8px at 392px 4.8px,#dccdea 20%,#0000),radial-gradient(ellipse 29px 5px at 476px 5px,rgba(204,189,225,.26),#0000),radial-gradient(ellipse 28.7px 4px at 473.2px 4px,#ddd0ec 20%,#0000),radial-gradient(ellipse 11px 7px at 451px 7px,#ddd0ec 20%,#0000),radial-gradient(ellipse 10px 7px at 475px 7px,#ddd0ec 20%,#0000),radial-gradient(ellipse 10px 6px at 496px 6px,#ddd0ec 20%,#0000),radial-gradient(ellipse 35px 13px at 422px 13px,#fff1,#0000),radial-gradient(ellipse 68px 14px at 442px 14px,rgba(200,185,223,.26),#0000),radial-gradient(ellipse 67px 7px at 435px 7px,#d8cbea 20%,#0000),radial-gradient(ellipse 43px 25px at 430px 25px,#d8cbea 20%,#0000),radial-gradient(ellipse 35px 17px at 476px 17px,#d8cbea 20%,#0000),radial-gradient(ellipse 32px 19px at 390px 19px,#d8cbea 20%,#0000),radial-gradient(ellipse 47px 13px at 421px 13px,rgba(202,185,223,.26),#0000),radial-gradient(ellipse 46px 7px at 416px 7px,#deceea 20%,#0000),radial-gradient(ellipse 30px 19px at 415px 19px,#deceea 25%,#0000),radial-gradient(circle 14px at 436px 14px,#deceea 40%,#0000),radial-gradient(circle 11px at 405px 11px,#deceea 42%,#0000),radial-gradient(ellipse 22px 12px at 387px 12px,#deceea 20%,#0000),radial-gradient(ellipse 20px 10px at 447px 10px,#deceea 20%,#0000),radial-gradient(ellipse 23.2px 3.9px at 470.8px 3.9px,rgba(222,206,234,.5),rgba(222,206,234,.4) 35%,rgba(222,206,234,.15) 70%,#0000),radial-gradient(ellipse 28px 10px at 416px 10px,#fff1,#0000),radial-gradient(ellipse 54px 10px at 421px 10px,rgba(200,185,223,.26),#0000),radial-gradient(ellipse 53px 7px at 415px 7px,#d8ccea 20%,#0000),radial-gradient(ellipse 34px 20px at 422px 20px,#d8ccea 20%,#0000),radial-gradient(ellipse 19px 11px at 390px 11px,#d8ccea 20%,#0000),radial-gradient(ellipse 20px 9px at 455px 9px,#d8ccea 20%,#0000),radial-gradient(ellipse 19.2px 4.8px at 374.4px 4.8px,#d8ccea 20%,#0000),radial-gradient(ellipse 40px 11px at 414px 11px,rgba(200,184,223,.26),#0000),radial-gradient(ellipse 39px 5px at 410px 5px,#d9ccea 20%,#0000),radial-gradient(ellipse 22px 15px at 417px 15px,#d9ccea 38%,#0000),radial-gradient(circle 11px at 431px 11px,#d9ccea 62%,#0000),radial-gradient(circle 9px at 404px 9px,#d9ccea 52%,#0000),radial-gradient(ellipse 15px 9px at 393px 9px,#d9ccea 20%,#0000),radial-gradient(ellipse 16px 10px at 438px 10px,#d9ccea 20%,#0000),radial-gradient(ellipse 14px 8px at 381px 8px,#d9ccea 20%,#0000),radial-gradient(ellipse 15.1px 3px at 380.4px 3px,rgba(217,204,234,.41),rgba(217,204,234,.32) 35%,rgba(217,204,234,.12) 70%,#0000),radial-gradient(ellipse 32px 8px at 441px 8px,#fff2,#0000),radial-gradient(ellipse 119px 7px at 432px 7px,rgba(198,183,221,.26),#0000),radial-gradient(ellipse 117.1px 4px at 421.4px 4px,#dbcdea 20%,#0000),radial-gradient(ellipse 39px 7px at 323px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 39px 6px at 392px 6px,#dbcdea 20%,#0000),radial-gradient(ellipse 39px 15px at 448px 15px,#dbcdea 20%,#0000),radial-gradient(circle 13px at 422px 13px,#dbcdea 54%,#0000),radial-gradient(ellipse 39px 6px at 520px 6px,#dbcdea 20%,#0000),radial-gradient(ellipse 51px 14px at 419px 14px,rgba(198,182,221,.26),#0000),radial-gradient(ellipse 50px 9px at 414px 9px,#dbcdea 20%,#0000),radial-gradient(ellipse 30px 20px at 415px 20px,#dbcdea 37%,#0000),radial-gradient(circle 12px at 435px 12px,#dbcdea 43%,#0000),radial-gradient(circle 14px at 407px 14px,#dbcdea 60%,#0000),radial-gradient(ellipse 25px 14px at 384px 14px,#dbcdea 20%,#0000),radial-gradient(ellipse 23px 16px at 446px 16px,#dbcdea 20%,#0000),radial-gradient(ellipse 28.5px 3.7px at 360.5px 3.7px,rgba(219,205,234,.51),rgba(219,205,234,.41) 35%,rgba(219,205,234,.15) 70%,#0000),radial-gradient(ellipse 16px 6px at 424px 6px,#fff2,#0000),radial-gradient(ellipse 50px 7px at 425px 7px,rgba(198,182,221,.26),#0000),radial-gradient(ellipse 48.9px 4px at 419.9px 4px,#dbcdea 20%,#0000),radial-gradient(ellipse 22px 7px at 388px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 23px 7px at 408px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 20px 12px at 428px 12px,#dbcdea 20%,#0000),radial-gradient(ellipse 18px 7px at 455px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 22px 11px at 370px 11px,rgba(203,188,225,.26),#0000),radial-gradient(ellipse 21px 6px at 367px 6px,#dccfeb 20%,#0000),radial-gradient(ellipse 16px 11px at 376px 11px,#dccfeb 20%,#0000),radial-gradient(ellipse 13px 8px at 356px 8px,#dccfeb 20%,#0000),radial-gradient(ellipse 15.3px 4.3px at 350.2px 4.3px,rgba(220,207,235,.42),rgba(220,207,235,.34) 35%,rgba(220,207,235,.13) 70%,#0000),radial-gradient(ellipse 27px 6px at 445px 6px,#fff2,#0000),radial-gradient(ellipse 118px 6px at 431px 6px,rgba(199,183,222,.26),#0000),radial-gradient(ellipse 115.2px 4px at 422.5px 4px,#dcceea 20%,#0000),radial-gradient(ellipse 33px 9px at 333px 9px,#dcceea 20%,#0000),radial-gradient(ellipse 33px 8px at 386px 8px,#dcceea 20%,#0000),radial-gradient(ellipse 33px 11px at 452px 11px,#dcceea 20%,#0000),radial-gradient(ellipse 33px 6px at 512px 6px,#dcceea 20%,#0000),radial-gradient(ellipse 30px 7px at 457px 7px,rgba(200,184,222,.26),#0000),radial-gradient(ellipse 29.2px 4px at 454.1px 4px,#daccea 20%,#0000),radial-gradient(ellipse 16px 10px at 455px 10px,#daccea 20%,#0000),radial-gradient(ellipse 14px 8px at 439px 8px,#daccea 20%,#0000),radial-gradient(ellipse 13px 6px at 476px 6px,#daccea 20%,#0000),radial-gradient(ellipse 11px 5px at 430px 5px,#daccea 20%,#0000),radial-gradient(ellipse 34px 10px at 368px 10px,rgba(202,186,224,.26),#0000),radial-gradient(ellipse 33px 6px at 365px 6px,#d9cbe9 20%,#0000),radial-gradient(ellipse 18px 11px at 366px 11px,#d9cbe9 20%,#0000),radial-gradient(ellipse 16px 11px at 346px 11px,#d9cbe9 20%,#0000),radial-gradient(ellipse 14px 7px at 387px 7px,#d9cbe9 20%,#0000),radial-gradient(ellipse 12px 6px at 340px 6px,#d9cbe9 20%,#0000),radial-gradient(ellipse 6.9px 3.7px at 310.9px 3.7px,rgba(203,188,224,.26),#0000),radial-gradient(ellipse 6.7px 4px at 309.7px 4px,#dccfeb 20%,#0000),radial-gradient(ellipse 7.4px 4.6px at 309.7px 4.6px,#dccfeb 20%,#0000),radial-gradient(ellipse 21px 10px at 465px 10px,rgba(201,185,222,.26),#0000),radial-gradient(ellipse 20px 5px at 462px 5px,#dbcdea 20%,#0000),radial-gradient(ellipse 18px 12px at 468px 12px,#dbcdea 20%,#0000),radial-gradient(ellipse 11px 7px at 449px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 10.7px 3.3px at 501.4px 3.3px,#fff2,#0000),radial-gradient(ellipse 11.6px 3.5px at 505.7px 3.5px,rgba(202,187,224,.26),#0000),radial-gradient(ellipse 11.4px 4px at 504px 4px,#dbcdea 20%,#0000),radial-gradient(ellipse 13px 7px at 504px 7px,#dbcdea 20%,#0000),radial-gradient(ellipse 26px 11px at 469px 11px,rgba(201,185,223,.26),#0000),radial-gradient(ellipse 25px 7px at 466px 7px,#daccea 20%,#0000),radial-gradient(ellipse 21px 13px at 474px 13px,#daccea 26%,#0000),radial-gradient(circle 8px at 489px 8px,#daccea 48%,#0000),radial-gradient(circle 8px at 469px 8px,#daccea 43%,#0000),radial-gradient(ellipse 17px 11px at 454px 11px,#daccea 20%,#0000),linear-gradient(0deg,rgba(226,210,236,0) 0,rgba(226,210,236,.3) 60%),radial-gradient(ellipse 18px 8px at 404px 8px,#fff2,#0000),radial-gradient(ellipse 13.5px 4.3px at 356.7px 4.3px,#fff3,#0000),radial-gradient(ellipse 112px 9px at 297px 9px,rgba(222,206,234,.68),rgba(222,206,234,.54) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(ellipse 87px 12px at 437px 12px,rgba(222,206,234,.71),rgba(222,206,234,.57) 35%,rgba(222,206,234,.21) 70%,#0000),radial-gradient(ellipse 113px 8px at 536px 8px,rgba(222,206,234,.66),rgba(222,206,234,.53) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(ellipse 25px 17px at 408px 17px,rgba(222,206,234,.83),rgba(222,206,234,.66) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(ellipse 19px 9px at 360px 9px,rgba(222,206,234,.83),rgba(222,206,234,.67) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(ellipse 43px 18px at 388px 18px,rgba(222,206,234,.9),rgba(222,206,234,.72) 35%,rgba(222,206,234,.27) 70%,#0000),radial-gradient(ellipse 43px 18px at 361px 18px,rgba(222,206,234,.87),rgba(222,206,234,.69) 35%,rgba(222,206,234,.26) 70%,#0000),radial-gradient(ellipse 24px 6px at 417px 6px,#fff3,#0000),radial-gradient(ellipse 11px 7px at 351px 7px,#fff2,#0000),radial-gradient(ellipse 96px 8px at 330px 8px,rgba(217,204,234,.74),rgba(217,204,234,.59) 35%,rgba(217,204,234,.22) 70%,#0000),radial-gradient(ellipse 95px 8px at 373px 8px,rgba(217,204,234,.67),rgba(217,204,234,.54) 35%,rgba(217,204,234,.2) 70%,#0000),radial-gradient(ellipse 95px 5px at 457px 5px,rgba(217,204,234,.76),rgba(217,204,234,.61) 35%,rgba(217,204,234,.23) 70%,#0000),radial-gradient(ellipse 90px 4.5px at 504.5px 4.5px,rgba(217,204,234,.71),rgba(217,204,234,.57) 35%,rgba(217,204,234,.21) 70%,#0000),radial-gradient(ellipse 34px 11px at 422px 11px,rgba(217,204,234,.81),rgba(217,204,234,.65) 35%,rgba(217,204,234,.24) 70%,#0000),radial-gradient(ellipse 15px 13px at 354px 13px,rgba(217,204,234,.84),rgba(217,204,234,.67) 35%,rgba(217,204,234,.25) 70%,#0000),radial-gradient(ellipse 38px 12px at 525px 12px,rgba(217,204,234,.79),rgba(217,204,234,.63) 35%,rgba(217,204,234,.24) 70%,#0000),radial-gradient(ellipse 28px 3.8px at 448.1px 3.8px,#fff3,#0000),radial-gradient(ellipse 22.9px 4.5px at 452.3px 4.5px,#fff2,#0000),radial-gradient(ellipse 67px 7px at 340px 7px,rgba(218,204,234,.71),rgba(218,204,234,.57) 35%,rgba(218,204,234,.21) 70%,#0000),radial-gradient(ellipse 59px 7px at 381px 7px,rgba(218,204,234,.73),rgba(218,204,234,.58) 35%,rgba(218,204,234,.22) 70%,#0000),radial-gradient(ellipse 60px 5px at 470px 5px,rgba(218,204,234,.73),rgba(218,204,234,.58) 35%,rgba(218,204,234,.22) 70%,#0000),radial-gradient(ellipse 55px 9px at 519px 9px,rgba(218,204,234,.66),rgba(218,204,234,.53) 35%,rgba(218,204,234,.2) 70%,#0000),radial-gradient(ellipse 40px 8px at 454px 8px,rgba(218,204,234,.91),rgba(218,204,234,.73) 35%,rgba(218,204,234,.27) 70%,#0000),radial-gradient(ellipse 33px 9px at 457px 9px,rgba(218,204,234,.81),rgba(218,204,234,.65) 35%,rgba(218,204,234,.24) 70%,#0000),radial-gradient(ellipse 22px 7px at 397px 7px,rgba(218,204,234,.93),rgba(218,204,234,.74) 35%,rgba(218,204,234,.28) 70%,#0000),radial-gradient(ellipse 41px 11px at 329px 11px,rgba(218,204,234,.89),rgba(218,204,234,.71) 35%,rgba(218,204,234,.27) 70%,#0000),radial-gradient(ellipse 13px 7px at 342px 7px,#fff2,#0000),radial-gradient(ellipse 15.8px 3.9px at 401.9px 3.9px,#fff2,#0000),radial-gradient(ellipse 74px 9px at 303px 9px,rgba(220,205,234,.7),rgba(220,205,234,.56) 35%,rgba(220,205,234,.21) 70%,#0000),radial-gradient(ellipse 73px 10px at 424px 10px,rgba(220,205,234,.7),rgba(220,205,234,.56) 35%,rgba(220,205,234,.21) 70%,#0000),radial-gradient(ellipse 69px 10px at 538px 10px,rgba(220,205,234,.8),rgba(220,205,234,.64) 35%,rgba(220,205,234,.24) 70%,#0000),radial-gradient(ellipse 18px 14px at 345px 14px,rgba(220,205,234,.84),rgba(220,205,234,.67) 35%,rgba(220,205,234,.25) 70%,#0000),radial-gradient(ellipse 23px 8px at 405px 8px,rgba(220,205,234,.79),rgba(220,205,234,.63) 35%,rgba(220,205,234,.24) 70%,#0000),radial-gradient(ellipse 18px 6px at 423px 6px,rgba(220,205,234,.79),rgba(220,205,234,.63) 35%,rgba(220,205,234,.24) 70%,#0000),radial-gradient(ellipse 18px 12px at 367px 12px,rgba(220,205,234,.84),rgba(220,205,234,.67) 35%,rgba(220,205,234,.25) 70%,#0000),radial-gradient(ellipse 29.8px 4.9px at 360.1px 4.9px,#fff3,#0000),radial-gradient(ellipse 22.5px 4.9px at 332.4px 4.9px,#fff2,#0000),radial-gradient(ellipse 99px 8px at 292px 8px,rgba(224,207,235,.74),rgba(224,207,235,.59) 35%,rgba(224,207,235,.22) 70%,#0000),radial-gradient(ellipse 122px 7px at 426px 7px,rgba(224,207,235,.82),rgba(224,207,235,.65) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(ellipse 119.1px 4.3px at 559.9px 4.3px,rgba(224,207,235,.82),rgba(224,207,235,.66) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(ellipse 43px 10px at 367px 10px,rgba(224,207,235,.84),rgba(224,207,235,.67) 35%,rgba(224,207,235,.25) 70%,#0000),radial-gradient(ellipse 32px 10px at 337px 10px,rgba(224,207,235,.81),rgba(224,207,235,.64) 35%,rgba(224,207,235,.24) 70%,#0000),radial-gradient(ellipse 24px 6px at 522px 6px,#fff2,#0000),radial-gradient(ellipse 12.2px 3.9px at 500.5px 3.9px,#fff3,#0000),radial-gradient(ellipse 85px 6px at 319px 6px,rgba(222,206,234,.7),rgba(222,206,234,.56) 35%,rgba(222,206,234,.21) 70%,#0000),radial-gradient(ellipse 70px 7px at 416px 7px,rgba(222,206,234,.81),rgba(222,206,234,.65) 35%,rgba(222,206,234,.24) 70%,#0000),radial-gradient(ellipse 97px 7px at 534px 7px,rgba(222,206,234,.68),rgba(222,206,234,.54) 35%,rgba(222,206,234,.2) 70%,#0000),radial-gradient(ellipse 35px 11px at 528px 11px,rgba(222,206,234,.8),rgba(222,206,234,.64) 35%,rgba(222,206,234,.24) 70%,#0000),radial-gradient(ellipse 17px 8px at 503px 8px,rgba(222,206,234,.84),rgba(222,206,234,.67) 35%,rgba(222,206,234,.25) 70%,#0000),radial-gradient(ellipse 26.9px 4.6px at 497.8px 4.6px,#fff3,#0000),radial-gradient(ellipse 18.3px 4.2px at 389.4px 4.2px,#fff3,#0000),radial-gradient(ellipse 62px 7px at 312px 7px,rgba(219,205,234,.67),rgba(219,205,234,.53) 35%,rgba(219,205,234,.2) 70%,#0000),radial-gradient(ellipse 59px 5px at 401px 5px,rgba(219,205,234,.86),rgba(219,205,234,.69) 35%,rgba(219,205,234,.26) 70%,#0000),radial-gradient(ellipse 70px 8px at 457px 8px,rgba(219,205,234,.74),rgba(219,205,234,.59) 35%,rgba(219,205,234,.22) 70%,#0000),radial-gradient(ellipse 59px 4.9px at 515.7px 4.9px,rgba(219,205,234,.67),rgba(219,205,234,.54) 35%,rgba(219,205,234,.2) 70%,#0000),radial-gradient(ellipse 38px 9px at 504px 9px,rgba(219,205,234,.84),rgba(219,205,234,.67) 35%,rgba(219,205,234,.25) 70%,#0000),radial-gradient(ellipse 26px 8px at 393px 8px,rgba(219,205,234,.92),rgba(219,205,234,.74) 35%,rgba(219,205,234,.28) 70%,#0000),radial-gradient(ellipse 24px 13px at 536px 13px,rgba(219,205,234,.79),rgba(219,205,234,.63) 35%,rgba(219,205,234,.24) 70%,#0000),linear-gradient(180deg,rgba(212,197,230,0) 34px,rgba(212,197,230,.85) 74px,rgba(212,197,230,.85) 96px,rgba(212,197,230,0) 150px);
  background-size: 100% 56px,99.4em 19.1px,151.2em 26.9px,107.9em 19.8px,101.1em 22.3px,160em 26px,160em 18px,160em 12px,160em 10px,160em 10px,160em 7.6px,160em 5.4px,160em 6.6px,160em 5.6px,160em 6px,160em 28px,160em 18px,160em 28px,160em 16px,160em 54px,160em 58px,160em 20px,160em 24px,160em 20px,160em 22px,160em 14px,160em 18px,160em 18px,160em 34px,160em 42px,160em 16px,160em 16px,160em 10px,160em 12px,160em 12px,137.4em 14px,137.4em 18px,137.4em 14px,137.4em 10px,137.4em 6.4px,137.4em 5.4px,137.4em 3.4px,137.4em 16px,137.4em 18px,137.4em 14px,137.4em 18px,137.4em 30px,137.4em 32px,137.4em 12px,137.4em 9.4px,137.4em 36px,137.4em 40px,137.4em 10px,137.4em 12px,137.4em 28px,137.4em 30px,137.4em 9px,137.4em 22px,166em 42px,166em 22px,166em 26px,166em 20px,166em 18px,166em 14px,166em 18px,166em 14px,166em 8.6px,166em 10px,166em 10px,166em 8.2px,166em 44px,166em 22px,166em 26px,166em 42px,166em 28px,166em 82px,166em 96px,166em 40px,166em 38px,166em 24px,166em 38px,166em 30px,166em 30px,166em 44px,166em 20px,166em 34px,166em 52px,166em 30px,166em 24px,166em 28px,166em 18px,137.4em 40px,137.4em 26px,137.4em 20px,137.4em 20px,137.4em 16px,137.4em 16px,137.4em 12px,137.4em 12px,137.4em 6.4px,137.4em 10px,137.4em 9.4px,137.4em 8.4px,137.4em 40px,137.4em 26px,137.4em 44px,137.4em 28px,137.4em 78px,137.4em 84px,137.4em 30px,137.4em 34px,137.4em 38px,137.4em 34px,137.4em 26px,137.4em 30px,137.4em 50px,137.4em 54px,137.4em 24px,137.4em 22px,137.4em 12px,137.4em 42px,137.4em 24px,137.4em 24px,137.4em 12px,160em 36px,160em 22px,160em 18px,160em 18px,160em 14px,160em 14px,160em 10px,160em 36px,160em 22px,160em 38px,160em 20px,160em 70px,160em 26px,160em 26px,160em 38px,160em 26px,160em 42px,160em 38px,160em 22px,160em 20px,160em 6.4px,85.3em 10px,85.3em 8.4px,85.3em 14px,85.3em 5.8px,85.3em 6.4px,85.3em 3.6px,85.3em 2.4px,85.3em 10px,85.3em 14px,85.3em 12px,85.3em 20px,85.3em 12px,85.3em 16px,85.3em 28px,85.3em 32px,85.3em 12px,85.3em 6.8px,85.3em 7.2px,85.3em 7.2px,85.3em 8.2px,85.3em 8.6px,82.3em 5.8px,82.3em 5px,82.3em 6.8px,82.3em 12px,82.3em 2.4px,82.3em 10px,82.3em 8px,82.3em 12px,82.3em 10px,82.3em 14px,82.3em 24px,82.3em 26px,82.3em 5.4px,82.3em 6.4px,82.3em 7.8px,82.3em 8.4px,82.3em 5.2px,82.3em 6.4px,85.3em 32px,85.3em 22px,85.3em 20px,85.3em 14px,85.3em 14px,85.3em 16px,85.3em 10px,85.3em 9.6px,85.3em 8px,85.3em 8.2px,85.3em 8.8px,85.3em 32px,85.3em 22px,85.3em 20px,85.3em 38px,85.3em 20px,85.3em 62px,85.3em 70px,85.3em 32px,85.3em 28px,85.3em 30px,85.3em 24px,85.3em 18px,85.3em 20px,85.3em 42px,85.3em 48px,85.3em 22px,85.3em 14px,85.3em 12px,85.3em 38px,85.3em 44px,85.3em 20px,85.3em 10px,85.3em 12px,85.3em 14px,85.3em 24px,85.3em 24px,85.3em 9.8px,85.3em 7.2px,166em 28px,166em 20px,166em 14px,166em 10px,166em 12px,166em 12px,166em 9.6px,166em 6.8px,166em 7.6px,166em 6.2px,166em 7.2px,166em 6.8px,166em 28px,166em 20px,166em 28px,166em 16px,166em 56px,166em 62px,166em 24px,166em 22px,166em 26px,166em 24px,166em 22px,166em 14px,166em 40px,166em 44px,166em 16px,166em 20px,166em 12px,166em 10px,166em 14px,166em 26px,166em 16px,156.6em 7.2px,156.6em 9.6px,156.6em 8px,156.6em 14px,156.6em 18px,156.6em 3.8px,156.6em 3.8px,156.6em 3px,156.6em 10px,156.6em 12px,156.6em 2.8px,156.6em 2.8px,85.9em 10px,85.9em 12px,85.9em 20px,85.9em 12px,85.9em 6.2px,85.9em 12px,85.9em 18px,85.9em 12px,85.9em 18px,85.9em 5.8px,85.9em 10px,85.9em 10px,85.9em 14px,85.9em 20px,85.9em 12px,85.9em 20px,85.9em 12px,85.9em 14px,85.9em 20px,85.9em 12px,85.9em 10px,85.9em 26px,85.9em 22px,85.9em 40px,85.9em 28px,85.9em 36px,85.9em 24px,85.9em 36px,85.9em 30px,85.9em 22px,85.9em 12px,137.4em 30px,137.4em 20px,137.4em 18px,137.4em 12px,137.4em 9.8px,137.4em 10px,137.4em 9.6px,137.4em 6.8px,137.4em 5.4px,137.4em 32px,137.4em 22px,137.4em 30px,137.4em 16px,137.4em 62px,137.4em 70px,137.4em 30px,137.4em 34px,137.4em 24px,137.4em 20px,137.4em 24px,137.4em 42px,137.4em 46px,137.4em 16px,137.4em 22px,137.4em 10px,137.4em 14px,137.4em 16px,156.6em 30px,156.6em 16px,156.6em 20px,156.6em 14px,156.6em 14px,156.6em 7.6px,156.6em 6px,156.6em 6.6px,156.6em 7.8px,156.6em 7.8px,156.6em 32px,156.6em 18px,156.6em 22px,156.6em 32px,156.6em 20px,156.6em 60px,156.6em 62px,156.6em 18px,156.6em 28px,156.6em 28px,156.6em 18px,156.6em 22px,156.6em 16px,156.6em 34px,156.6em 36px,156.6em 12px,156.6em 9.6px,156.6em 12px,156.6em 40px,156.6em 42px,156.6em 9px,156.6em 9px,156.6em 14px,156.6em 14px,156.6em 7.4px,156.6em 10px,156.6em 9.8px,156.6em 12px,156.6em 7.2px,127.8em 12px,127.8em 8.8px,127.8em 18px,127.8em 12px,127.8em 9px,127.8em 7.6px,127.8em 12px,127.8em 12px,127.8em 14px,127.8em 12px,127.8em 10px,127.8em 8px,127.8em 6.4px,127.8em 12px,127.8em 9.2px,127.8em 20px,127.8em 14px,127.8em 16px,127.8em 10px,127.8em 22px,127.8em 18px,127.8em 18px,127.8em 18px,127.8em 18px,127.8em 9.2px,127.8em 16px,127.8em 36px,127.8em 26px,127.8em 22px,127.8em 26px,127.8em 26px,127.8em 26px,127.8em 16px,127.8em 22px,127.8em 20px,85.9em 24px,85.9em 16px,85.9em 14px,85.9em 8.8px,85.9em 8.8px,85.9em 10px,85.9em 8.2px,85.9em 4.8px,85.9em 5px,85.9em 6px,85.9em 24px,85.9em 18px,85.9em 32px,85.9em 20px,85.9em 46px,85.9em 48px,85.9em 22px,85.9em 18px,85.9em 18px,85.9em 22px,85.9em 18px,85.9em 34px,85.9em 40px,85.9em 16px,85.9em 12px,85.9em 8.8px,85.9em 14px,85.9em 28px,85.9em 32px,85.9em 9.2px,85.9em 8.8px,85.9em 9.4px,85.3em 22px,85.3em 16px,85.3em 12px,85.3em 9.6px,85.3em 9px,85.3em 10px,85.3em 9px,85.3em 6.2px,85.3em 6.6px,85.3em 5.4px,85.3em 5px,85.3em 5.8px,85.3em 24px,85.3em 18px,85.3em 26px,85.3em 12px,85.3em 44px,85.3em 54px,85.3em 20px,85.3em 20px,85.3em 18px,85.3em 12px,85.3em 14px,85.3em 34px,85.3em 36px,85.3em 18px,85.3em 12px,85.3em 12px,85.3em 22px,85.3em 14px,85.3em 18px,85.3em 18px,85.3em 6.8px,85.3em 4.6px,85.3em 6.2px,82.3em 24px,82.3em 20px,82.3em 12px,82.3em 9.8px,82.3em 8.8px,82.3em 12px,82.3em 10px,82.3em 6.2px,82.3em 5.6px,82.3em 5px,82.3em 24px,82.3em 20px,82.3em 34px,82.3em 16px,82.3em 48px,82.3em 58px,82.3em 20px,82.3em 18px,82.3em 22px,82.3em 20px,82.3em 16px,82.3em 16px,82.3em 22px,82.3em 40px,82.3em 42px,82.3em 22px,82.3em 20px,82.3em 10px,82.3em 8.6px,127.8em 16px,127.8em 14px,127.8em 10px,127.8em 7.4px,127.8em 4.2px,127.8em 28px,127.8em 16px,127.8em 34px,127.8em 34px,127.8em 36px,127.8em 12px,127.8em 14px,127.8em 14px,127.8em 9px,127.8em 10px,127.8em 8.6px,127.8em 28px,127.8em 28px,127.8em 14px,127.8em 6.6px,127.8em 8.6px,127.8em 9.6px,127.8em 22px,127.8em 22px,127.8em 7.2px,127.8em 6.4px,127.8em 5px,127.8em 7.2px,82.1em 18px,82.1em 16px,82.1em 20px,82.1em 8.6px,82.1em 5.4px,82.1em 9.6px,82.1em 6.4px,82.1em 6.6px,82.1em 6.8px,82.1em 7.4px,82.1em 3.6px,82.1em 3.8px,82.1em 20px,82.1em 16px,82.1em 22px,82.1em 20px,82.1em 10px,82.1em 38px,82.1em 42px,82.1em 12px,82.1em 10px,82.1em 10px,82.1em 10px,82.1em 30px,82.1em 20px,82.1em 40px,82.1em 44px,82.1em 14px,82.1em 12px,82.1em 14px,82.1em 14px,82.1em 14px,82.1em 18px,82.1em 14px,82.3em 18px,82.3em 14px,82.3em 10px,82.3em 9.4px,82.3em 9px,82.3em 6px,82.3em 7px,82.3em 5.2px,82.3em 5px,82.3em 3.4px,82.3em 18px,82.3em 14px,82.3em 24px,82.3em 12px,82.3em 36px,82.3em 38px,82.3em 12px,82.3em 18px,82.3em 18px,82.3em 12px,82.3em 12px,82.3em 26px,82.3em 30px,82.3em 14px,82.3em 7px,82.3em 9px,82.3em 20px,82.3em 22px,82.3em 8.6px,82.3em 6.8px,82.3em 12px,82.3em 14px,82.3em 3.2px,82.3em 3.4px,82.3em 4.8px,82.3em 5.6px,82.1em 12px,82.1em 10px,82.1em 7.8px,82.1em 7.4px,82.1em 4px,82.1em 14px,82.1em 8.6px,82.1em 26px,82.1em 30px,82.1em 14px,82.1em 7.8px,82.1em 10px,82.1em 20px,82.1em 26px,82.1em 9px,82.1em 5px,82.1em 7.4px,82.1em 8.4px,82.1em 16px,82.1em 18px,82.1em 6.2px,82.1em 4.8px,156.6em 14px,156.6em 9.8px,156.6em 16px,156.6em 20px,156.6em 9.8px,156.6em 30px,156.6em 20px,100% 64px,104.8em 17.7px,76.9em 22.4px,92.6em 17.3px,104.4em 27.1px,109.1em 12px,109.1em 7.4px,109.1em 8.4px,109.1em 2.6px,109.1em 12px,109.1em 8px,109.1em 24px,109.1em 28px,109.1em 7.4px,109.1em 9.2px,109.1em 7px,109.1em 14px,109.1em 16px,109.1em 18px,109.1em 5px,109.1em 4.4px,109.1em 5.2px,163em 7px,163em 7px,163em 8px,163em 14px,161.8em 6.8px,161.8em 14px,161.8em 2.6px,161.8em 12px,161.8em 8px,161.8em 14px,161.8em 26px,161.8em 30px,161.8em 8px,161.8em 10px,161.8em 9px,161.8em 10px,161.8em 10px,163em 26px,163em 14px,163em 14px,163em 7.4px,163em 6.8px,163em 26px,163em 40px,163em 24px,163em 50px,163em 56px,163em 58px,163em 24px,163em 26px,163em 24px,163em 20px,163em 30px,163em 30px,163em 34px,163em 26px,163em 28px,88.8em 16px,88.8em 10px,88.8em 8.2px,88.8em 4.6px,88.8em 18px,88.8em 8.6px,88.8em 32px,88.8em 36px,88.8em 16px,88.8em 9.4px,88.8em 12px,88.8em 22px,88.8em 22px,88.8em 7.2px,88.8em 14px,109.1em 26px,109.1em 20px,109.1em 14px,109.1em 9px,109.1em 8px,109.1em 6.4px,109.1em 28px,109.1em 30px,109.1em 20px,109.1em 54px,109.1em 56px,109.1em 28px,109.1em 22px,109.1em 14px,109.1em 18px,109.1em 42px,109.1em 46px,109.1em 18px,109.1em 16px,109.1em 18px,109.1em 18px,109.1em 6.6px,109.1em 8.2px,161.8em 24px,161.8em 12px,161.8em 6.6px,161.8em 5.4px,161.8em 26px,161.8em 28px,161.8em 16px,161.8em 50px,161.8em 56px,161.8em 22px,161.8em 24px,161.8em 18px,161.8em 18px,161.8em 28px,161.8em 12px,161.8em 26px,161.8em 16px,88.8em 24px,88.8em 26px,88.8em 16px,88.8em 48px,88.8em 26px,88.8em 6.8px,98.7em 18px,98.7em 12px,98.7em 7.4px,98.7em 4.2px,98.7em 4.2px,98.7em 18px,98.7em 18px,98.7em 10px,98.7em 34px,98.7em 36px,98.7em 14px,98.7em 9.6px,98.7em 14px,98.7em 22px,98.7em 24px,98.7em 7px,98.7em 8.2px,98.7em 12px,98.7em 8.6px,161.8em 16px,161.8em 2.8px,161.8em 20px,161.8em 12px,161.8em 30px,161.8em 34px,161.8em 10px,161.8em 6.8px,161.8em 20px,161.8em 12px,161.8em 14px,161.8em 4.2px,163em 20px,163em 12px,163em 3.8px,163em 18px,163em 9.8px,163em 40px,163em 44px,163em 14px,163em 12px,163em 14px,163em 26px,163em 30px,163em 12px,163em 7.8px,163em 8px,163em 20px,109.1em 16px,109.1em 12px,109.1em 7.8px,109.1em 4.4px,109.1em 22px,109.1em 12px,109.1em 32px,109.1em 38px,109.1em 16px,109.1em 12px,109.1em 24px,109.1em 26px,109.1em 7px,109.1em 9.2px,109.1em 10px,81.2em 6.2px,81.2em 7.4px,81.2em 8px,81.2em 12px,81.2em 12px,81.2em 2.8px,81.2em 3px,81.2em 3.6px,81.2em 6.6px,81.2em 6.8px,81.2em 7.8px,81.2em 2.2px,81.2em 1.6px,81.2em 1.6px,81.2em 20px,81.2em 16px,81.2em 10px,81.2em 5.6px,81.2em 22px,81.2em 22px,81.2em 14px,81.2em 42px,81.2em 42px,81.2em 20px,81.2em 14px,81.2em 30px,81.2em 36px,81.2em 9.2px,81.2em 16px,81.2em 7.4px,81.2em 5.4px,81.2em 6px,81.2em 8.2px,81.2em 9.6px,98.7em 26px,98.7em 16px,98.7em 26px,98.7em 24px,98.7em 14px,98.7em 50px,98.7em 34px,98.7em 16px,117.1em 20px,117.1em 14px,117.1em 10px,117.1em 7px,117.1em 5.8px,117.1em 3.8px,117.1em 20px,117.1em 22px,117.1em 10px,117.1em 38px,117.1em 46px,117.1em 20px,117.1em 14px,117.1em 26px,117.1em 30px,117.1em 14px,117.1em 7.8px,117.1em 12px,117.1em 26px,117.1em 28px,117.1em 8.6px,117.1em 6.2px,113.6em 9.8px,113.6em 10px,113.6em 14px,113.6em 8.8px,113.6em 9px,113.6em 7.2px,113.6em 4px,113.6em 16px,113.6em 14px,113.6em 8px,113.6em 20px,113.6em 18px,113.6em 22px,113.6em 30px,113.6em 14px,113.6em 14px,113.6em 18px,113.6em 6.6px,112em 8.4px,112em 14px,112em 9.6px,112em 9px,112em 5px,112em 14px,112em 12px,112em 8px,112em 16px,112em 10px,112em 26px,112em 18px,112em 20px,112em 10px,117.1em 14px,117.1em 8.8px,117.1em 7px,117.1em 4px,117.1em 18px,117.1em 10px,117.1em 28px,117.1em 30px,117.1em 14px,117.1em 12px,117.1em 18px,117.1em 20px,117.1em 18px,117.1em 4.2px,117.1em 4.8px,117.1em 5.4px,117.1em 22px,117.1em 24px,117.1em 6.6px,117.1em 7px,83.6em 9.2px,83.6em 14px,83.6em 8.8px,83.6em 10px,83.6em 6px,83.6em 14px,83.6em 14px,83.6em 8.6px,83.6em 12px,83.6em 18px,83.6em 18px,83.6em 26px,83.6em 20px,83.6em 22px,83.6em 14px,83.6em 12px,83.6em 7.4px,112em 12px,112em 10px,112em 22px,112em 12px,112em 26px,112em 26px,112em 28px,112em 22px,112em 24px,112em 22px,112em 6.8px,112em 20px,112em 20px,112em 4.2px,112em 6.4px,112em 8.8px,112em 9.2px,112em 9.6px,112em 2.6px,112em 3px,83.6em 16px,83.6em 12px,83.6em 3px,83.6em 22px,83.6em 14px,83.6em 32px,83.6em 34px,83.6em 10px,83.6em 22px,83.6em 22px,83.6em 6.6px,83.6em 20px,83.6em 24px,83.6em 6.8px,83.6em 5.2px,83.6em 7.4px,81.2em 16px,81.2em 9.6px,81.2em 16px,81.2em 12px,81.2em 10px,113.6em 6px,113.6em 6.4px,113.6em 8px,113.6em 12px,113.6em 9px,100% 100px,127.4em 18px,127.4em 12px,127.4em 30px,127.4em 18px,127.4em 20px,127.4em 20px,127.4em 6.4px,91.5em 20px,91.5em 12px,91.5em 30px,91.5em 22px,91.5em 16px,127.4em 24px,127.4em 24px,127.4em 16px,127.4em 48px,127.4em 36px,127.4em 28px,86.5em 16px,86.5em 8px,86.5em 18px,86.5em 16px,86.5em 12px,86.5em 12px,86.5em 6.6px,103.5em 7.4px,103.5em 8px,103.5em 12px,103.5em 14px,103.5em 8.6px,103.5em 9.6px,101.8em 10px,101.8em 8px,101.8em 14px,101.8em 14px,101.8em 12px,91.5em 26px,91.5em 28px,91.5em 14px,91.5em 50px,91.5em 34px,91.5em 38px,101.8em 26px,101.8em 14px,101.8em 38px,101.8em 28px,101.8em 22px,101.8em 24px,101.8em 20px,101.8em 7.8px,86.5em 20px,86.5em 20px,86.5em 14px,86.5em 40px,86.5em 22px,86.5em 18px,86.5em 9.6px,103.5em 22px,103.5em 10px,103.5em 30px,103.5em 22px,103.5em 18px,103.5em 18px,103.5em 20px,103.5em 16px,103.5em 6px,93.9em 16px,93.9em 14px,93.9em 8px,93.9em 14px,93.9em 12px,93.9em 30px,93.9em 26px,93.9em 12px,91.8em 28px,91.8em 18px,91.8em 40px,91.8em 24px,91.8em 28px,91.8em 28px,91.8em 32px,91.8em 7.4px,159.3em 12px,159.3em 14px,159.3em 8px,159.3em 14px,159.3em 14px,159.3em 24px,159.3em 14px,93.9em 22px,93.9em 12px,93.9em 22px,93.9em 16px,93.9em 8.6px,148.2em 12px,148.2em 12px,148.2em 8px,148.2em 18px,148.2em 16px,148.2em 22px,148.2em 12px,103.5em 14px,103.5em 8px,103.5em 20px,103.5em 16px,103.5em 12px,103.5em 10px,101.8em 20px,101.8em 12px,101.8em 22px,101.8em 22px,101.8em 14px,101.8em 12px,148.2em 7.4px,148.2em 8px,148.2em 9.2px,148.2em 20px,148.2em 10px,148.2em 24px,148.2em 14px,159.3em 6.6px,159.3em 7px,159.3em 8px,159.3em 14px,91.8em 22px,91.8em 14px,91.8em 26px,91.8em 16px,91.8em 16px,91.8em 22px,100% 60px,97.1em 16px,97.1em 8.6px,97.1em 18px,97.1em 24px,97.1em 16px,97.1em 34px,97.1em 18px,97.1em 36px,97.1em 36px,140.1em 12px,140.1em 14px,140.1em 16px,140.1em 16px,140.1em 10px,140.1em 9px,140.1em 22px,140.1em 26px,140.1em 24px,111.4em 7.6px,111.4em 9px,111.4em 14px,111.4em 14px,111.4em 10px,111.4em 18px,111.4em 16px,111.4em 18px,111.4em 14px,111.4em 22px,101.6em 14px,101.6em 7.8px,101.6em 18px,101.6em 20px,101.6em 20px,101.6em 28px,101.6em 16px,101.6em 12px,101.6em 24px,84.1em 9.8px,84.1em 9.8px,84.1em 16px,84.1em 14px,84.1em 8.6px,84.1em 20px,84.1em 20px,86.4em 12px,86.4em 7.8px,86.4em 12px,86.4em 14px,86.4em 14px,86.4em 22px,86.4em 16px,82.8em 9.2px,82.8em 8.4px,82.8em 14px,82.8em 10px,82.8em 16px,82.8em 9.8px,82.8em 18px,82.8em 16px,82.8em 26px,100% 170px;
  background-position: 0 0,52.5em 23.8px,134.5em 18.6px,64em 25.5px,43.5em 11.6px,105em 31px,105em 28px,105em 49px,105em 50.8px,105em 44px,105em 38px,105em 33.5px,105em 37.1px,105em 40.9px,105em 32.5px,105em 11px,105em 16px,105em 7px,105em 6px,105em 4px,105em -3px,105em 32px,105em 38px,105em 42px,105em 33px,105em 14px,105em 23px,105em 33px,105em 11px,105em 0,105em 34px,105em 31px,105em 29px,105em 21px,105em 13px,67em 26px,67em 18px,67em 19px,67em 16px,67em 32.3px,67em 33.1px,67em 22.1px,67em 14px,67em 5px,67em 9px,67em 8px,67em 10px,67em 3px,67em 23px,67em 15.2px,67em 0,67em 1px,67em 28px,67em 27px,67em 5px,67em 4px,67em 22px,67em 5px,30em 40px,30em 28px,30em 27px,30em 71px,30em 64px,30em 66px,30em 37px,30em 45px,30em 21.6px,30em 52px,30em 46px,30em 50.7px,30em 9px,30em 13px,30em 9px,30em 7px,30em 5px,30em -1px,30em -10px,30em 53px,30em 47px,30em 35px,30em 42px,30em 52px,30em 35px,30em 6px,30em 24px,30em 22px,30em 1px,30em 31px,30em 29px,30em 6px,30em 13px,67em 47px,67em 35px,67em 29px,67em 73px,67em 73px,67em 62px,67em 53px,67em 31px,67em 23.1px,67em 55px,67em 55.6px,67em 47.4px,67em 19px,67em 17px,67em 8px,67em 6px,67em 8px,67em -5px,67em 49px,67em 57px,67em 56px,67em 41px,67em 32px,67em 46px,67em 10px,67em 1px,67em 42px,67em 32px,67em 22px,67em 8px,67em 20px,67em 8px,67em 18px,105em 31px,105em 28px,105em 24px,105em 57px,105em 57px,105em 51px,105em 35px,105em 5px,105em 12px,105em 8px,105em 8px,105em -4px,105em 40px,105em 45px,105em 39px,105em 36px,105em 7px,105em 5px,105em 25px,105em 8px,105em 27.4px,81.5em 19px,81.5em 18.1px,81.5em 21px,81.5em 21.1px,81.5em 30px,81.5em 23.4px,81.5em 26px,81.5em 12px,81.5em 11px,81.5em 12px,81.5em 9px,81.5em 16px,81.5em 10px,81.5em 7px,81.5em 5px,81.5em 24px,81.5em 15.5px,81.5em 20.7px,81.5em 26.1px,81.5em 26.4px,81.5em 19.8px,34.5em 19.5px,34.5em 18.5px,34.5em 21px,34.5em 21px,34.5em 25.4px,34.5em 15px,34.5em 13.9px,34.5em 14px,34.5em 13px,34.5em 14px,34.5em 8px,34.5em 10px,34.5em 18.9px,34.5em 22.4px,34.5em 26.1px,34.5em 25.8px,34.5em 22.3px,34.5em 16.1px,81.5em 48px,81.5em 34px,81.5em 31px,81.5em 72px,81.5em 70px,81.5em 59px,81.5em 49px,81.5em 37.6px,81.5em 57.3px,81.5em 54.9px,81.5em 43.9px,81.5em 26px,81.5em 19px,81.5em 17px,81.5em 12px,81.5em 11px,81.5em 17px,81.5em 1px,81.5em 45px,81.5em 59px,81.5em 56px,81.5em 46px,81.5em 33px,81.5em 44px,81.5em 13px,81.5em 5px,81.5em 39px,81.5em 37px,81.5em 28px,81.5em 12px,81.5em 6px,81.5em 28px,81.5em 19px,81.5em 26px,81.5em 32px,81.5em 12px,81.5em 11px,81.5em 24.6px,81.5em 20.6px,30em 34px,30em 30px,30em 23px,30em 56px,30em 53px,30em 49px,30em 43.5px,30em 38.8px,30em 25.7px,30em 44.2px,30em 39.8px,30em 36.4px,30em 14px,30em 15px,30em 13px,30em 12px,30em 6px,30em 2px,30em 38px,30em 45px,30em 41px,30em 33px,30em 39px,30em 33px,30em 9px,30em 6px,30em 29px,30em 34px,30em 17px,30em 28px,30em 32px,30em 10px,30em 18px,46em 24.7px,46em 14.9px,46em 14px,46em 18px,46em 11px,46em 23.7px,46em 21.3px,46em 18px,46em 16px,46em 13px,46em 18.7px,46em 21.6px,86.5em 24.1px,86.5em 24px,86.5em 29px,86.5em 24px,86.5em 24.1px,86.5em 29px,86.5em 37px,86.5em 40px,86.5em 33px,86.5em 24.8px,86.5em 18.8px,86.5em 17px,86.5em 14px,86.5em 14px,86.5em 16px,86.5em 14px,86.5em 14px,86.5em 15px,86.5em 14px,86.5em 19px,86.5em 20px,86.5em 10px,86.5em 19px,86.5em 9px,86.5em 17px,86.5em 17px,86.5em 29px,86.5em 20px,86.5em 15px,86.5em 13px,86.5em 19px,67em 37px,67em 32px,67em 56px,67em 56px,67em 56.3px,67em 45px,67em 39px,67em 43.4px,67em 46.6px,67em 14px,67em 16px,67em 14px,67em 13px,67em 6px,67em 1px,67em 34px,67em 41px,67em 45px,67em 47px,67em 31px,67em 10px,67em 7px,67em 32px,67em 35px,67em 22px,67em 27px,67em 35px,46em 40px,46em 35px,46em 27px,46em 61px,46em 56px,46em 53.6px,46em 47px,46em 38.5px,46em 46.9px,46em 41.9px,46em 17px,46em 22px,46em 11px,46em 14px,46em 13px,46em 10px,46em 5px,46em 42px,46em 43px,46em 48px,46em 43px,46em 41px,46em 46px,46em 17px,46em 10px,46em 42px,46em 33.2px,46em 26px,46em 6px,46em 9px,46em 22.2px,46em 29px,46em 32px,46em 16px,46em 35.5px,46em 18px,46em 20px,46em 25px,46em 22.5px,20.5em 24px,20.5em 23.3px,20.5em 28px,20.5em 26px,20.5em 30.6px,20.5em 26.2px,20.5em 39px,20.5em 37px,20.5em 31px,20.5em 31px,20.5em 28px,20.5em 26.6px,20.5em 27.5px,20.5em 16px,20.5em 16.8px,20.5em 13px,20.5em 16px,20.5em 17px,20.5em 16px,20.5em 14px,20.5em 17px,20.5em 22px,20.5em 17px,20.5em 14px,20.5em 19.9px,20.5em 19px,20.5em 10px,20.5em 19px,20.5em 29px,20.5em 25px,20.5em 20px,20.5em 13px,20.5em 19px,20.5em 22px,20.5em 19px,86.5em 49px,86.5em 30px,86.5em 32px,86.5em 67.2px,86.5em 66.5px,86.5em 63px,86.5em 41.7px,86.5em 58.6px,86.5em 57.7px,86.5em 51.4px,86.5em 33px,86.5em 17px,86.5em 15px,86.5em 13px,86.5em 27px,86.5em 9px,86.5em 47px,86.5em 58px,86.5em 59px,86.5em 52px,86.5em 38px,86.5em 12px,86.5em 9px,86.5em 34px,86.5em 18px,86.5em 30.3px,86.5em 32px,86.5em 18px,86.5em 11px,86.5em 31.4px,86.5em 26.2px,86.5em 18.8px,81.5em 41px,81.5em 34px,81.5em 25px,81.5em 57.7px,81.5em 52.1px,81.5em 50px,81.5em 45.5px,81.5em 39.8px,81.5em 27.9px,81.5em 48.2px,81.5em 43px,81.5em 39.2px,81.5em 24px,81.5em 21px,81.5em 17px,81.5em 17px,81.5em 19px,81.5em 6px,81.5em 40px,81.5em 48px,81.5em 44px,81.5em 32px,81.5em 39px,81.5em 17px,81.5em 12px,81.5em 37px,81.5em 34px,81.5em 27px,81.5em 14px,81.5em 21px,81.5em 17px,81.5em 16px,81.5em 26.3px,81.5em 23.3px,81.5em 19.4px,34.5em 51px,34.5em 45px,34.5em 69px,34.5em 64.7px,34.5em 65.8px,34.5em 58px,34.5em 53px,34.5em 58.3px,34.5em 54.8px,34.5em 56.8px,34.5em 34px,34.5em 30px,34.5em 16px,34.5em 16px,34.5em 27px,34.5em 5px,34.5em 49px,34.5em 57px,34.5em 59px,34.5em 56px,34.5em 19px,34.5em 32px,34.5em 39px,34.5em 25px,34.5em 11px,34.5em 48px,34.5em 43px,34.5em 27px,34.5em 23.9px,20.5em 49px,20.5em 34px,20.5em 36px,20.5em 59.3px,20.5em 51.9px,20.5em 17px,20.5em 17px,20.5em 31px,20.5em 22px,20.5em 12px,20.5em 48px,20.5em 53px,20.5em 52px,20.5em 39.4px,20.5em 45px,20.5em 39.9px,20.5em 20px,20.5em 15px,20.5em 32px,20.5em 22.9px,20.5em 26.4px,20.5em 31.6px,20.5em 25px,20.5em 16px,20.5em 29.1px,20.5em 26px,20.5em 22.3px,20.5em 28.7px,48em 31px,48em 29px,48em 35px,48em 26.9px,48em 46.1px,48em 39.5px,48em 50.1px,48em 49.2px,48em 45.1px,48em 26.6px,48em 43.6px,48em 42.5px,48em 16px,48em 18px,48em 19px,48em 19px,48em 19px,48em 11px,48em 12px,48em 32px,48em 42px,48em 34px,48em 24px,48em 15px,48em 30px,48em 15px,48em 11px,48em 43px,48em 45px,48em 36px,48em 33px,48em 39px,48em 18px,48em 20px,34.5em 44px,34.5em 37px,34.5em 32px,34.5em 56.3px,34.5em 52.6px,34.5em 50.3px,34.5em 45.8px,34.5em 46.9px,34.5em 43.5px,34.5em 44.4px,34.5em 31px,34.5em 27px,34.5em 20px,34.5em 20px,34.5em 26px,34.5em 15px,34.5em 45px,34.5em 48px,34.5em 44px,34.5em 39px,34.5em 31px,34.5em 24px,34.5em 16px,34.5em 39px,34.5em 30.3px,34.5em 34.2px,34.5em 22px,34.5em 18px,34.5em 30.8px,34.5em 26.3px,34.5em 21px,34.5em 20px,34.5em 24px,34.5em 26.4px,34.5em 27.9px,34.5em 27px,48em 32px,48em 29px,48em 26.5px,48em 40.1px,48em 32.9px,48em 21px,48em 20.9px,48em 19px,48em 16px,48em 34px,48em 35.6px,48em 35px,48em 19px,48em 16px,48em 32.3px,48em 24.8px,48em 27.2px,48em 32.1px,48em 18px,48em 19px,48em 29.3px,48em 25.8px,46em 32px,46em 29.8px,46em 20px,46em 22px,46em 21.5px,46em 17px,46em 20px,0 10px,74.5em 44.5px,20em 42.7px,86em 37.2px,16em 43.3px,51.5em 48px,51.5em 45px,51.5em 45.6px,51.5em 51.8px,51.5em 39px,51.5em 39px,51.5em 36px,51.5em 34px,51.5em 52.8px,51.5em 52.2px,51.5em 42px,51.5em 38px,51.5em 38px,51.5em 37px,51.5em 41.6px,51.5em 49.7px,51.5em 48.9px,77.5em 46.6px,77.5em 41.3px,77.5em 40.2px,77.5em 40px,138em 47.5px,138em 48px,138em 54.6px,138em 41px,138em 41.2px,138em 41px,138em 36px,138em 36px,138em 44.4px,138em 54px,138em 55px,138em 41px,138em 41px,77.5em 84px,77.5em 70px,77.5em 101px,77.5em 88.7px,77.5em 87.2px,77.5em 66px,77.5em 40px,77.5em 39px,77.5em 60px,77.5em 45px,77.5em 31px,77.5em 79px,77.5em 90px,77.5em 88px,77.5em 79px,77.5em 55px,77.5em 47px,77.5em 37px,77.5em 41px,77.5em 38px,90em 58px,90em 58px,90em 69.6px,90em 61.4px,90em 42px,90em 42.2px,90em 42px,90em 36px,90em 62px,90em 58.3px,90em 58px,90em 46px,90em 40px,90em 45.5px,90em 41px,51.5em 68px,51.5em 65px,51.5em 86px,51.5em 79.7px,51.5em 71.4px,51.5em 71.8px,51.5em 48px,51.5em 42px,51.5em 40px,51.5em 41px,51.5em 33px,51.5em 73px,51.5em 73px,51.5em 49px,51.5em 69px,51.5em 43px,51.5em 35px,51.5em 71px,51.5em 63px,51.5em 43px,51.5em 41px,51.5em 52.1px,51.5em 51.1px,138em 67px,138em 84px,138em 72px,138em 68.1px,138em 48px,138em 43px,138em 42px,138em 42px,138em 33px,138em 64px,138em 73px,138em 69px,138em 68px,138em 42px,138em 55px,138em 40px,138em 47px,90em 63px,90em 46px,90em 44px,90em 39px,90em 45px,90em 54.2px,36em 61px,36em 55px,36em 73.7px,36em 66.2px,36em 61.1px,36em 48px,36em 46px,36em 46px,36em 44px,36em 41px,36em 67px,36em 62.4px,36em 62px,36em 45px,36em 43px,36em 58.4px,36em 48.6px,36em 47px,36em 49.1px,138em 67px,138em 61.7px,138em 47px,138em 46px,138em 52px,138em 41px,138em 62px,138em 50.3px,138em 45px,138em 46px,138em 45px,138em 49.4px,77.5em 61px,77.5em 60px,77.5em 66.8px,77.5em 48px,77.5em 47.5px,77.5em 41px,77.5em 39px,77.5em 67px,77.5em 68px,77.5em 67px,77.5em 47px,77.5em 43px,77.5em 63px,77.5em 51px,77.5em 61.8px,77.5em 47px,51.5em 72px,51.5em 67px,51.5em 82.8px,51.5em 75.1px,51.5em 49px,51.5em 48px,51.5em 56px,51.5em 42px,51.5em 76px,51.5em 66px,51.5em 55px,51.5em 45px,51.5em 51.4px,51.5em 58.8px,51.5em 48px,39.5em 57.4px,39.5em 50.7px,39.5em 49.6px,39.5em 51px,39.5em 49px,39.5em 52.8px,39.5em 57.5px,39.5em 57.1px,39.5em 53.8px,39.5em 51.9px,39.5em 49.6px,39.5em 55.9px,39.5em 55.3px,39.5em 52.4px,39.5em 68px,39.5em 58px,39.5em 81px,39.5em 70.9px,39.5em 52px,39.5em 49px,39.5em 49px,39.5em 46px,39.5em 44px,39.5em 72px,39.5em 70px,39.5em 43px,39.5em 44px,39.5em 53.6px,39.5em 48px,39.5em 62.3px,39.5em 64.1px,39.5em 61.2px,39.5em 56.4px,39.5em 51.6px,36em 66px,36em 64px,36em 48px,36em 49px,36em 49px,36em 41px,36em 46px,36em 50px,31.5em 70px,31.5em 69px,31.5em 83px,31.5em 76.9px,31.5em 72.6px,31.5em 70.4px,31.5em 57px,31.5em 50px,31.5em 50px,31.5em 52px,31.5em 41px,31.5em 74px,31.5em 71px,31.5em 56px,31.5em 45px,31.5em 70px,31.5em 54.1px,31.5em 63px,31.5em 47px,31.5em 47px,31.5em 64.7px,31.5em 55.2px,76.5em 61.7px,76.5em 62px,76.5em 64px,76.5em 60.3px,76.5em 65.6px,76.5em 72.2px,76.5em 65px,76.5em 52px,76.5em 53px,76.5em 52.4px,76.5em 52px,76.5em 57px,76.5em 51px,76.5em 48px,76.5em 61px,76.5em 66px,76.5em 51px,76.5em 54.7px,61.5em 60.6px,61.5em 61px,61.5em 59.3px,61.5em 63.5px,61.5em 54.4px,61.5em 51px,61.5em 53px,61.5em 52.6px,61.5em 53px,61.5em 53px,61.5em 48px,61.5em 55px,61.5em 49px,61.5em 52px,31.5em 71px,31.5em 70.1px,31.5em 80.2px,31.5em 73.1px,31.5em 53px,31.5em 53px,31.5em 57px,31.5em 49px,31.5em 74px,31.5em 67px,31.5em 61px,31.5em 55px,31.5em 52px,31.5em 60.9px,31.5em 67px,31.5em 56px,31.5em 49px,31.5em 50px,31.5em 65.3px,31.5em 56.4px,22em 62.7px,22em 64px,22em 64.9px,22em 67px,22em 56.1px,22em 54px,22em 54px,22em 53.4px,22em 53px,22em 54px,22em 57px,22em 51px,22em 56px,22em 57px,22em 52px,22em 53px,22em 55.6px,61.5em 80px,61.5em 73px,61.5em 54px,61.5em 54px,61.5em 66px,61.5em 59px,61.5em 51px,61.5em 62px,61.5em 56px,61.5em 52px,61.5em 71.1px,61.5em 57px,61.5em 52px,61.5em 58.4px,61.5em 63px,61.5em 58.8px,61.5em 56.6px,61.5em 54.4px,61.5em 62.5px,61.5em 60.4px,22em 78px,22em 69px,22em 70.8px,22em 55px,22em 53px,22em 61px,22em 50px,22em 72px,22em 58px,22em 53px,22em 58.6px,22em 52px,22em 51px,22em 67.5px,22em 58.8px,22em 59.9px,39.5em 55px,39.5em 55.3px,39.5em 55px,39.5em 56px,39.5em 56px,76.5em 67.2px,76.5em 62px,76.5em 60.8px,76.5em 61px,76.5em 61px,0 10px,55.5em 58px,55.5em 57px,55.5em 54px,55.5em 64px,55.5em 67px,55.5em 55px,55.5em 64.1px,66.5em 59px,66.5em 59px,66.5em 55px,66.5em 68px,66.5em 60px,55.5em 76px,55.5em 60px,55.5em 59px,55.5em 52px,55.5em 56px,55.5em 58px,82em 62px,82em 62.4px,82em 62px,82em 67px,82em 62px,82em 61px,82em 68.3px,106.5em 64.1px,106.5em 63.1px,106.5em 62px,106.5em 62px,106.5em 63px,106.5em 62.7px,41em 65px,41em 63.6px,41em 63px,41em 62px,41em 62px,66.5em 85px,66.5em 63px,66.5em 63px,66.5em 61px,66.5em 62px,66.5em 58px,41em 64px,41em 63px,41em 60px,41em 67px,41em 80px,41em 63px,41em 62px,41em 67.8px,82em 81px,82em 65px,82em 64px,82em 61px,82em 65px,82em 64px,82em 65px,106.5em 66px,106.5em 66px,106.5em 62px,106.5em 70px,106.5em 74px,106.5em 66px,106.5em 65px,106.5em 65px,106.5em 71.6px,23.5em 77px,23.5em 67px,23.5em 66.7px,23.5em 67px,23.5em 67px,23.5em 62px,23.5em 68px,23.5em 67px,38em 66px,38em 64px,38em 60px,38em 71px,38em 76px,38em 66px,38em 61px,38em 79.2px,51em 78px,51em 67px,51em 67.3px,51em 66px,51em 66px,51em 66px,51em 67px,23.5em 68px,23.5em 68px,23.5em 66px,23.5em 69px,23.5em 72.6px,94em 79px,94em 70px,94em 69.3px,94em 68px,94em 69px,94em 69px,94em 69px,106.5em 71px,106.5em 70.5px,106.5em 69px,106.5em 70px,106.5em 70px,106.5em 71px,41em 71px,41em 70px,41em 70px,41em 68px,41em 70px,41em 71px,94em 72.4px,94em 71.3px,94em 71.8px,94em 72px,94em 72px,94em 69px,94em 72px,51em 79.6px,51em 73.9px,51em 72.8px,51em 73px,38em 73px,38em 72px,38em 71px,38em 79px,38em 86px,38em 71px,0 40px,80.5em 91px,80.5em 84.8px,80.5em 76px,80.5em 75px,80.5em 75px,80.5em 75px,80.5em 76px,80.5em 75px,80.5em 75px,141.5em 83px,141.5em 85px,141.5em 74px,141.5em 72px,141.5em 73px,141.5em 72.7px,141.5em 73px,141.5em 73px,141.5em 73px,52.5em 87.5px,52.5em 88.5px,52.5em 79px,52.5em 80px,52.5em 81px,52.5em 78px,52.5em 80px,52.5em 80px,52.5em 81px,52.5em 80px,19em 81px,19em 76.3px,19em 67px,19em 66px,19em 66px,19em 68px,19em 69px,19em 70px,19em 68px,42em 79.7px,42em 79.7px,42em 68px,42em 72px,42em 71.2px,42em 70px,42em 70px,66.5em 88px,66.5em 85.4px,66.5em 78px,66.5em 78px,66.5em 76px,66.5em 78px,66.5em 78px,17.5em 87.4px,17.5em 86.9px,17.5em 80px,17.5em 78px,17.5em 77px,17.5em 79.2px,17.5em 79px,17.5em 79px,17.5em 78px,0 0;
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