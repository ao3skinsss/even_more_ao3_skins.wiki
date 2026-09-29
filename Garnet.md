```css

:root {
  --velvet: #430d2c;
  --velvet-2: #570439;
  --band: #4f0a34;
  --well: #3a0d27;
  --ru-bright: #df3a54;
  --facet: #ff738a;
  --glint: #ffc6d5;
  --gold: #e09488;
  --gold-light: #ffccbf;
  --gold-deep: #8e5952;
  --ivory: #f7ded8;
  --text: #eacdc6;
  --muted: #c7abb7;
  --blush: #f8b1bd;
  --mauve: #d2adbe;
  --topaz: #eba76a;
  --foil: linear-gradient(180deg, #fff2ef 0%, #ffdbd0 25%, #ffd2c6 30%, #f3aa9c 46%, #b3736b 50%, #b8776f 52%, #bf7c73 57%, #bd7a71 60%, #ffbcad 78%, #ffc3b5 80%, #ffece6 100%);
  --rule: linear-gradient(90deg, rgba(255, 150, 140, 0) 0, rgba(255, 150, 140, 0.3) 28%, rgba(255, 226, 216, 0.95) 50%, rgba(255, 150, 140, 0.3) 72%, rgba(255, 150, 140, 0) 100%);
  --rule-soft: linear-gradient(90deg, rgba(255, 150, 140, 0) 0, rgba(255, 170, 160, 0.16) 25%, rgba(255, 200, 190, 0.36) 50%, rgba(255, 170, 160, 0.16) 75%, rgba(255, 150, 140, 0) 100%);
  --spark-core: radial-gradient(circle closest-side, rgba(255, 248, 244, 1) 0, rgba(255, 190, 170, 0.8) 40%, rgba(255, 120, 100, 0) 100%);
  --spark-halo: radial-gradient(ellipse closest-side, rgba(255, 90, 80, 0.45), rgba(223, 40, 60, 0.18) 55%, rgba(223, 40, 60, 0) 100%);
  --ember: radial-gradient(circle closest-side, rgba(255, 214, 200, 0.95) 0, rgba(255, 110, 90, 0.8) 30%, rgba(223, 40, 60, 0.3) 64%, rgba(223, 40, 60, 0) 100%);
  --ember-hot: radial-gradient(circle closest-side, #ffffff 0, rgba(255, 196, 180, 0.95) 30%, rgba(255, 80, 90, 0.45) 64%, rgba(255, 80, 90, 0) 100%);
  --inner-light: radial-gradient(ellipse 80% 110% at 50% 100%, rgba(255, 120, 86, 0.95) 0, rgba(213, 27, 40, 0.75) 45%, rgba(130, 10, 30, 0) 100%), linear-gradient(180deg, #6e0a22, #82091f);
  --inner-light-hot: radial-gradient(ellipse 90% 125% at 50% 100%, rgba(255, 150, 110, 1) 0, rgba(233, 42, 58, 0.85) 45%, rgba(150, 12, 36, 0) 100%), linear-gradient(180deg, #7c0c27, #960b25);
  --soft-pill: linear-gradient(180deg, rgba(255, 200, 200, 0.08), rgba(255, 200, 200, 0.03));
  --soft-pill-hot: linear-gradient(180deg, rgba(255, 175, 175, 0.17), rgba(255, 150, 150, 0.07));
  --glow-top: radial-gradient(ellipse 55% 150px at 50% 0, rgba(223, 58, 84, 0.16), rgba(223, 58, 84, 0) 100%);
  --edge: rgba(255, 170, 160, 0.12);
}

html {
  color-scheme: dark;
  scrollbar-color: var(--gold-deep) var(--velvet);
  accent-color: var(--ru-bright);
  -webkit-text-size-adjust: 100%;
  text-size-adjust: 100%;
}

body,
body.javascript,
body.logged-in {
  background-color: var(--velvet);
  background-image: radial-gradient(ellipse 1000px 560px at 50% -150px, rgba(223, 58, 84, 0.32), rgba(163, 47, 58, 0.11) 46%, rgba(67, 13, 44, 0) 72%), linear-gradient(180deg, #550137 0, var(--velvet) 760px);
  color: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
}

#outer,
#outer.wrapper,
#inner {
  background: transparent;
  color: var(--ivory);
}

#outer #main {
  padding: 8px 4% 56px;
  font-size: 14px;
  line-height: 1.45;
}

h1,
h2,
h3,
h4,
h5,
h6,
.heading {
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-weight: 400;
  color: var(--ivory);
}

em,
i,
cite {
  font-style: italic;
}

a,
a:link,
a:visited {
  color: var(--gold-light);
  border-bottom: none;
  text-decoration: none;
}

a:visited {
  color: #f2baae;
}

a:hover,
a:visited:hover,
a:focus {
  color: var(--glint);
}

#outer a.tag:hover,
#outer a.tag:focus,
#outer .listbox .heading a.tag:visited:hover {
  background-color: transparent;
  color: var(--glint);
}

a:active,
a:focus,
button:focus,
input:focus,
select:focus,
textarea:focus {
  outline: none;
}

#outer :focus-visible,
#outer a:focus-visible,
#outer button:focus-visible,
#outer input:focus-visible,
#outer select:focus-visible,
#outer textarea:focus-visible {
  outline: 2px solid var(--facet) !important;
  outline-offset: 2px !important;
}

::selection {
  background: rgba(223, 58, 84, 0.62);
  color: #ffffff;
}

hr {
  border: 0;
}

#outer input[type=text],
#outer input[type=password],
#outer input[type=email],
#outer input[type=search],
#outer input[type=url],
#outer input[type=number],
#outer input:not([type]),
#outer textarea,
#outer select {
  box-sizing: border-box;
  background: var(--well);
  color: var(--ivory);
  border: 1px solid rgba(255, 170, 160, 0.12);
  border-bottom: 1px solid rgba(255, 150, 140, 0.38);
  border-radius: 0;
  box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.6);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 15px;
  line-height: 1.4;
  padding: 7px 10px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

#outer input[type=text]:focus,
#outer input[type=password]:focus,
#outer input[type=email]:focus,
#outer input[type=search]:focus,
#outer input:not([type]):focus,
#outer textarea:focus,
#outer select:focus {
  background: #49062f;
  border-color: rgba(255, 115, 138, 0.45);
  border-bottom-color: var(--facet);
  box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.6), 0 6px 14px -8px rgba(223, 58, 84, 0.9);
}

#outer select {
  -webkit-appearance: none;
  appearance: none;
  padding-right: 30px;
  background-image: linear-gradient(45deg, rgba(0, 0, 0, 0) 50%, var(--gold) 50%), linear-gradient(135deg, var(--gold) 50%, rgba(0, 0, 0, 0) 50%);
  background-position: right 15px center, right 10px center;
  background-size: 5px 5px, 5px 5px;
  background-repeat: no-repeat;
  cursor: pointer;
}

#outer select option {
  background: var(--velvet-2);
  color: var(--ivory);
}

#outer textarea {
  line-height: 1.6;
  resize: vertical;
}

#outer input[type=checkbox],
#outer input[type=radio] {
  accent-color: var(--ru-bright);
  width: 15px;
  height: 15px;
  vertical-align: -2px;
}

#outer label {
  color: var(--ivory);
}

#outer fieldset,
#outer form dl,
#outer fieldset dl dl,
#outer fieldset fieldset fieldset,
#outer fieldset fieldset dl dl,
#outer dd.hideme,
#outer form blockquote.userstuff {
  background: transparent;
  border: 0;
  box-shadow: none;
}

#outer .footnote,
#outer p.footnote {
  color: var(--muted);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-style: italic;
}

#outer .datetime {
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
}

#outer #header .menu,
#outer #header .menu::before,
#outer li.blurb,
#outer li.blurb::before,
#outer #main form.filters > fieldset,
#outer #main form.filters > fieldset::before,
#outer #main dl.work.meta,
#outer #main dl.work.meta::before,
#outer #workskin,
#outer #main li.comment,
#outer #main div.post.comment fieldset,
#outer #main #kudos,
#outer #main .bookmark div.user.module,
#outer #main div.primary.header.module,
#outer #main .work.navigation .secondary,
#outer #dashboard,
#outer #dashboard .secondary,
#modal {
  --oct: linear-gradient(var(--fill), var(--fill)) padding-box;
  --rim: linear-gradient(var(--edge), var(--edge)) border-box;
  --fill: var(--band);
  --edge: rgba(255, 170, 160, 0.16);
}

#outer #header {
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
  z-index: 50;
  margin: 0 0 6px;
  padding: 10px 4% 0;
  background: transparent;
  border: 0;
  box-shadow: none;
  font-size: 14px;
}

#outer #header a,
#outer #header fieldset,
#outer #header form,
#outer #header p,
#outer #header li,
#outer #header h1 {
  background: transparent;
  border: 0;
  box-shadow: none;
}

#outer #header .clear {
  display: none;
}

#outer #header #greeting,
#outer #header #login {
  order: 1;
  align-self: stretch;
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  align-items: center;
  float: none;
  margin: 0;
  padding: 0;
}

#outer #header #greeting ul.user,
#outer #header #login ul.user {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  align-items: center;
  float: none;
  padding: 0;
  margin: 0;
}

#outer #header #greeting ul.user > li {
  float: none;
  margin: 0;
}

#outer #header #greeting ul.user > li + li::before {
  content: '';
  display: inline-block;
  width: 4px;
  height: 4px;
  margin: 0 2px;
  vertical-align: 2px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #header #greeting ul.user > li > a,
#outer #header #login a {
  display: inline-block;
  padding: 7px 10px;
  background: transparent;
  border-radius: 0;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.2em;
  line-height: 1.4;
  text-transform: uppercase;
  transition: color 0.2s ease;
}

#outer #header #greeting ul.user > li > a:hover,
#outer #header #greeting ul.user > li > a:focus,
#outer #header #greeting .dropdown:hover > a,
#outer #header #greeting .open > a {
  background: transparent;
  color: var(--glint);
  border-radius: 0;
  text-shadow: 0 0 12px rgba(255, 115, 138, 0.6);
}

#outer #header #greeting p.icon {
  float: none;
  order: 2;
  margin: 0 0 0 10px;
  padding: 0;
  width: auto;
  height: auto;
  line-height: 0;
}

#outer #header #greeting p.icon a {
  display: block;
  padding: 2px;
  background: var(--velvet);
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.28), 0 6px 14px rgba(0, 0, 0, 0.55);
}

#outer #header #greeting img.icon {
  display: block;
  width: 26px;
  height: 26px;
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.12);
}

#outer #header h1.heading {
  order: 2;
  position: relative;
  float: none;
  margin: 4px 0 0;
  padding: 164px 0 30px;
  text-align: center;
  line-height: 1;
  font-size: 14px;
  --stone-size: 12px 12px, 28px 4px, 4px 23px, 10px 10px, 20.7px 4px, 4px 17.1px, 8px 8px, 17.6px 4px, 4px 14.6px, 12px 12px, 25.9px 4px, 4px 21.3px, 10px 10px, 19.2px 4px, 4px 15.9px, 8px 8px, 16.6px 4px, 4px 13.8px, 32px 16px, 20px 9px, 14px 19px, 9px 28px, 25px 10px, 42px 12px, 6px 16px, 7px 21px, 15px 27px, 7px 9px, 22px 24px, 22px 3px, 15px 12px, 17px 9px, 5px 34px, 14px 26px, 10px 14px, 10px 6px, 7px 9px, 8px 8px, 8px 9px, 15px 10px, 18px 14px, 7px 13px, 7px 20px, 4px 10px, 9px 24px, 4px 10px, 9px 22px, 5px 8px, 8px 4px, 27px 23px, 4px 7px, 46px 4px, 43px 24px, 2px 12px, 10px 12px, 6px 6px, 2px 11px, 6px 5px, 7px 4px, 13px 22px, 3px 10px, 7px 26px, 15px 22px, 10px 4px, 5px 10px, 16px 9px, 5px 4px, 21px 35px, 3px 6px, 5px 8px, 16px 5px, 4px 8px, 34px 42px, 6px 8px, 2px 7px, 6px 14px, 25px 19px, 8px 7px, 8px 6px, 9px 22px, 10px 21px, 7px 38px, 13px 7px, 43px 24px, 22px 31px, 16px 34px, 9px 5px, 5px 10px, 7px 12px, 18px 13px, 4px 4px, 7px 38px, 6px 6px, 8px 12px, 7px 17px, 3px 9px, 4px 5px, 18px 14px, 40px 48px, 6px 5px, 3px 7px, 5px 15px, 3px 7px, 8px 20px, 31px 38px, 4px 4px, 2px 6px, 3px 4px, 6px 8px, 7px 3px, 5px 6px, 2px 7px, 22px 49px, 31px 38px, 5px 3px, 16px 26px, 11px 19px, 3px 7px, 14px 16px, 5px 18px, 11px 11px, 5px 4px, 11px 10px, 5px 4px, 6px 6px, 2px 6px, 4px 6px, 12px 14px, 3px 4px, 3px 10px, 7px 16px, 6px 4px, 5px 4px, 6px 5px, 5px 10px, 13px 15px, 14px 31px, 12px 11px, 16px 22px, 3px 9px, 7px 24px, 3px 3px, 8px 12px, 4px 4px, 4px 3px, 3px 6px, 2px 8px, 8px 17px, 10px 12px, 8px 17px, 12px 26px, 31px 38px, 13px 10px, 26px 30px, 14px 22px, 24px 43px, 6px 9px, 4px 3px, 2px 5px, 8px 6px, 9px 6px, 15px 8px, 8px 7px, 31px 34px, 25px 32px, 6px 4px, 7px 6px, 21px 15px, 22px 30px, 4px 25px, 8px 22px, 4px 6px, 5px 9px, 2px 4px, 18px 23px, 4px 2px, 22px 18px, 7px 17px, 24px 29px, 5px 2px, 1px 7px, 2px 4px, 19px 16px, 5px 5px, 38px 35px, 13px 18px, 8px 9px, 29px 30px, 9px 22px, 19px 24px, 9px 21px, 3px 11px, 10px 11px, 10px 11px, 11px 13px, 2px 7px, 34px 42px, 22px 36px, 3px 4px, 7px 6px, 3px 4px, 6px 7px, 8px 12px, 2px 3px, 3px 3px, 14px 22px, 4px 11px, 4px 5px, 4px 10px, 1px 6px, 15px 22px, 4px 3px, 11px 10px, 17px 16px, 11px 18px, 19px 16px, 11px 9px, 13px 26px, 11px 13px, 21px 20px, 13px 26px, 12px 23px, 18px 7px, 40px 18px, 4px 8px, 21px 16px, 12px 23px, 7px 19px, 13px 9px, 9px 16px, 2px 4px, 22px 36px, 7px 9px, 22px 36px, 3px 3px, 21px 20px, 5px 2px, 4px 4px, 3px 5px, 4px 5px, 21px 15px, 5px 5px, 3px 3px, 4px 9px, 7px 12px, 7px 18px, 24px 27px, 11px 21px, 18px 21px, 8px 12px, 27px 23px, 1px 5px, 1px 5px, 3px 3px, 4px 6px, 10px 11px, 5px 13px, 3px 4px, 2px 5px, 3px 3px, 5px 8px, 9px 22px, 5px 9px, 10px 27px, 6px 5px, 11px 15px, 5px 5px, 10px 9px, 8px 15px, 3px 2px, 1px 5px, 1px 5px, 6px 9px, 7px 17px, 2px 3px, 19px 11px, 17px 16px, 6px 10px, 2px 4px, 3px 3px, 4px 2px, 5px 5px, 8px 6px, 5px 3px, 23px 37px, 10px 15px, 13px 14px, 8px 18px, 29px 42px, 9px 10px, 2px 7px, 7px 26px, 16px 28px, 7px 30px, 2px 6px, 3px 2px, 2px 3px, 2px 2px, 1px 4px, 2px 3px, 12px 17px, 31px 34px, 24px 18px, 29px 30px, 15px 15px, 11px 12px, 2px 2px, 4px 2px, 27px 41px, 22px 19px, 23px 15px, 56px 32px, 26px 35px, 14px 11px, 19px 6px, 11px 8px, 5px 3px, 29px 40px, 9px 33px, 10px 29px, 11px 15px, 6px 15px, 29px 42px, 50px 57px, 4px 8px, 5px 6px, 36px 47px, 12px 17px, 36px 47px, 11px 13px, 36px 47px, 15px 22px, 36px 47px, 4px 2px, 14px 21px, 19px 24px, 11px 13px, 2px 3px, 1px 4px, 7px 38px, 2px 3px, 18px 19px, 12px 5px, 9px 4px, 2px 4px, 2px 3px, 8px 15px, 11px 26px, 3px 5px, 3px 2px, 9px 13px, 16px 34px, 13px 15px, 18px 20px, 9px 17px, 20px 30px, 2px 3px, 29px 30px, 14px 15px, 14px 15px, 10px 10px, 10px 10px, 8px 27px, 8px 27px, 10px 10px, 10px 10px, 8px 13px, 8px 13px, 7px 16px, 12px 18px, 10px 19px, 11px 11px, 6px 8px, 6px 8px, 6px 12px, 5px 12px, 6px 12px, 10px 20px, 9px 4px, 9px 4px, 25px 24px, 12px 16px, 10px 16px, 8px 10px, 15px 27px, 7px 8px, 21px 29px, 7px 8px, 21px 29px, 15px 27px, 25px 24px, 9px 19px, 21px 33px, 15px 21px, 15px 21px, 14px 16px, 21px 33px, 7px 22px, 9px 27px, 7px 22px, 9px 27px, 3px 6px, 7px 22px, 7px 22px, 3px 6px, 14px 27px, 14px 22px, 3px 6px, 3px 6px, 15px 27px, 8px 11px, 4px 4px, 19px 21px, 11px 16px, 4px 4px, 3px 5px, 3px 5px, 3px 5px, 7px 10px, 14px 27px, 13px 15px, 14px 16px, 16px 21px, 7px 10px, 8px 7px, 4px 8px, 3px 4px, 3px 4px, 9px 13px, 7px 12px, 10px 17px, 7px 7px, 9px 11px, 12px 15px, 11px 14px, 5px 7px, 9px 12px, 7px 25px, 1px 5px, 12px 15px, 1px 5px, 7px 8px, 13px 11px, 12px 22px, 11px 7px, 4px 12px, 4px 7px, 19px 23px, 13px 14px, 1px 3px, 1px 3px, 8px 9px, 12px 7px, 6px 36px, 1px 3px, 16px 36px, 1px 3px, 25px 49px, 20px 53px, 32px 29px, 35px 20px, 35px 36px, 32px 29px, 19px 53px, 25px 49px, 25px 42px, 16px 29px, 37px 29px, 31px 36px, 22px 25px, 37px 11px, 6px 52px, 25px 47px, 7px 15px, 11px 22px, 6px 6px, 6px 6px, 16px 15px, 3px 14px, 3px 14px, 5px 9px, 9px 10px, 3px 14px, 3px 14px, 5px 9px, 12px 13px, 6px 13px, 5px 7px, 5px 7px, 6px 13px, 3px 11px, 9px 19px, 17px 5px, 3px 11px, 5px 8px, 3px 11px, 5px 8px, 5px 9px, 5px 9px, 5px 6px, 11px 19px, 5px 6px, 15px 26px, 5px 6px, 11px 19px, 5px 6px, 11px 19px, 4px 8px, 6px 6px, 4px 5px, 7px 10px, 4px 5px, 33px 32px, 9px 7px, 33px 32px, 9px 7px, 20px 26px, 4px 4px, 17px 16px, 7px 2px, 5px 8px, 3px 7px, 12px 20px, 3px 7px, 18px 23px, 4px 4px, 17px 14px, 7px 31px, 15px 18px, 13px 11px, 9px 7px, 5px 8px, 12px 16px, 8px 16px, 3px 7px, 17px 16px, 8px 13px, 23px 29px, 13px 11px, 15px 18px, 9px 7px, 3px 4px, 4px 4px, 8px 13px, 3px 5px, 18px 37px, 13px 23px, 11px 14px, 2px 8px, 3px 5px, 11px 10px, 6px 13px, 3px 5px, 3px 5px, 5px 2px, 5px 2px, 3px 5px, 3px 5px, 4px 2px, 3px 5px, 17px 28px, 16px 17px, 12px 13px, 5px 20px, 7px 15px, 6px 9px, 7px 36px, 15px 28px, 14px 25px, 14px 14px, 10px 10px, 6px 9px, 15px 28px, 14px 25px, 14px 14px, 10px 9px, 20px 37px, 7px 15px, 11px 12px, 2px 2px, 15px 47px, 5px 39px, 12px 46px, 5px 39px, 14px 37px, 12px 46px, 7px 15px, 11px 12px, 18px 25px, 6px 9px, 29px 6px, 14px 34px, 6px 20px, 3px 8px, 3px 8px, 2px 3px, 6px 8px, 2px 3px, 3px 8px, 39px 56px, 54px 51px, 39px 56px, 37px 78px, 39px 56px, 54px 51px, 39px 56px, 27px 76px, 16px 17px, 12px 15px, 10px 13px, 8px 13px, 14px 15px, 13px 10px, 13px 10px, 12px 25px, 28px 33px, 16px 23px, 7px 6px, 7px 6px, 7px 6px, 4px 16px, 4px 16px, 10px 13px, 4px 15px, 16px 30px, 10px 13px, 6px 9px, 14px 18px, 20px 23px, 5px 15px, 6px 8px, 8px 13px, 14px 15px, 5px 7px, 5px 7px, 6px 9px, 14px 18px, 20px 23px, 7px 8px, 10px 11px, 3px 7px, 9px 18px, 8px 13px, 2px 7px, 4px 14px, 2px 7px, 4px 12px, 15px 26px, 7px 12px, 10px 11px, 6px 10px, 10px 20px, 5px 12px, 14px 25px, 2px 2px, 15px 25px, 11px 18px, 2px 2px, 18px 27px, 2px 6px, 10px 11px, 2px 6px, 5px 15px, 2px 2px, 2px 2px, 2px 2px, 2px 2px, 8px 16px, 37px 30px, 39px 39px, 28px 55px, 20px 42px, 30px 39px, 39px 37px, 9px 13px, 100px 166px, 8px 22px, 8px 22px, 8px 22px, 16px 14px, 16px 14px, 16px 14px, 16px 14px, 18px 10px, 12px 15px, 8px 10px, 8px 10px, 8px 11px, 9px 9px, 9px 9px, 18px 17px, 34px 14px, 54px 31px, 17px 12px, 17px 12px, 17px 12px, 17px 12px, 16px 12px, 38px 45px, 34px 41px, 20px 33px, 20px 23px, 8px 16px, 15px 16px, 28px 38px, 11px 15px, 24px 43px, 10px 19px, 5px 8px, 4px 8px, 17px 9px, 10px 11px, 8px 11px, 10px 2px, 14px 5px, 14px 20px, 7px 9px, 11px 8px, 6px 5px, 9px 6px, 16px 9px, 6px 5px, 21px 33px, 8px 41px, 18px 62px, 45px 43px, 34px 14px, 54px 22px, 37px 20px, 4px 7px, 4px 4px, 8px 41px, 12px 59px, 8px 41px, 14px 20px, 7px 23px, 4px 4px, 6px 5px, 28px 35px, 10px 19px, 3px 7px, 3px 7px, 16px 26px, 11px 16px, 12px 16px, 12px 15px, 6px 10px, 5px 2px, 14px 6px, 2px 6px, 2px 6px, 21px 25px, 11px 22px, 10px 19px, 2px 6px, 2px 4px, 6px 7px, 2px 4px, 6px 10px, 5px 7px, 13px 21px, 11px 16px, 2px 3px, 4px 12px, 2px 3px, 5px 5px, 14px 28px, 2px 3px, 11px 15px, 5px 5px, 9px 5px, 2px 3px, 5px 4px, 77px 34px, 137px 189px;
  --stone-pos: 125px 70px, 117px 74px, 129px 64.5px, 48px 71px, 42.6px 74px, 51px 67.4px, 127px 184px, 122.2px 186px, 129px 180.7px, 51.7px 189.2px, 44.7px 193.2px, 55.7px 184.5px, 91.7px 55px, 87.1px 58px, 94.7px 52px, 147.9px 135.2px, 143.6px 137.2px, 149.9px 132.3px, 113px 104px, 64px 135px, 91px -1px, 100px 160px, 96px 134px, 114px 132px, 0 114px, 161px 191px, 118px 157px, 84px 224px, 155px 97px, 47px 144px, 59px 144px, 71px 254px, 158px 184px, 160px 176px, 149px 172px, 55px 36px, 73px 1px, 95px 17px, 111px 223px, 161px 175px, 8px 80px, 47px 238px, 18px 189px, 139px 193px, 140px 202px, 172px 172px, 41px 16px, 20px 90px, 159px 81px, 56px 236px, 145px 124px, 111px 144px, 114px 146px, 34px 126px, 57px 28px, 27px 33px, 88px 40px, 51px 227px, 106px 258px, 170px 146px, 98px 47px, 32px 150px, 144px 58px, 105px 1px, 46px 14px, 92px 254px, 144px 120px, 137px 88px, 80px 218px, 0 133px, -1px 128px, 45px 219px, 31px 187px, 45px 214px, 124px 218px, 100px 92px, 101px 239px, 106px 244px, 74px 201px, 52px 40px, 50px 45px, 47px 34px, 169px 122px, 114px 146px, 112px 145px, 132px 163px, 81px 131px, 73px 12px, 74px 12px, 74px -1px, 52px 34px, 48px 36px, 65px 227px, 59px 229px, 134px 209px, 57px 8px, 55px 248px, 27px 225px, 29px 185px, 67px 109px, 6px 174px, 21px 173px, 125px 238px, 176px 133px, 151px 115px, 92px 209px, 48px 59px, 26px 196px, 109px 232px, 158px 126px, 113px 193px, 98px 102px, 161px 80px, 150px 114px, 73px 10px, 59px 2px, 62px 19px, 40px 22px, 31px 23px, 23px 41px, 3px 78px, 0 141px, -1px 140px, 73px 245px, 84px 48px, 96px 208px, 127px 188px, 125px 195px, 132px 182px, 50px 54px, 150px 201px, 101px 187px, 127px 196px, 67px 110px, 113px 148px, 91px -1px, 49px 7px, 1px 112px, 3px 176px, 12px 192px, 13px 186px, 60px 242px, 60px 230px, 64px 238px, 109px 240px, 118px 230px, 157px 213px, 163px 161px, 160px 162px, 163px 161px, 168px 152px, 151px 114px, 148px 129px, 146px 132px, 151px 143px, 137px 132px, 14px 147px, 0 128px, 45px 189px, 69px 227px, 69px 230px, 66px 220px, 77px 225px, 82px 213px, 129px 186px, 151px 34px, 146px 33px, 131px 23px, 122px 9px, 122px 7px, 19px 45px, 10px 153px, 10px 155px, 20px 209px, 124px 231px, 121px 228px, 133px 225px, 134px 210px, 120px 226px, 135px 79px, 61px 44px, 26px 92px, 26px 92px, 42px 98px, 54px 190px, 119px 208px, 128px 182px, 113px 186px, 119px 194px, 111px 196px, 113px 201px, 112px 201px, 104px 200px, 138px 183px, 41px 36px, 44px 184px, 30px 186px, 23px 185px, 89px 252px, 106px 141px, 46px 19px, 0 124px, 4px 164px, 63px 243px, 125px 227px, 120px 207px, 127px 201px, 64px 65px, 51px 82px, 99px 209px, 143px 56px, 30px 86px, 25px 82px, 26px 85px, 39px 82px, 26px 92px, 38px 80px, 30px 104px, 35px 101px, 52px 109px, 29px 103px, 23px 119px, 48px 137px, 50px 122px, 23px 131px, 70px 115px, 23px 119px, 23px 92px, 61px 113px, 23px 98px, 43px 183px, 26px 189px, 26px 216px, 25px 187px, 53px 197px, 52px 109px, 105px 216px, 128px 198px, 129px 199px, 68px 174px, 132px 25px, 99px 0, 119px 6px, 17px 166px, 17px 175px, 15px 178px, 1px 155px, 17px 170px, 5px 159px, 4px 164px, 55px 233px, 66px 246px, 65px 250px, 120px 229px, 173px 174px, 90px 48px, 58px 48px, 57px 68px, 36px 132px, 110px 211px, 106px 209px, 119px 194px, 66px 31px, 68px 16px, 69px 37px, 62px 36px, 33px 81px, 28px 83px, 18px 132px, 21px 140px, 26px 212px, 87px 240px, 85px 231px, 134px 209px, 155px 218px, 47px 146px, 49px 147px, 33px 135px, 84px 162px, 83px 166px, 57px 142px, 128px 191px, 97px 135px, 92px 131px, 103px 3px, 111px 15px, 97px 16px, 104px 23px, 103px 35px, 78px 4px, 24px 65px, 20px 52px, 7px 56px, 21px 195px, 23px 210px, 67px 244px, 66px 235px, 65px 243px, 65px 245px, 121px 236px, 113px 231px, 83px 215px, 90px 212px, 73px 232px, 100px 207px, 110px 215px, 125px 230px, 149px 111px, 134px 85px, 134px 82px, 130px 118px, 92px 108px, 91px 131px, 145px 81px, 138px 78px, 132px 77px, 92px 50px, 90px 15px, 82px 19px, 84px -1px, 100px 46px, 79px 34px, 103px 34px, 95px 62px, 125px 83px, 127px 84px, 119px 33px, 131px 48px, 120px 35px, 124px 36px, 120px 34px, 144px 57px, 121px 36px, 82px 56px, 25px 148px, 112px 199px, 124px 36px, 88px 49px, 49px 49px, 48px 35px, 10px 133px, 4px 135px, 1px 133px, 4px 125px, 26px 142px, 55px 200px, 32px 179px, 25px 194px, 71px 177px, 122px 193px, 141px 166px, 132px 163px, 129px 175px, 138px 161px, 134px 168px, 138px 180px, 95px 116px, 113px 186px, 12px 179px, 158px 179px, 135px 28px, 39px 28px, 120px 10px, 56px 10px, 39px 226px, 135px 226px, 6px 144px, 170px 144px, 98px 248px, 169px 89px, 3px 88px, 12px 84px, 50px 245px, 128px 245px, 102px 1px, 77px 1px, 102px 251px, 159px 82px, 30px 226px, 145px 226px, 128px 227px, 93px 0, 79px 0, 3px 83px, 127px 11px, 114px 28px, 105px 2px, 63px 28px, 58px 2px, 42px 11px, 31px 227px, 159px 162px, 105px 229px, 0 154px, 5px 155px, 77px 248px, 58px 229px, 57px 232px, 55px 227px, 120px 232px, 120px 227px, 181px 125px, 120px 10px, 57px 10px, 0 125px, 0 99px, 5px 87px, 0 133px, 181px 133px, 7px 57px, 18px 69px, 13px 173px, 4px 177px, 15px 179px, 167px 173px, 23px 45px, 23px 214px, 158px 214px, 164px 167px, 170px 99px, 164px 180px, 158px 179px, 168px 154px, 164px 87px, 12px 87px, 157px 44px, 154px 35px, 27px 35px, 16px 162px, 13px 165px, 12px 190px, 12px 88px, 15px 91px, 92px 0, 80px 1px, 15px 88px, 11px 164px, 17px 192px, 55px 232px, 92px 249px, 128px 232px, 164px 167px, 2px 169px, 5px 155px, 14px 172px, 55px 227px, 125px 227px, 159px 159px, 161px 164px, 157px 39px, 26px 39px, 7px 82px, 9px 84px, 21px 187px, 26px 222px, 157px 187px, 157px 222px, 159px 82px, 157px 39px, 125px 10px, 92px 0, 57px 0, 27px 10px, 8px 39px, 0 82px, 0 134px, 8px 190px, 27px 225px, 61px 228px, 100px 228px, 120px 225px, 157px 172px, 159px 135px, 154px 93px, 30px 59px, 85px 253px, 93px 253px, 39px 212px, 127px 57px, 54px 57px, 16px 138px, 20px 139px, 54px 193px, 127px 193px, 163px 138px, 152px 136px, 23px 158px, 33px 183px, 146px 183px, 155px 158px, 154px 42px, 83px 1px, 38px 37px, 27px 42px, 16px 102px, 27px 211px, 163px 102px, 23px 159px, 156px 159px, 114px 33px, 106px 20px, 65px 33px, 67px 20px, 65px 225px, 67px 225px, 114px 225px, 106px 225px, 158px 124px, 14px 108px, 120px 36px, 92px 1px, 60px 36px, 0 130px, 26px 136px, 151px 130px, 149px 136px, 129px 37px, 38px 215px, 38px 211px, 93px 10px, 87px 255px, 144px 38px, 102px 26px, 37px 38px, 26px 38px, 38px 45px, 38px 37px, 49px 39px, 18px 104px, 16px 115px, 26px 121px, 28px 111px, 19px 97px, 19px 151px, 37px 219px, 35px 212px, 157px 154px, 161px 110px, 155px 115px, 151px 104px, 149px 121px, 92px 259px, 142px 215px, 157px 97px, 152px 53px, 140px 46px, 146px 68px, 139px 70px, 52px 66px, 29px 53px, 25px 81px, 23px 93px, 29px 206px, 61px 223px, 83px 252px, 96px 252px, 120px 223px, 152px 206px, 84px 10px, 36px 53px, 36px 50px, 33px 70px, 29px 77px, 51px 41px, 26px 68px, 36px 202px, 48px 190px, 38px 187px, 36px 186px, 35px 180px, 29px 174px, 142px 202px, 131px 187px, 134px 186px, 135px 180px, 145px 174px, 129px 190px, 151px 181px, 147px 188px, 85px 47px, 77px 1px, 87px 4px, 87px 6px, 92px 4px, 93px 11px, 87px 6px, 26px 181px, 26px 188px, 26px 194px, 93px 244px, 129px 37px, 121px 36px, 127px 54px, 27px 100px, 27px 156px, 60px 225px, 85px 245px, 122px 225px, 154px 156px, 120px 36px, 65px 1px, 25px 36px, 0 93px, 25px 172px, 65px 212px, 120px 172px, 147px 94px, 115px 59px, 78px 46px, 80px 204px, 143px 133px, 141px 144px, 27px 157px, 144px 157px, 57px 198px, 131px 76px, 141px 97px, 114px 36px, 63px 36px, 114px 222px, 102px 45px, 102px 203px, 94px 47px, 78px 203px, 63px 198px, 94px 204px, 131px 179px, 134px 166px, 139px 155px, 117px 41px, 53px 68px, 33px 133px, 29px 144px, 54px 189px, 125px 189px, 47px 179px, 36px 166px, 25px 155px, 62px 196px, 55px 61px, 62px 56px, 41px 165px, 143px 118px, 78px 45px, 102px 47px, 78px 212px, 102px 203px, 105px 198px, 115px 196px, 118px 192px, 116px 198px, 117px 202px, 117px 206px, 57px 41px, 112px 40px, 105px 41px, 115px 56px, 70px 40px, 61px 41px, 44px 162px, 56px 192px, 138px 162px, 117px 41px, 92px 52px, 90px 52px, 90px 210px, 92px 210px, 141px 115px, 92px 36px, 53px 36px, 25px 76px, 29px 133px, 53px 188px, 92px 188px, 134px 161px, -40px 49px, 98px 80px, 78px 80px, 98px 162px, 92px 118px, 76px 118px, 76px 132px, 92px 132px, 43px 150px, 51px 72px, 88px 53px, 88px 201px, 96px 55px, 78px 198px, 97px 198px, 43px 97px, 39px 112px, 37px 121px, 94px 119px, 73px 119px, 73px 133px, 94px 133px, 92px 132px, 107px 81px, 45px 82px, 56px 85px, 68px 95px, 108px 64px, 45px 151px, 47px 144px, 51px 177px, 52px 144px, 59px 169px, 69px 192px, 110px 192px, 96px 121px, 121px 181px, 121px 72px, 87px 198px, 85px 194px, 73px 183px, 80px 57px, 85px 60px, 108px 114px, 90px 60px, 72px 121px, 70px 145px, 67px 146px, 84px 155px, 86px 135px, 96px 144px, 111px 138px, 93px 121px, 108px 106px, 80px 160px, 87px 66px, 84px 68px, 86px 70px, 92px 68px, 73px 61px, 73px 66px, 93px 194px, 108px 145px, 96px 144px, 115px 169px, 79px 166px, 102px 166px, 100px 160px, 113px 178px, 109px 181px, 121px 177px, 57px 72px, 92px 64px, 85px 62px, 86px 203px, 96px 203px, 67px 88px, 69px 77px, 59px 76px, 86px 55px, 87px 200px, 85px 200px, 95px 200px, 93px 200px, 100px 97px, 63px 65px, 60px 70px, 104px 60px, 80px 91px, 78px 60px, 94px 194px, 97px 175px, 131px 82px, 122px 72px, 100px 97px, 65px 82px, 131px 179px, 94px 64px, 70px 118px, 21px 37px;
}

#outer #header h1.heading:hover,
#outer #header h1.heading:has(a:focus-visible) {
  --stone-pos: 125px 70px, 117px 74px, 129px 64.5px, 48px 71px, 42.6px 74px, 51px 67.4px, 127px 184px, 122.2px 186px, 129px 180.7px, 51.7px 189.2px, 44.7px 193.2px, 55.7px 184.5px, 91.7px 55px, 87.1px 58px, 94.7px 52px, 147.9px 135.2px, 143.6px 137.2px, 149.9px 132.3px, 108px 96px, 59px 127px, 92px 1px, 95px 152px, 91px 126px, 109px 124px, 0 114px, 162px 192px, 113px 149px, 87px 229px, 157px 100px, 42px 136px, 54px 136px, 71px 255px, 159px 186px, 161px 178px, 152px 177px, 58px 41px, 73px 1px, 97px 20px, 114px 228px, 162px 177px, 10px 83px, 47px 239px, 19px 191px, 142px 198px, 142px 205px, 173px 173px, 42px 18px, 23px 94px, 161px 84px, 57px 237px, 150px 131px, 106px 136px, 109px 138px, 39px 133px, 60px 32px, 27px 33px, 92px 46px, 53px 230px, 106px 258px, 171px 147px, 102px 54px, 36px 156px, 146px 61px, 105px 1px, 46px 14px, 93px 255px, 149px 127px, 141px 94px, 84px 224px, 0 133px, 0 129px, 47px 222px, 34px 191px, 47px 218px, 127px 223px, 95px 84px, 102px 241px, 107px 246px, 79px 208px, 55px 45px, 54px 51px, 51px 40px, 170px 124px, 109px 138px, 107px 137px, 127px 155px, 76px 123px, 74px 14px, 76px 14px, 74px 0, 54px 37px, 51px 40px, 68px 232px, 62px 233px, 136px 213px, 57px 9px, 55px 249px, 28px 226px, 31px 188px, 62px 101px, 6px 174px, 23px 177px, 126px 240px, 176px 134px, 153px 118px, 97px 216px, 52px 64px, 28px 199px, 112px 236px, 161px 131px, 108px 185px, 93px 94px, 162px 82px, 153px 118px, 74px 11px, 60px 3px, 64px 22px, 40px 22px, 32px 24px, 23px 41px, 4px 79px, 0 141px, 0 141px, 75px 247px, 89px 55px, 101px 215px, 132px 195px, 125px 195px, 137px 189px, 53px 59px, 151px 203px, 96px 179px, 122px 188px, 62px 102px, 108px 140px, 92px 0, 51px 10px, 2px 113px, 4px 177px, 12px 192px, 14px 187px, 61px 244px, 62px 233px, 66px 241px, 111px 243px, 121px 234px, 158px 214px, 165px 164px, 162px 166px, 165px 164px, 169px 154px, 153px 118px, 152px 135px, 149px 137px, 154px 148px, 141px 138px, 16px 150px, 1px 129px, 49px 195px, 72px 232px, 72px 234px, 70px 225px, 80px 230px, 86px 219px, 133px 192px, 151px 35px, 147px 34px, 132px 25px, 123px 11px, 124px 10px, 20px 46px, 12px 155px, 11px 157px, 20px 209px, 124px 231px, 124px 232px, 134px 226px, 136px 213px, 121px 228px, 139px 86px, 65px 50px, 29px 97px, 30px 98px, 46px 104px, 58px 196px, 116px 203px, 133px 189px, 108px 178px, 123px 200px, 113px 200px, 117px 207px, 116px 208px, 108px 207px, 136px 180px, 43px 40px, 48px 190px, 34px 191px, 27px 191px, 90px 254px, 101px 133px, 46px 20px, 0 125px, 5px 165px, 64px 245px, 128px 231px, 123px 211px, 131px 207px, 68px 71px, 53px 84px, 103px 216px, 146px 61px, 34px 91px, 28px 87px, 30px 91px, 43px 89px, 30px 98px, 42px 86px, 34px 110px, 39px 108px, 47px 101px, 34px 110px, 27px 125px, 43px 129px, 45px 114px, 26px 136px, 65px 107px, 27px 125px, 27px 97px, 56px 105px, 26px 103px, 47px 189px, 27px 191px, 27px 217px, 27px 191px, 57px 203px, 47px 101px, 100px 208px, 123px 190px, 124px 191px, 63px 166px, 132px 25px, 99px 0, 119px 6px, 19px 170px, 19px 178px, 16px 180px, 4px 159px, 20px 174px, 7px 162px, 5px 165px, 57px 237px, 67px 248px, 66px 251px, 123px 233px, 174px 175px, 95px 55px, 62px 54px, 62px 75px, 41px 139px, 114px 217px, 110px 215px, 123px 200px, 69px 36px, 71px 20px, 73px 43px, 66px 42px, 37px 87px, 31px 88px, 21px 137px, 24px 145px, 27px 213px, 89px 243px, 88px 235px, 136px 213px, 156px 219px, 42px 138px, 44px 139px, 37px 142px, 79px 154px, 78px 158px, 52px 134px, 123px 183px, 92px 127px, 87px 123px, 104px 4px, 113px 18px, 99px 19px, 107px 27px, 107px 41px, 79px 5px, 26px 68px, 21px 54px, 7px 57px, 21px 195px, 24px 211px, 69px 246px, 68px 239px, 67px 245px, 66px 247px, 123px 239px, 115px 235px, 86px 219px, 94px 218px, 74px 234px, 104px 213px, 114px 221px, 127px 234px, 153px 117px, 138px 91px, 137px 86px, 125px 110px, 87px 100px, 86px 123px, 148px 86px, 142px 83px, 136px 83px, 97px 57px, 93px 20px, 85px 24px, 86px 2px, 104px 53px, 83px 40px, 107px 41px, 92px 57px, 120px 75px, 122px 76px, 123px 39px, 134px 53px, 123px 39px, 127px 40px, 123px 39px, 146px 61px, 123px 39px, 87px 63px, 29px 155px, 113px 200px, 127px 40px, 93px 56px, 52px 53px, 51px 40px, 11px 135px, 5px 137px, 2px 134px, 5px 127px, 29px 147px, 59px 206px, 35px 184px, 27px 197px, 66px 169px, 117px 185px, 136px 158px, 127px 155px, 124px 167px, 142px 167px, 138px 175px, 141px 184px, 90px 108px, 108px 178px, 14px 182px, 160px 182px, 136px 30px, 40px 30px, 122px 13px, 58px 13px, 40px 228px, 136px 228px, 7px 146px, 171px 146px, 99px 249px, 170px 90px, 4px 89px, 14px 87px, 50px 246px, 128px 246px, 102px 2px, 77px 2px, 102px 252px, 162px 86px, 31px 227px, 146px 227px, 129px 228px, 94px 1px, 80px 1px, 3px 83px, 128px 13px, 117px 32px, 106px 4px, 66px 32px, 59px 4px, 43px 13px, 32px 228px, 162px 166px, 106px 231px, 1px 155px, 6px 157px, 78px 249px, 59px 231px, 58px 234px, 57px 230px, 121px 234px, 122px 230px, 181px 125px, 121px 12px, 58px 12px, 0 125px, 1px 100px, 6px 89px, 0 133px, 181px 133px, 8px 58px, 20px 72px, 15px 175px, 5px 178px, 16px 181px, 169px 175px, 23px 46px, 23px 215px, 158px 215px, 166px 170px, 171px 100px, 165px 181px, 159px 181px, 169px 155px, 166px 90px, 14px 90px, 158px 45px, 154px 35px, 27px 35px, 19px 166px, 15px 168px, 13px 191px, 14px 90px, 17px 94px, 93px 1px, 81px 2px, 17px 92px, 13px 167px, 18px 193px, 57px 235px, 93px 250px, 130px 235px, 166px 170px, 3px 170px, 6px 156px, 17px 176px, 57px 231px, 127px 231px, 161px 162px, 162px 166px, 157px 39px, 26px 39px, 8px 84px, 10px 86px, 22px 189px, 26px 222px, 158px 188px, 157px 222px, 160px 84px, 158px 40px, 125px 11px, 92px 0, 57px 0, 27px 11px, 9px 41px, 2px 86px, 1px 136px, 8px 190px, 27px 225px, 63px 231px, 103px 233px, 120px 225px, 158px 174px, 160px 136px, 157px 98px, 33px 64px, 86px 254px, 94px 254px, 41px 216px, 131px 63px, 58px 63px, 19px 142px, 23px 144px, 58px 199px, 131px 199px, 166px 142px, 155px 141px, 26px 163px, 36px 188px, 149px 188px, 158px 163px, 155px 43px, 84px 2px, 40px 40px, 28px 43px, 18px 106px, 28px 212px, 165px 106px, 26px 164px, 159px 164px, 117px 38px, 109px 24px, 68px 38px, 70px 25px, 68px 230px, 70px 229px, 117px 230px, 109px 229px, 161px 129px, 16px 111px, 123px 41px, 93px 2px, 63px 41px, 2px 133px, 30px 142px, 153px 133px, 153px 142px, 131px 40px, 40px 218px, 40px 213px, 94px 12px, 88px 256px, 145px 40px, 105px 31px, 38px 40px, 27px 40px, 40px 48px, 40px 40px, 52px 44px, 21px 109px, 19px 119px, 30px 127px, 32px 117px, 22px 102px, 22px 155px, 38px 221px, 36px 214px, 160px 158px, 163px 112px, 158px 119px, 154px 109px, 153px 127px, 92px 260px, 144px 218px, 160px 101px, 153px 55px, 142px 49px, 149px 72px, 143px 76px, 56px 73px, 30px 55px, 28px 86px, 26px 98px, 30px 208px, 64px 228px, 84px 254px, 97px 254px, 123px 228px, 153px 208px, 85px 12px, 38px 56px, 39px 55px, 37px 76px, 33px 83px, 55px 47px, 29px 72px, 38px 205px, 52px 196px, 41px 192px, 39px 191px, 39px 186px, 33px 180px, 144px 205px, 134px 192px, 137px 191px, 139px 186px, 149px 180px, 132px 194px, 154px 185px, 149px 192px, 89px 54px, 80px 5px, 89px 7px, 90px 11px, 94px 7px, 96px 15px, 91px 13px, 29px 185px, 28px 192px, 28px 197px, 94px 246px, 130px 38px, 124px 41px, 131px 60px, 31px 106px, 31px 162px, 63px 230px, 86px 247px, 125px 230px, 158px 162px, 123px 40px, 67px 4px, 28px 40px, 3px 97px, 27px 176px, 68px 216px, 122px 175px, 150px 99px, 120px 66px, 82px 53px, 85px 211px, 148px 140px, 145px 151px, 31px 163px, 148px 163px, 61px 204px, 135px 82px, 145px 103px, 117px 41px, 66px 41px, 117px 227px, 106px 51px, 106px 209px, 99px 54px, 82px 210px, 67px 204px, 99px 211px, 136px 186px, 138px 173px, 143px 161px, 121px 47px, 58px 75px, 38px 140px, 33px 151px, 59px 196px, 130px 196px, 52px 186px, 40px 173px, 29px 161px, 67px 203px, 59px 68px, 66px 63px, 46px 172px, 148px 125px, 82px 51px, 107px 54px, 82px 218px, 107px 210px, 109px 204px, 119px 203px, 122px 199px, 120px 205px, 121px 208px, 121px 212px, 61px 47px, 116px 46px, 109px 47px, 119px 63px, 74px 46px, 65px 47px, 49px 169px, 60px 199px, 143px 169px, 121px 47px, 97px 59px, 95px 59px, 95px 217px, 97px 217px, 145px 121px, 96px 42px, 58px 43px, 29px 82px, 33px 139px, 58px 195px, 96px 194px, 139px 168px, 124px 49px, 93px 72px, 73px 72px, 93px 154px, 87px 110px, 71px 110px, 71px 124px, 87px 124px, 38px 142px, 46px 64px, 83px 45px, 83px 193px, 91px 47px, 73px 190px, 92px 190px, 38px 89px, 34px 104px, 32px 113px, 89px 111px, 68px 111px, 68px 125px, 89px 125px, 87px 124px, 102px 73px, 40px 74px, 51px 77px, 63px 87px, 103px 56px, 40px 143px, 42px 136px, 46px 169px, 47px 136px, 54px 161px, 64px 184px, 105px 184px, 91px 113px, 116px 173px, 116px 64px, 82px 190px, 80px 186px, 68px 175px, 75px 49px, 80px 52px, 103px 106px, 85px 52px, 67px 113px, 65px 137px, 62px 138px, 79px 147px, 81px 127px, 91px 136px, 106px 130px, 88px 113px, 103px 98px, 75px 152px, 82px 58px, 79px 60px, 81px 62px, 87px 60px, 68px 53px, 68px 58px, 88px 186px, 103px 137px, 91px 136px, 110px 161px, 74px 158px, 97px 158px, 95px 152px, 108px 170px, 104px 173px, 116px 169px, 52px 64px, 87px 56px, 80px 54px, 81px 195px, 91px 195px, 62px 80px, 64px 69px, 54px 68px, 81px 47px, 82px 192px, 80px 192px, 90px 192px, 88px 192px, 95px 89px, 58px 57px, 55px 62px, 99px 52px, 75px 83px, 73px 52px, 89px 186px, 92px 167px, 126px 74px, 117px 64px, 95px 89px, 60px 74px, 126px 171px, 89px 56px, 65px 110px, 16px 29px;
}

#outer #header h1.heading a {
  display: block;
  position: static;
  padding: 0;
  font-size: 14px;
  line-height: 1;
  color: var(--gold-light);
  text-decoration: none;
}

#outer #header h1.heading::before {
  content: '';
  position: absolute;
  top: 109px;
  left: 50%;
  width: 132px;
  height: 52px;
  margin-left: -66px;
  background: radial-gradient(closest-side, rgba(12, 0, 6, 0.62) 0, rgba(12, 0, 6, 0.34) 48%, rgba(12, 0, 6, 0) 100%);
  transform: translate(0, 0) scale(1);
  transition: transform 0.9s ease-in-out;
}

#outer #header h1.heading a::before {
  content: '';
  position: absolute;
  top: 7px;
  left: 50%;
  z-index: 1;
  box-sizing: border-box;
  width: 184px;
  height: 264px;
  margin-left: -46px;
  border-radius: 50%;
  transform: translate(46px, 66px) rotateX(0deg) rotateY(0deg) translate(-46px, -66px) scale(0.5);
  transform-origin: 0 0;
  background-color: #6d0303;
  background-image: radial-gradient(circle 5px at 6px 6px, rgba(255, 255, 255, 0.99) 0, rgba(255, 240, 236, 0.9) 30%, rgba(255, 240, 236, 0) 100%), radial-gradient(ellipse 13px 1px at 14px 2px, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0)), radial-gradient(ellipse 1px 10.5px at 2px 11.5px, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0)), radial-gradient(circle 3.6px at 5px 5px, rgba(255, 255, 255, 0.99) 0, rgba(255, 240, 236, 0.9) 30%, rgba(255, 240, 236, 0) 100%), radial-gradient(ellipse 9.4px 1px at 10.4px 2px, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0)), radial-gradient(ellipse 1px 7.6px at 2px 8.6px, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0)), radial-gradient(circle 3px at 4px 4px, rgba(255, 255, 255, 0.99) 0, rgba(255, 240, 236, 0.9) 30%, rgba(255, 240, 236, 0) 100%), radial-gradient(ellipse 7.8px 1px at 8.8px 2px, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0)), radial-gradient(ellipse 1px 6.3px at 2px 7.3px, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0)), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), conic-gradient(from 315.5deg at 11.5px 12.8px, #790202 0 67.2deg, #0000 0), conic-gradient(from 337.3deg at 2.5px 12.8px, #790202 0 67.2deg, #0000 0), conic-gradient(from 12.8deg at -0.1px 9.2px, #720202 0 81deg, #0000 0), conic-gradient(from 266.1deg at 10.1px 9.2px, #720202 0 81deg, #0000 0), conic-gradient(from 16.1deg at -0.3px 26.1px, #720202 0 77.8deg, #0000 0), conic-gradient(from 266.1deg at 8.3px 26.1px, #720202 0 77.8deg, #0000 0), conic-gradient(from 192.8deg at 10.1px 0.8px, #940202 0 81deg, #0000 0), conic-gradient(from 86.1deg at -0.1px 0.8px, #940202 0 81deg, #0000 0), conic-gradient(from 147.6deg at 1.5px -0.1px, #790202 0 37.2deg, #0000 0), conic-gradient(from 175.1deg at 6.5px -0.1px, #790202 0 37.2deg, #0000 0), conic-gradient(from 190.2deg at 7.2px -1.4px, #720202 0 18.6deg, #0000 0), conic-gradient(from 28.3deg at 1.9px 18.4px, #6a0101 0 20.7deg, #0000 0), conic-gradient(from 310.9deg at 10.1px 19.4px, #720202 0 20.7deg, #0000 0), conic-gradient(from 336.3deg at 6.1px 8.2px, #720202 0 63.6deg, #0000 0), conic-gradient(from 92.5deg at 0.1px 0.3px, #720202 0 63.3deg, #0000 0), conic-gradient(from 204.2deg at 5.9px 0.3px, #720202 0 63.3deg, #0000 0), conic-gradient(from 349.8deg at 2.9px 14.6px, #6a0101 0 17.4deg, #0000 0), conic-gradient(from 352.7deg at 2.1px 14.6px, #6a0101 0 17.4deg, #0000 0), conic-gradient(from 172.7deg at 2.9px -2.6px, #6a0101 0 17.4deg, #0000 0), conic-gradient(from 327.6deg at 4.3px 17.3px, #6a0101 0 41.5deg, #0000 0), conic-gradient(from 251.2deg at 9.3px 0.6px, #a80404 0 112.4deg, #0000 0), conic-gradient(from 288.8deg at 8.7px 3.6px, #a80404 0 74.5deg, #0000 0), conic-gradient(from 86.1deg at 1px 0.2px, #6a0101 0 96.4deg, #0000 0), conic-gradient(from 331.2deg at 12px 16.9px, #720202 0 171.3deg, #0000 0), conic-gradient(from 208.8deg at 7px 4.2px, #720202 0 151.3deg, #0000 0), conic-gradient(from 213.5deg at 6px 3px, #720202 0 115.2deg, #0000 0), conic-gradient(from 273.9deg at 7.9px 26.2px, #6a0101 0 99deg, #0000 0), conic-gradient(from 114.1deg at -1px -0.6px, #6a0101 0 28.4deg, #0000 0), conic-gradient(from 322.6deg at 14.3px 33.7px, #c80303 0 53.2deg, #0000 0), conic-gradient(from 217.4deg at 8px -0.6px, #6a0101 0 28.4deg, #0000 0), conic-gradient(from 344.3deg at 6.7px 33.7px, #c80303 0 53.2deg, #0000 0), conic-gradient(from 347.2deg at 7.1px 26.2px, #6a0101 0 99deg, #0000 0), conic-gradient(from 177.4deg at 24px 0.2px, #6a0101 0 96.4deg, #0000 0), conic-gradient(from 170.9deg at 4.3px 2.7px, #6a0101 0 41.5deg, #0000 0), conic-gradient(from 164.3deg at 14.3px -0.7px, #c80303 0 53.2deg, #0000 0), conic-gradient(from 208.3deg at 13.1px 2.6px, #6a0101 0 54.5deg, #0000 0), conic-gradient(from 272.7deg at 13.9px 17.9px, #720202 0 47.5deg, #0000 0), conic-gradient(from 142.6deg at 2.2px -0.7px, #6a0101 0 44.7deg, #0000 0), conic-gradient(from 142.6deg at 6.7px -0.7px, #c80303 0 53.2deg, #0000 0), conic-gradient(from 185.1deg at 7.1px -3.3px, #830303 0 11deg, #0000 0), conic-gradient(from 93.9deg at 1.6px 0.3px, #940202 0 92deg, #0000 0), conic-gradient(from 242.8deg at 7.2px 22.1px, #830303 0 100.9deg, #0000 0), conic-gradient(from 174.1deg at 7.4px 0.3px, #940202 0 92deg, #0000 0), conic-gradient(from 67deg at -0.4px 1.7px, #790202 0 80.6deg, #0000 0), conic-gradient(from 117.2deg at 6.6px -0.4px, #940202 0 78.5deg, #0000 0), conic-gradient(from 164.3deg at 0.4px -0.4px, #940202 0 78.5deg, #0000 0), conic-gradient(from 212.4deg at 3.4px 1.7px, #790202 0 80.6deg, #0000 0), conic-gradient(from 212.4deg at 14.7px 9.8px, #5f0303 0 100.4deg, #0000 0), conic-gradient(from 212.4deg at 13.9px 15.2px, #790202 0 116.3deg, #0000 0), conic-gradient(from 247deg at 3.4px 4.3px, #5f0303 0 80.6deg, #0000 0), conic-gradient(from 32.4deg at -0.4px 4.3px, #5f0303 0 80.6deg, #0000 0), conic-gradient(from 215.2deg at 14.8px 11.2px, #6a0101 0 122.1deg, #0000 0), conic-gradient(from 309.8deg at 9.7px 13.2px, #830303 0 27.5deg, #0000 0), conic-gradient(from 322.6deg at 2.6px 4.5px, #790202 0 61.1deg, #0000 0), conic-gradient(from 335deg at 7.5px 18.3px, #6a0101 0 75.2deg, #0000 0), conic-gradient(from 324.8deg at 6.8px 16.8px, #790202 0 57.9deg, #0000 0), conic-gradient(from 336.3deg at 1.4px 4.5px, #790202 0 61.1deg, #0000 0), conic-gradient(from 156.9deg at -0.3px -4.8px, #830303 0 16.3deg, #0000 0), conic-gradient(from 6.8deg at -0.3px 9.8px, #790202 0 16.3deg, #0000 0), conic-gradient(from 336.9deg at 3.3px 9.8px, #790202 0 16.3deg, #0000 0), conic-gradient(from 300.7deg at 4.4px 10.4px, #720202 0 35.6deg, #0000 0), conic-gradient(from 47.3deg at -0.7px 9.8px, #5f0303 0 100.4deg, #0000 0), conic-gradient(from 309.8deg at 8.5px 15.3px, #6a0101 0 75.2deg, #0000 0), conic-gradient(from 337.3deg at 4.2px 16.8px, #790202 0 57.9deg, #0000 0), conic-gradient(from 97.2deg at 2.9px 2.6px, #6a0101 0 54.5deg, #0000 0), conic-gradient(from 203.7deg at 4.4px -0.4px, #720202 0 35.6deg, #0000 0), conic-gradient(from 37.4deg at -0.2px 4.5px, #720202 0 50deg, #0000 0), conic-gradient(from 186.8deg at 3.8px 0.4px, #790202 0 19.4deg, #0000 0), conic-gradient(from 356.7deg at 0 3.5px, #720202 0 97.1deg, #0000 0), conic-gradient(from 266.1deg at 3px 3.5px, #720202 0 97.1deg, #0000 0), conic-gradient(from 147.6deg at 4.7px 2.7px, #6a0101 0 41.5deg, #0000 0), conic-gradient(from 23.7deg at 2.6px 12.4px, #720202 0 35.6deg, #0000 0), conic-gradient(from 335deg at 5.1px 17.2px, #720202 0 47.7deg, #0000 0), conic-gradient(from 219.8deg at 4.4px 6.2px, #720202 0 90.8deg, #0000 0), conic-gradient(from 212.4deg at 6.3px 7.4px, #6a0101 0 98.2deg, #0000 0), conic-gradient(from 115deg at 0.2px 0.3px, #6a0101 0 27.5deg, #0000 0), conic-gradient(from 217.4deg at 11.8px -0.7px, #6a0101 0 27.5deg, #0000 0), conic-gradient(from 336.3deg at 5.5px 9.7px, #720202 0 14.6deg, #0000 0), conic-gradient(from 49.4deg at 2.1px 8.6px, #720202 0 43.3deg, #0000 0), conic-gradient(from 302.7deg at 6.5px 25.2px, #6a0101 0 64.1deg, #0000 0), conic-gradient(from 137.9deg at 0.2px -0.4px, #830303 0 39.5deg, #0000 0), conic-gradient(from 37.4deg at 0.3px 14.7px, #6a0101 0 146deg, #0000 0), conic-gradient(from 354.1deg at 0.5px 5.6px, #830303 0 8.5deg, #0000 0), conic-gradient(from 267.3deg at 6.9px 5.6px, #720202 0 43.3deg, #0000 0), conic-gradient(from 31.3deg at 7px 9px, #6a0101 0 295.2deg, #0000 0), conic-gradient(from 211.3deg at 10px 13.1px, #720202 0 108.9deg, #0000 0), conic-gradient(from 271.1deg at 11.4px 7.3px, #6a0101 0 87deg, #0000 0), conic-gradient(from 93.9deg at 0 0.2px, #940202 0 83.6deg, #0000 0), conic-gradient(from 86.1deg at -5.3px 0.9px, #940202 0 77.8deg, #0000 0), conic-gradient(from 148.7deg at 6.1px 2.8px, #6a0101 0 63.7deg, #0000 0), conic-gradient(from 350.9deg at 3.9px 11.4px, #720202 0 129.8deg, #0000 0), conic-gradient(from 184.4deg at 0.7px 0.4px, #6a0101 0 143.3deg, #0000 0), conic-gradient(from 355.6deg at 0.7px 5.9px, #6a0101 0 6.3deg, #0000 0), conic-gradient(from 120.7deg at -0.1px -0.6px, #6a0101 0 73.3deg, #0000 0), conic-gradient(from 267.3deg at 10.4px 7.1px, #720202 0 83.6deg, #0000 0), conic-gradient(from 184.4deg at 5.7px 32.1px, #720202 0 173.7deg, #0000 0), conic-gradient(from 197.7deg at 0.9px 1.6px, #6a0101 0 160.5deg, #0000 0), conic-gradient(from 1.9deg at 0.3px 32.1px, #720202 0 173.7deg, #0000 0), conic-gradient(from 342.3deg at 0.5px 2.9px, #6a0101 0 49.9deg, #0000 0), conic-gradient(from 59.3deg at -0.2px 10.3px, #6a0101 0 22.7deg, #720202 0 56.9deg, #5f0303 0 88.3deg, #0000 0), conic-gradient(from 358.1deg at 1.8px 53.3px, #720202 0 11.5deg, #6a0101 0 61.2deg, #0000 0), conic-gradient(from 16.1deg at -5.3px 26.1px, #720202 0 11.1deg, #6a0101 0 77.8deg, #0000 0), conic-gradient(from 322.6deg at 27.7px 36.1px, #6a0101 0 2.1deg, #720202 0 6.5deg, #c80303 0 53.6deg, #0000 0), conic-gradient(from 343.9deg at 7.3px 36.1px, #c80303 0 47.1deg, #720202 0 51.5deg, #6a0101 0 53.6deg, #0000 0), conic-gradient(from 266.1deg at 37.3px 26.1px, #6a0101 0 66.7deg, #720202 0 77.8deg, #0000 0), conic-gradient(from 300.7deg at 17.2px 53.3px, #6a0101 0 47deg, #720202 0 61.2deg, #0000 0), conic-gradient(from 212.4deg at 25.2px 10.3px, #5f0303 0 29.3deg, #790202 0 72.2deg, #6a0101 0 88.3deg, #0000 0), conic-gradient(from 239.3deg at 25.2px 37.7px, #6a0101 0 19.9deg, #720202 0 44.2deg, #6a0101 0 88.3deg, #0000 0), conic-gradient(from 178.1deg at 17.2px -18.3px, #720202 0 4deg, #6a0101 0 12.8deg, #720202 0 29.1deg, #6a0101 0 61.2deg, #0000 0), conic-gradient(from 196.1deg at 37.3px 2.9px, #940202 0 14.4deg, #6a0101 0 71.5deg, #940202 0 77.8deg, #0000 0), conic-gradient(from 142.6deg at 3.3px -0.1px, #6a0101 0 11.1deg, #c80303 0 53.6deg, #0000 0), conic-gradient(from 163.9deg at 19.7px -0.1px, #c80303 0 50.2deg, #6a0101 0 53.6deg, #0000 0), conic-gradient(from 86.1deg at -0.3px 2.9px, #940202 0 6.2deg, #6a0101 0 62.1deg, #940202 0 77.8deg, #0000 0), conic-gradient(from 120.7deg at 1.8px -0.3px, #6a0101 0 32.1deg, #720202 0 61.2deg, #0000 0), conic-gradient(from 32.4deg at -0.2px 36.7px, #6a0101 0 46.7deg, #720202 0 65.6deg, #6a0101 0 88.3deg, #0000 0), conic-gradient(from 16.3deg at 0.7px 13.3px, #6a0101 0 35.7deg, #0000 0), conic-gradient(from 164.7deg at 2.7px 2.3px, #6c0f0f 0 14.7deg, #0000 0), conic-gradient(from 76.3deg at 2.7px 0.2px, #720202 0 165.9deg, #0000 0), conic-gradient(from 217.4deg at 6.1px 1.7px, #720202 0 80.4deg, #0000 0), conic-gradient(from 86.1deg at 2.4px 3px, #6a0101 0 83.9deg, #0000 0), conic-gradient(from 9deg at 0.1px 5.3px, #6c0f0f 0 155.1deg, #0000 0), conic-gradient(from 195.9deg at 2.9px 5.3px, #940202 0 155.1deg, #0000 0), conic-gradient(from 339.6deg at 4.2px 10.7px, #a80404 0 28.5deg, #0000 0), conic-gradient(from 229.9deg at 9.4px 2.7px, #c80303 0 57.9deg, #0000 0), conic-gradient(from 189deg at 2.9px 8.7px, #a80404 0 155.1deg, #0000 0), conic-gradient(from 15.9deg at 0.1px 8.7px, #a80404 0 155.1deg, #0000 0), conic-gradient(from 200.4deg at 5px -0.6px, #790202 0 51.8deg, #0000 0), conic-gradient(from 72.2deg at 2.6px 5.7px, #830303 0 57.9deg, #0000 0), conic-gradient(from 192.7deg at 5.6px 0.3px, #720202 0 14.5deg, #0000 0), conic-gradient(from 231.3deg at 3.8px 4.6px, #6a0101 0 144deg, #0000 0), conic-gradient(from 344.7deg at 1.2px 4.6px, #6a0101 0 144deg, #0000 0), conic-gradient(from 152.7deg at 0.4px 0.3px, #720202 0 14.5deg, #0000 0), conic-gradient(from 15.3deg at -2.7px 19.3px, #790202 0 10.4deg, #0000 0), conic-gradient(from 339deg at 7.1px 16.1px, #720202 0 27deg, #0000 0), conic-gradient(from 343.8deg at 0.6px 2.6px, #6c0f0f 0 105deg, #0000 0), conic-gradient(from 334.3deg at 5.7px 19.3px, #790202 0 10.4deg, #0000 0), conic-gradient(from 327.9deg at 1.6px 8px, #830303 0 66.3deg, #0000 0), conic-gradient(from 195.3deg at 5.7px -8.3px, #720202 0 10.4deg, #0000 0), conic-gradient(from 325.8deg at 3.4px 8px, #790202 0 66.3deg, #0000 0), conic-gradient(from 207.3deg at 5.6px -0.7px, #6a0101 0 24.7deg, #0000 0), conic-gradient(from 128deg at -0.6px -0.7px, #6a0101 0 24.7deg, #0000 0), conic-gradient(from 23deg at -0.2px 6.6px, #720202 0 36deg, #0000 0), conic-gradient(from 12.3deg at 0.3px 5.6px, #c80303 0 139.7deg, #0000 0), conic-gradient(from 301.1deg at 5.2px 6.6px, #720202 0 36deg, #0000 0), conic-gradient(from 301.1deg at 15.4px 27px, #c80303 0 46.7deg, #0000 0), conic-gradient(from 203deg at 5.2px -0.6px, #940202 0 36deg, #0000 0), conic-gradient(from 192.3deg at 10.7px 13.4px, #a80404 0 139.7deg, #0000 0), conic-gradient(from 121.1deg at -0.2px -0.6px, #940202 0 36deg, #0000 0), conic-gradient(from 28deg at 0.3px 13.4px, #a80404 0 139.7deg, #0000 0), conic-gradient(from 342.8deg at 2.5px 8px, #790202 0 28.6deg, #0000 0), conic-gradient(from 308.4deg at 6.8px 7.1px, #790202 0 19.5deg, #0000 0), conic-gradient(from 344.1deg at 1.2px 5.3px, #6c0f0f 0 47.5deg, #0000 0), conic-gradient(from 354deg at 1.4px 11.4px, #720202 0 68.2deg, #0000 0), conic-gradient(from 328.4deg at 2.8px 5.3px, #6c0f0f 0 47.5deg, #0000 0), conic-gradient(from 216.6deg at 33.9px 13.1px, #6a0101 0 71.2deg, #0000 0), conic-gradient(from 196.3deg at 9.8px -0.5px, #940202 0 46.6deg, #0000 0), conic-gradient(from 72.2deg at -0.9px 13.1px, #6a0101 0 71.2deg, #0000 0), conic-gradient(from 117.1deg at -0.8px -0.5px, #940202 0 46.6deg, #0000 0), conic-gradient(from 338.3deg at 10.4px 23.4px, #6c0f0f 0 37.9deg, #0000 0), conic-gradient(from 330deg at 2px 4.4px, #830303 0 64.5deg, #0000 0), conic-gradient(from 86.1deg at 3.3px 4px, #6a0101 0 110.1deg, #0000 0), conic-gradient(from 62.2deg at 3.3px 0.8px, #790202 0 194.1deg, #0000 0), conic-gradient(from 58.8deg at 1.8px 4.8px, #830303 0 83.8deg, #0000 0), conic-gradient(from 208.8deg at 2.9px 2.6px, #720202 0 157.1deg, #0000 0), conic-gradient(from 12.3deg at -0.4px 21px, #b70202 0 46.7deg, #0000 0), conic-gradient(from 331.2deg at 3.8px 9.4px, #720202 0 12.6deg, #0000 0), conic-gradient(from 344.7deg at 5.9px 20.6px, #6c0f0f 0 45.3deg, #0000 0), conic-gradient(from 189.9deg at 3.7px 2px, #790202 0 135.6deg, #0000 0), conic-gradient(from 273.9deg at 10.9px 12.5px, #6c0f0f 0 107.8deg, #0000 0), conic-gradient(from 345.2deg at 5.3px 33.8px, #720202 0 15.5deg, #0000 0), conic-gradient(from 310.1deg at 26.1px 30.7px, #940202 0 13.4deg, #0000 0), conic-gradient(from 20.4deg at 0 11.6px, #720202 0 51.8deg, #0000 0), conic-gradient(from 297.1deg at 9.8px 7.5px, #c80303 0 46.6deg, #0000 0), conic-gradient(from 163.7deg at 2.6px -0.3px, #6a0101 0 57.5deg, #0000 0), conic-gradient(from 154.6deg at 9.6px 8.7px, #5f0303 0 153.4deg, #0000 0), conic-gradient(from 327.6deg at 3.4px 16.3px, #5f0303 0 41.2deg, #0000 0), conic-gradient(from 28.8deg at 0.1px 4.4px, #720202 0 157.1deg, #0000 0), conic-gradient(from 179.4deg at 19.5px 2.1px, #6a0101 0 86.8deg, #0000 0), conic-gradient(from 351.2deg at 4.6px 13.3px, #5f0303 0 41.2deg, #0000 0), conic-gradient(from 51.6deg at 2.6px 4.8px, #6a0101 0 108.1deg, #0000 0), conic-gradient(from 49.9deg at -0.4px 7.3px, #720202 0 57.9deg, #0000 0), conic-gradient(from 212.1deg at 60.1px -65.3px, #830303 0 4.5deg, #0000 0), conic-gradient(from 16.3deg at -0.8px 7.5px, #a80404 0 46.6deg, #0000 0), conic-gradient(from 6deg at 0.1px 4.5px, #872e2d 0 78.7deg, #0000 0), conic-gradient(from 325.5deg at 2px 4.4px, #830303 0 64.5deg, #0000 0), conic-gradient(from 8.8deg at 2.9px 10.7px, #5f0303 0 27.7deg, #0000 0), conic-gradient(from 15.3deg at -0.7px 8.3px, #940202 0 10.4deg, #0000 0), conic-gradient(from 25.7deg at 2.1px 34.4px, #6c0f0f 0 25.6deg, #0000 0), conic-gradient(from 15.3deg at 0.3px 11.9px, #5f0303 0 117.3deg, #0000 0), conic-gradient(from 25.7deg at 3px 10.8px, #6c0f0f 0 63.2deg, #0000 0), conic-gradient(from 353.7deg at 1px 9.7px, #6c0f0f 0 22.2deg, #0000 0), conic-gradient(from 334.3deg at 2.1px 5px, #830303 0 125.6deg, #0000 0), conic-gradient(from 220.7deg at 11.9px -0.3px, #790202 0 39.2deg, #0000 0), conic-gradient(from 167.3deg at 3.7px 4.6px, #790202 0 176.4deg, #0000 0), conic-gradient(from 195.3deg at 3.7px -3.3px, #830303 0 10.4deg, #0000 0), conic-gradient(from 164.1deg at 2.3px 1.1px, #6a0101 0 46.8deg, #0000 0), conic-gradient(from 55.1deg at 1.2px 0.9px, #b70202 0 293deg, #0000 0), conic-gradient(from 11.9deg at 3.8px 0.9px, #b70202 0 293deg, #0000 0), conic-gradient(from 149.1deg at 0.7px 1.1px, #6a0101 0 46.8deg, #0000 0), conic-gradient(from 154.3deg at -0.7px -3.3px, #940202 0 10.4deg, #0000 0), conic-gradient(from 117.8deg at -12.8px -7.9px, #790202 0 7.1deg, #0000 0), conic-gradient(from 34.7deg at 0.3px 1.7px, #790202 0 114.2deg, #0000 0), conic-gradient(from 75deg at -0.5px 6.2px, #830303 0 71.9deg, #0000 0), conic-gradient(from 344.7deg at 5.9px 14.2px, #940202 0 74.9deg, #0000 0), conic-gradient(from 40.7deg at -0.3px 13.2px, #940202 0 18.9deg, #0000 0), conic-gradient(from 220.5deg at 5px 15.5px, #720202 0 130.6deg, #0000 0), conic-gradient(from 128.7deg at 0 -0.3px, #5f0303 0 53.2deg, #0000 0), conic-gradient(from 186deg at 3.1px 2.8px, #940202 0 25.2deg, #0000 0), conic-gradient(from 179.4deg at 6.1px -11.8px, #6a0101 0 6.9deg, #0000 0), conic-gradient(from 194.8deg at 21.8px -16.5px, #b70202 0 16.3deg, #0000 0), conic-gradient(from 191.6deg at 14.1px -0.6px, #940202 0 21.6deg, #0000 0), conic-gradient(from 120.4deg at 3.9px -0.2px, #a80404 0 74.9deg, #0000 0), conic-gradient(from 120.4deg at -0.3px -0.2px, #940202 0 18.9deg, #0000 0), conic-gradient(from 148.8deg at 2.9px 2.8px, #940202 0 25.2deg, #0000 0), conic-gradient(from 148.8deg at -6.8px -16.5px, #b70202 0 16.3deg, #0000 0), conic-gradient(from 146.9deg at -0.1px -0.6px, #940202 0 21.6deg, #0000 0), conic-gradient(from 164.7deg at 10.1px -0.2px, #a80404 0 74.9deg, #0000 0), conic-gradient(from 220.7deg at 10.3px -0.2px, #5f0303 0 18.9deg, #0000 0), conic-gradient(from 0.6deg at -0.4px 105.3px, #6a0101 0 9.3deg, #0000 0), conic-gradient(from 79.9deg at -8.2px 3.1px, #5f0303 0 48.8deg, #0000 0), conic-gradient(from 344.7deg at 3.8px 12.6px, #830303 0 90.4deg, #0000 0), conic-gradient(from 66.2deg at -1.1px 0.9px, #940202 0 54.8deg, #0000 0), conic-gradient(from 301.1deg at 9.7px 48.6px, #720202 0 65deg, #0000 0), conic-gradient(from 186.1deg at 4.8px -0.7px, #830303 0 157.1deg, #0000 0), conic-gradient(from 238.9deg at 10.2px 43.7px, #6a0101 0 114.9deg, #0000 0), conic-gradient(from 174deg at 0.4px -1.2px, #940202 0 22.8deg, #0000 0), conic-gradient(from 293.8deg at 7.1px 36.9px, #720202 0 125.2deg, #0000 0), conic-gradient(from 301.1deg at 5px 46.8px, #6a0101 0 117.9deg, #0000 0), conic-gradient(from 231.3deg at 15.2px 3.1px, #5f0303 0 48.8deg, #0000 0), conic-gradient(from 284.8deg at 7.2px 12.6px, #830303 0 90.4deg, #0000 0), conic-gradient(from 205.7deg at 6.2px 9.6px, #6a0101 0 311.7deg, #0000 0), conic-gradient(from 159deg at 0.9px 2.9px, #c80303 0 27deg, #0000 0), conic-gradient(from 359.4deg at 0.3px 2.3px, #6c0f0f 0 91.9deg, #0000 0), conic-gradient(from 344.1deg at 8.9px 36px, #720202 0 30.7deg, #0000 0), conic-gradient(from 9deg at 0.1px 8.3px, #6c0f0f 0 155.1deg, #0000 0), conic-gradient(from 334.6deg at 3px 8.7px, #6a0101 0 9.1deg, #0000 0), conic-gradient(from 12.7deg at -0.3px 10.4px, #6a0101 0 3.6deg, #0000 0), conic-gradient(from 31.6deg at -0.2px 2.6px, #720202 0 62.3deg, #0000 0), conic-gradient(from 174deg at 5.1px 1.9px, #c80303 0 27deg, #0000 0), conic-gradient(from 148.4deg at 0.3px -0.4px, #720202 0 79.6deg, #0000 0), conic-gradient(from 154.6deg at 0 -0.7px, #6a0101 0 9.1deg, #0000 0), conic-gradient(from 344.1deg at 11px 40px, #720202 0 19.4deg, #6c0f0f 0 104.2deg, #5f0303 0 136.3deg, #0000 0), conic-gradient(from 301.1deg at 27px 51.8px, #c80303 0 28.1deg, #720202 0 55.8deg, #6a0101 0 61.8deg, #720202 0 92.6deg, #b70202 0 117.9deg, #0000 0), conic-gradient(from 239.6deg at 28px 40px, #940202 0 3.3deg, #790202 0 15.5deg, #5f0303 0 41.7deg, #6c0f0f 0 89.5deg, #830303 0 106.2deg, #6c0f0f 0 116.6deg, #720202 0 124.1deg, #790202 0 136.3deg, #0000 0), conic-gradient(from 196.3deg at 36.8px 39px, #5f0303 0 10.4deg, #6a0101 0 119deg, #940202 0 137deg, #5f0303 0 142.6deg, #790202 0 147.4deg, #0000 0), conic-gradient(from 164.1deg at 28px 16px, #940202 0 12.2deg, #6a0101 0 30.1deg, #b70202 0 42deg, #6a0101 0 81.8deg, #830303 0 93deg, #5f0303 0 120deg, #830303 0 136.3deg, #0000 0), conic-gradient(from 121.1deg at 27px -0.8px, #c80303 0 55.4deg, #6a0101 0 62.4deg, #c80303 0 117.9deg, #0000 0), conic-gradient(from 59.6deg at 11px 16px, #720202 0 15.5deg, #5f0303 0 41.7deg, #830303 0 54.5deg, #6a0101 0 73.5deg, #720202 0 80.7deg, #6a0101 0 124.1deg, #940202 0 136.3deg, #0000 0), conic-gradient(from 16.3deg at 0.2px 38px, #5f0303 0 10.4deg, #830303 0 25.2deg, #720202 0 31.1deg, #6a0101 0 137deg, #5f0303 0 147.4deg, #0000 0), conic-gradient(from 78.9deg at -3.4px 5.4px, #6a0101 0 41.8deg, #0000 0), conic-gradient(from 8.6deg at 0.2px 15px, #bd2524 0 50.7deg, #0000 0), conic-gradient(from 120.7deg at -0.3px -0.1px, #f55c51 0 49.4deg, #0000 0), conic-gradient(from 16.1deg at 0 13.4px, #720202 0 56.9deg, #0000 0), conic-gradient(from 16.1deg at -0.9px 12.6px, #5f0303 0 81.6deg, #0000 0), conic-gradient(from 234.2deg at 13.7px 0, #6a0101 0 28.2deg, #0000 0), conic-gradient(from 305.8deg at 13.5px 10.3px, #6a0101 0 37.8deg, #0000 0), conic-gradient(from 193.2deg at 11.7px 2.3px, #722322 0 65.7deg, #0000 0), conic-gradient(from 343.9deg at 9.5px 33px, #6c0f0f 0 70.3deg, #0000 0), conic-gradient(from 343.9deg at 2px 20.6px, #5f0303 0 123.1deg, #0000 0), conic-gradient(from 193.2deg at 6.8px 4.1px, #c80303 0 150.9deg, #0000 0), conic-gradient(from 15.9deg at 0.2px 4.1px, #dc0707 0 150.9deg, #0000 0), conic-gradient(from 166.8deg at 6.2px -0.6px, #dc0707 0 95.9deg, #0000 0), conic-gradient(from 350.1deg at 2px 13.5px, #6a0101 0 17.8deg, #0000 0), conic-gradient(from 172.1deg at 2px 2.5px, #720202 0 17.8deg, #0000 0), conic-gradient(from 359.6deg at -0.2px 6.9px, #c80303 0 121.1deg, #0000 0), conic-gradient(from 120.7deg at 0.2px 0, #872e2d 0 50.7deg, #0000 0), conic-gradient(from 120.7deg at 6.3px -0.3px, #dc0707 0 72.5deg, #0000 0), conic-gradient(from 59.3deg at -0.2px 6.1px, #f55c51 0 121.1deg, #0000 0), conic-gradient(from 144.5deg at 2.5px 0.4px, #720202 0 51.6deg, #0000 0), conic-gradient(from 127.5deg at 2.7px 2.5px, #6a0101 0 68.6deg, #0000 0), conic-gradient(from 16.1deg at -0.5px 7.3px, #b70202 0 151.6deg, #0000 0), conic-gradient(from 13.2deg at -2.6px 26.6px, #720202 0 4.5deg, #0000 0), conic-gradient(from 239.3deg at 6.1px 4.3px, #722322 0 77.7deg, #0000 0), conic-gradient(from 287deg at 8px 13.4px, #720202 0 56.9deg, #0000 0), conic-gradient(from 234.2deg at 14.5px 11px, #5f0303 0 109.7deg, #0000 0), conic-gradient(from 223deg at 5.1px 2.7px, #942020 0 77.7deg, #0000 0), conic-gradient(from 59.3deg at -0.1px 2.7px, #940202 0 77.7deg, #0000 0), conic-gradient(from 163.9deg at 3.5px 0.4px, #720202 0 51.6deg, #0000 0), conic-gradient(from 163.9deg at 11.3px 2.5px, #6a0101 0 68.6deg, #0000 0), conic-gradient(from 192.3deg at 20.5px 7.3px, #b70202 0 151.6deg, #0000 0), conic-gradient(from 120.7deg at 3.8px -0.4px, #722322 0 65.8deg, #0000 0), conic-gradient(from 191deg at 7.3px 1.4px, #bd2524 0 90.1deg, #0000 0), conic-gradient(from 11deg at 0.3px 6.4px, #722322 0 90.1deg, #0000 0), conic-gradient(from 163.9deg at 5px -1.1px, #6a0101 0 35.7deg, #0000 0), conic-gradient(from 343.9deg at 4.2px 14px, #6c0f0f 0 32.4deg, #0000 0), conic-gradient(from 352.1deg at 1.3px 8.5px, #942020 0 16.4deg, #0000 0), conic-gradient(from 300.7deg at 3.8px 14px, #6a0101 0 50.7deg, #0000 0), conic-gradient(from 7.9deg at 0.1px 7.6px, #722322 0 51.1deg, #0000 0), conic-gradient(from 188.6deg at 3.8px 0, #720202 0 50.7deg, #0000 0), conic-gradient(from 166.8deg at 9.7px -0.3px, #c80303 0 72.5deg, #0000 0), conic-gradient(from 173.5deg at 3.2px -0.4px, #6a0101 0 65.8deg, #0000 0), conic-gradient(from 59.3deg at -6.4px 7.6px, #a80404 0 41.8deg, #0000 0), conic-gradient(from 191deg at 5.7px 3.6px, #6a0101 0 90.1deg, #0000 0), conic-gradient(from 11deg at 1.5px 16.1px, #720202 0 103.4deg, #0000 0), conic-gradient(from 294.4deg at 4.8px 13.6px, #720202 0 47.9deg, #0000 0), conic-gradient(from 281.1deg at 11.7px 22.7px, #872e2d 0 65.7deg, #0000 0), conic-gradient(from 58.9deg at -1px 1.4px, #940202 0 38.4deg, #0000 0), conic-gradient(from 300.7deg at 9.7px 25.3px, #790202 0 72.5deg, #0000 0), conic-gradient(from 300.7deg at 8.4px 15.5px, #6a0101 0 48.3deg, #0000 0), conic-gradient(from 262.6deg at 3px 1.4px, #942020 0 38.4deg, #0000 0), conic-gradient(from 353.5deg at 4.8px 27.4px, #872e2d 0 65.8deg, #0000 0), conic-gradient(from 199.6deg at 2px 1.9px, #940202 0 144.3deg, #0000 0), conic-gradient(from 120.7deg at 2.5px -0.7px, #a80404 0 88deg, #0000 0), conic-gradient(from 16.1deg at 0 1.9px, #940202 0 144.3deg, #0000 0), conic-gradient(from 330.5deg at 2.7px 14.2px, #720202 0 36deg, #0000 0), conic-gradient(from 58.9deg at 0 0.8px, #6a0101 0 61.8deg, #0000 0), conic-gradient(from 0.4deg at 0.2px 1.9px, #722322 0 58.9deg, #0000 0), conic-gradient(from 120.7deg at 0.2px 0.1px, #722322 0 58.9deg, #0000 0), conic-gradient(from 59.3deg at 0 1.2px, #6a0101 0 61.8deg, #0000 0), conic-gradient(from 343.9deg at 6.2px 17px, #6c0f0f 0 25.6deg, #5f0303 0 32.4deg, #0000 0), conic-gradient(from 300.7deg at 39px 40px, #c80303 0 6.3deg, #790202 0 43.4deg, #0000 0), conic-gradient(from 239.3deg at 39px 16.8px, #bd2524 0 11.5deg, #872e2d 0 61.8deg, #0000 0), conic-gradient(from 196.1deg at 28px 0, #6c0f0f 0 43.5deg, #0000 0), conic-gradient(from 300.4deg at 24px 55px, #b70202 0 32.7deg, #5f0303 0 40.4deg, #720202 0 43.5deg, #0000 0), conic-gradient(from 238.9deg at 39px 23.2px, #dc0707 0 30.4deg, #722322 0 48.1deg, #a80404 0 61.8deg, #0000 0), conic-gradient(from 195.9deg at 39px 0, #720202 0 10.3deg, #c80303 0 37.1deg, #f55c51 0 43.4deg, #0000 0), conic-gradient(from 163.7deg at 13.2px -29px, #b70202 0 24.8deg, #6a0101 0 32.4deg, #0000 0), linear-gradient(292deg, rgba(255, 238, 232, 0) 55.5px, rgba(255, 238, 232, 0.14) 67.1px, rgba(255, 246, 242, 0.5) 77.5px, rgba(255, 238, 232, 0.14) 87.9px, rgba(255, 238, 232, 0) 99.5px), conic-gradient(from 355.8deg at 1.7px 24.5px, #720202 0 19.9deg, #0000 0), conic-gradient(from 344.4deg at 6.3px 24.5px, #b70202 0 19.9deg, #0000 0), conic-gradient(from 164.4deg at 1.7px -2.5px, #c80303 0 19.9deg, #0000 0), conic-gradient(from 16.1deg at 0 14px, #a80404 0 34.5deg, #0000 0), conic-gradient(from 309.4deg at 16px 14px, #c80303 0 34.5deg, #0000 0), conic-gradient(from 196.1deg at 16px 0, #dc0707 0 34.5deg, #0000 0), conic-gradient(from 129.4deg at 0 0, #dc0707 0 34.5deg, #0000 0), conic-gradient(from 239.3deg at 19.1px -0.2px, #c80303 0 23.4deg, #0000 0), conic-gradient(from 308.7deg at 3.6px 14.9px, #720202 0 75.7deg, #0000 0), conic-gradient(from 317.5deg at 4px 10.5px, #6a0101 0 84.9deg, #0000 0), conic-gradient(from 137.5deg at 4px -0.5px, #6a0101 0 84.9deg, #0000 0), conic-gradient(from 355.8deg at 1px 13.4px, #830303 0 57deg, #0000 0), conic-gradient(from 99.5deg at 5.7px 0.1px, #830303 0 133.3deg, #0000 0), conic-gradient(from 127.2deg at 3.3px 0.1px, #830303 0 133.3deg, #0000 0), conic-gradient(from 277.3deg at 18.3px 17.1px, #c80303 0 43.5deg, #0000 0), conic-gradient(from 261.4deg at 34.3px 8.9px, #830303 0 39.3deg, #0000 0), conic-gradient(from 239.3deg at 55px 11px, #dc0707 0 56.9deg, #0000 0), conic-gradient(from 50.6deg at -2px 13px, #790202 0 8.7deg, #0000 0), conic-gradient(from 300.7deg at 19px 13px, #790202 0 8.7deg, #0000 0), conic-gradient(from 230.6deg at 19px -1px, #790202 0 8.7deg, #0000 0), conic-gradient(from 120.7deg at -2px -1px, #790202 0 8.7deg, #0000 0), conic-gradient(from 343.9deg at 4.2px 14.5px, #dc0707 0 102.5deg, #0000 0), conic-gradient(from 51.3deg at 2.8px 21.5px, #6a0101 0 74.3deg, #0000 0), conic-gradient(from 129deg at 23.9px 31.1px, #b70202 0 201.6deg, #0000 0), conic-gradient(from 157.7deg at 6.6px 0.1px, #a80404 0 71.4deg, #0000 0), conic-gradient(from 163.9deg at 13.9px 2px, #b70202 0 70.5deg, #0000 0), conic-gradient(from 16.1deg at -1.1px 16.3px, #720202 0 12.1deg, #0000 0), conic-gradient(from 219.2deg at 15.7px -0.4px, #dc0707 0 20deg, #0000 0), conic-gradient(from 231.3deg at 6.7px 33.8px, #6a0101 0 158.1deg, #0000 0), conic-gradient(from 202.3deg at 8.2px 10.2px, #720202 0 133.4deg, #0000 0), conic-gradient(from 202.3deg at 24.7px 0.6px, #6a0101 0 28.8deg, #0000 0), conic-gradient(from 220.8deg at 9.6px 7.9px, #940202 0 123.4deg, #0000 0), conic-gradient(from 196.1deg at 8.1px -8.3px, #790202 0 12.1deg, #0000 0), conic-gradient(from 151.8deg at -3.1px -8.3px, #790202 0 12.1deg, #0000 0), conic-gradient(from 243.8deg at 17.7px 0.3px, #c80303 0 34.8deg, #0000 0), conic-gradient(from 139.2deg at -2.6px -0.5px, #720202 0 12.2deg, #0000 0), conic-gradient(from 28.6deg at -2.6px 11.5px, #720202 0 12.2deg, #0000 0), conic-gradient(from 100.3deg at 5px -0.1px, #6a0101 0 159.4deg, #0000 0), conic-gradient(from 109.7deg at 2.7px 1.1px, #720202 0 123.1deg, #0000 0), conic-gradient(from 96.8deg at 4.6px 0.3px, #b70202 0 98.8deg, #0000 0), conic-gradient(from 307.2deg at 3.7px 8.9px, #790202 0 133.3deg, #0000 0), conic-gradient(from 289.7deg at 7.7px 7.6px, #720202 0 50.7deg, #0000 0), conic-gradient(from 209.4deg at 7.1px -0.9px, #b70202 0 21.6deg, #0000 0), conic-gradient(from 297.1deg at 3.5px 3.9px, #720202 0 161.1deg, #0000 0), conic-gradient(from 120.7deg at 1.3px -0.1px, #b70202 0 140.7deg, #0000 0), conic-gradient(from 231deg at 6.7px -0.4px, #f0453c 0 31.9deg, #0000 0), conic-gradient(from 220.8deg at 17.3px 12.8px, #720202 0 155.4deg, #0000 0), conic-gradient(from 171.6deg at -1.7px -23px, #dc0707 0 4.2deg, #0000 0), conic-gradient(from 204.7deg at 17.9px 38.2px, #f0453c 0 139.2deg, #0000 0), conic-gradient(from 97.3deg at -5.8px 1.7px, #6a0101 0 31.4deg, #0000 0), conic-gradient(from 81.4deg at -0.3px 5.1px, #c80303 0 39.3deg, #0000 0), conic-gradient(from 98.6deg at 20.7px 0.3px, #dc0707 0 145.2deg, #0000 0), conic-gradient(from 51.3deg at 22.3px -19.8px, #6a0101 0 158.1deg, #0000 0), conic-gradient(from 305.6deg at 1.9px 7px, #6a0101 0 70.5deg, #0000 0), conic-gradient(from 4.2deg at -0.2px 4.9px, #ff9f8c 0 47.5deg, #0000 0), conic-gradient(from 4.2deg at -1.7px 64px, #790202 0 4.2deg, #0000 0), conic-gradient(from 196.1deg at 12.4px 39.7px, #940202 0 155.5deg, #0000 0), conic-gradient(from 175.8deg at 5.2px 2.9px, #a80404 0 132.5deg, #0000 0), conic-gradient(from 127.2deg at -2.3px -5px, #a80404 0 37.1deg, #0000 0), conic-gradient(from 59.3deg at -0.5px -1.6px, #6a0101 0 104.6deg, #0000 0), conic-gradient(from 184.2deg at 4.2px -0.9px, #dc0707 0 47.5deg, #0000 0), conic-gradient(from 309deg at 7.1px 5.9px, #f0453c 0 21.6deg, #0000 0), conic-gradient(from 319.2deg at 19.4px 32.9px, #6a0101 0 56.6deg, #0000 0), conic-gradient(from 319.2deg at 10.3px 19.5px, #940202 0 18.5deg, #0000 0), conic-gradient(from 6deg at -0.4px 12.4px, #a80404 0 10.1deg, #0000 0), conic-gradient(from 174deg at 2.1px -0.4px, #a80404 0 60.4deg, #0000 0), conic-gradient(from 343.9deg at 7.1px 24.5px, #720202 0 71deg, #0000 0), conic-gradient(from 327.8deg at 38.8px 63.9px, #790202 0 3.6deg, #0000 0), conic-gradient(from 33.7deg at -0.5px 5.7px, #830303 0 118.1deg, #0000 0), conic-gradient(from 150.6deg at 8.6px -0.4px, #720202 0 53.8deg, #0000 0), conic-gradient(from 319.2deg at 8.6px 11.5px, #720202 0 12.2deg, #0000 0), conic-gradient(from 259.7deg at 4.8px 1.2px, #790202 0 96.1deg, #0000 0), conic-gradient(from 250.3deg at 12.5px 3.4px, #720202 0 29.1deg, #0000 0), conic-gradient(from 15.6deg at 0.2px 4.8px, #790202 0 105.2deg, #0000 0), conic-gradient(from 4.2deg at 0.1px 5.8px, #790202 0 55.1deg, #0000 0), conic-gradient(from 139.2deg at 1.6px -0.9px, #b70202 0 56.6deg, #0000 0), conic-gradient(from 174deg at 8.4px -2.7px, #830303 0 39.7deg, #0000 0), conic-gradient(from 139.2deg at -0.3px -0.5px, #6a0101 0 18.5deg, #0000 0), conic-gradient(from 184.2deg at 1.9px 0.2px, #830303 0 55.1deg, #0000 0), conic-gradient(from 148deg at 0.6px -0.3px, #720202 0 130.3deg, #0000 0), conic-gradient(from 15.6deg at 1.2px 7.8px, #790202 0 105.2deg, #0000 0), conic-gradient(from 32deg at -0.7px 3px, #720202 0 105.6deg, #0000 0), conic-gradient(from 239.3deg at 4.8px 7.8px, #790202 0 105.2deg, #0000 0), conic-gradient(from 220.8deg at 4.8px 2.3px, #720202 0 36.5deg, #0000 0), conic-gradient(from 130.2deg at -12.7px -14.1px, #720202 0 17.6deg, #0000 0), conic-gradient(from 331.4deg at 7.1px 16.4px, #790202 0 83.5deg, #0000 0), conic-gradient(from 232.8deg at 2.3px 1.3px, #720202 0 68deg, #0000 0), conic-gradient(from 24.7deg at 0.1px -0.2px, #830303 0 139.2deg, #0000 0), conic-gradient(from 190.9deg at 2.7px -0.5px, #720202 0 48.4deg, #0000 0), conic-gradient(from 127.2deg at 3px 1.6px, #720202 0 57deg, #0000 0), conic-gradient(from 163.9deg at 2.7px -16.2px, #6a0101 0 20.3deg, #0000 0), conic-gradient(from 29.4deg at -0.7px 4.2px, #790202 0 21.9deg, #0000 0), conic-gradient(from 22.3deg at 2.8px 4.8px, #720202 0 133.4deg, #0000 0), conic-gradient(from 220.8deg at 5px 2.1px, #720202 0 84.8deg, #0000 0), conic-gradient(from 54.9deg at 2.7px 4px, #720202 0 84.3deg, #0000 0), conic-gradient(from 330.6deg at 1.7px 3.2px, #790202 0 45.5deg, #0000 0), conic-gradient(from 355.8deg at 3px 4.4px, #720202 0 57deg, #0000 0), conic-gradient(from 359.8deg at 22px 14px, #830303 0 24deg, #a80404 0 53.5deg, #790202 0 66.5deg, #dc0707 0 114deg, #790202 0 127deg, #dc0707 0 156.5deg, #6a0101 0 204deg, #dc0707 0 233.5deg, #790202 0 246.5deg, #dc0707 0 294deg, #790202 0 307deg, #c80303 0 336.5deg, #830303 0 360deg), conic-gradient(from 0deg at 71px 95px, #940202 0 6.4deg, #6a0101 0 76.1deg, #dc0707 0 101.3deg, #c80303 0 116.3deg, #6a0101 0 156.6deg, #720202 0 163.9deg, #6a0101 0 170.6deg, #f0453c 0 196.1deg, #720202 0 216.7deg, #6a0101 0 236.1deg, #dc0707 0 282.4deg, #830303 0 296.3deg, #c80303 0 303.9deg, #b70202 0 335.6deg, #720202 0 343.9deg, #a80404 0 352.6deg, #790202 0 355.8deg, #940202 0 360deg);
  background-size: var(--stone-size);
  background-position: var(--stone-pos);
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(26, 0, 8, 0.6), inset 0 0 5px 1px rgba(255, 140, 120, 0.08), 0 0 28px 2px rgba(200, 30, 36, 0.24);
  transition: transform 0.9s ease-in-out, background-position 0.9s ease-in-out;
}

#outer #header h1.heading img.logo {
  display: block;
  position: absolute;
  top: 7px;
  left: 50%;
  z-index: 2;
  float: none;
  box-sizing: content-box;
  width: 0;
  height: 0;
  max-width: none;
  margin: 0 0 0 -46px;
  padding: 132px 92px;
  border: 0;
  border-radius: 50%;
  outline: 0;
  transform: translate(46px, 66px) rotateX(0deg) rotateY(0deg) translate(-46px, -66px) scale(0.5);
  transform-origin: 0 0;
  background-color: #6d0303;
  background-image: linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), linear-gradient(#0000, #0000), radial-gradient(circle 4.6px at 6px 6px, rgba(255, 255, 255, 0.99) 0, rgba(255, 240, 236, 0.9) 30%, rgba(255, 240, 236, 0) 100%), radial-gradient(ellipse 12px 1px at 13px 2px, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0)), radial-gradient(ellipse 1px 9.7px at 2px 10.7px, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0)), radial-gradient(circle 3.3px at 5px 5px, rgba(255, 255, 255, 0.99) 0, rgba(255, 240, 236, 0.9) 30%, rgba(255, 240, 236, 0) 100%), radial-gradient(ellipse 8.6px 1px at 9.6px 2px, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0)), radial-gradient(ellipse 1px 6.9px at 2px 7.9px, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0)), radial-gradient(circle 2.8px at 4px 4px, rgba(255, 255, 255, 0.99) 0, rgba(255, 240, 236, 0.9) 30%, rgba(255, 240, 236, 0) 100%), radial-gradient(ellipse 7.3px 1px at 8.3px 2px, rgba(255, 255, 255, 0.95), rgba(255, 255, 255, 0)), radial-gradient(ellipse 1px 5.9px at 2px 6.9px, rgba(255, 255, 255, 0.8), rgba(255, 255, 255, 0)), conic-gradient(from 63.4deg at -22.2px 26.6px, #ff9f8c 0 4.4deg, #0000 0), conic-gradient(from 231.5deg at 27px -4.2px, #720202 0 17.5deg, #0000 0), conic-gradient(from 143deg at -20.5px -28.2px, #dc0707 0 9deg, #0000 0), conic-gradient(from 259.3deg at 9px 26.8px, #940202 0 82.8deg, #0000 0), conic-gradient(from 113.2deg at -5px -3.2px, #f0453c 0 10.5deg, #0000 0), conic-gradient(from 163.9deg at 38.2px -1px, #c80303 0 93.4deg, #0000 0), conic-gradient(from 223.5deg at 6.2px 10.3px, #6a0101 0 115.1deg, #0000 0), conic-gradient(from 160.2deg at -0.8px -6.4px, #720202 0 16.8deg, #0000 0), linear-gradient(240.2deg, #0000 12.6px, #c80303 0 14.1px, #0000 0), conic-gradient(from 58.3deg at -0.9px 4.7px, #a80404 0 64.4deg, #0000 0), conic-gradient(from 13.7deg at 0.1px 17.7px, #6a0101 0 103.5deg, #0000 0), conic-gradient(from 267.5deg at 19.8px 1.8px, #6a0101 0 148.2deg, #0000 0), conic-gradient(from 37.8deg at -1.6px 13.9px, #f0453c 0 12.9deg, #0000 0), conic-gradient(from 165.3deg at 14.9px 0.2px, #a80404 0 92.3deg, #0000 0), conic-gradient(from 160.2deg at 2.2px -0.4px, #6a0101 0 25.4deg, #0000 0), conic-gradient(from 125deg at 1px -0.5px, #b70202 0 60.7deg, #0000 0), conic-gradient(from 55deg at -0.7px 7.2px, #a80404 0 69.5deg, #0000 0), conic-gradient(from 292.7deg at 6px 6.4px, #781414 0 90.6deg, #0000 0), conic-gradient(from 286.1deg at 4.7px 8.8px, #790202 0 90.8deg, #0000 0), conic-gradient(from 328.7deg at 4.5px 8.2px, #c80303 0 56.6deg, #0000 0), conic-gradient(from 335deg at 4.5px 9.4px, #720202 0 69.4deg, #0000 0), conic-gradient(from 199.7deg at 15.3px 5.8px, #830303 0 92.3deg, #0000 0), conic-gradient(from 119.3deg at -4.1px -2.2px, #6a0101 0 6.8deg, #0000 0), conic-gradient(from 150deg at 0.4px -0.5px, #790202 0 28deg, #0000 0), conic-gradient(from 8.5deg at 0.2px 22.8px, #6a0101 0 7.5deg, #0000 0), conic-gradient(from 226.4deg at 3.9px 6.6px, #720202 0 104.6deg, #0000 0), conic-gradient(from 167.7deg at -0.6px -21.4px, #6a0101 0 10.1deg, #0000 0), conic-gradient(from 192.7deg at 4.5px 8.9px, #5f0303 0 142deg, #0000 0), conic-gradient(from 74.9deg at 0.4px 7.6px, #781414 0 89deg, #0000 0), conic-gradient(from 358.7deg at 1px 8.8px, #790202 0 40.2deg, #0000 0), conic-gradient(from 247.4deg at 10.6px -0.5px, #720202 0 22.1deg, #0000 0), conic-gradient(from 140.9deg at 23px 12.8px, #720202 0 89.2deg, #0000 0), conic-gradient(from 343.9deg at 1.9px 8.2px, #720202 0 29.8deg, #0000 0), conic-gradient(from 304.1deg at 2.4px 1.9px, #b70202 0 148.7deg, #0000 0), conic-gradient(from 320.2deg at 26.7px 24.7px, #dc0707 0 55.3deg, #0000 0), conic-gradient(from 199.1deg at 2.5px 6.2px, #f0453c 0 143.6deg, #0000 0), conic-gradient(from 25deg at -23.8px 64.8px, #c80303 0 3.2deg, #0000 0), conic-gradient(from 172.4deg at 5.2px -1.3px, #781414 0 43.3deg, #0000 0), conic-gradient(from 9.8deg at -0.4px 10.7px, #c80303 0 113.2deg, #0000 0), conic-gradient(from 100.1deg at -16.8px -2.7px, #830303 0 8.8deg, #0000 0), conic-gradient(from 115.4deg at 3.8px 0.2px, #790202 0 111deg, #0000 0), conic-gradient(from 128.2deg at -1.4px -2.7px, #5f0303 0 25.4deg, #0000 0), conic-gradient(from 300.7deg at 1.9px 10.2px, #722322 0 67.5deg, #0000 0), linear-gradient(105.2deg, #0000 6.3px, #942020 0 6.9px, #0000 0), conic-gradient(from 175.3deg at 12.5px -7.1px, #5f0303 0 8.1deg, #0000 0), conic-gradient(from 4.5deg at 0.2px 4px, #942020 0 87.4deg, #0000 0), conic-gradient(from 331.3deg at 2.8px 9.8px, #942020 0 103.5deg, #0000 0), conic-gradient(from 226.4deg at 16.8px 3.2px, #720202 0 69deg, #0000 0), conic-gradient(from 108.1deg at -0.6px -0.1px, #790202 0 55.8deg, #0000 0), conic-gradient(from 112.8deg at 3.6px 20px, #5f0303 0 51.1deg, #0000 0), conic-gradient(from 171.6deg at 2px -0.3px, #b70202 0 71.9deg, #0000 0), conic-gradient(from 273.5deg at 5.6px 7.8px, #5f0303 0 54deg, #0000 0), conic-gradient(from 229.2deg at 14.2px -0.4px, #5f0303 0 25.1deg, #0000 0), conic-gradient(from 280.1deg at 4.4px 8px, #830303 0 54.8deg, #0000 0), conic-gradient(from 165.2deg at 28px 20.6px, #720202 0 55.6deg, #0000 0), conic-gradient(from 175.6deg at 5.4px 1.4px, #790202 0 106.5deg, #0000 0), conic-gradient(from 258.1deg at 2.4px 8.5px, #790202 0 109.7deg, #0000 0), conic-gradient(from 201.6deg at 6.8px -1.7px, #b70202 0 13.1deg, #0000 0), conic-gradient(from 129.2deg at 4.9px 9.4px, #6a0101 0 251.7deg, #0000 0), conic-gradient(from 44.4deg at -9px 12.4px, #830303 0 22.6deg, #0000 0), conic-gradient(from 120.7deg at -0.6px -0.5px, #6c0f0f 0 47.1deg, #0000 0), conic-gradient(from 8.1deg at -0.4px 24.2px, #6c0f0f 0 15.2deg, #0000 0), conic-gradient(from 9.8deg at -0.1px 21.9px, #830303 0 14.7deg, #0000 0), conic-gradient(from 204.5deg at 4.8px 28.8px, #940202 0 52.5deg, #0000 0), conic-gradient(from 297.2deg at 13.6px 7.3px, #790202 0 30.5deg, #0000 0), conic-gradient(from 304.1deg at 36.1px 24.6px, #dc0707 0 72deg, #0000 0), conic-gradient(from 330.2deg at 19.8px 35.1px, #f0453c 0 36deg, #0000 0), conic-gradient(from 306.6deg at 11.2px 21.8px, #6a0101 0 30.7deg, #0000 0), conic-gradient(from 231.5deg at 10px -0.2px, #b70202 0 17.5deg, #0000 0), conic-gradient(from 353deg at 1.6px 11px, #a80404 0 24.5deg, #0000 0), conic-gradient(from 211.1deg at 6.9px 1.7px, #720202 0 85.6deg, #0000 0), conic-gradient(from 301.7deg at 5.4px 13.9px, #720202 0 83.9deg, #0000 0), conic-gradient(from 273.1deg at 9.4px 3.9px, #c80303 0 22.4deg, #0000 0), conic-gradient(from 3.1deg at 1.7px 18.8px, #940202 0 113.2deg, #0000 0), conic-gradient(from 322deg at 4.1px 6.6px, #a80404 0 50.9deg, #0000 0), conic-gradient(from 26.4deg at 3.6px 3.9px, #dc0707 0 89.3deg, #0000 0), conic-gradient(from 31.8deg at 3.5px 4.8px, #790202 0 85.4deg, #0000 0), conic-gradient(from 60.5deg at -0.1px 1.2px, #790202 0 100.5deg, #0000 0), conic-gradient(from 305deg at 1.9px 5.4px, #790202 0 81.4deg, #0000 0), conic-gradient(from 213deg at 18.2px 3px, #6a0101 0 67.1deg, #0000 0), conic-gradient(from 169deg at 19.8px 10.6px, #720202 0 40.8deg, #0000 0), conic-gradient(from 311.2deg at 6.9px 6.5px, #c80303 0 25.6deg, #0000 0), conic-gradient(from 201.3deg at 6.8px -8.6px, #830303 0 7.6deg, #0000 0), conic-gradient(from 24.8deg at -0.3px 13.1px, #720202 0 99.1deg, #0000 0), conic-gradient(from 12.4deg at 0.3px 7.1px, #830303 0 32.2deg, #0000 0), conic-gradient(from 26.5deg at -0.2px 15.1px, #6a0101 0 101.7deg, #0000 0), conic-gradient(from 83.2deg at 5.4px 17.1px, #5f0303 0 44.1deg, #0000 0), conic-gradient(from 59.3deg at -0.3px 2.4px, #6a0101 0 59.6deg, #0000 0), conic-gradient(from 166.7deg at 1.2px -0.4px, #a80404 0 81deg, #0000 0), conic-gradient(from 265.1deg at 2.1px 4.1px, #790202 0 104.5deg, #0000 0), conic-gradient(from 29.7deg at 0.4px 7.7px, #a80404 0 14.7deg, #0000 0), conic-gradient(from 109.3deg at -1px -0.4px, #6a0101 0 27.2deg, #0000 0), conic-gradient(from 41deg at -4px 9px, #830303 0 14.7deg, #0000 0), conic-gradient(from 15.3deg at -0.4px 6.9px, #c80303 0 100deg, #0000 0), conic-gradient(from 327.7deg at 20.5px 47.7px, #6a0101 0 165.2deg, #0000 0), conic-gradient(from 13.7deg at -0.3px 17.7px, #5f0303 0 69.5deg, #0000 0), conic-gradient(from 121.7deg at -0.2px -0.5px, #830303 0 51.3deg, #0000 0), conic-gradient(from 304.2deg at 14.7px 26.3px, #6a0101 0 86.8deg, #0000 0), conic-gradient(from 341deg at 3.6px 19.1px, #c80303 0 50.1deg, #0000 0), conic-gradient(from 163.9deg at -1px -8.3px, #6c0f0f 0 9.4deg, #0000 0), conic-gradient(from 273.1deg at 14.6px 16px, #722322 0 70.8deg, #0000 0), conic-gradient(from 285.3deg at 3.7px 5.3px, #6a0101 0 71.2deg, #0000 0), conic-gradient(from 323.5deg at 7.2px 9.1px, #5f0303 0 58.4deg, #0000 0), conic-gradient(from 352.1deg at 0.4px 3px, #790202 0 67.4deg, #0000 0), conic-gradient(from 255.1deg at 10.7px 7.8px, #830303 0 72.5deg, #0000 0), conic-gradient(from 103deg at -3.5px 0.3px, #830303 0 16.4deg, #0000 0), conic-gradient(from 122.9deg at -0.3px -0.2px, #b70202 0 15.7deg, #0000 0), conic-gradient(from 62.6deg at -0.7px 1.2px, #830303 0 90.8deg, #0000 0), conic-gradient(from 198.7deg at 3.7px 0.2px, #790202 0 40.6deg, #0000 0), conic-gradient(from 332.1deg at 6.9px 11.4px, #720202 0 46.6deg, #0000 0), conic-gradient(from 149deg at 0.8px -0.6px, #790202 0 63.8deg, #0000 0), conic-gradient(from 116.3deg at -0.3px -0.2px, #c80303 0 66.8deg, #0000 0), conic-gradient(from 155.9deg at 0.3px -2.8px, #790202 0 10.3deg, #0000 0), conic-gradient(from 344.6deg at 0.2px 3.7px, #720202 0 77.1deg, #0000 0), conic-gradient(from 235.1deg at 22.1px -10.1px, #790202 0 6.2deg, #0000 0), conic-gradient(from 131.2deg at -0.2px -0.7px, #a80404 0 19.9deg, #0000 0), conic-gradient(from 337.1deg at 4.5px 10.4px, #dc0707 0 45.7deg, #0000 0), conic-gradient(from 184.5deg at 13.6px -0.1px, #781414 0 32.6deg, #0000 0), conic-gradient(from 161deg at 9.9px 11.8px, #722322 0 28.7deg, #0000 0), conic-gradient(from 218.9deg at 11px 3.4px, #790202 0 155.8deg, #0000 0), conic-gradient(from 305.2deg at 11.1px 15.6px, #6a0101 0 63.8deg, #0000 0), conic-gradient(from 189deg at 3.6px -2.9px, #720202 0 14deg, #0000 0), conic-gradient(from 283.5deg at 11.6px 24.6px, #790202 0 58.3deg, #0000 0), conic-gradient(from 85.6deg at 0.8px 0.5px, #a80404 0 120.7deg, #0000 0), conic-gradient(from 26.4deg at -39.1px 90px, #dc0707 0 2.5deg, #0000 0), conic-gradient(from 191.1deg at 3.8px 0.2px, #a80404 0 60.2deg, #0000 0), conic-gradient(from 171deg at 3.1px -1.1px, #b70202 0 53.3deg, #0000 0), conic-gradient(from 342.1deg at 6.7px 21.6px, #830303 0 6.1deg, #0000 0), conic-gradient(from 326.3deg at 1.6px 7.7px, #790202 0 30.6deg, #0000 0), conic-gradient(from 126.3deg at 0.3px 9.1px, #6a0101 0 46.6deg, #0000 0), conic-gradient(from 158.3deg at 5.5px -0.1px, #720202 0 48.2deg, #0000 0), conic-gradient(from 154.7deg at 3.7px -0.7px, #6a0101 0 51.8deg, #0000 0), conic-gradient(from 26.5deg at -1.3px 11.3px, #940202 0 119.1deg, #0000 0), conic-gradient(from 83.2deg at 6.2px 17px, #5f0303 0 65.4deg, #0000 0), conic-gradient(from 327.2deg at 2.9px 9.2px, #830303 0 127.7deg, #0000 0), conic-gradient(from 303.8deg at 10.2px 13.8px, #6a0101 0 203.4deg, #0000 0), conic-gradient(from 333.4deg at 11.1px 22.7px, #830303 0 53deg, #0000 0), conic-gradient(from 16.1deg at 3px 28.6px, #6a0101 0 108deg, #0000 0), conic-gradient(from 208.6deg at 5.7px 0.3px, #a80404 0 16.2deg, #0000 0), conic-gradient(from 58deg at 0.9px 1.2px, #6a0101 0 161deg, #0000 0), conic-gradient(from 5.8deg at -0.2px 6.2px, #790202 0 19.8deg, #0000 0), conic-gradient(from 240.1deg at 8.8px 0.9px, #b70202 0 34.8deg, #0000 0), conic-gradient(from 240.5deg at 8.8px 1.8px, #790202 0 84.1deg, #0000 0), conic-gradient(from 63.5deg at -12.4px 12.9px, #dc0707 0 14.5deg, #0000 0), conic-gradient(from 278deg at 7.6px 5.1px, #c80303 0 73.7deg, #0000 0), conic-gradient(from 238.3deg at 9.8px 8.7px, #6a0101 0 52.1deg, #0000 0), conic-gradient(from 331deg at 8.9px 5.4px, #830303 0 26.8deg, #0000 0), conic-gradient(from 44.6deg at -0.5px 4.4px, #5f0303 0 41.7deg, #0000 0), conic-gradient(from 46.6deg at -0.4px 5.6px, #720202 0 39.8deg, #0000 0), conic-gradient(from 103.4deg at 0.4px 4px, #6a0101 0 75.7deg, #0000 0), conic-gradient(from 2.3deg at 1.7px 71px, #720202 0 15.9deg, #0000 0), conic-gradient(from 8.2deg at 0.4px 20.9px, #6a0101 0 161.6deg, #0000 0), conic-gradient(from 344.1deg at 8.8px 33.6px, #c80303 0 12.4deg, #0000 0), conic-gradient(from 25.4deg at -7.2px 20.5px, #940202 0 4.3deg, #0000 0), conic-gradient(from 15.2deg at -2.6px 19.8px, #720202 0 6.1deg, #0000 0), conic-gradient(from 16deg at -0.5px 3.5px, #830303 0 139.1deg, #0000 0), conic-gradient(from 55.4deg at 2.7px 20px, #720202 0 112.9deg, #0000 0), conic-gradient(from 167.6deg at 3.7px -0.1px, #830303 0 90.5deg, #0000 0), conic-gradient(from 78.1deg at 0.1px 4.5px, #6a0101 0 93.9deg, #0000 0), conic-gradient(from 161.1deg at 4.4px 10.5px, #790202 0 74.5deg, #0000 0), conic-gradient(from 30.7deg at 8.4px 5.9px, #720202 0 153.8deg, #0000 0), conic-gradient(from 118.2deg at 1.1px -0.5px, #6a0101 0 86.3deg, #0000 0), conic-gradient(from 13.3deg at -0.2px 3px, #c80303 0 155.8deg, #0000 0), conic-gradient(from 205.4deg at 2.4px 0.7px, #720202 0 96deg, #0000 0), conic-gradient(from 299.6deg at 29.7px 17.1px, #790202 0 2deg, #0000 0), conic-gradient(from 130.2deg at -0.1px -0.6px, #830303 0 31.5deg, #0000 0), conic-gradient(from 167.8deg at 22.4px 20.8px, #781414 0 89.4deg, #0000 0), conic-gradient(from 345.4deg at 0.6px 5.8px, #720202 0 42.3deg, #0000 0), conic-gradient(from 161.4deg at 3.8px 2.3px, #830303 0 34.7deg, #0000 0), conic-gradient(from 47.6deg at 11px 27.1px, #720202 0 11.6deg, #0000 0), conic-gradient(from 328deg at 6.5px 13.6px, #790202 0 50.8deg, #0000 0), conic-gradient(from 332.1deg at 13px 22.3px, #720202 0 44.9deg, #0000 0), conic-gradient(from 345.4deg at 4.9px 21.9px, #790202 0 63.6deg, #0000 0), conic-gradient(from 346.1deg at 2.3px 10.7px, #a80404 0 93.2deg, #0000 0), conic-gradient(from 59.3deg at -0.4px 4.9px, #dc0707 0 65.8deg, #0000 0), conic-gradient(from 309.2deg at 7.3px 8.4px, #6a0101 0 14.6deg, #0000 0), conic-gradient(from 359.5deg at 7.2px 11.5px, #781414 0 123.6deg, #0000 0), conic-gradient(from 7.4deg at 0.2px 7px, #830303 0 64.4deg, #0000 0), conic-gradient(from 169deg at 15.1px -1.2px, #720202 0 18.4deg, #0000 0), conic-gradient(from 37.4deg at 19.8px 2.6px, #6a0101 0 142.8deg, #0000 0), conic-gradient(from 351.6deg at 2px 10.6px, #790202 0 11.9deg, #0000 0), conic-gradient(from 306deg at 6.5px 5.5px, #6a0101 0 24.2deg, #0000 0), conic-gradient(from 348.1deg at 1px 4.3px, #830303 0 86.8deg, #0000 0), conic-gradient(from 1deg at 0.1px 7.5px, #5f0303 0 37.9deg, #0000 0), conic-gradient(from 15.2deg at 3.4px 11.8px, #940202 0 6.1deg, #0000 0), conic-gradient(from 75.7deg at -0.2px 0.3px, #b70202 0 101.5deg, #0000 0), conic-gradient(from 78.1deg at -0.3px 0.9px, #b70202 0 89.5deg, #0000 0), conic-gradient(from 168.4deg at 12.1px 3.7px, #720202 0 37.4deg, #0000 0), conic-gradient(from 342.7deg at 10.7px 39.6px, #bd2524 0 5.7deg, #0000 0), conic-gradient(from 125.6deg at 0.4px 0.4px, #c80303 0 43.5deg, #0000 0), conic-gradient(from 64.2deg at -0.4px 1.6px, #6a0101 0 102.3deg, #0000 0), conic-gradient(from 115.4deg at -0.6px -0.9px, #940202 0 55.2deg, #0000 0), conic-gradient(from 175.3deg at 14.2px 13px, #5f0303 0 63deg, #0000 0), conic-gradient(from 244.2deg at 4px 1.7px, #781414 0 46.2deg, #0000 0), conic-gradient(from 244.2deg at 11.5px 4.9px, #6c0f0f 0 52deg, #0000 0), conic-gradient(from 301.4deg at 17.3px 16.4px, #940202 0 40.4deg, #0000 0), conic-gradient(from 196.1deg at 14.1px -3.8px, #a80404 0 37.9deg, #0000 0), conic-gradient(from 342.7deg at 3.7px 16.2px, #790202 0 80.6deg, #0000 0), conic-gradient(from 64.2deg at -0.2px 4.8px, #720202 0 97.6deg, #0000 0), conic-gradient(from 342.7deg at 3.6px 16.6px, #6a0101 0 32.1deg, #0000 0), conic-gradient(from 253.1deg at 8.4px 10.8px, #720202 0 123deg, #0000 0), conic-gradient(from 252.7deg at 21.9px 13.2px, #830303 0 43.6deg, #0000 0), conic-gradient(from 342.7deg at 7.5px 29.2px, #6a0101 0 33.4deg, #0000 0), conic-gradient(from 26.7deg at 0.3px 19.7px, #830303 0 73.4deg, #0000 0), conic-gradient(from 250.6deg at 19.1px 3px, #940202 0 30.8deg, #0000 0), conic-gradient(from 249deg at 41px 8.8px, #790202 0 47.8deg, #0000 0), conic-gradient(from 27.9deg at 0.3px 6.4px, #a80404 0 136deg, #0000 0), conic-gradient(from 131.8deg at -3.3px -5.9px, #c80303 0 19.3deg, #0000 0), conic-gradient(from 31deg at -2.3px 19.2px, #830303 0 69deg, #0000 0), conic-gradient(from 352.7deg at 3.5px 15.3px, #940202 0 145.6deg, #0000 0), conic-gradient(from 321.2deg at 25.4px 31.9px, #b70202 0 9.9deg, #0000 0), conic-gradient(from 320.1deg at 8.7px 14.3px, #790202 0 13.8deg, #0000 0), conic-gradient(from 0.3deg at -0.2px 4.6px, #940202 0 37.2deg, #0000 0), conic-gradient(from 43.3deg at -21.3px 61.4px, #6a0101 0 4.7deg, #0000 0), conic-gradient(from 153.2deg at 3.7px -0.4px, #720202 0 49.6deg, #0000 0), conic-gradient(from 96.4deg at 12.3px 5.3px, #6a0101 0 106.4deg, #0000 0), conic-gradient(from 102.6deg at -0.2px 0, #a80404 0 44.6deg, #0000 0), conic-gradient(from 116.4deg at 12.5px 8.5px, #830303 0 204.9deg, #0000 0), conic-gradient(from 222.6deg at 5.6px -0.1px, #720202 0 36.5deg, #0000 0), conic-gradient(from 332.2deg at 0.8px 4.7px, #830303 0 64.1deg, #0000 0), conic-gradient(from 332.2deg at 0.7px 5.4px, #790202 0 50.8deg, #0000 0), conic-gradient(from 38.8deg at -1.2px 6px, #c80303 0 12.3deg, #0000 0), conic-gradient(from 18.2deg at 9.4px 6.2px, #6a0101 0 265.2deg, #0000 0), conic-gradient(from 340.3deg at 1.3px 4.4px, #6c0f0f 0 133.9deg, #0000 0), conic-gradient(from 327.4deg at 2.4px 3.6px, #781414 0 59.6deg, #0000 0), conic-gradient(from 17.2deg at -1.2px 12.6px, #720202 0 8.7deg, #0000 0), conic-gradient(from 337.6deg at 3.3px 11.2px, #6a0101 0 281.8deg, #0000 0), conic-gradient(from 295.5deg at 4px 8.8px, #720202 0 298.4deg, #0000 0), conic-gradient(from 18.7deg at 7.4px 46.5px, #6a0101 0 4.2deg, #0000 0), conic-gradient(from 196deg at 7.4px 11px, #720202 0 162.4deg, #0000 0), conic-gradient(from 127.5deg at 7.3px -0.5px, #6a0101 0 73.8deg, #0000 0), conic-gradient(from 190.9deg at 6.4px -3.4px, #940202 0 14.6deg, #0000 0), conic-gradient(from 13.3deg at 15.6px 10.6px, #720202 0 71.8deg, #0000 0), conic-gradient(from 345deg at 0.5px 4.7px, #b70202 0 26.2deg, #0000 0), conic-gradient(from 290.1deg at 0.8px 5px, #940202 0 81deg, #0000 0), conic-gradient(from 181.2deg at 1.3px 2.2px, #940202 0 241.3deg, #0000 0), conic-gradient(from 192.7deg at 3.9px 5.1px, #6a0101 0 132.8deg, #0000 0), conic-gradient(from 54.3deg at 2.7px 5.5px, #872e2d 0 66.4deg, #0000 0), conic-gradient(from 169.1deg at 2.8px -1px, #6c0f0f 0 24.2deg, #0000 0), conic-gradient(from 135.7deg at -0.2px -1.1px, #6c0f0f 0 21.2deg, #0000 0), conic-gradient(from 322.2deg at 2.2px 6.2px, #dc0707 0 21.7deg, #0000 0), conic-gradient(from 17.9deg at -0.2px 3.8px, #a80404 0 37.6deg, #0000 0), conic-gradient(from 13.8deg at -0.5px 8.7px, #830303 0 41.7deg, #0000 0), conic-gradient(from 198.7deg at 8.9px 6.4px, #790202 0 133.4deg, #0000 0), conic-gradient(from 302.9deg at 4.7px 9.1px, #bd2524 0 40deg, #0000 0), conic-gradient(from 313.8deg at 7.6px 27.6px, #942020 0 50.2deg, #0000 0), conic-gradient(from 342.9deg at 0.7px 2.1px, #872e2d 0 140deg, #0000 0), conic-gradient(from 13.3deg at -2.6px 17px, #942020 0 38.8deg, #0000 0), conic-gradient(from 132.5deg at 1.8px -0.4px, #830303 0 74.4deg, #0000 0), linear-gradient(334.2deg, #0000 5.2px, #781414 0 13.5px, #0000 0), conic-gradient(from 26.2deg at 3.7px 7.2px, #c80303 0 84.7deg, #0000 0), conic-gradient(from 111deg at 1.2px -0.6px, #940202 0 96.9deg, #0000 0), conic-gradient(from 219.2deg at 0.7px 4.3px, #940202 0 150.4deg, #0000 0), conic-gradient(from 351.6deg at 0.7px 6.4px, #940202 0 155.1deg, #0000 0), conic-gradient(from 351.6deg at 4px 29.6px, #b70202 0 11.9deg, #0000 0), conic-gradient(from 31.8deg at -3.7px 16.5px, #790202 0 13.8deg, #0000 0), conic-gradient(from 346.1deg at 0.7px 2.7px, #6a0101 0 105.7deg, #0000 0), conic-gradient(from 343.9deg at 2.3px 10.9px, #f0453c 0 73.7deg, #0000 0), conic-gradient(from 343.9deg at 2.1px 16.1px, #940202 0 66.8deg, #0000 0), conic-gradient(from 19.1deg at -0.1px 10.3px, #b70202 0 25.8deg, #0000 0), conic-gradient(from 173deg at 0.9px -1.9px, #f0453c 0 18.4deg, #0000 0), conic-gradient(from 11.4deg at 0.1px 3px, #dc0707 0 39.8deg, #0000 0), conic-gradient(from 70.6deg at -1.4px 2px, #bd2524 0 20.6deg, #0000 0), conic-gradient(from 36.3deg at -1.6px 8.2px, #940202 0 14.2deg, #0000 0), conic-gradient(from 123.8deg at -6px -4.2px, #dc0707 0 2.4deg, #0000 0), conic-gradient(from 113.2deg at -1px -0.2px, #a80404 0 10.5deg, #0000 0), conic-gradient(from 323deg at 8.4px 23.2px, #6c0f0f 0 64.1deg, #0000 0), conic-gradient(from 323deg at 4.1px 15.4px, #a80404 0 60deg, #0000 0), conic-gradient(from 25.4deg at 0.3px 14px, #bd2524 0 51.4deg, #0000 0), conic-gradient(from 15.6deg at -0.2px 19.5px, #942020 0 13deg, #0000 0), conic-gradient(from 271.2deg at 19.6px 12.2px, #722322 0 71.9deg, #0000 0), conic-gradient(from 211.1deg at 13.2px -4.6px, #6a0101 0 13.2deg, #0000 0), conic-gradient(from 344.1deg at 2px 8.9px, #a80404 0 14.6deg, #0000 0), conic-gradient(from 89.2deg at -0.6px 9.1px, #940202 0 66.3deg, #0000 0), conic-gradient(from 312.7deg at 16.6px 13px, #5f0303 0 22.7deg, #0000 0), conic-gradient(from 192.6deg at 3.9px 18.9px, #720202 0 43.3deg, #0000 0), conic-gradient(from 12.6deg at 0.1px 6.8px, #940202 0 9.7deg, #0000 0), conic-gradient(from 125.8deg at -0.1px -0.6px, #6a0101 0 65.4deg, #0000 0), conic-gradient(from 251.3deg at 1.8px 2.2px, #b70202 0 119.8deg, #0000 0), conic-gradient(from 7.8deg at -0.3px 2.2px, #790202 0 77.9deg, #0000 0), conic-gradient(from 359.6deg at 0.1px 3.2px, #830303 0 158.3deg, #0000 0), conic-gradient(from 249.9deg at 1.7px 2.5px, #6a0101 0 98.3deg, #0000 0), conic-gradient(from 44.4deg at 0.2px 5.8px, #720202 0 60.3deg, #0000 0), conic-gradient(from 110.4deg at -6.8px 2.5px, #6a0101 0 33.2deg, #0000 0), conic-gradient(from 118.9deg at 0.9px -0.6px, #c80303 0 64.6deg, #0000 0), conic-gradient(from 67.2deg at 20.8px 16.9px, #720202 0 87.6deg, #0000 0), conic-gradient(from 201.4deg at 16px -2px, #790202 0 56.5deg, #0000 0), conic-gradient(from 61.2deg at 3px 1.5px, #720202 0 146.6deg, #0000 0), conic-gradient(from 236.4deg at 1.7px 2.4px, #790202 0 136deg, #0000 0), conic-gradient(from 93.3deg at -0.5px 0.3px, #720202 0 19.5deg, #0000 0), conic-gradient(from 62.6deg at 3.2px 11px, #5f0303 0 101.2deg, #0000 0), conic-gradient(from 118.2deg at 10.1px 3.3px, #6a0101 0 95.7deg, #0000 0), conic-gradient(from 63.8deg at -0.8px 8.9px, #720202 0 40.9deg, #0000 0), conic-gradient(from 67deg at -1px 22.8px, #6a0101 0 46.3deg, #0000 0), conic-gradient(from 338.8deg at 23.5px 35.2px, #f0453c 0 42.2deg, #0000 0), conic-gradient(from 175.3deg at 13.1px -0.4px, #5f0303 0 79deg, #0000 0), conic-gradient(from 57.9deg at -1.1px 2.9px, #830303 0 60.3deg, #0000 0), conic-gradient(from 24.5deg at 3.1px 4.9px, #6a0101 0 69.4deg, #0000 0), conic-gradient(from 54.4deg at -0.3px 3px, #bd2524 0 66.4deg, #0000 0), conic-gradient(from 357.4deg at 2.9px 65.5px, #722322 0 18.2deg, #0000 0), conic-gradient(from 39.6deg at -0.8px 10.4px, #942020 0 127.5deg, #0000 0), conic-gradient(from 152deg at 4.3px 6.2px, #bd2524 0 38.2deg, #0000 0), conic-gradient(from 300.7deg at 5.9px 14.8px, #872e2d 0 77.4deg, #0000 0), conic-gradient(from 10.2deg at -0.3px 10.9px, #722322 0 112.7deg, #0000 0), conic-gradient(from 300.7deg at 28.7px 42.2px, #722322 0 42.4deg, #0000 0), conic-gradient(from 21.7deg at 3.5px 41.4px, #6a0101 0 26.5deg, #0000 0), conic-gradient(from 335.9deg at 1.3px 6.1px, #720202 0 55deg, #0000 0), conic-gradient(from 313.5deg at 1.6px 5.6px, #790202 0 89.4deg, #0000 0), linear-gradient(28.2deg, #0000 8.5px, #6a0101 0 22.3px, #0000 0), conic-gradient(from 195.3deg at 11.8px -0.5px, #720202 0 24.2deg, #0000 0), conic-gradient(from 273.2deg at 81.7px 31.6px, #6a0101 0 10.7deg, #0000 0), conic-gradient(from 2.9deg at -1.7px 47.1px, #720202 0 12.7deg, #0000 0), conic-gradient(from 298.2deg at 67.2px 73.4px, #6a0101 0 18.5deg, #0000 0), conic-gradient(from 175.3deg at 13px -1.3px, #5f0303 0 34.8deg, #0000 0), conic-gradient(from 358.4deg at 14.2px 23.9px, #6a0101 0 41.1deg, #0000 0), conic-gradient(from 239.3deg at 4.7px -0.1px, #bd2524 0 16.2deg, #0000 0), conic-gradient(from 61.2deg at 10.9px 1.6px, #a80404 0 60.3deg, #0000 0), conic-gradient(from 207.8deg at 4.7px 6.6px, #720202 0 304.3deg, #0000 0), conic-gradient(from 2.9deg at 0.2px 9.4px, #720202 0 107deg, #0000 0), conic-gradient(from 28.8deg at 0.2px 1.7px, #872e2d 0 94.1deg, #0000 0), conic-gradient(from 183.1deg at 1.2px -3.3px, #830303 0 7.1deg, #0000 0), linear-gradient(93deg, #0000 2.1px, #940202 0 2.7px, #0000 0), conic-gradient(from 216.5deg at 3.1px -0.5px, #830303 0 23.6deg, #0000 0), conic-gradient(from 216.5deg at 9.1px -2.5px, #6a0101 0 23.6deg, #0000 0), conic-gradient(from 240.1deg at 12.1px 0.5px, #790202 0 31.6deg, #0000 0), conic-gradient(from 105.1deg at 2.4px -0.2px, #790202 0 132.8deg, #0000 0), conic-gradient(from 199deg at 1.6px 0.3px, #790202 0 27.6deg, #0000 0), conic-gradient(from 327.1deg at 1.8px 3.3px, #790202 0 77.8deg, #0000 0), conic-gradient(from 203.3deg at 6.5px 6.3px, #790202 0 5.2deg, #0000 0), conic-gradient(from 16.3deg at 1px 24.6px, #720202 0 7deg, #0000 0), conic-gradient(from 188.6deg at 3.1px -0.7px, #f0453c 0 25.1deg, #0000 0), conic-gradient(from 152.2deg at 0.9px -1.6px, #830303 0 35.8deg, #0000 0), conic-gradient(from 320.2deg at 6.7px 13.1px, #a80404 0 55.9deg, #0000 0), conic-gradient(from 306.6deg at 13.5px 23.5px, #6a0101 0 69.5deg, #0000 0), conic-gradient(from 330.2deg at 9px 16px, #a80404 0 60.1deg, #0000 0), conic-gradient(from 340.1deg at 4.9px 20.4px, #830303 0 74.9deg, #0000 0), conic-gradient(from 16.1deg at -2.3px 20.2px, #720202 0 38.9deg, #0000 0), conic-gradient(from 335.9deg at 17.2px 31.6px, #6a0101 0 29.8deg, #0000 0), conic-gradient(from 202.6deg at 1.1px 1.6px, #830303 0 178.5deg, #0000 0), conic-gradient(from 356.1deg at 20.2px 7.9px, #720202 0 49deg, #0000 0), conic-gradient(from 315.5deg at 11.5px 12.8px, #720202 0 18.5deg, #6a0101 0 44.3deg, #720202 0 67.2deg, #0000 0), conic-gradient(from 337.3deg at 2.5px 12.8px, #a80404 0 13.6deg, #b70202 0 67.2deg, #0000 0), conic-gradient(from 12.8deg at -0.1px 9.2px, #6a0101 0 81deg, #0000 0), conic-gradient(from 266.1deg at 10.1px 9.2px, #722322 0 49.2deg, #781414 0 81deg, #0000 0), conic-gradient(from 16.1deg at -0.3px 26.1px, #720202 0 77.8deg, #0000 0), conic-gradient(from 266.1deg at 8.3px 26.1px, #722322 0 77.8deg, #0000 0), conic-gradient(from 192.8deg at 10.1px 0.8px, #720202 0 38deg, #6a0101 0 81deg, #0000 0), conic-gradient(from 86.1deg at -0.1px 0.8px, #6a0101 0 81deg, #0000 0), conic-gradient(from 147.6deg at 1.5px -0.1px, #6a0101 0 37.2deg, #0000 0), conic-gradient(from 175.1deg at 6.5px -0.1px, #5f0303 0 37.2deg, #0000 0), conic-gradient(from 190.2deg at 7.2px -1.4px, #720202 0 18.6deg, #0000 0), conic-gradient(from 28.3deg at 1.9px 18.4px, #6a0101 0 20.7deg, #0000 0), conic-gradient(from 310.9deg at 10.1px 19.4px, #5f0303 0 20.7deg, #0000 0), conic-gradient(from 336.3deg at 6.1px 8.2px, #720202 0 63.6deg, #0000 0), conic-gradient(from 92.5deg at 0.1px 0.3px, #720202 0 21.6deg, #790202 0 63.3deg, #0000 0), conic-gradient(from 204.2deg at 5.9px 0.3px, #720202 0 63.3deg, #0000 0), conic-gradient(from 349.8deg at 2.9px 14.6px, #781414 0 10.6deg, #6c0f0f 0 17.4deg, #0000 0), conic-gradient(from 352.7deg at 2.1px 14.6px, #720202 0 17.4deg, #0000 0), conic-gradient(from 172.7deg at 2.9px -2.6px, #720202 0 17.4deg, #0000 0), conic-gradient(from 327.6deg at 4.3px 17.3px, #6a0101 0 41.5deg, #0000 0), conic-gradient(from 251.2deg at 9.3px 0.6px, #6a0101 0 112.4deg, #0000 0), conic-gradient(from 288.8deg at 8.7px 3.6px, #6a0101 0 74.5deg, #0000 0), conic-gradient(from 86.1deg at 1px 0.2px, #6a0101 0 67.7deg, #720202 0 96.4deg, #0000 0), conic-gradient(from 331.2deg at 12px 16.9px, #781414 0 9.2deg, #6c0f0f 0 171.3deg, #0000 0), conic-gradient(from 208.8deg at 7px 4.2px, #6a0101 0 15.2deg, #720202 0 151.3deg, #0000 0), conic-gradient(from 213.5deg at 6px 3px, #720202 0 115.2deg, #0000 0), conic-gradient(from 273.9deg at 7.9px 26.2px, #720202 0 99deg, #0000 0), conic-gradient(from 114.1deg at -1px -0.6px, #6c0f0f 0 28.4deg, #0000 0), conic-gradient(from 322.6deg at 14.3px 33.7px, #6c0f0f 0 53.2deg, #0000 0), conic-gradient(from 217.4deg at 8px -0.6px, #c80303 0 28.4deg, #0000 0), conic-gradient(from 344.3deg at 6.7px 33.7px, #6a0101 0 13.5deg, #c80303 0 15deg, #6a0101 0 41.6deg, #a80404 0 46.5deg, #720202 0 53.2deg, #0000 0), conic-gradient(from 347.2deg at 7.1px 26.2px, #781414 0 10.6deg, #942020 0 14.2deg, #781414 0 15.9deg, #722322 0 99deg, #0000 0), conic-gradient(from 177.4deg at 24px 0.2px, #720202 0 60.4deg, #6a0101 0 96.4deg, #0000 0), conic-gradient(from 170.9deg at 4.3px 2.7px, #720202 0 41.5deg, #0000 0), conic-gradient(from 164.3deg at 14.3px -0.7px, #6a0101 0 53.2deg, #0000 0), conic-gradient(from 208.3deg at 13.1px 2.6px, #6a0101 0 54.5deg, #0000 0), conic-gradient(from 272.7deg at 13.9px 17.9px, #6a0101 0 47.5deg, #0000 0), conic-gradient(from 142.6deg at 2.2px -0.7px, #790202 0 6.6deg, #a80404 0 44.7deg, #0000 0), conic-gradient(from 142.6deg at 6.7px -0.7px, #720202 0 53.2deg, #0000 0), conic-gradient(from 185.1deg at 7.1px -3.3px, #720202 0 11deg, #0000 0), conic-gradient(from 93.9deg at 1.6px 0.3px, #720202 0 92deg, #0000 0), conic-gradient(from 242.8deg at 7.2px 22.1px, #720202 0 100.9deg, #0000 0), conic-gradient(from 174.1deg at 7.4px 0.3px, #720202 0 92deg, #0000 0), conic-gradient(from 67deg at -0.4px 1.7px, #6a0101 0 80.6deg, #0000 0), conic-gradient(from 117.2deg at 6.6px -0.4px, #720202 0 68.2deg, #6a0101 0 73.2deg, #6c0f0f 0 78.5deg, #0000 0), conic-gradient(from 164.3deg at 0.4px -0.4px, #790202 0 78.5deg, #0000 0), conic-gradient(from 212.4deg at 3.4px 1.7px, #6a0101 0 80.6deg, #0000 0), conic-gradient(from 212.4deg at 14.7px 9.8px, #790202 0 39.6deg, #5f0303 0 100.4deg, #0000 0), conic-gradient(from 212.4deg at 13.9px 15.2px, #5f0303 0 101.1deg, #720202 0 116.3deg, #0000 0), conic-gradient(from 247deg at 3.4px 4.3px, #5f0303 0 80.6deg, #0000 0), conic-gradient(from 32.4deg at -0.4px 4.3px, #6a0101 0 80.6deg, #0000 0), conic-gradient(from 215.2deg at 14.8px 11.2px, #5f0303 0 122.1deg, #0000 0), conic-gradient(from 309.8deg at 9.7px 13.2px, #720202 0 27.5deg, #0000 0), conic-gradient(from 322.6deg at 2.6px 4.5px, #6a0101 0 61.1deg, #0000 0), conic-gradient(from 335deg at 7.5px 18.3px, #6a0101 0 59.5deg, #790202 0 75.2deg, #0000 0), conic-gradient(from 324.8deg at 6.8px 16.8px, #720202 0 21.3deg, #6a0101 0 57.9deg, #0000 0), conic-gradient(from 336.3deg at 1.4px 4.5px, #6a0101 0 61.1deg, #0000 0), conic-gradient(from 156.9deg at -0.3px -4.8px, #c80303 0 16.3deg, #0000 0), conic-gradient(from 6.8deg at -0.3px 9.8px, #720202 0 16.3deg, #0000 0), conic-gradient(from 336.9deg at 3.3px 9.8px, #6a0101 0 16.3deg, #0000 0), conic-gradient(from 300.7deg at 4.4px 10.4px, #6a0101 0 35.6deg, #0000 0), conic-gradient(from 47.3deg at -0.7px 9.8px, #6a0101 0 100.4deg, #0000 0), conic-gradient(from 309.8deg at 8.5px 15.3px, #b70202 0 50.2deg, #830303 0 75.2deg, #0000 0), conic-gradient(from 337.3deg at 4.2px 16.8px, #a80404 0 22.6deg, #b70202 0 57.9deg, #0000 0), conic-gradient(from 97.2deg at 2.9px 2.6px, #5f0303 0 27.3deg, #940202 0 54.5deg, #0000 0), conic-gradient(from 203.7deg at 4.4px -0.4px, #6a0101 0 35.6deg, #0000 0), conic-gradient(from 37.4deg at -0.2px 4.5px, #720202 0 50deg, #0000 0), conic-gradient(from 186.8deg at 3.8px 0.4px, #6a0101 0 19.4deg, #0000 0), conic-gradient(from 356.7deg at 0 3.5px, #5f0303 0 97.1deg, #0000 0), conic-gradient(from 266.1deg at 3px 3.5px, #781414 0 97.1deg, #0000 0), conic-gradient(from 147.6deg at 4.7px 2.7px, #720202 0 21.1deg, #6a0101 0 41.5deg, #0000 0), conic-gradient(from 23.7deg at 2.6px 12.4px, #720202 0 35.6deg, #0000 0), conic-gradient(from 335deg at 5.1px 17.2px, #790202 0 47.7deg, #0000 0), conic-gradient(from 219.8deg at 4.4px 6.2px, #6a0101 0 90.8deg, #0000 0), conic-gradient(from 212.4deg at 6.3px 7.4px, #720202 0 98.2deg, #0000 0), conic-gradient(from 115deg at 0.2px 0.3px, #781414 0 27.5deg, #0000 0), conic-gradient(from 217.4deg at 11.8px -0.7px, #6a0101 0 7.9deg, #720202 0 27.5deg, #0000 0), conic-gradient(from 336.3deg at 5.5px 9.7px, #720202 0 14.6deg, #0000 0), conic-gradient(from 49.4deg at 2.1px 8.6px, #6a0101 0 43.3deg, #0000 0), conic-gradient(from 302.7deg at 6.5px 25.2px, #790202 0 34.2deg, #720202 0 64.1deg, #0000 0), conic-gradient(from 137.9deg at 0.2px -0.4px, #720202 0 39.5deg, #0000 0), conic-gradient(from 37.4deg at 0.3px 14.7px, #720202 0 146deg, #0000 0), conic-gradient(from 354.1deg at 0.5px 5.6px, #830303 0 8.5deg, #0000 0), conic-gradient(from 267.3deg at 6.9px 5.6px, #720202 0 43.3deg, #0000 0), conic-gradient(from 31.3deg at 7px 9px, #6a0101 0 152.8deg, #940202 0 295.2deg, #0000 0), conic-gradient(from 211.3deg at 10px 13.1px, #6a0101 0 108.9deg, #0000 0), conic-gradient(from 271.1deg at 11.4px 7.3px, #6a0101 0 52.9deg, #720202 0 87deg, #0000 0), conic-gradient(from 93.9deg at 0 0.2px, #830303 0 83.6deg, #0000 0), conic-gradient(from 86.1deg at -5.3px 0.9px, #940202 0 77.8deg, #0000 0), conic-gradient(from 148.7deg at 6.1px 2.8px, #6a0101 0 63.7deg, #0000 0), conic-gradient(from 350.9deg at 3.9px 11.4px, #940202 0 129.8deg, #0000 0), conic-gradient(from 184.4deg at 0.7px 0.4px, #720202 0 143.3deg, #0000 0), conic-gradient(from 355.6deg at 0.7px 5.9px, #720202 0 6.3deg, #0000 0), conic-gradient(from 120.7deg at -0.1px -0.6px, #6a0101 0 23.6deg, #720202 0 73.3deg, #0000 0), conic-gradient(from 267.3deg at 10.4px 7.1px, #720202 0 83.6deg, #0000 0), conic-gradient(from 184.4deg at 5.7px 32.1px, #720202 0 171.9deg, #830303 0 173.7deg, #0000 0), conic-gradient(from 197.7deg at 0.9px 1.6px, #6a0101 0 160.5deg, #0000 0), conic-gradient(from 1.9deg at 0.3px 32.1px, #6a0101 0 10.8deg, #720202 0 18deg, #b70202 0 28.6deg, #720202 0 35.4deg, #6a0101 0 173.7deg, #0000 0), conic-gradient(from 342.3deg at 0.5px 2.9px, #6a0101 0 49.9deg, #0000 0), conic-gradient(from 59.3deg at -0.2px 10.3px, #6a0101 0 88.3deg, #0000 0), conic-gradient(from 358.1deg at 1.8px 53.3px, #6a0101 0 0.4deg, #5f0303 0 1.2deg, #6a0101 0 61.2deg, #0000 0), conic-gradient(from 16.1deg at -5.3px 26.1px, #720202 0 51.4deg, #6a0101 0 77.8deg, #0000 0), conic-gradient(from 322.6deg at 27.7px 36.1px, #781414 0 7.3deg, #942020 0 53.6deg, #0000 0), conic-gradient(from 343.9deg at 7.3px 36.1px, #790202 0 39.9deg, #720202 0 53.6deg, #0000 0), conic-gradient(from 266.1deg at 37.3px 26.1px, #722322 0 25.9deg, #781414 0 58.6deg, #722322 0 77.8deg, #0000 0), conic-gradient(from 300.7deg at 17.2px 53.3px, #720202 0 51.8deg, #940202 0 53.4deg, #c80303 0 60deg, #940202 0 60.3deg, #781414 0 61.2deg, #0000 0), conic-gradient(from 212.4deg at 25.2px 10.3px, #5f0303 0 8.4deg, #720202 0 88.3deg, #0000 0), conic-gradient(from 239.3deg at 25.2px 37.7px, #6a0101 0 79.5deg, #830303 0 88.3deg, #0000 0), conic-gradient(from 178.1deg at 17.2px -18.3px, #790202 0 22.8deg, #720202 0 61.2deg, #0000 0), conic-gradient(from 196.1deg at 37.3px 2.9px, #720202 0 77.8deg, #0000 0), conic-gradient(from 142.6deg at 3.3px -0.1px, #720202 0 53.6deg, #0000 0), conic-gradient(from 163.9deg at 19.7px -0.1px, #c80303 0 50.2deg, #6a0101 0 53.6deg, #0000 0), conic-gradient(from 86.1deg at -0.3px 2.9px, #720202 0 77.8deg, #0000 0), conic-gradient(from 120.7deg at 1.8px -0.3px, #6a0101 0 61.2deg, #0000 0), conic-gradient(from 32.4deg at -0.2px 36.7px, #6a0101 0 14.7deg, #5f0303 0 20.9deg, #940202 0 88.3deg, #0000 0), conic-gradient(from 16.3deg at 0.7px 13.3px, #5f0303 0 4.5deg, #6a0101 0 35.7deg, #0000 0), conic-gradient(from 164.7deg at 2.7px 2.3px, #781414 0 14.7deg, #0000 0), conic-gradient(from 76.3deg at 2.7px 0.2px, #720202 0 165.9deg, #0000 0), conic-gradient(from 217.4deg at 6.1px 1.7px, #720202 0 80.4deg, #0000 0), conic-gradient(from 86.1deg at 2.4px 3px, #720202 0 83.9deg, #0000 0), conic-gradient(from 9deg at 0.1px 5.3px, #6a0101 0 155.1deg, #0000 0), conic-gradient(from 195.9deg at 2.9px 5.3px, #940202 0 155.1deg, #0000 0), conic-gradient(from 339.6deg at 4.2px 10.7px, #720202 0 28.5deg, #0000 0), conic-gradient(from 229.9deg at 9.4px 2.7px, #830303 0 57.9deg, #0000 0), conic-gradient(from 189deg at 2.9px 8.7px, #720202 0 108.9deg, #940202 0 155.1deg, #0000 0), conic-gradient(from 15.9deg at 0.1px 8.7px, #830303 0 56.4deg, #bd2524 0 155.1deg, #0000 0), conic-gradient(from 200.4deg at 5px -0.6px, #5f0303 0 51.8deg, #0000 0), conic-gradient(from 72.2deg at 2.6px 5.7px, #6a0101 0 57.9deg, #0000 0), conic-gradient(from 192.7deg at 5.6px 0.3px, #6a0101 0 14.5deg, #0000 0), conic-gradient(from 231.3deg at 3.8px 4.6px, #790202 0 144deg, #0000 0), conic-gradient(from 344.7deg at 1.2px 4.6px, #6a0101 0 144deg, #0000 0), conic-gradient(from 152.7deg at 0.4px 0.3px, #6a0101 0 14.5deg, #0000 0), conic-gradient(from 15.3deg at -2.7px 19.3px, #6a0101 0 10.4deg, #0000 0), conic-gradient(from 339deg at 7.1px 16.1px, #722322 0 13.2deg, #bd2524 0 27deg, #0000 0), conic-gradient(from 343.8deg at 0.6px 2.6px, #6c0f0f 0 64.4deg, #781414 0 105deg, #0000 0), conic-gradient(from 334.3deg at 5.7px 19.3px, #781414 0 7.6deg, #6c0f0f 0 10.4deg, #0000 0), conic-gradient(from 327.9deg at 1.6px 8px, #6a0101 0 66.3deg, #0000 0), conic-gradient(from 195.3deg at 5.7px -8.3px, #6a0101 0 10.4deg, #0000 0), conic-gradient(from 325.8deg at 3.4px 8px, #6a0101 0 66.3deg, #0000 0), conic-gradient(from 207.3deg at 5.6px -0.7px, #6a0101 0 24.7deg, #0000 0), conic-gradient(from 128deg at -0.6px -0.7px, #6a0101 0 24.7deg, #0000 0), conic-gradient(from 23deg at -0.2px 6.6px, #722322 0 36deg, #0000 0), conic-gradient(from 12.3deg at 0.3px 5.6px, #bd2524 0 76.2deg, #942020 0 102.5deg, #722322 0 139.7deg, #0000 0), conic-gradient(from 301.1deg at 5.2px 6.6px, #bd2524 0 36deg, #0000 0), conic-gradient(from 301.1deg at 15.4px 27px, #942020 0 42.4deg, #bd2524 0 46.7deg, #0000 0), conic-gradient(from 203deg at 5.2px -0.6px, #a80404 0 36deg, #0000 0), conic-gradient(from 192.3deg at 10.7px 13.4px, #720202 0 120.8deg, #b70202 0 139.7deg, #0000 0), conic-gradient(from 121.1deg at -0.2px -0.6px, #720202 0 36deg, #0000 0), conic-gradient(from 28deg at 0.3px 13.4px, #6a0101 0 139.7deg, #0000 0), conic-gradient(from 342.8deg at 2.5px 8px, #5f0303 0 28.6deg, #0000 0), conic-gradient(from 308.4deg at 6.8px 7.1px, #6a0101 0 19.5deg, #0000 0), conic-gradient(from 344.1deg at 1.2px 5.3px, #6a0101 0 47.5deg, #0000 0), conic-gradient(from 354deg at 1.4px 11.4px, #dc0707 0 68.2deg, #0000 0), conic-gradient(from 328.4deg at 2.8px 5.3px, #781414 0 47.5deg, #0000 0), conic-gradient(from 216.6deg at 33.9px 13.1px, #6a0101 0 8.4deg, #790202 0 13.1deg, #830303 0 28.3deg, #6a0101 0 68.5deg, #790202 0 71.2deg, #0000 0), conic-gradient(from 196.3deg at 9.8px -0.5px, #830303 0 46.6deg, #0000 0), conic-gradient(from 72.2deg at -0.9px 13.1px, #5f0303 0 35.3deg, #6a0101 0 62.8deg, #830303 0 71.2deg, #0000 0), conic-gradient(from 117.1deg at -0.8px -0.5px, #6a0101 0 46.6deg, #0000 0), conic-gradient(from 338.3deg at 10.4px 23.4px, #720202 0 8deg, #6a0101 0 37.9deg, #0000 0), conic-gradient(from 330deg at 2px 4.4px, #720202 0 64.5deg, #0000 0), conic-gradient(from 86.1deg at 3.3px 4px, #720202 0 110.1deg, #0000 0), conic-gradient(from 62.2deg at 3.3px 0.8px, #dc0707 0 194.1deg, #0000 0), conic-gradient(from 58.8deg at 1.8px 4.8px, #720202 0 83.8deg, #0000 0), conic-gradient(from 208.8deg at 2.9px 2.6px, #6a0101 0 157.1deg, #0000 0), conic-gradient(from 12.3deg at -0.4px 21px, #722322 0 5.3deg, #942020 0 13.9deg, #722322 0 46.7deg, #0000 0), conic-gradient(from 331.2deg at 3.8px 9.4px, #6c0f0f 0 12.6deg, #0000 0), conic-gradient(from 344.7deg at 5.9px 20.6px, #6c0f0f 0 45.3deg, #0000 0), conic-gradient(from 189.9deg at 3.7px 2px, #6c0f0f 0 135.6deg, #0000 0), conic-gradient(from 273.9deg at 10.9px 12.5px, #6c0f0f 0 77.4deg, #781414 0 107.8deg, #0000 0), conic-gradient(from 345.2deg at 5.3px 33.8px, #c80303 0 4.5deg, #940202 0 15.3deg, #6c0f0f 0 15.5deg, #0000 0), conic-gradient(from 310.1deg at 26.1px 30.7px, #6a0101 0 13.4deg, #0000 0), conic-gradient(from 20.4deg at 0 11.6px, #6a0101 0 27deg, #830303 0 51.8deg, #0000 0), conic-gradient(from 297.1deg at 9.8px 7.5px, #830303 0 46.6deg, #0000 0), conic-gradient(from 163.7deg at 2.6px -0.3px, #6a0101 0 57.5deg, #0000 0), conic-gradient(from 154.6deg at 9.6px 8.7px, #790202 0 69deg, #6a0101 0 153.4deg, #0000 0), conic-gradient(from 327.6deg at 3.4px 16.3px, #6a0101 0 41.2deg, #0000 0), conic-gradient(from 28.8deg at 0.1px 4.4px, #720202 0 157.1deg, #0000 0), conic-gradient(from 179.4deg at 19.5px 2.1px, #720202 0 76.5deg, #6a0101 0 86.8deg, #0000 0), conic-gradient(from 351.2deg at 4.6px 13.3px, #830303 0 41.2deg, #0000 0), conic-gradient(from 51.6deg at 2.6px 4.8px, #6a0101 0 71.4deg, #790202 0 80.9deg, #5f0303 0 108.1deg, #0000 0), conic-gradient(from 49.9deg at -0.4px 7.3px, #5f0303 0 57.9deg, #0000 0), conic-gradient(from 212.1deg at 60.1px -65.3px, #6a0101 0 4.5deg, #0000 0), conic-gradient(from 16.3deg at -0.8px 7.5px, #5f0303 0 46.6deg, #0000 0), conic-gradient(from 6deg at 0.1px 4.5px, #720202 0 78.7deg, #0000 0), conic-gradient(from 325.5deg at 2px 4.4px, #6a0101 0 64.5deg, #0000 0), conic-gradient(from 8.8deg at 2.9px 10.7px, #6a0101 0 27.7deg, #0000 0), conic-gradient(from 15.3deg at -0.7px 8.3px, #6a0101 0 10.4deg, #0000 0), conic-gradient(from 25.7deg at 2.1px 34.4px, #6a0101 0 14.5deg, #5f0303 0 20.6deg, #6a0101 0 25.6deg, #0000 0), conic-gradient(from 15.3deg at 0.3px 11.9px, #5f0303 0 66.9deg, #830303 0 101.1deg, #5f0303 0 117.3deg, #0000 0), conic-gradient(from 25.7deg at 3px 10.8px, #830303 0 63.2deg, #0000 0), conic-gradient(from 353.7deg at 1px 9.7px, #c80303 0 22.2deg, #0000 0), conic-gradient(from 334.3deg at 2.1px 5px, #781414 0 125.6deg, #0000 0), conic-gradient(from 220.7deg at 11.9px -0.3px, #6c0f0f 0 35.4deg, #781414 0 39.2deg, #0000 0), conic-gradient(from 167.3deg at 3.7px 4.6px, #940202 0 10.7deg, #790202 0 95.7deg, #940202 0 176.4deg, #0000 0), conic-gradient(from 195.3deg at 3.7px -3.3px, #720202 0 10.4deg, #0000 0), conic-gradient(from 164.1deg at 2.3px 1.1px, #720202 0 46.8deg, #0000 0), conic-gradient(from 55.1deg at 1.2px 0.9px, #720202 0 293deg, #0000 0), conic-gradient(from 11.9deg at 3.8px 0.9px, #720202 0 293deg, #0000 0), conic-gradient(from 149.1deg at 0.7px 1.1px, #6a0101 0 46.8deg, #0000 0), conic-gradient(from 154.3deg at -0.7px -3.3px, #790202 0 10.4deg, #0000 0), conic-gradient(from 117.8deg at -12.8px -7.9px, #722322 0 7.1deg, #0000 0), conic-gradient(from 34.7deg at 0.3px 1.7px, #6c0f0f 0 114.2deg, #0000 0), conic-gradient(from 75deg at -0.5px 6.2px, #6c0f0f 0 61deg, #781414 0 71.9deg, #0000 0), conic-gradient(from 344.7deg at 5.9px 14.2px, #781414 0 74.9deg, #0000 0), conic-gradient(from 40.7deg at -0.3px 13.2px, #830303 0 18.9deg, #0000 0), conic-gradient(from 220.5deg at 5px 15.5px, #6c0f0f 0 130.6deg, #0000 0), conic-gradient(from 128.7deg at 0 -0.3px, #781414 0 53.2deg, #0000 0), conic-gradient(from 186deg at 3.1px 2.8px, #6a0101 0 25.2deg, #0000 0), conic-gradient(from 179.4deg at 6.1px -11.8px, #720202 0 6.9deg, #0000 0), conic-gradient(from 194.8deg at 21.8px -16.5px, #720202 0 13.4deg, #6a0101 0 16.3deg, #0000 0), conic-gradient(from 191.6deg at 14.1px -0.6px, #6a0101 0 21.6deg, #0000 0), conic-gradient(from 120.4deg at 3.9px -0.2px, #b70202 0 74.9deg, #0000 0), conic-gradient(from 120.4deg at -0.3px -0.2px, #790202 0 18.9deg, #0000 0), conic-gradient(from 148.8deg at 2.9px 2.8px, #6a0101 0 25.2deg, #0000 0), conic-gradient(from 148.8deg at -6.8px -16.5px, #6a0101 0 4.9deg, #830303 0 16.3deg, #0000 0), conic-gradient(from 146.9deg at -0.1px -0.6px, #830303 0 21.6deg, #0000 0), conic-gradient(from 164.7deg at 10.1px -0.2px, #6a0101 0 69.8deg, #720202 0 74.9deg, #0000 0), conic-gradient(from 220.7deg at 10.3px -0.2px, #6a0101 0 18.9deg, #0000 0), conic-gradient(from 0.6deg at -0.4px 105.3px, #720202 0 1deg, #830303 0 1.3deg, #720202 0 1.7deg, #830303 0 2.1deg, #720202 0 2.5deg, #830303 0 3.7deg, #790202 0 6.6deg, #720202 0 7.9deg, #6a0101 0 9.3deg, #0000 0), conic-gradient(from 79.9deg at -8.2px 3.1px, #a80404 0 12deg, #6a0101 0 48.8deg, #0000 0), conic-gradient(from 344.7deg at 3.8px 12.6px, #6a0101 0 90.4deg, #0000 0), conic-gradient(from 66.2deg at -1.1px 0.9px, #942020 0 54.8deg, #0000 0), conic-gradient(from 301.1deg at 9.7px 48.6px, #722322 0 31.8deg, #bd2524 0 39.3deg, #722322 0 56.1deg, #bd2524 0 57deg, #942020 0 58.5deg, #bd2524 0 60.6deg, #942020 0 65deg, #0000 0), conic-gradient(from 186.1deg at 4.8px -0.7px, #830303 0 157.1deg, #0000 0), conic-gradient(from 238.9deg at 10.2px 43.7px, #722322 0 114.9deg, #0000 0), conic-gradient(from 174deg at 0.4px -1.2px, #940202 0 22.8deg, #0000 0), conic-gradient(from 293.8deg at 7.1px 36.9px, #722322 0 64.5deg, #bd2524 0 64.9deg, #c80303 0 65.2deg, #dc0707 0 67deg, #bd2524 0 67.4deg, #722322 0 69deg, #bd2524 0 75.4deg, #722322 0 125.2deg, #0000 0), conic-gradient(from 301.1deg at 5px 46.8px, #dc0707 0 69.2deg, #722322 0 117.9deg, #0000 0), conic-gradient(from 231.3deg at 15.2px 3.1px, #6a0101 0 48.8deg, #0000 0), conic-gradient(from 284.8deg at 7.2px 12.6px, #6a0101 0 77deg, #720202 0 90.4deg, #0000 0), conic-gradient(from 205.7deg at 6.2px 9.6px, #720202 0 179.2deg, #6a0101 0 311.7deg, #0000 0), conic-gradient(from 159deg at 0.9px 2.9px, #720202 0 27deg, #0000 0), conic-gradient(from 359.4deg at 0.3px 2.3px, #6a0101 0 91.9deg, #0000 0), conic-gradient(from 344.1deg at 8.9px 36px, #722322 0 1.8deg, #6a0101 0 7.7deg, #720202 0 14deg, #6a0101 0 14.9deg, #720202 0 17.3deg, #6a0101 0 30.7deg, #0000 0), conic-gradient(from 9deg at 0.1px 8.3px, #6a0101 0 155.1deg, #0000 0), conic-gradient(from 334.6deg at 3px 8.7px, #940202 0 9.1deg, #0000 0), conic-gradient(from 12.7deg at -0.3px 10.4px, #a80404 0 3.6deg, #0000 0), conic-gradient(from 31.6deg at -0.2px 2.6px, #720202 0 62.3deg, #0000 0), conic-gradient(from 174deg at 5.1px 1.9px, #720202 0 27deg, #0000 0), conic-gradient(from 148.4deg at 0.3px -0.4px, #720202 0 79.6deg, #0000 0), conic-gradient(from 154.6deg at 0 -0.7px, #6a0101 0 9.1deg, #0000 0), conic-gradient(from 344.1deg at 11px 40px, #720202 0 35.8deg, #6a0101 0 129.4deg, #5f0303 0 136.3deg, #0000 0), conic-gradient(from 301.1deg at 27px 51.8px, #942020 0 36.3deg, #dc0707 0 117.9deg, #0000 0), conic-gradient(from 239.6deg at 28px 40px, #781414 0 81.6deg, #6c0f0f 0 133.5deg, #a80404 0 136.3deg, #0000 0), conic-gradient(from 196.3deg at 36.8px 39px, #6a0101 0 13deg, #830303 0 54.9deg, #720202 0 67.3deg, #940202 0 72.6deg, #790202 0 74.7deg, #940202 0 76deg, #790202 0 77deg, #940202 0 77.7deg, #5f0303 0 80.3deg, #790202 0 89.7deg, #5f0303 0 99.3deg, #6a0101 0 127.9deg, #720202 0 140.8deg, #940202 0 147.4deg, #0000 0), conic-gradient(from 164.1deg at 28px 16px, #720202 0 46.4deg, #6a0101 0 67.4deg, #720202 0 85.9deg, #830303 0 105.9deg, #6a0101 0 133.2deg, #722322 0 136.3deg, #0000 0), conic-gradient(from 121.1deg at 27px -0.8px, #790202 0 3.8deg, #c80303 0 22deg, #6a0101 0 62.2deg, #720202 0 94deg, #dc0707 0 112.3deg, #781414 0 117.9deg, #0000 0), conic-gradient(from 59.6deg at 11px 16px, #830303 0 8.9deg, #720202 0 52.8deg, #6a0101 0 72.7deg, #790202 0 81.1deg, #830303 0 83.7deg, #720202 0 92.5deg, #6a0101 0 102.5deg, #720202 0 136.3deg, #0000 0), conic-gradient(from 16.3deg at 0.2px 38px, #5f0303 0 2.9deg, #6a0101 0 24deg, #5f0303 0 85.2deg, #830303 0 140.3deg, #6a0101 0 147.4deg, #0000 0), conic-gradient(from 78.9deg at -3.4px 5.4px, #722322 0 41.8deg, #0000 0), conic-gradient(from 8.6deg at 0.2px 15px, #830303 0 25deg, #781414 0 50.7deg, #0000 0), conic-gradient(from 120.7deg at -0.3px -0.1px, #781414 0 49.4deg, #0000 0), conic-gradient(from 16.1deg at 0 13.4px, #6a0101 0 56.9deg, #0000 0), conic-gradient(from 16.1deg at -0.9px 12.6px, #dc0707 0 3.3deg, #6a0101 0 81.6deg, #0000 0), conic-gradient(from 234.2deg at 13.7px 0, #722322 0 10.8deg, #a80404 0 28.2deg, #0000 0), conic-gradient(from 305.8deg at 13.5px 10.3px, #6a0101 0 37.8deg, #0000 0), conic-gradient(from 193.2deg at 11.7px 2.3px, #781414 0 65.7deg, #0000 0), conic-gradient(from 343.9deg at 9.5px 33px, #6a0101 0 0.8deg, #720202 0 13.9deg, #5f0303 0 15.9deg, #6a0101 0 16deg, #720202 0 18.5deg, #6a0101 0 26.6deg, #5f0303 0 70.3deg, #0000 0), conic-gradient(from 343.9deg at 2px 20.6px, #5f0303 0 123.1deg, #0000 0), conic-gradient(from 193.2deg at 6.8px 4.1px, #722322 0 150.9deg, #0000 0), conic-gradient(from 15.9deg at 0.2px 4.1px, #942020 0 150.9deg, #0000 0), conic-gradient(from 166.8deg at 6.2px -0.6px, #720202 0 95.9deg, #0000 0), conic-gradient(from 350.1deg at 2px 13.5px, #872e2d 0 17.8deg, #0000 0), conic-gradient(from 172.1deg at 2px 2.5px, #790202 0 17.8deg, #0000 0), conic-gradient(from 359.6deg at -0.2px 6.9px, #722322 0 48.9deg, #872e2d 0 121.1deg, #0000 0), conic-gradient(from 120.7deg at 0.2px 0, #781414 0 50.7deg, #0000 0), conic-gradient(from 120.7deg at 6.3px -0.3px, #720202 0 3.7deg, #6c0f0f 0 17.2deg, #781414 0 72.5deg, #0000 0), conic-gradient(from 59.3deg at -0.2px 6.1px, #720202 0 8.7deg, #790202 0 121.1deg, #0000 0), conic-gradient(from 144.5deg at 2.5px 0.4px, #720202 0 51.6deg, #0000 0), conic-gradient(from 127.5deg at 2.7px 2.5px, #830303 0 8.7deg, #720202 0 59.5deg, #6a0101 0 68.6deg, #0000 0), conic-gradient(from 16.1deg at -0.5px 7.3px, #a80404 0 17.4deg, #6a0101 0 95.9deg, #830303 0 151.6deg, #0000 0), conic-gradient(from 13.2deg at -2.6px 26.6px, #722322 0 4.5deg, #0000 0), conic-gradient(from 239.3deg at 6.1px 4.3px, #781414 0 77.7deg, #0000 0), conic-gradient(from 287deg at 8px 13.4px, #781414 0 24.6deg, #b70202 0 56.9deg, #0000 0), conic-gradient(from 234.2deg at 14.5px 11px, #dc0707 0 23.5deg, #a80404 0 55.7deg, #781414 0 92.7deg, #dc0707 0 109.7deg, #0000 0), conic-gradient(from 223deg at 5.1px 2.7px, #781414 0 77.7deg, #0000 0), conic-gradient(from 59.3deg at -0.1px 2.7px, #720202 0 77.7deg, #0000 0), conic-gradient(from 163.9deg at 3.5px 0.4px, #781414 0 28.2deg, #722322 0 51.6deg, #0000 0), conic-gradient(from 163.9deg at 11.3px 2.5px, #722322 0 68.6deg, #0000 0), conic-gradient(from 192.3deg at 20.5px 7.3px, #722322 0 151.6deg, #0000 0), conic-gradient(from 120.7deg at 3.8px -0.4px, #781414 0 65.8deg, #0000 0), conic-gradient(from 191deg at 7.3px 1.4px, #781414 0 90.1deg, #0000 0), conic-gradient(from 11deg at 0.3px 6.4px, #bd2524 0 90.1deg, #0000 0), conic-gradient(from 163.9deg at 5px -1.1px, #722322 0 35.7deg, #0000 0), conic-gradient(from 343.9deg at 4.2px 14px, #5f0303 0 32.4deg, #0000 0), conic-gradient(from 352.1deg at 1.3px 8.5px, #830303 0 16.4deg, #0000 0), conic-gradient(from 300.7deg at 3.8px 14px, #872e2d 0 50.7deg, #0000 0), conic-gradient(from 7.9deg at 0.1px 7.6px, #781414 0 51.1deg, #0000 0), conic-gradient(from 188.6deg at 3.8px 0, #790202 0 50.7deg, #0000 0), conic-gradient(from 166.8deg at 9.7px -0.3px, #790202 0 10.3deg, #720202 0 13.8deg, #790202 0 15.6deg, #720202 0 19.7deg, #790202 0 32.3deg, #830303 0 41deg, #dc0707 0 60.8deg, #5f0303 0 72.5deg, #0000 0), conic-gradient(from 173.5deg at 3.2px -0.4px, #720202 0 65.8deg, #0000 0), conic-gradient(from 59.3deg at -6.4px 7.6px, #790202 0 41.8deg, #0000 0), conic-gradient(from 191deg at 5.7px 3.6px, #720202 0 90.1deg, #0000 0), conic-gradient(from 11deg at 1.5px 16.1px, #720202 0 103.4deg, #0000 0), conic-gradient(from 294.4deg at 4.8px 13.6px, #790202 0 47.9deg, #0000 0), conic-gradient(from 281.1deg at 11.7px 22.7px, #6c0f0f 0 41.1deg, #bd2524 0 59.9deg, #942020 0 65.7deg, #0000 0), conic-gradient(from 58.9deg at -1px 1.4px, #722322 0 38.4deg, #0000 0), conic-gradient(from 300.7deg at 9.7px 25.3px, #722322 0 72.5deg, #0000 0), conic-gradient(from 300.7deg at 8.4px 15.5px, #722322 0 48.3deg, #0000 0), conic-gradient(from 262.6deg at 3px 1.4px, #942020 0 38.4deg, #0000 0), conic-gradient(from 353.5deg at 4.8px 27.4px, #942020 0 8.3deg, #bd2524 0 28.2deg, #781414 0 38deg, #b70202 0 65.8deg, #0000 0), conic-gradient(from 199.6deg at 2px 1.9px, #781414 0 144.3deg, #0000 0), conic-gradient(from 120.7deg at 2.5px -0.7px, #830303 0 15.7deg, #781414 0 88deg, #0000 0), conic-gradient(from 16.1deg at 0 1.9px, #940202 0 144.3deg, #0000 0), conic-gradient(from 330.5deg at 2.7px 14.2px, #722322 0 36deg, #0000 0), conic-gradient(from 58.9deg at 0 0.8px, #bd2524 0 61.8deg, #0000 0), conic-gradient(from 0.4deg at 0.2px 1.9px, #942020 0 58.9deg, #0000 0), conic-gradient(from 120.7deg at 0.2px 0.1px, #722322 0 58.9deg, #0000 0), conic-gradient(from 59.3deg at 0 1.2px, #6a0101 0 61.8deg, #0000 0), conic-gradient(from 343.9deg at 6.2px 17px, #c80303 0 32.4deg, #0000 0), conic-gradient(from 300.7deg at 39px 40px, #722322 0 43.4deg, #0000 0), conic-gradient(from 239.3deg at 39px 16.8px, #781414 0 61.8deg, #0000 0), conic-gradient(from 196.1deg at 28px 0, #6a0101 0 5.4deg, #720202 0 10.1deg, #6a0101 0 15.1deg, #790202 0 28deg, #720202 0 28.8deg, #940202 0 28.8deg, #790202 0 30.3deg, #940202 0 43.5deg, #0000 0), conic-gradient(from 300.4deg at 24px 55px, #722322 0 43.5deg, #0000 0), conic-gradient(from 238.9deg at 39px 23.2px, #720202 0 61.8deg, #0000 0), conic-gradient(from 195.9deg at 39px 0, #720202 0 41.1deg, #5f0303 0 43.4deg, #0000 0), conic-gradient(from 163.7deg at 13.2px -29px, #830303 0 32.4deg, #0000 0), linear-gradient(#0000, #0000), conic-gradient(from 355.8deg at 1.7px 24.5px, #830303 0 4.9deg, #6a0101 0 19.9deg, #0000 0), conic-gradient(from 344.4deg at 6.3px 24.5px, #6a0101 0 1.8deg, #a80404 0 19.9deg, #0000 0), conic-gradient(from 164.4deg at 1.7px -2.5px, #940202 0 14.9deg, #a80404 0 19.9deg, #0000 0), conic-gradient(from 16.1deg at 0 14px, #720202 0 18.2deg, #830303 0 34.5deg, #0000 0), conic-gradient(from 309.4deg at 16px 14px, #c80303 0 3.1deg, #a80404 0 34.5deg, #0000 0), conic-gradient(from 196.1deg at 16px 0, #940202 0 2.3deg, #dc0707 0 34.5deg, #0000 0), conic-gradient(from 129.4deg at 0 0, #f0453c 0 34.5deg, #0000 0), conic-gradient(from 239.3deg at 19.1px -0.2px, #f0453c 0 23.4deg, #0000 0), conic-gradient(from 308.7deg at 3.6px 14.9px, #720202 0 75.7deg, #0000 0), conic-gradient(from 317.5deg at 4px 10.5px, #722322 0 84.9deg, #0000 0), conic-gradient(from 137.5deg at 4px -0.5px, #5f0303 0 50.3deg, #720202 0 84.9deg, #0000 0), conic-gradient(from 355.8deg at 1px 13.4px, #830303 0 57deg, #0000 0), conic-gradient(from 99.5deg at 5.7px 0.1px, #ff9f8c 0 45.6deg, #720202 0 133.3deg, #0000 0), conic-gradient(from 127.2deg at 3.3px 0.1px, #720202 0 54.8deg, #5f0303 0 133.3deg, #0000 0), conic-gradient(from 277.3deg at 18.3px 17.1px, #830303 0 43.5deg, #0000 0), conic-gradient(from 261.4deg at 34.3px 8.9px, #830303 0 33.9deg, #b70202 0 39.3deg, #0000 0), conic-gradient(from 239.3deg at 55px 11px, #f0453c 0 11.2deg, #6a0101 0 12.8deg, #940202 0 18.3deg, #790202 0 56.9deg, #0000 0), conic-gradient(from 50.6deg at -2px 13px, #830303 0 8.7deg, #0000 0), conic-gradient(from 300.7deg at 19px 13px, #c80303 0 8.7deg, #0000 0), conic-gradient(from 230.6deg at 19px -1px, #dc0707 0 8.7deg, #0000 0), conic-gradient(from 120.7deg at -2px -1px, #f0453c 0 8.7deg, #0000 0), conic-gradient(from 343.9deg at 4.2px 14.5px, #6a0101 0 62.1deg, #f0453c 0 102.5deg, #0000 0), conic-gradient(from 51.3deg at 2.8px 21.5px, #6a0101 0 74.3deg, #0000 0), conic-gradient(from 129deg at 23.9px 31.1px, #c80303 0 22.1deg, #b70202 0 141.8deg, #6a0101 0 201.6deg, #0000 0), conic-gradient(from 157.7deg at 6.6px 0.1px, #a80404 0 2.9deg, #6a0101 0 35.4deg, #c80303 0 71.4deg, #0000 0), conic-gradient(from 163.9deg at 13.9px 2px, #a80404 0 70.5deg, #0000 0), conic-gradient(from 16.1deg at -1.1px 16.3px, #6a0101 0 12.1deg, #0000 0), conic-gradient(from 219.2deg at 15.7px -0.4px, #940202 0 20deg, #0000 0), conic-gradient(from 231.3deg at 6.7px 33.8px, #ffccb4 0 158.1deg, #0000 0), conic-gradient(from 202.3deg at 8.2px 10.2px, #830303 0 133.4deg, #0000 0), conic-gradient(from 202.3deg at 24.7px 0.6px, #dc0707 0 6deg, #c80303 0 13.5deg, #ffccb4 0 28.8deg, #0000 0), conic-gradient(from 220.8deg at 9.6px 7.9px, #dc0707 0 123.4deg, #0000 0), conic-gradient(from 196.1deg at 8.1px -8.3px, #940202 0 12.1deg, #0000 0), conic-gradient(from 151.8deg at -3.1px -8.3px, #a80404 0 5.4deg, #5f0303 0 12.1deg, #0000 0), conic-gradient(from 243.8deg at 17.7px 0.3px, #6a0101 0 3.8deg, #830303 0 34.8deg, #0000 0), conic-gradient(from 139.2deg at -2.6px -0.5px, #6a0101 0 4deg, #720202 0 12.2deg, #0000 0), conic-gradient(from 28.6deg at -2.6px 11.5px, #722322 0 12.2deg, #0000 0), conic-gradient(from 100.3deg at 5px -0.1px, #5f0303 0 159.4deg, #0000 0), conic-gradient(from 109.7deg at 2.7px 1.1px, #5f0303 0 37.7deg, #ff9f8c 0 123.1deg, #0000 0), conic-gradient(from 96.8deg at 4.6px 0.3px, #ff9f8c 0 79.7deg, #720202 0 83.6deg, #940202 0 98.8deg, #0000 0), conic-gradient(from 307.2deg at 3.7px 8.9px, #790202 0 133.3deg, #0000 0), conic-gradient(from 289.7deg at 7.7px 7.6px, #720202 0 50.7deg, #0000 0), conic-gradient(from 209.4deg at 7.1px -0.9px, #830303 0 21.6deg, #0000 0), conic-gradient(from 297.1deg at 3.5px 3.9px, #720202 0 161.1deg, #0000 0), conic-gradient(from 120.7deg at 1.3px -0.1px, #790202 0 140.7deg, #0000 0), conic-gradient(from 231deg at 6.7px -0.4px, #ffccb4 0 31.9deg, #0000 0), conic-gradient(from 220.8deg at 17.3px 12.8px, #dc0707 0 155.4deg, #0000 0), conic-gradient(from 171.6deg at -1.7px -23px, #5f0303 0 2.3deg, #ff9f8c 0 4.2deg, #0000 0), conic-gradient(from 204.7deg at 17.9px 38.2px, #5f0303 0 28.5deg, #a80404 0 139.2deg, #0000 0), conic-gradient(from 97.3deg at -5.8px 1.7px, #dc0707 0 7deg, #f0453c 0 22.3deg, #6a0101 0 31.4deg, #0000 0), conic-gradient(from 81.4deg at -0.3px 5.1px, #c80303 0 10.8deg, #b70202 0 17.6deg, #dc0707 0 39.3deg, #0000 0), conic-gradient(from 98.6deg at 20.7px 0.3px, #720202 0 8.9deg, #6a0101 0 145.2deg, #0000 0), conic-gradient(from 51.3deg at 22.3px -19.8px, #720202 0 119.9deg, #6a0101 0 154.5deg, #830303 0 158.1deg, #0000 0), conic-gradient(from 305.6deg at 1.9px 7px, #dc0707 0 70.5deg, #0000 0), conic-gradient(from 4.2deg at -0.2px 4.9px, #ff9f8c 0 47.5deg, #0000 0), conic-gradient(from 4.2deg at -1.7px 64px, #a80404 0 1.3deg, #b70202 0 2.7deg, #6a0101 0 4.2deg, #0000 0), conic-gradient(from 196.1deg at 12.4px 39.7px, #720202 0 2.4deg, #6a0101 0 29.6deg, #940202 0 116.4deg, #6a0101 0 138deg, #830303 0 155.5deg, #0000 0), conic-gradient(from 175.8deg at 5.2px 2.9px, #830303 0 132.5deg, #0000 0), conic-gradient(from 127.2deg at -2.3px -5px, #a80404 0 37.1deg, #0000 0), conic-gradient(from 59.3deg at -0.5px -1.6px, #6a0101 0 104.6deg, #0000 0), conic-gradient(from 184.2deg at 4.2px -0.9px, #5f0303 0 47.5deg, #0000 0), conic-gradient(from 309deg at 7.1px 5.9px, #f0453c 0 21.6deg, #0000 0), conic-gradient(from 319.2deg at 19.4px 32.9px, #6a0101 0 56.6deg, #0000 0), conic-gradient(from 319.2deg at 10.3px 19.5px, #6a0101 0 18.5deg, #0000 0), conic-gradient(from 6deg at -0.4px 12.4px, #940202 0 10.1deg, #0000 0), conic-gradient(from 174deg at 2.1px -0.4px, #a80404 0 60.4deg, #0000 0), conic-gradient(from 343.9deg at 7.1px 24.5px, #a80404 0 71deg, #0000 0), conic-gradient(from 327.8deg at 38.8px 63.9px, #a80404 0 2.6deg, #c80303 0 3.6deg, #0000 0), conic-gradient(from 33.7deg at -0.5px 5.7px, #a80404 0 118.1deg, #0000 0), conic-gradient(from 150.6deg at 8.6px -0.4px, #c80303 0 8.6deg, #6a0101 0 53.8deg, #0000 0), conic-gradient(from 319.2deg at 8.6px 11.5px, #720202 0 12.2deg, #0000 0), conic-gradient(from 259.7deg at 4.8px 1.2px, #790202 0 96.1deg, #0000 0), conic-gradient(from 250.3deg at 12.5px 3.4px, #720202 0 29.1deg, #0000 0), conic-gradient(from 15.6deg at 0.2px 4.8px, #720202 0 105.2deg, #0000 0), conic-gradient(from 4.2deg at 0.1px 5.8px, #5f0303 0 55.1deg, #0000 0), conic-gradient(from 139.2deg at 1.6px -0.9px, #a80404 0 41.5deg, #6a0101 0 56.6deg, #0000 0), conic-gradient(from 174deg at 8.4px -2.7px, #6a0101 0 11.3deg, #a80404 0 39.7deg, #0000 0), conic-gradient(from 139.2deg at -0.3px -0.5px, #6a0101 0 18.5deg, #0000 0), conic-gradient(from 184.2deg at 1.9px 0.2px, #830303 0 55.1deg, #0000 0), conic-gradient(from 148deg at 0.6px -0.3px, #ff9f8c 0 130.3deg, #0000 0), conic-gradient(from 15.6deg at 1.2px 7.8px, #ff9f8c 0 105.2deg, #0000 0), conic-gradient(from 32deg at -0.7px 3px, #5f0303 0 105.6deg, #0000 0), conic-gradient(from 239.3deg at 4.8px 7.8px, #5f0303 0 105.2deg, #0000 0), conic-gradient(from 220.8deg at 4.8px 2.3px, #b70202 0 36.5deg, #0000 0), conic-gradient(from 130.2deg at -12.7px -14.1px, #720202 0 17.6deg, #0000 0), conic-gradient(from 331.4deg at 7.1px 16.4px, #790202 0 83.5deg, #0000 0), conic-gradient(from 232.8deg at 2.3px 1.3px, #720202 0 68deg, #0000 0), conic-gradient(from 24.7deg at 0.1px -0.2px, #6a0101 0 139.2deg, #0000 0), conic-gradient(from 190.9deg at 2.7px -0.5px, #720202 0 48.4deg, #0000 0), conic-gradient(from 127.2deg at 3px 1.6px, #5f0303 0 57deg, #0000 0), conic-gradient(from 163.9deg at 2.7px -16.2px, #5f0303 0 20.3deg, #0000 0), conic-gradient(from 29.4deg at -0.7px 4.2px, #790202 0 21.9deg, #0000 0), conic-gradient(from 22.3deg at 2.8px 4.8px, #790202 0 133.4deg, #0000 0), conic-gradient(from 220.8deg at 5px 2.1px, #b70202 0 84.8deg, #0000 0), conic-gradient(from 54.9deg at 2.7px 4px, #720202 0 84.3deg, #0000 0), conic-gradient(from 330.6deg at 1.7px 3.2px, #a80404 0 45.5deg, #0000 0), conic-gradient(from 355.8deg at 3px 4.4px, #720202 0 57deg, #0000 0), conic-gradient(from 359.8deg at 22px 14px, #720202 0 92.8deg, #b70202 0 105.8deg, #dc0707 0 360deg), conic-gradient(from 0deg at 71px 95px, #830303 0 7.7deg, #6a0101 0 75.8deg, #720202 0 90.5deg, #c80303 0 101.3deg, #b70202 0 104.7deg, #dc0707 0 123.7deg, #a80404 0 129.3deg, #6a0101 0 138.9deg, #a80404 0 141deg, #6a0101 0 142.4deg, #720202 0 162.6deg, #5f0303 0 180deg, #720202 0 189.2deg, #ff9f8c 0 192.6deg, #940202 0 199.4deg, #720202 0 209.2deg, #830303 0 252.4deg, #6a0101 0 297.6deg, #720202 0 305.5deg, #940202 0 309.5deg, #a80404 0 313.3deg, #c80303 0 317.5deg, #6c0f0f 0 329.4deg, #722322 0 338.7deg, #6a0101 0 343.8deg, #c80303 0 360deg);
  background-size: var(--stone-size);
  background-position: var(--stone-pos);
  background-repeat: no-repeat;
  box-shadow: inset 0 0 0 1px rgba(26, 0, 8, 0.6), inset 0 0 5px 1px rgba(255, 140, 120, 0.08);
  opacity: 0;
  transition: transform 0.9s ease-in-out, background-position 0.9s ease-in-out, opacity 0.9s ease-in-out;
}

#outer #header h1.heading a::after {
  content: '';
  position: absolute;
  top: -5px;
  left: 50%;
  z-index: 3;
  width: 232px;
  height: 312px;
  margin-left: -58px;
  transform: translate(58px, 78px) rotateX(0deg) rotateY(0deg) translate(-58px, -78px) scale(0.5);
  transform-origin: 0 0;
  background-image: radial-gradient(circle 2.1px at 182.5px 60.5px,#fffcf0,rgba(255,244,214,.75) 30%,rgba(255,236,190,0)),conic-gradient(from 28.55deg at -0.8px 10.3px,rgba(65,22,18,.56) 0deg,rgba(99,45,24,.77) 3.54deg,rgba(141,90,41,.95) 7.97deg,#a87d3a 10.63deg,#c7a959 14.17deg,#d8c67d 18.6deg,#d6cb8d 21.26deg,#c5bb84 23.03deg,#9e8d57 26.57deg,#91793c 30.11deg,#997a35 35.43deg,#957130 40.74deg,rgba(99,37,19,.96) 48.71deg,rgba(52,19,10,.77) 53.14deg,#0000 53.15deg),radial-gradient(circle 6px at 182.4px 61.7px,#93824b 0px,#c7b672 1px,#cdbb78 1.5px,#bba35a 2px,#b49749 2.5px,#af9042 3px,#a17f38 3.5px,#875d26 4px,#74431d 4.5px,rgba(104,53,28,.95) 5px,rgba(99,48,33,.71) 5.5px,#633021 5.5px,#0000 6px),radial-gradient(10.2px 9.4px at 176.8px 66.9px,rgba(0,0,0,.61),rgba(0,0,0,.28) 50%,#0000),radial-gradient(circle 2.1px at 49.5px 60.5px,#fffcf0,rgba(255,244,214,.75) 30%,rgba(255,236,190,0)),conic-gradient(from 278.31deg at 10.8px 10.3px,rgba(53,19,10,.75) 0deg,rgba(99,37,20,.96) 4.43deg,#b18f43 13.29deg,#ceb25a 18.6deg,#ccb25b 20.37deg,#a8924d 23.91deg,#a08d4f 26.57deg,#ab9b5e 29.23deg,#bca964 31.88deg,#b49346 38.97deg,#ac843d 41.63deg,rgba(149,100,46,.97) 44.28deg,rgba(108,53,26,.82) 48.71deg,rgba(72,25,19,.62) 52.25deg,rgba(65,22,18,.56) 53.14deg,#0000 53.15deg),radial-gradient(circle 6px at 49.6px 61.7px,#94824a 0px,#af9d5d .5px,#c3ae64 1px,#d2b962 2px,#b99a49 3px,#a28039 3.5px,#875d27 4px,#74431d 4.5px,rgba(104,53,28,.95) 5px,rgba(99,48,33,.71) 5.5px,#633021 5.5px,#0000 6px),radial-gradient(10px 9.5px at 55.4px 66.8px,rgba(0,0,0,.58),rgba(0,0,0,.26) 50%,#0000),radial-gradient(circle 2.1px at 49.5px 248.5px,#fffcf0,rgba(255,244,214,.75) 30%,rgba(255,236,190,0)),conic-gradient(from 208.55deg at 10.8px -0.3px,rgba(49,17,14,.75) 0deg,rgba(75,31,18,.86) 2.66deg,rgba(130,81,34,.99) 8.86deg,#8f672b 11.51deg,#927130 15.06deg,#917838 22.14deg,#8e773b 23.91deg,#a3935f 27.46deg,#d2c892 31deg,#efe6ad 32.77deg,#e8da9b 34.54deg,#a7833b 40.74deg,rgba(103,38,20,.92) 48.71deg,rgba(71,26,14,.56) 53.14deg,#0000 53.15deg),radial-gradient(circle 6px at 49.6px 250.3px,#94814a 0px,#c2b070 1px,#b49749 2.5px,#a07e37 3.5px,#74441e 4.5px,rgba(104,53,28,.95) 5px,rgba(99,48,33,.71) 5.5px,#633021 5.5px,#0000 6px),radial-gradient(8.7px 10.9px at 56.3px 246.3px,rgba(0,0,0,.45),rgba(0,0,0,.2) 50%,#0000),radial-gradient(circle 2.1px at 181.5px 248.5px,#fffcf0,rgba(255,244,214,.75) 30%,rgba(255,236,190,0)),conic-gradient(from 98.31deg at -0.8px -0.3px,rgba(72,26,14,.56) 0deg,rgba(103,38,20,.92) 4.43deg,#a6843f 12.4deg,#dbc77b 18.6deg,#e0d085 20.37deg,#b4a363 23.91deg,#9e8a4b 27.46deg,#9e8644 29.23deg,#ba9f4e 32.77deg,#bea04e 36.31deg,#ac893f 39.86deg,rgba(134,85,36,.98) 44.28deg,rgba(87,38,20,.87) 49.6deg,rgba(58,20,16,.76) 52.25deg,rgba(52,18,15,.7) 53.14deg,#0000 53.15deg),radial-gradient(circle 6px at 182.4px 250.3px,#917d44 0px,#cbb66b 1px,#d4bd6d 1.5px,#c7ab57 2.5px,#a38139 3.5px,#75441e 4.5px,rgba(104,53,28,.95) 5px,rgba(99,48,33,.71) 5.5px,#633021 5.5px,#0000 6px),radial-gradient(9px 10.4px at 175.7px 245.8px,rgba(0,0,0,.32),rgba(0,0,0,.14) 50%,#0000);
  background-size: 232px 312px,10px 10px,232px 312px,232px 312px,232px 312px,10px 10px,232px 312px,232px 312px,232px 312px,10px 10px,232px 312px,232px 312px,232px 312px,10px 10px,232px 312px,232px 312px;
  background-position: 0 0,172.5px 58.9px,0 0,0 0,0 0,49.5px 58.9px,0 0,0 0,0 0,49.5px 243.1px,0 0,0 0,0 0,172.5px 243.1px,0 0,0 0;
  background-repeat: no-repeat;
  transition: transform 0.9s ease-in-out;
}

#outer #header h1.heading:hover::before,
#outer #header h1.heading:has(a:focus-visible)::before {
  transform: translate(-1px, -3px) scale(1.04);
}

#outer #header h1.heading:hover a::before,
#outer #header h1.heading:has(a:focus-visible) a::before {
  transform: translate(46px, 66px) rotateX(-12deg) rotateY(8deg) translate(-46px, -66px) scale(0.5);
}

#outer #header h1.heading:hover img.logo,
#outer #header h1.heading:has(a:focus-visible) img.logo {
  transform: translate(46px, 66px) rotateX(-12deg) rotateY(8deg) translate(-46px, -66px) scale(0.5);
  opacity: 1;
}

#outer #header h1.heading:hover a::after,
#outer #header h1.heading:has(a:focus-visible) a::after {
  transform: translate(58px, 78px) rotateX(-12deg) rotateY(8deg) translate(-58px, -78px) scale(0.5);
}

#outer #header h1.heading a span {
  display: inline-block;
  padding: 0 0 0 0.33em;
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 27px;
  font-weight: 400;
  letter-spacing: 0.33em;
  line-height: 1.25;
  text-transform: uppercase;
  text-wrap: balance;
  background: var(--foil);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: var(--gold-light);
  filter: drop-shadow(0 1px 0 rgba(0, 0, 0, 0.85)) drop-shadow(0 0 14px rgba(224, 148, 136, 0.22));
  transition: filter 0.4s ease;
}

#outer #header h1.heading a:hover span {
  filter: drop-shadow(0 1px 0 rgba(0, 0, 0, 0.85)) drop-shadow(0 0 16px rgba(255, 204, 191, 0.45)) brightness(1.12);
}

#outer #header h1.heading::after {
  content: '';
  position: absolute;
  bottom: 4px;
  left: 50%;
  width: 360px;
  height: 20px;
  margin-left: -180px;
  background-image: var(--spark-core), var(--spark-halo), var(--rule);
  background-size: 5px 5px, 46px 12px, 360px 1px;
  background-position: 177.5px 7.5px, 157px 4px, 0px 9.5px;
  background-repeat: no-repeat;
}

#outer #header nav[aria-label=Site] {
  order: 3;
  align-self: stretch;
}

#outer #header ul.primary {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  float: none;
  width: auto;
  margin: 10px 0 0;
  padding: 11px 0;
  background: radial-gradient(ellipse 42% 50% at 50% 50%, rgba(223, 58, 84, 0.2), rgba(223, 58, 84, 0.06) 60%, rgba(223, 58, 84, 0) 100%);
  box-shadow: none;
}

#outer #header ul.primary > li {
  float: none;
  margin: 0;
}

#outer #header ul.primary > li:first-of-type {
  margin-left: 0;
}

#outer #header ul.primary > li.dropdown + li.dropdown::before {
  content: '';
  display: inline-block;
  width: 5px;
  height: 5px;
  margin: 0 2px;
  vertical-align: 2px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #header ul.primary > li > a,
#outer #header ul.primary > li > a:visited {
  display: inline-block;
  padding: 8px 8px;
  background: transparent;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 11.5px;
  font-weight: 500;
  letter-spacing: 0.19em;
  line-height: 1.3;
  text-transform: uppercase;
  transition: color 0.2s ease, text-shadow 0.2s ease;
}

#outer #header ul.primary > li > a:hover,
#outer #header ul.primary > li > a:focus,
#outer #header ul.primary > li.dropdown:hover > a,
#outer #header ul.primary > li.open > a {
  background: transparent;
  color: var(--glint);
  text-shadow: 0 0 12px rgba(255, 115, 138, 0.65);
}

#outer #header .menu,
#outer #header .dropdown .menu,
#outer #greeting .menu {
  box-sizing: border-box;
  min-width: 23em;
  padding: 12px 0;
  border: 1px solid transparent;
  border-radius: 0;
  z-index: 55;
  --fill: var(--velvet-2);
  background: var(--oct), var(--rim);
  box-shadow: inset 0 1px 0 rgba(255, 190, 180, 0.1);
  filter: drop-shadow(0 16px 22px rgba(0, 0, 0, 0.7));
}

#outer #header .menu::before {
  content: none;
}

#outer #header .menu li {
  float: none;
  margin: 0;
  border: 0;
  text-align: left;
}

#outer #header .dropdown .menu a,
#outer #header .primary .menu a,
#outer #header #greeting .dropdown .menu a {
  display: block;
  padding: 8px 20px 8px 24px;
  background: transparent;
  border-radius: 0;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.14em;
  line-height: 1.45;
  text-transform: uppercase;
  text-shadow: none;
  white-space: normal;
}

#outer #header .dropdown .menu a:hover,
#outer #header .dropdown .menu a:focus,
#outer #header .primary .menu a:hover,
#outer #header .primary .menu a:focus {
  background: linear-gradient(90deg, rgba(223, 58, 84, 0), rgba(223, 58, 84, 0.32) 18%, rgba(223, 58, 84, 0.32) 82%, rgba(223, 58, 84, 0));
  color: var(--glint);
}

#outer #header .dropdown .menu a:hover::before,
#outer #header .dropdown .menu a:focus::before {
  content: '';
  display: inline-block;
  width: 4px;
  height: 4px;
  margin: 0 8px 0 -12px;
  vertical-align: 2px;
  background: var(--ember-hot);
  transform: scale(1.6);
}

#outer #header li.search {
  display: flex;
  align-items: center;
  float: none;
  margin: 4px 12px;
  color: var(--ivory);
}

#outer #header #search,
#outer #header #search fieldset {
  margin: 0;
  padding: 0;
  background: transparent;
  border: 0;
  box-shadow: none;
  font-size: 14px;
}

#outer #header #search p {
  display: flex;
  align-items: center;
  margin: 0;
  padding: 0;
  position: relative;
}

#outer #header #search .text,
#outer #header #search input[type=text] {
  width: 190px;
  height: 30px;
  margin: 0 6px 0 0;
  padding: 4px 10px;
  background: rgba(30, 0, 14, 0.45);
  border: 1px solid rgba(255, 170, 160, 0.08);
  border-radius: 0;
  color: var(--ivory);
  font-size: 14px;
  box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.5), inset 0 -1px 0 rgba(255, 150, 140, 0.3);
}

#outer #header #search .tip {
  background: var(--velvet-2);
  border: 1px solid rgba(255, 170, 160, 0.25);
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  letter-spacing: 0.1em;
  padding: 4px 8px;
}

#outer #header #search .submit {
  display: inline-block;
  margin: 0;
  padding: 0;
  float: none;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions button,
#outer #main .actions span.current,
#outer #main .action,
#outer #main input[type=submit],
#outer #main button,
#outer #header #search input[type=submit],
#modal .action {
  box-sizing: border-box;
  display: inline-block;
  height: auto;
  min-height: 0;
  margin: 3px 0;
  padding: 8px 14px 7px;
  background: var(--soft-pill);
  border: 1px solid rgba(255, 170, 160, 0.1);
  border-radius: 0;
  box-shadow: inset 0 1px 0 rgba(255, 214, 204, 0.08), 0 2px 6px rgba(0, 0, 0, 0.3);
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.18em;
  line-height: 1.35;
  text-align: center;
  text-decoration: none;
  text-shadow: 0 1px 0 rgba(0, 0, 0, 0.7);
  text-transform: uppercase;
  white-space: nowrap;
  cursor: pointer;
  vertical-align: middle;
  transition: background-color 0.25s ease, box-shadow 0.25s ease, color 0.25s ease, border-color 0.25s ease;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions button:hover,
#outer #main .actions button:focus,
#outer #main .action:hover,
#outer #main .action:focus,
#outer #main input[type=submit]:hover,
#outer #main input[type=submit]:focus,
#outer #main button:hover,
#outer #main button:focus,
#outer #header #search input[type=submit]:hover,
#outer #header #search input[type=submit]:focus,
#modal .action:hover,
#modal .action:focus {
  background: var(--soft-pill-hot);
  border-color: rgba(255, 190, 180, 0.28);
  box-shadow: 0 0 14px rgba(223, 58, 84, 0.35), inset 0 1px 0 rgba(255, 214, 204, 0.14), 0 2px 6px rgba(0, 0, 0, 0.3);
  color: #fff4f0;
  text-shadow: 0 0 10px rgba(255, 115, 138, 0.55);
}

#outer #main .actions a:active,
#outer #main input[type=submit]:active,
#outer #main button:active {
  background: rgba(20, 0, 10, 0.3);
  box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.6);
}

#outer #main .actions span.current,
#outer #main .actions .current,
#outer #main .navigation span.current {
  background: var(--inner-light);
  border-color: transparent;
  box-shadow: 0 0 18px rgba(223, 58, 84, 0.55), inset 0 1px 0 rgba(255, 220, 210, 0.3);
  color: #fff6f2;
  cursor: default;
  text-shadow: 0 1px 2px rgba(60, 0, 10, 0.7);
}

#outer #header #search input[type=submit],
#outer #main .filters dd.submit input[type=submit],
#outer #main form#new_work_search > fieldset:first-of-type > p.submit input[type=submit] {
  background: var(--inner-light);
  border-color: transparent;
  box-shadow: 0 0 18px rgba(223, 58, 84, 0.55), inset 0 1px 0 rgba(255, 220, 210, 0.3);
  color: #fff6f2;
  text-shadow: 0 1px 2px rgba(60, 0, 10, 0.7);
}

#outer #header #search input[type=submit]:hover,
#outer #header #search input[type=submit]:focus,
#outer #main .filters dd.submit input[type=submit]:hover,
#outer #main .filters dd.submit input[type=submit]:focus,
#outer #main form#new_work_search > fieldset:first-of-type > p.submit input[type=submit]:hover,
#outer #main form#new_work_search > fieldset:first-of-type > p.submit input[type=submit]:focus {
  background: var(--inner-light-hot);
  border-color: transparent;
  box-shadow: 0 0 26px rgba(248, 63, 99, 0.7), inset 0 1px 0 rgba(255, 230, 220, 0.4);
  color: #ffffff;
}

#outer #main ol.pagination {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  column-gap: 7px;
  float: none;
  clear: both;
  margin: 18px auto;
  padding: 0;
  text-align: center;
}

#outer #main ol.pagination li {
  display: block;
  margin: 4px 0;
  padding: 0;
}

#outer #main ol.pagination li a,
#outer #main ol.pagination li a:link,
#outer #main ol.pagination li a:visited,
#outer #main ol.pagination li span {
  --oct: linear-gradient(var(--fill), var(--fill)) padding-box;
  --rim: linear-gradient(var(--edge), var(--edge)) border-box;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.12);
  box-sizing: border-box;
  display: inline-block;
  min-width: 34px;
  height: 34px;
  margin: 0;
  padding: 9px 10px 0;
  background: none;
  border: 1px solid transparent;
  border-radius: 0;
  box-shadow: none;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.06em;
  line-height: 1.2;
  text-shadow: none;
  text-transform: uppercase;
  transition: color 0.25s ease;
}

#outer #main ol.pagination li.previous a,
#outer #main ol.pagination li.previous span,
#outer #main ol.pagination li.next a,
#outer #main ol.pagination li.next span {
  padding: 10px 14px 0;
  font-size: 10.5px;
  letter-spacing: 0.16em;
}

#outer #main ol.pagination li a:hover,
#outer #main ol.pagination li a:focus,
#outer #main ol.pagination li a:active {
  background: rgba(255, 170, 160, 0.08);
  border-color: transparent;
  box-shadow: none;
  color: #fff2ee;
  text-shadow: 0 0 10px rgba(255, 115, 138, 0.7);
}

#outer #main ol.pagination li a.current,
#outer #main ol.pagination li a.current:hover,
#outer #main ol.pagination li span.current {
  background: var(--inner-light);
  border-color: transparent;
  box-shadow: 0 0 16px rgba(223, 58, 84, 0.55), inset 0 1px 0 rgba(255, 220, 210, 0.3);
  color: #fff6f2;
  font-weight: 600;
  text-shadow: 0 1px 2px rgba(60, 0, 10, 0.8);
  cursor: default;
}

#outer #main ol.pagination li span.disabled {
  background: none;
  color: rgba(208, 188, 197, 0.45);
}

#outer #main ol.pagination li span.gap {
  min-width: 30px;
  background: radial-gradient(circle at 7px 17px, rgba(255, 205, 192, 0.95) 0, rgba(255, 130, 115, 0.45) 1.3px, rgba(255, 130, 115, 0) 3px), radial-gradient(circle at 15px 17px, rgba(255, 205, 192, 0.95) 0, rgba(255, 130, 115, 0.45) 1.3px, rgba(255, 130, 115, 0) 3px), radial-gradient(circle at 23px 17px, rgba(255, 205, 192, 0.95) 0, rgba(255, 130, 115, 0.45) 1.3px, rgba(255, 130, 115, 0) 3px);
  border: 0;
  box-shadow: none;
  color: transparent;
  text-shadow: none;
}

#outer #main > h2.heading {
  display: block;
  clear: both;
  position: relative;
  margin: 22px auto 8px;
  padding: 0 0 26px;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.3em;
  line-height: 1.6;
  text-align: center;
  text-transform: uppercase;
}

#outer #main > h2.heading a.tag {
  display: block;
  margin: 8px 0 0;
  padding: 0;
  background: var(--foil);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 36px;
  font-style: italic;
  letter-spacing: 0;
  line-height: 1.12;
  text-transform: none;
  text-wrap: balance;
  filter: drop-shadow(0 0 18px rgba(255, 80, 80, 0.4));
}

#outer #main > h2.heading a.tag:hover {
  -webkit-text-fill-color: var(--glint);
}

#outer #main > h2.heading::after {
  content: '';
  position: absolute;
  bottom: 6px;
  left: 50%;
  width: 180px;
  height: 16px;
  margin-left: -90px;
  background-size: 4px 4px, 36px 10px, 180px 1px;
  background-image: var(--spark-core), var(--spark-halo), var(--rule);
  background-position: 88px 6px, 72px 3px, 0px 7.5px;
  background-repeat: no-repeat;
}

#outer #main div.navigation.actions.module,
#outer #main > .navigation.actions {
  float: none;
  clear: both;
  width: auto;
  margin: 4px 0 0;
  padding: 0;
  text-align: center;
}

#outer #main div.navigation.actions > ul.navigation.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  column-gap: 8px;
  float: none;
  margin: 0;
  padding: 0;
}

#outer #main div.navigation.actions > ul.navigation.actions > li {
  margin: 0;
  padding: 0;
}

#outer #main a.rss span {
  background: none;
  padding: 0;
}

#outer #main .index:has(> li.blurb) {
  display: flex;
  flex-wrap: wrap;
  align-items: stretch;
  column-gap: 18px;
  margin: 14px 0 10px;
  padding: 0;
  background: transparent;
  box-shadow: none;
}

#outer #main.filtered {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: flex-start;
}

#outer #main.filtered > * {
  flex: 0 0 100%;
  min-width: 0;
}

#outer #main.filtered::after {
  content: none;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.work.index {
  flex: 1 1 auto;
  float: none;
  width: 73.5%;
}

#outer #main.filtered > form.filters {
  flex: 0 0 24.5%;
  margin-left: 2%;
}

#outer #main li.blurb {
  flex: 1 1 100%;
  min-width: 0;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  position: relative;
  z-index: 0;
  margin: 0 0 18px;
  padding: 30px 24px 18px;
  border: 1px solid transparent;
  border-radius: 0;
  overflow: visible;
  color: var(--text);
  box-shadow: none;
  transition: filter 0.4s ease;
}

#outer #main li.blurb {
  background: var(--glow-top), var(--oct), var(--rim);
  --fill: var(--velvet-2);
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
}

#outer #main li.blurb::before {
  content: none;
}

#outer #main li.blurb::after {
  content: '';
  display: block;
  position: absolute;
  left: 18%;
  right: 18%;
  bottom: 6px;
  height: 46%;
  z-index: -1;
  visibility: visible;
  clear: none;
  font-size: 0;
  background: radial-gradient(ellipse 50% 100% at 50% 100%, rgba(223, 58, 84, 0.26), rgba(223, 58, 84, 0.08) 55%, rgba(223, 58, 84, 0) 100%);
  opacity: 0;
  transform: translateY(14px);
  transition: opacity 0.5s ease, transform 0.6s ease;
}

#outer #main li.blurb:hover {
  filter: drop-shadow(0 12px 20px rgba(223, 58, 84, 0.2));
}

#outer #main li.blurb:hover::before {
  filter: brightness(1.35);
}

#outer #main li.blurb:hover::after {
  opacity: 1;
  transform: translateY(0);
}

#outer #main .blurb .module,
#outer #main .blurb .header {
  float: none;
}

#outer #main li.blurb div.header.module {
  position: relative;
  min-height: 56px;
  margin: 0 0 4px;
  padding: 0 0 18px 70px;
  width: auto;
}

#outer #main li.blurb div.header.module::after {
  content: '';
  position: absolute;
  bottom: 4px;
  left: 0;
  right: 0;
  height: 1px;
  background: var(--rule-soft);
}

#outer #main li.blurb div.header.module::before {
  content: '';
  position: absolute;
  bottom: -2.5px;
  left: 50%;
  width: 36px;
  height: 10px;
  margin-left: -18px;
  z-index: 1;
  transform: none;
  background-image: var(--spark-core), var(--spark-halo);
  background-size: 4px 4px, 36px 10px;
  background-position: 16px 3px, 0 0;
  background-repeat: no-repeat;
}

#outer #main .blurb .header .heading,
#outer #main .blurb .header ul {
  margin: 0;
}

#outer #main .blurb h4.heading {
  margin: 0 0 3px;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.2em;
  line-height: 1.7;
  text-transform: uppercase;
}

#outer #main .blurb h4.heading > a:first-of-type,
#outer #main .blurb h4.heading > a:first-of-type:link {
  display: block;
  margin: 0 0 3px;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 21px;
  font-style: italic;
  letter-spacing: 0;
  line-height: 1.18;
  text-transform: none;
  text-wrap: balance;
  transition: color 0.2s ease;
}

#outer #main .blurb h4.heading > a:first-of-type:visited {
  color: #e6c9c2;
}

#outer #main .blurb h4.heading > a:first-of-type:hover {
  color: var(--glint);
}

#outer #main .blurb h4.heading > a:not(:first-of-type) {
  color: var(--gold-light);
  font-weight: 500;
}

#outer #main .blurb h4.heading > a:not(:first-of-type):hover {
  color: var(--glint);
}

#outer #main img[alt="(Restricted)"],
#outer #main img[alt="(Hidden by Admin)"] {
  box-sizing: border-box;
  display: inline-block;
  width: 11px;
  height: 14px;
  padding: 0 0 0 11px;
  margin: 0 0 0 9px;
  border: 0;
  vertical-align: -2px;
  background: radial-gradient(circle at 5.5px 2px, #2a1615 0 1.3px, transparent 1.5px), linear-gradient(#2a1615, #2a1615), linear-gradient(180deg, #ffddd3 0, #f2a798 30%, #c37f77 62%, #8e5952 100%), radial-gradient(circle at 5.5px 5.5px, transparent 0 2.6px, #ffbbac 2.8px 3.4px, #af6f67 3.6px 4.3px, transparent 4.5px);
  background-size: 11px 7px, 1px 3px, 11px 7px, 11px 8px;
  background-position: 0 7px, 5px 9px, 0 7px, 0 0;
  background-repeat: no-repeat;
  filter: drop-shadow(0 1px 1px rgba(0, 0, 0, 0.6));
}

#outer #main img[alt="(Hidden by Admin)"] {
  background-image: radial-gradient(circle at 5.5px 2px, #2a1615 0 1.3px, transparent 1.5px), linear-gradient(#2a1615, #2a1615), linear-gradient(180deg, #f18d7d 0, #c02719 45%, #7a140a 100%), radial-gradient(circle at 5.5px 5.5px, transparent 0 2.6px, #ffbbac 2.8px 3.4px, #af6f67 3.6px 4.3px, transparent 4.5px);
}

#outer #main .blurb h5.fandoms {
  margin: 2px 0 0;
  color: var(--blush);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14px;
  font-style: italic;
  line-height: 1.4;
}

#outer #main .blurb h5.fandoms a.tag {
  color: var(--blush);
  font-size: 14px;
  line-height: 1.4;
}

#outer #main .blurb h5.fandoms a.tag:hover,
#outer #main .blurb h5.fandoms a.tag:focus {
  background: none;
  color: var(--glint);
}

#outer #main li.blurb .header p.datetime {
  position: absolute;
  top: -12px;
  right: 6px;
  margin: 0;
  color: var(--muted);
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.2em;
  line-height: 1.4;
  text-transform: uppercase;
}

#outer #main .blurb ul.required-tags {
  position: static;
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-start;
  align-content: flex-start;
  align-items: baseline;
  width: auto;
  height: auto;
  margin: 7px 0 0;
  padding: 0;
  background: none;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.18em;
  line-height: 1.7;
  text-transform: uppercase;
}

#outer #main .blurb ul.required-tags li,
#outer #main .blurb ul.required-tags li + li + li,
#outer #main .blurb ul.required-tags li + li + li + li {
  position: static;
  display: inline;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0;
  white-space: nowrap;
}

#outer #main .blurb ul.required-tags li:nth-child(1) {
  order: 1;
}

#outer #main .blurb ul.required-tags li:nth-child(3) {
  order: 2;
}

#outer #main .blurb ul.required-tags li:nth-child(2) {
  order: 3;
}

#outer #main .blurb ul.required-tags li:nth-child(4) {
  order: 4;
}

#outer #main .blurb ul.required-tags li:not(:last-child)::after {
  content: '\2022';
  display: inline-block;
  margin: 0 0.6em 0 0.4em;
  color: #ffb2a4;
  font-size: 8px;
  letter-spacing: 0;
  vertical-align: 1.5px;
  text-shadow: 0 0 4px rgba(255, 90, 80, 0.95), 0 0 9px rgba(223, 40, 60, 0.6);
}

#outer #main .blurb ul.required-tags li a,
#outer #main .blurb ul.required-tags li a:link,
#outer #main .blurb ul.required-tags li a:visited {
  display: inline;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  color: var(--gold);
  font-weight: inherit;
  text-decoration: none;
}

#outer #main .blurb ul.required-tags li a:hover,
#outer #main .blurb ul.required-tags li a:focus {
  color: var(--gold-light);
}

#outer #main .blurb ul.required-tags span.rating,
#outer #main .blurb ul.required-tags span.category,
#outer #main .blurb ul.required-tags span.warnings,
#outer #main .blurb ul.required-tags span.iswip,
#outer #main .blurb ul.required-tags span.external-work {
  position: static;
  display: inline;
  width: auto;
  height: auto;
  margin: 0;
  padding: 0;
  overflow: visible;
  background: none;
  box-shadow: none;
  filter: none;
  color: inherit;
  font-weight: inherit;
}

#outer #main .blurb ul.required-tags span.rating::before,
#outer #main .blurb ul.required-tags span.category::before,
#outer #main .blurb ul.required-tags span.warnings::before,
#outer #main .blurb ul.required-tags span.iswip::before,
#outer #main .blurb ul.required-tags span.external-work::before {
  content: '';
  position: absolute;
  top: 4px;
  left: 4px;
  width: 44px;
  height: 44px;
  background-image: var(--g-sym);
  background-repeat: no-repeat;
  transform: scale(0.5);
  transform-origin: 0 0;
}

#outer #main .blurb ul.required-tags li:nth-child(3) span::before {
  left: 28px;
}

#outer #main .blurb ul.required-tags li:nth-child(2) span::before {
  top: 28px;
}

#outer #main .blurb ul.required-tags li:nth-child(4) span::before {
  top: 28px;
  left: 28px;
}

#outer #main .blurb ul.required-tags span.rating::after,
#outer #main .blurb ul.required-tags span.category::after,
#outer #main .blurb ul.required-tags span.warnings::after,
#outer #main .blurb ul.required-tags span.iswip::after,
#outer #main .blurb ul.required-tags span.external-work::after {
  content: none;
  position: static;
  display: inline;
  color: inherit;
  font: inherit;
  letter-spacing: inherit;
  text-shadow: none;
}

#outer #main .blurb ul.required-tags span.rating-general-audience::after {
  content: 'General';
}

#outer #main .blurb ul.required-tags span.rating-teen::after {
  content: 'Teen And Up';
}

#outer #main .blurb ul.required-tags span.warning-yes::after {
  content: 'Warnings Apply';
}

#outer #main .blurb ul.required-tags span.warning-choosenotto::after {
  content: 'Chose Not To Warn';
}

#outer #main .blurb ul.required-tags span.warning-no::after {
  content: 'No Warnings';
}

#outer #main .blurb ul.required-tags span.external-work::after {
  content: 'External Work';
}

#outer #main .blurb ul.required-tags span.complete-yes::after {
  content: 'Complete';
}

#outer #main .blurb ul.required-tags span.complete-no::after {
  content: 'In Progress';
}

#outer .required-tags span.text {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  font-size: 1px;
  color: transparent;
}

#outer #main .blurb ul.required-tags span.rating-mature span.text,
#outer #main .blurb ul.required-tags span.rating-explicit span.text,
#outer #main .blurb ul.required-tags span.rating-notrated span.text,
#outer #main .blurb ul.required-tags span.category span.text {
  position: static;
  display: inline;
  width: auto;
  height: auto;
  overflow: visible;
  clip: auto;
  color: inherit;
  font-size: inherit;
}

#outer #main .blurb ul.tags {
  margin: 12px 0 0;
  padding: 0;
  line-height: 1.75;
}

#outer #main .blurb ul.tags li {
  display: inline;
  margin: 0;
  padding: 0;
}

#outer #main .blurb ul.tags li::after,
#outer #main .blurb ul.tags.commas li::after {
  content: '\2022\200B';
  display: inline;
  margin: 0 5px 0 8px;
  color: #ffb2a4;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 9px;
  font-weight: 400;
  vertical-align: 2px;
  text-shadow: 0 0 4px rgba(255, 90, 80, 0.95), 0 0 9px rgba(223, 40, 60, 0.6);
}

#outer #main .blurb ul.tags li:last-child::after {
  content: none;
}

#outer #main .blurb ul.tags a.tag,
#outer #main .blurb ul.tags a.tag:visited {
  padding: 0;
  background: none;
  border: 0;
  color: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13.5px;
  line-height: 1.75;
  transition: color 0.2s ease;
}

#outer #main .blurb ul.tags li.warnings a.tag {
  color: var(--topaz);
  font-weight: 700;
}

#outer #main .blurb ul.tags li.relationships a.tag {
  color: var(--gold-light);
  font-weight: 600;
  background: none;
}

#outer #main .blurb ul.tags li.freeforms a.tag {
  color: var(--mauve);
}

#outer #main .blurb ul.tags a.tag:hover,
#outer #main .blurb ul.tags li a.tag:hover {
  background: none;
  color: var(--glint);
  text-decoration: underline;
  text-decoration-color: rgba(255, 115, 138, 0.6);
  text-underline-offset: 0.22em;
}

#outer #main .blurb blockquote.userstuff.summary,
#outer #main .blurb blockquote.summary {
  margin: 12px 0 4px;
  padding: 0;
  border: 0;
  color: #e3c5bd;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14.5px;
  line-height: 1.62;
  text-align: left;
}

#outer #main .blurb blockquote.summary p {
  margin: 0 0 0.6em;
}

#outer #main .blurb blockquote.summary p:last-child {
  margin-bottom: 0;
}

#outer #main .blurb ul.series {
  margin: 10px 0 12px;
  padding: 0;
}

#outer #main .blurb ul.series li {
  display: block;
  margin: 0;
  padding: 0;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  letter-spacing: 0.18em;
  text-transform: uppercase;
}

#outer #main .blurb ul.series li::before {
  content: '';
  display: inline-block;
  width: 5px;
  height: 5px;
  margin: 0 10px 0 2px;
  vertical-align: 2px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #main .blurb ul.series strong {
  color: var(--ivory);
  font-weight: 700;
}

#outer #main .blurb ul.series a {
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 15px;
  font-style: italic;
  letter-spacing: 0;
  text-transform: none;
}

#outer #main .blurb ul.series a:hover {
  color: var(--glint);
}

#outer #main dl.stats {
  float: none;
  clear: both;
  margin: auto 0 0;
  padding: 14px 0 0;
  background: var(--rule-soft) 0 0 no-repeat;
  background-size: 100% 1px;
  box-shadow: none;
  text-align: center;
  white-space: nowrap;
  line-height: 1.9;
  min-width: 0;
  max-width: 100%;
}

#outer #main li.blurb dl.stats {
  margin-top: auto;
}

#outer #main dl.stats dt,
#outer #main dl.stats dd {
  display: inline;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  background: none;
}

#outer #main dl.stats dt {
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
}

#outer #main dl.stats dt::before {
  content: '';
  display: inline-block;
  width: 4px;
  height: 4px;
  margin: 0 7px 0 0;
  vertical-align: 1px;
  background: none;
}

#outer #main dl.stats dd {
  margin: 0 0 0 4px;
  color: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13.5px;
  font-variant-numeric: lining-nums tabular-nums;
  white-space: nowrap;
}

#outer #main dl.stats dd::after {
  content: ' \200C';
  white-space: normal;
  word-spacing: 0.9em;
}

#outer #main dl.stats dd a {
  color: var(--gold-light);
  border: 0;
}

#outer #main dl.stats dd a:hover {
  color: var(--glint);
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  column-gap: 6px;
  float: none;
  clear: none;
  margin: 10px 0 0;
  padding: 0;
}

#outer #main li.blurb > ul.actions:empty,
#outer #main li.blurb > ul.actions:not(:has(li)) {
  display: none;
}

form.filters {
  font-size: 12.25px;
  margin-top: 14px;
  margin-bottom: 18px;
  padding: 0;
  background: transparent;
  border: 0;
  box-shadow: none;
}

#outer #main form.filters > fieldset {
  position: relative;
  z-index: 1;
  box-sizing: border-box;
  margin: 0;
  padding: 24px 20px 20px;
  border: 1px solid transparent;
  --fill: var(--velvet-2);
  background: var(--glow-top), var(--oct), var(--rim);
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
  overflow: visible;
}

#outer #main form.filters > fieldset::before {
  content: none;
}

#outer #main .filters legend {
  display: block;
  float: left;
  width: 100%;
  height: auto;
  margin: 0 0 12px;
  padding: 0 0 12px;
  font-size: 11px;
  opacity: 1;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-weight: 500;
  letter-spacing: 0.28em;
  text-align: center;
  text-transform: uppercase;
  position: relative;
  background: var(--rule-soft) 0 100% no-repeat;
  background-size: 100% 1px;
}

#outer #main .filters legend::after {
  content: '';
  position: absolute;
  bottom: -3px;
  left: 50%;
  width: 6px;
  height: 6px;
  margin-left: -3px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #main .filters legend + * {
  clear: both;
}

#outer #main .filters dl,
#outer #main .filters dl dl,
#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters .group,
#outer #main .filters .expandable {
  float: none;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 0;
  background: transparent;
  border: 0;
  box-shadow: none;
}

#outer #main .filters dt {
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main .filters dt label {
  color: var(--gold);
}

#outer #main .filters dd.sort,
#outer #main .filters dd.search,
#outer #main .filters dd.language,
#outer #main .filters dd.autocomplete {
  margin: 6px 0 14px;
}

#outer #main .filters dt.sort,
#outer #main .filters dt.search,
#outer #main .filters dt.language,
#outer #main .filters dt.autocomplete {
  margin: 12px 0 0;
}

#outer #main .filters select,
#outer #main .filters input[type=text] {
  width: 100%;
  min-width: 0;
}

#outer #main .filters dt.heading {
  display: flex;
  align-items: center;
  column-gap: 8px;
  margin: 20px 0 6px;
  padding: 0;
  color: var(--ivory);
}

#outer #main .filters dt.heading h4,
#outer #main .filters h4.heading {
  display: inline;
  margin: 0;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 19px;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0;
  text-transform: none;
}

#outer #main .filters dt.heading::after {
  content: '';
  flex: 1 1 auto;
  height: 1px;
  background: linear-gradient(90deg, rgba(255, 176, 164, 0.55), rgba(255, 176, 164, 0));
}

#outer #main .filters a.help.symbol,
#outer #main a.help.symbol.question {
  border: 0;
  background: none;
}

#outer #main .filters a.help span.symbol,
#outer #main a.help.symbol span.symbol,
#outer #main span.symbol.question {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
  width: 16px;
  height: 16px;
  padding: 0;
  border: 1px solid rgba(255, 170, 160, 0.35);
  background: transparent;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-style: normal;
  line-height: 1;
  text-align: center;
}

#outer #main a.help.symbol span.symbol span,
#outer #main span.symbol.question span {
  display: block;
  margin: 0;
  padding: 0;
  line-height: 1;
  text-box: trim-both cap alphabetic;
}

#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander {
  display: block;
  box-sizing: border-box;
  width: 100%;
  height: auto;
  min-height: 0;
  margin: 0;
  padding: 7px 22px 7px 2px;
  position: relative;
  background: transparent;
  border: 0;
  border-bottom: 1px solid rgba(224, 148, 136, 0.14);
  border-radius: 0;
  box-shadow: none;
  color: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14.5px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.4;
  text-align: left;
  text-shadow: none;
  text-transform: none;
  white-space: normal;
  transition: color 0.2s ease, background 0.2s ease;
}

#outer #main .filters .expander::after {
  content: '';
  position: absolute;
  right: 6px;
  top: 50%;
  width: 6px;
  height: 6px;
  margin-top: -4px;
  border-right: 1.5px solid var(--gold);
  border-bottom: 1.5px solid var(--gold);
  transform: rotate(-45deg);
  transition: transform 0.25s ease, border-color 0.2s ease;
}

#outer #main .filters .expanded .expander::after {
  transform: rotate(45deg);
  margin-top: -6px;
}

#outer #main .filters .expander:hover,
#outer #main .filters .expander:focus {
  background: linear-gradient(90deg, rgba(223, 58, 84, 0.16), rgba(223, 58, 84, 0));
  border-color: rgba(224, 148, 136, 0.14);
  box-shadow: none;
  color: var(--glint);
}

#outer #main .filters .expander:hover::after {
  border-color: var(--facet);
}

#outer #main .filters .collapsed::after,
#outer #main .filters .expanded::after {
  content: none;
}

#outer #main .filters dd.expandable {
  padding: 6px 0 8px 4px;
}

#outer #main .filters dd.expandable li {
  display: block;
  margin: 0;
  padding: 0;
}

#outer #main .filters dd.expandable label {
  display: flex;
  align-items: flex-start;
  margin: 0;
  padding: 3px 0;
  color: var(--text);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13.5px;
  line-height: 1.4;
  cursor: pointer;
}

#outer #main .filters dd.expandable label > span:last-child {
  flex: 1 1 auto;
  min-width: 0;
  overflow-wrap: break-word;
}

#outer #main .filters .indicator::before,
#outer #main .filters [type=checkbox] + .indicator::before,
#outer #main .filters [type=radio] + .indicator::before {
  content: '';
  display: inline-block;
  box-sizing: border-box;
  width: 12px;
  height: 12px;
  margin: 3px 10px 0 0;
  padding: 0;
  background: var(--well);
  border: 1px solid rgba(255, 170, 160, 0.35);
  border-radius: 0;
  color: transparent;
  box-shadow: inset 0 0 0 2px var(--well);
  vertical-align: top;
}

#outer #main .filters [type=radio] + .indicator::before {
  border-radius: 50%;
  transform: scale(0.92);
}

#outer #main .filters input:checked + .indicator::before,
#outer #main .filters [type=checkbox]:checked + .indicator::before,
#outer #main .filters [type=radio]:checked + .indicator::before {
  background: var(--ru-bright);
  border-color: rgba(255, 205, 195, 0.7);
  box-shadow: inset 0 0 0 2px var(--well), 0 0 8px rgba(223, 58, 84, 0.8);
}

#outer #main .filters .exclude [type=checkbox]:checked + .indicator::before {
  background: #c02719;
  box-shadow: inset 0 0 0 2px var(--well), 0 0 8px rgba(192, 39, 25, 0.8);
}

#outer #main .filters input:checked + .indicator + span {
  color: #ffffff;
  font-weight: 600;
}

#outer #main .filters input:focus-visible + .indicator + span {
  outline: 2px solid var(--facet);
  outline-offset: 2px;
}

#outer #main .filters dl.range dt,
#outer #main .filters dl.range dd {
  margin: 4px 0;
}

#outer #main .filters dl.range dt label,
#outer #main .filters dt label {
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main .filters dd.submit {
  margin: 4px 0 8px;
  text-align: center;
}

#outer #main .filters dd.submit input[type=submit],
#outer #main .filters .submit input {
  width: 100%;
  margin: 0;
  padding: 10px 8px 9px;
  white-space: normal;
}

#outer #main .filters p.footnote {
  float: none;
  margin: 12px 0 0;
  padding: 0;
  font-size: 13px;
  text-align: center;
}

#outer #main .filters p.footnote a {
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-style: normal;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main .filters p.footnote a:hover {
  color: var(--glint);
}

#outer #main form.filters + h4.landmark,
#outer #main form.filters + h4.landmark + ol.pagination {
  clear: both;
}

#outer #main ul.work.navigation.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  column-gap: 7px;
  float: none;
  margin: 18px 0 6px;
  padding: 0;
  text-align: center;
}

#outer #main ul.work.navigation.actions > li {
  margin: 0;
  padding: 0;
}

#outer #main ul.work.navigation.actions > li button.collapsed::after,
#outer #main ul.work.navigation.actions > li button.expanded::after {
  content: '';
  display: inline-block;
  width: 5px;
  height: 5px;
  margin: 0 0 0 9px;
  vertical-align: 2px;
  border-right: 1.5px solid currentColor;
  border-bottom: 1.5px solid currentColor;
  transform: rotate(45deg);
}

#outer #main ul.work.navigation.actions > li button.expanded::after {
  transform: rotate(225deg);
  vertical-align: -1px;
}

#outer #main ul.work.navigation > li:has(> .secondary) {
  display: contents;
}

#outer #main ul.work.navigation::after {
  content: '';
  order: 9;
  flex: 1 1 100%;
  height: 0;
}

#outer #main ul.work.navigation > li > .secondary {
  position: static;
  order: 10;
  flex: 0 1 auto;
  width: auto;
  max-width: 100%;
  margin: 8px 6px 4px;
}

#outer #main ul.work.navigation > li.download > .secondary {
  order: 11;
}

#outer #main .work.navigation .secondary {
  box-sizing: border-box;
  top: 100%;
  margin-top: 4px;
  padding: 12px 16px;
  border: 1px solid transparent;
  border-radius: 0;
  --fill: var(--velvet-2);
  background: var(--oct), var(--rim);
  box-shadow: none;
  filter: drop-shadow(0 12px 16px rgba(0, 0, 0, 0.7));
  column-gap: 10px;
}

#outer #main .work.navigation .secondary li {
  margin: 2px 0;
}

#outer #main .work.navigation .secondary li a,
#outer #main .work.navigation .secondary li a:link {
  padding: 5px 10px;
  background: transparent;
  border: 0;
  box-shadow: none;
  color: var(--gold-light);
}

#outer #main .work.navigation .secondary li a:hover {
  background: rgba(223, 58, 84, 0.25);
  box-shadow: none;
  color: var(--glint);
}

#outer #main .work.navigation .secondary select {
  min-width: 12em;
  font-size: 14px;
}

#outer #main div.wrapper,
#outer #main .wrapper:has(> .meta) {
  box-shadow: none;
  border: 0;
}

#outer #main dl.work.meta {
  display: grid;
  grid-template-columns: auto 1fr;
  column-gap: 4%;
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  max-width: 860px;
  margin: 20px auto 30px;
  padding: 36px 5% 28px 3%;
  border: 1px solid transparent;
  background: var(--glow-top), var(--oct), var(--rim);
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
  overflow: visible;
  --fill: var(--velvet-2);
}

#outer #main dl.work.meta::before {
  content: none;
}

#outer #main dl.work.meta::after {
  content: none;
}

#outer #main dl.work.meta > dt,
#outer #main dl.work.meta > dd {
  float: none;
  width: auto;
  min-width: 0;
  max-width: 100%;
  margin: 0;
  padding: 7px 0;
  border: 0;
  overflow-wrap: break-word;
}

#outer #main dl.work.meta > dt {
  padding-top: 9px;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.16em;
  white-space: nowrap;
  line-height: 1.5;
  text-align: right;
  text-transform: uppercase;
}

#outer #main dl.work.meta > dd {
  color: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14.5px;
  line-height: 1.55;
  background: var(--rule-soft) 0 100% no-repeat;
  background-size: 100% 1px;
}

#outer #main dl.work.meta > dd:last-of-type {
  background: none;
}

#outer #main dl.work.meta dd ul {
  display: inline;
  margin: 0;
  padding: 0;
}

#outer #main dl.work.meta dd ul li {
  display: inline;
  margin: 0;
  padding: 0;
}

#outer #main dl.work.meta dd ul.commas li::after {
  content: '\2022\200B';
  display: inline;
  margin: 0 6px 0 9px;
  color: #ffb2a4;
  font-size: 9px;
  font-weight: 400;
  vertical-align: 2px;
  text-shadow: 0 0 4px rgba(255, 90, 80, 0.95), 0 0 9px rgba(223, 40, 60, 0.6);
}

#outer #main dl.work.meta dd ul.commas li:last-child::after {
  content: none;
}

#outer #main dl.work.meta a.tag {
  color: var(--ivory);
  border: 0;
  background: none;
  line-height: 1.55;
}

#outer #main dl.work.meta dd.rating a.tag,
#outer #main dl.work.meta dd.warning a.tag,
#outer #main dl.work.meta dd.category a.tag {
  font-weight: 600;
}

#outer #main dl.work.meta dd.warning a.tag {
  color: var(--topaz);
}

#outer #main dl.work.meta dd.fandom a.tag {
  color: var(--blush);
  font-style: italic;
}

#outer #main dl.work.meta dd.relationship a.tag {
  color: var(--gold-light);
  font-weight: 600;
}

#outer #main dl.work.meta dd.freeform a.tag {
  color: #d7b9c7;
}

#outer #main dl.work.meta a.tag:hover {
  background: none;
  color: var(--glint);
  text-decoration: underline;
  text-decoration-color: rgba(255, 115, 138, 0.6);
  text-underline-offset: 0.22em;
}

#outer #main dl.work.meta dd.series span.series,
#outer #workskin span.series {
  display: inline;
}

#outer #main span.series .divider {
  display: inline-block;
  width: 5px;
  height: 5px;
  margin: 0 10px;
  vertical-align: 2px;
  background: var(--ember);
  color: transparent;
  font-size: 0;
  transform: scale(1.6);
}

#outer #main span.series .previous + .divider::before,
#outer #main span.series .position + .divider::after {
  content: none;
}

#outer #main span.series a.previous,
#outer #main span.series a.next {
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}

#outer #main span.series .position a {
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 16px;
  font-style: italic;
}

#outer #main dl.work.meta dd.stats {
  padding-top: 10px;
}

#outer #main dl.work.meta dl.stats {
  display: block;
  float: none;
  margin: 0;
  padding: 0;
  background: none;
  text-align: left;
}

#outer #main dl.work.meta dl.stats dt::before {
  content: none;
}

#outer #main dl.work.meta dl.stats dt {
  font-size: 8.5px;
}

#outer #main dl.work.meta dl.stats dd {
  margin-left: 5px;
  font-size: 14px;
}

#outer #main dl.work.meta dl.stats dd::after {
  word-spacing: 1.3em;
}

#outer #workskin {
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  max-width: 860px;
  margin: 0 auto;
  padding: 44px 7% 46px;
  border: 1px solid transparent;
  --fill: #540536;
  --edge: rgba(255, 170, 160, 0.12);
  background: radial-gradient(ellipse 340px 190px at 50% 0, rgba(223, 58, 84, 0.14), rgba(223, 58, 84, 0) 100%), var(--oct), var(--rim);
  color: var(--text);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 17px;
  overflow: visible;
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
}

#outer #work-skin.wrapper {
  overflow: visible;
}

#outer #workskin .preface {
  margin: 0 auto;
  padding: 0;
  max-width: 38em;
  border: 0;
}

#outer #workskin .preface h2.title {
  position: relative;
  display: block;
  margin: 0 0 6px;
  padding: 10px 0 0;
  border: 0;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 38px;
  font-style: italic;
  font-weight: 400;
  line-height: 1.12;
  text-align: center;
  text-wrap: balance;
}

#outer #workskin .preface h3.byline {
  margin: 10px 0 18px;
  border: 0;
  text-align: center;
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 11.5px;
  font-weight: 500;
  letter-spacing: 0.3em;
  text-transform: uppercase;
}

#outer #workskin .preface h3.byline::before,
#outer #workskin .preface h3.byline::after {
  content: '';
  display: inline-block;
  width: 40px;
  height: 1px;
  margin: 0 14px;
  vertical-align: 4px;
  background: linear-gradient(90deg, rgba(255, 176, 164, 0), rgba(255, 190, 176, 0.75));
}

#outer #workskin .preface h3.byline::after {
  background: linear-gradient(90deg, rgba(255, 190, 176, 0.75), rgba(255, 176, 164, 0));
}

#outer #workskin .preface h3.byline a {
  color: var(--gold-light);
  border: 0;
}

#outer #workskin .preface .module {
  float: none;
  min-height: 0;
  margin: 0;
  padding: 10px 0 8px;
}

#outer #workskin .preface .module > h3.heading,
#outer #workskin .end.notes > h3.heading,
#outer #workskin #series > h3.heading {
  display: flex;
  align-items: center;
  column-gap: 12px;
  margin: 12px 0 8px;
  padding: 0;
  border: 0;
  background: none;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.3em;
  text-transform: uppercase;
}

#outer #workskin .preface .module > h3.heading::before,
#outer #workskin .preface .module > h3.heading::after,
#outer #workskin .end.notes > h3.heading::before,
#outer #workskin .end.notes > h3.heading::after,
#outer #workskin #series > h3.heading::before,
#outer #workskin #series > h3.heading::after {
  content: '';
  flex: 1 1 auto;
  height: 1px;
  background: linear-gradient(90deg, rgba(255, 176, 164, 0), rgba(255, 176, 164, 0.5));
}

#outer #workskin .preface .module > h3.heading::after,
#outer #workskin .end.notes > h3.heading::after,
#outer #workskin #series > h3.heading::after {
  background: linear-gradient(90deg, rgba(255, 176, 164, 0.5), rgba(255, 176, 164, 0));
}

#outer #workskin .preface blockquote.userstuff,
#outer #workskin .end.notes blockquote.userstuff {
  margin: 0;
  padding: 0;
  border: 0;
  color: #e3c5bd;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 16px;
  line-height: 1.7;
}

#outer #workskin .preface blockquote.userstuff p,
#outer #workskin .end.notes blockquote.userstuff p {
  margin: 0 0 0.8em;
}

#outer #workskin .preface p.jump,
#outer #workskin .notes > p {
  margin: 10px 0 0;
  color: var(--muted);
  font-size: 14px;
  font-style: italic;
  text-align: center;
}

#outer #workskin .chapter .preface,
#outer #workskin .chapter.preface {
  margin: 30px auto 0;
  padding: 0;
  border: 0;
  text-align: center;
}

#outer #workskin #chapters .chapter > .chapter.preface.group:first-child,
#outer #workskin #chapters .chapter > div.preface:first-of-type {
  position: relative;
  padding: 40px 0 0;
  background-size: 5px 5px, 46px 12px, 100% 1px;
  background-image: var(--spark-core), var(--spark-halo), var(--rule);
  background-position: 50% 4px, 50% 0.5px, 0 6px;
  background-repeat: no-repeat;
}

#outer #workskin .chapter h3.title {
  display: inline-block;
  max-width: 100%;
  margin: 14px 0 10px;
  padding: 0 0.14em 4px 0;
  overflow: hidden;
  text-indent: -0.46em;
  text-align: left;
  vertical-align: top;
  border: 0;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 32px;
  font-style: italic;
  font-weight: 400;
  line-height: 1.22;
}

#outer #workskin .chapter h3.title a {
  position: absolute;
  top: 22px;
  left: 0;
  right: 0;
  text-indent: 0;
  text-align: center;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 11px;
  font-style: normal;
  font-weight: 500;
  letter-spacing: 0.38em;
  line-height: 1.4;
  text-transform: uppercase;
}

#outer #workskin .chapter h3.title a:hover {
  color: var(--glint);
}

#outer #workskin .chapter .preface .module {
  max-width: 34em;
  margin: 0 auto;
  text-align: left;
}

#outer #workskin #chapters div.userstuff.module,
#outer #workskin #chapters > div.userstuff {
  float: none;
  max-width: 36em;
  margin: 24px auto 0;
  padding: 0;
}

#chapters .userstuff {
  color: var(--text);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 18px;
  line-height: 1.8;
}

#chapters .userstuff p {
  margin: 0 0 1.05em;
}

#chapters .userstuff p[align=center] {
  margin-top: 1.3em;
  margin-bottom: 1.3em;
}

#workskin .userstuff a {
  color: var(--gold-light);
  text-decoration: underline;
  text-decoration-color: rgba(224, 148, 136, 0.5);
  text-decoration-thickness: 1px;
  text-underline-offset: 0.2em;
}

#outer #workskin #chapters div.userstuff.module > p:first-of-type:not([align=center]):not([style*=center])::first-letter,
#outer #workskin #chapters > div.userstuff > p:first-of-type:not([align=center]):not([style*=center])::first-letter {
  float: left;
  margin: 8px 16px 0 0;
  padding: 13px 15px 9px;
  border: 3px solid transparent;
  color: #ffe6dc;
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 3.85em;
  font-style: normal;
  line-height: 0.86;
  text-shadow: 0 0 10px rgba(255, 130, 100, 0.8), 0 0 26px rgba(223, 40, 60, 0.7), 0 0 50px rgba(223, 40, 60, 0.45);
  background: radial-gradient(circle closest-side, rgba(223, 58, 84, 0.3), rgba(223, 58, 84, 0) 100%);
}

.userstuff blockquote,
.userstuff address {
  border-inline-start: 1px solid rgba(224, 148, 136, 0.55);
}

.userstuff h3 {
  border-bottom-color: rgba(224, 148, 136, 0.5);
}

.userstuff h6 {
  border-bottom-color: rgba(224, 148, 136, 0.4);
}

.userstuff h2 {
  color: var(--ivory);
}

.userstuff table th,
.userstuff table td {
  border-color: rgba(224, 148, 136, 0.3);
}

.userstuff code,
.userstuff pre,
.userstuff kbd {
  font-family: Menlo, Monaco, Consolas, "Courier New", monospace;
}

#outer #workskin hr,
#outer .userstuff hr {
  position: relative;
  overflow: visible;
  width: 62%;
  height: 24px;
  margin: 2.2em auto;
  padding: 0;
  border: 0;
  background-size: 6px 6px, 40px 12px, 100% 1px;
  background-image: var(--spark-core), var(--spark-halo), var(--rule);
  background-position: 50% 50%, 50% 50%, 0 50%;
  background-repeat: no-repeat;
}

#outer #workskin hr::before,
#outer .userstuff hr::before {
  content: none;
}

#outer #workskin hr::after,
#outer .userstuff hr::after {
  content: none;
}

#outer #workskin .chapter .preface.group:last-child,
#outer #workskin .afterword {
  margin: 34px auto 0;
  padding: 0;
  border: 0;
  text-align: left;
}

#outer #workskin .end.notes,
#outer #workskin #series {
  max-width: 34em;
  margin: 0 auto;
  padding: 6px 0 4px;
  min-height: 0;
}

#outer #workskin #series ul {
  margin: 0;
  padding: 0;
  text-align: center;
}

#outer #workskin #series li {
  display: block;
  margin: 0;
}

#outer #workskin .afterword .series h3,
#outer #workskin div.afterword .series h3 {
  border: 0;
}

#outer #main #feedback {
  max-width: 860px;
  margin: 26px auto 0;
}

#outer #main #feedback > ul.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  column-gap: 8px;
  float: none;
  margin: 0 0 18px;
  padding: 0;
  text-align: center;
}

#outer #main #feedback > ul.actions > li {
  margin: 0;
  padding: 0;
}

#outer #main #kudo_submit,
#outer #main #new_kudo input[type=submit] {
  min-width: 132px;
  height: 46px;
  margin: 3px 6px;
  padding: 0 28px;
  border: 0;
  border-radius: 0;
  box-shadow: 0 0 24px rgba(223, 58, 84, 0.6), inset 0 1px 0 rgba(255, 220, 210, 0.35);
  filter: none;
  color: #fff6f2;
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 12px;
  font-weight: 700;
  letter-spacing: 0.26em;
  text-shadow: 0 1px 2px rgba(60, 0, 10, 0.7);
  background: var(--inner-light);
}

#outer #main #kudo_submit:hover,
#outer #main #kudo_submit:focus,
#outer #main #new_kudo input[type=submit]:hover,
#outer #main #new_kudo input[type=submit]:focus {
  background: var(--inner-light-hot);
  box-shadow: 0 0 34px rgba(248, 63, 99, 0.75), inset 0 1px 0 rgba(255, 230, 220, 0.45);
  filter: none;
  color: #ffffff;
}

#outer #main #kudos_message {
  text-align: center;
}

#outer #main #kudos {
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  margin: 0 auto 22px;
  padding: 16px 28px;
  border: 1px solid transparent;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.12);
  background: var(--glow-top), var(--oct), var(--rim);
  text-align: center;
  box-shadow: 0 8px 22px rgba(20, 0, 10, 0.3), inset 0 1px 0 rgba(255, 190, 180, 0.08);
}

#outer #main p.kudos,
#outer #main #kudos p.kudos {
  min-height: 0;
  margin: 0;
  padding: 0;
  background: none;
  color: #dcbfb8;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 15px;
  font-style: italic;
  line-height: 1.6;
}

#outer #main p.kudos::before {
  content: '';
  display: block;
  width: 6px;
  height: 6px;
  margin: 0 auto 10px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #main p.kudos a {
  color: var(--gold-light);
  font-style: normal;
}

#outer #main div.post.comment,
#outer #main #add_comment div.comment {
  border: 0;
  background: transparent;
  box-shadow: none;
}

#outer #main div.post.comment fieldset {
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  margin: 0 0 22px;
  padding: 18px 24px 16px;
  border: 1px solid transparent;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.12);
  background: var(--glow-top), var(--oct), var(--rim);
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
}

#outer #main div.post.comment h4.heading {
  margin: 0 0 4px;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 20px;
  font-style: italic;
}

#outer #main div.post.comment h4.heading select {
  width: auto;
  min-width: 11em;
  margin: 0 0 0 8px;
  padding: 4px 30px 4px 10px;
  font-size: 14px;
  font-style: normal;
  vertical-align: middle;
}

#outer #main div.post.comment p {
  padding: 4px 0;
}

#outer #main div.post.comment p.footnote {
  float: none;
  text-align: right;
  font-size: 12px;
}

#outer #main div.post.comment textarea {
  min-height: 9em;
  margin: 4px 0 0;
  border: 1px solid rgba(255, 170, 160, 0.12);
  border-bottom-color: rgba(255, 150, 140, 0.4);
}

#outer #main p.character_counter,
#outer #main .comment .character_counter {
  float: left;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}

#outer #main div.post.comment p.submit {
  float: right;
  padding: 2px 0 0;
}

#outer #main ol.thread {
  margin: 0;
  padding: 0;
}

#outer #main li.comment {
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  margin: 0 0 16px;
  padding: 18px 22px 12px 20px;
  border: 1px solid transparent;
  --fill: #500b35;
  --edge: rgba(255, 170, 160, 0.12);
  background: var(--glow-top), var(--oct), var(--rim);
  overflow: visible;
  color: var(--text);
  box-shadow: 0 8px 22px rgba(20, 0, 10, 0.3), inset 0 1px 0 rgba(255, 190, 180, 0.08);
}

#outer #main li.comment.even,
#outer #main .thread .even {
  --fill: #5c003c;
  margin: 0 0 16px;
}

#outer #main li.comment::after {
  content: '';
  display: block;
  clear: both;
  height: 0;
  visibility: hidden;
}

#outer #main .comment h4.byline::after {
  content: none;
}

#outer #main .comment div.icon {
  position: relative;
  float: left;
  top: auto;
  left: auto;
  width: 56px;
  height: 56px;
  margin: 0 18px 8px 0;
  padding: 3px;
  box-sizing: border-box;
  border: 0;
  background: var(--velvet);
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.28), 0 6px 14px rgba(0, 0, 0, 0.55);
}

#outer #main .comment div.icon a,
#outer #main .comment div.icon img.icon {
  display: block;
  width: 50px;
  height: 50px;
  border: 0;
}

#outer #main .comment div.icon img.icon {
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.12);
}

#outer #main .comment .icon .visitor,
#outer #main .comment .icon .anonymous {
  display: block;
  width: 50px;
  height: 50px;
  background: radial-gradient(circle closest-side, rgba(255, 214, 200, 0.9) 0, rgba(255, 110, 90, 0.55) 16%, rgba(223, 40, 60, 0.16) 50%, rgba(223, 40, 60, 0) 100%), linear-gradient(180deg, #5f003e, #4c0c32);
  box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.9), 0 0 0 1px var(--velvet);
}

#outer #main li.comment h4.byline,
#outer #main .comment h4.heading.byline {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  column-gap: 8px;
  overflow: hidden;
  margin: 0 0 10px;
  padding: 0 0 8px;
  min-height: 0;
  background: var(--rule-soft) left 0 bottom 0 no-repeat;
  background-size: 100% 1px;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.16em;
  line-height: 1.6;
  text-transform: uppercase;
}

#outer #main li.comment h4.byline > a,
#outer #main li.comment h4.byline > span:first-child {
  color: var(--gold-light);
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.2em;
}

#outer #main li.comment h4.byline .role {
  color: var(--muted);
  font-weight: 400;
}

#outer #main li.comment h4.byline .parent a {
  color: var(--gold-light);
}

#outer #main .comment .posted,
#outer #main li.comment span.posted.datetime {
  margin-left: auto;
  float: none;
  color: var(--muted);
  font-size: 9.5px;
  letter-spacing: 0.14em;
}

#outer #main li.comment abbr {
  border: 0;
  text-decoration: none;
  cursor: help;
}

#outer #main li.comment blockquote.userstuff {
  display: block;
  min-height: 0;
  margin: 0 0 8px;
  padding: 0;
  border: 0;
  color: var(--text);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 15.5px;
  line-height: 1.65;
}

#outer #main li.comment blockquote.userstuff p {
  margin: 0 0 0.7em;
}

#outer #main li.comment p.edited {
  margin: 0 0 6px;
  color: var(--muted);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 12.5px;
  font-style: italic;
}

#outer #main li.comment ul.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  column-gap: 5px;
  clear: both;
  float: none;
  margin: 0;
  padding: 0;
}

#outer #main li.comment ul.actions li {
  margin: 0;
  padding: 0;
}

#outer #main li.comment ul.actions a {
  padding: 6px 10px 5px;
  font-size: 9.5px;
}

#outer #main ol.thread ol.thread,
#outer #main #comments_placeholder ol.thread ol.thread {
  position: relative;
  margin: 0 0 0 14px;
  padding: 0 0 0 22px;
}

#outer #main ol.thread ol.thread::before {
  content: '';
  position: absolute;
  top: -16px;
  bottom: 34px;
  left: 0;
  width: 1px;
  background: linear-gradient(180deg, rgba(255, 170, 160, 0.55), rgba(255, 150, 140, 0.1));
}

#outer #main ol.thread ol.thread > li.comment::before {
  content: '';
  position: absolute;
  top: 33px;
  left: -23px;
  width: 22px;
  height: 7px;
  background: radial-gradient(circle at 1.5px 3.5px, rgba(255, 230, 220, 1) 0, rgba(255, 110, 90, 0.8) 1.4px, rgba(223, 40, 60, 0) 3.4px) 0 0 no-repeat, linear-gradient(rgba(255, 170, 160, 0.45), rgba(255, 170, 160, 0.45)) 0 3px no-repeat;
  background-size: 7px 7px, 22px 1px;
}

#outer #main ol.thread > li:not(.comment) {
  margin: 0;
  padding: 0;
  list-style: none;
}

#outer #dashboard,
#outer #dashboard.own {
  box-sizing: border-box;
  position: relative;
  z-index: 1;
  margin-top: 18px;
  padding: 16px 10px 14px;
  border: 1px solid transparent;
  border-radius: 0;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.12);
  background: var(--glow-top), var(--oct), var(--rim);
  opacity: 1;
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
}

#outer #dashboard ul.navigation,
#outer #dashboard ul {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  float: none;
  position: relative;
  margin: 0;
  padding: 14px 0 12px;
  border: 0;
  text-align: center;
}

#outer #dashboard ul.navigation ~ ul.navigation {
  background: var(--rule-soft) center 0 no-repeat;
  background-size: 78% 1px;
}

#outer #dashboard ul.navigation ~ ul.navigation::before {
  content: '';
  position: absolute;
  top: -3px;
  left: 50%;
  width: 6px;
  height: 6px;
  margin-left: -3px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #dashboard li {
  display: block;
  flex: 1 1 9em;
  margin: 0;
  padding: 0;
}

#outer #dashboard a,
#outer #dashboard span {
  display: block;
  margin: 1px 0;
  padding: 4px 6px;
  background: transparent;
  border: 0;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.16em;
  line-height: 1.6;
  text-transform: uppercase;
  box-shadow: none;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus {
  background: linear-gradient(90deg, rgba(223, 58, 84, 0), rgba(223, 58, 84, 0.28) 20%, rgba(223, 58, 84, 0.28) 80%, rgba(223, 58, 84, 0));
  color: var(--glint);
}

#outer #dashboard span.current,
#outer #dashboard .current {
  margin: 2px 12%;
  padding: 4px 6px;
  background: var(--inner-light);
  border: 1px solid transparent;
  box-shadow: 0 0 18px rgba(223, 58, 84, 0.55), inset 0 1px 0 rgba(255, 220, 210, 0.3);
  color: #fff6f2;
}

#outer #dashboard .secondary {
  box-sizing: border-box;
  display: block;
  position: absolute;
  z-index: 60;
  right: auto;
  left: 50%;
  width: 12em;
  margin-left: -6em;
  padding: 8px 0;
  border: 1px solid transparent;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.16);
  background: var(--oct), var(--rim);
  box-shadow: none;
  filter: drop-shadow(0 10px 14px rgba(0, 0, 0, 0.7));
}

#outer #dashboard .secondary li {
  flex: 1 1 100%;
}

#outer #main div.primary.header.module {
  float: none;
  width: auto;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 22px;
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  min-height: 0;
  margin: 18px 0 20px;
  padding: 18px 24px;
  border: 1px solid transparent;
  --fill: #540536;
  --edge: rgba(255, 170, 160, 0.16);
  background: var(--glow-top), var(--oct), var(--rim);
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
}

#outer #main div.primary.header.module > h2.heading {
  display: block;
  order: 2;
  flex: 1 1 auto;
  min-width: 0;
  margin: 0;
  padding: 6px 0;
  border: 0;
  background: var(--foil);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 34px;
  font-style: italic;
  line-height: 1.15;
  text-align: left;
}

#outer #main div.primary.header.module > p.icon {
  position: static;
  order: 1;
  flex: 0 0 auto;
  width: 96px;
  height: 96px;
  margin: 0;
  padding: 4px;
  box-sizing: border-box;
  background: var(--velvet);
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.28), 0 6px 14px rgba(0, 0, 0, 0.55);
}

#outer #main div.primary.header.module > p.icon a,
#outer #main div.primary.header.module > p.icon img {
  position: static;
  display: block;
  width: 88px;
  height: 88px;
  border: 0;
}

#outer #main div.primary.header.module > p.icon img {
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.12);
}

#outer #main div.primary.header.module > ul.navigation.actions {
  display: flex;
  order: 3;
  flex: 1 1 380px;
  flex-wrap: wrap;
  justify-content: flex-end;
  column-gap: 7px;
  float: none;
  margin: 8px 0 4px;
  padding: 0;
}

#outer #main div.primary.header.module > ul.navigation.actions li {
  margin: 0;
  padding: 0;
}

#outer #main .listbox,
#outer #main fieldset fieldset.listbox {
  clear: none;
  margin: 0 0 18px;
  padding: 0;
  background: transparent;
  border: 0;
  box-shadow: none;
  overflow: visible;
}

#outer #main .listbox > h3.heading,
#outer #main .listbox > .heading {
  display: flex;
  align-items: center;
  column-gap: 14px;
  margin: 8px 0 12px;
  padding: 0;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.34em;
  text-transform: uppercase;
}

#outer #main .listbox > h3.heading::before,
#outer #main .listbox > h3.heading::after {
  content: '';
  flex: 1 1 auto;
  height: 7px;
  background: linear-gradient(90deg, rgba(255, 176, 164, 0), rgba(255, 176, 164, 0.6)) 0 3px no-repeat;
  background-size: 100% 1px;
}

#outer #main .listbox > h3.heading::after {
  background: linear-gradient(90deg, rgba(255, 176, 164, 0.6), rgba(255, 176, 164, 0)) 0 3px no-repeat;
  background-size: 100% 1px;
}

#outer #main .listbox .index {
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  background: transparent;
  box-shadow: none;
}

#outer #main #user-fandoms ol.index {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  column-gap: 26px;
  padding: 2px 0 4px;
}

#outer #main #user-fandoms ol.index li {
  margin: 2px 0;
  color: var(--muted);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14px;
}

#outer #main #user-fandoms ol.index li a {
  color: var(--blush);
  font-style: italic;
  font-size: 15px;
}

#outer #main li.bookmark p.status {
  position: absolute;
  top: 12px;
  right: 22px;
  display: flex;
  align-items: center;
  column-gap: 6px;
  width: auto;
  margin: 0;
  z-index: 1;
}

#outer #main li.bookmark .status a,
#outer #main li.bookmark .status span {
  display: inline-block;
  width: auto;
  height: auto;
}

#outer #main li.bookmark .status span.rec,
#outer #main li.bookmark .status .rec {
  display: inline-block;
  position: static;
  width: auto;
  height: auto;
  background: none;
  box-shadow: none;
  transform: none;
}

#outer #main li.bookmark span.count {
  display: none;
}

#outer #main li.bookmark > p.status:has(span.rec,
span.private,
span.hidden) {
  position: static;
  order: 1;
  align-self: center;
  width: auto;
  margin: 12px 0 -23px;
  z-index: auto;
}

#outer #main li.bookmark:has(> p.status span.rec,
> p.status span.private,
> p.status span.hidden) > div.user.module {
  order: 2;
}

#outer #main li.bookmark:has(> p.status span.rec,
> p.status span.private,
> p.status span.hidden) > div.user.module ~ * {
  order: 3;
}

#outer #main li.bookmark > p.status span.rec .text,
#outer #main li.bookmark > p.status span.private .text,
#outer #main li.bookmark > p.status span.hidden .text {
  position: relative;
  z-index: 2;
  display: inline-block;
  width: auto;
  height: auto;
  overflow: visible;
  clip: auto;
  padding: 4px 12px 3px;
  border: 1px solid rgba(255, 170, 160, 0.3);
  background: rgba(30, 0, 14, 0.55);
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.35);
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 0;
  font-weight: 600;
  letter-spacing: 0;
  line-height: 1.4;
  text-transform: uppercase;
}

#outer #main li.bookmark > p.status span.rec .text {
  border-color: rgba(255, 115, 138, 0.55);
  background: var(--inner-light);
  color: #fff6f2;
  box-shadow: 0 0 14px rgba(223, 58, 84, 0.5);
}

#outer #main li.bookmark > p.status span.private .text {
  border-color: rgba(210, 173, 190, 0.45);
  color: var(--mauve);
}

#outer #main li.bookmark > p.status span.hidden .text {
  border-color: rgba(242, 171, 159, 0.5);
  color: #f2ab9f;
}

#outer #main li.bookmark > p.status span.rec .text::after,
#outer #main li.bookmark > p.status span.private .text::after,
#outer #main li.bookmark > p.status span.hidden .text::after {
  font-size: 9px;
  letter-spacing: 0.22em;
}

#outer #main li.bookmark > p.status span.rec .text::after {
  content: 'Rec';
}

#outer #main li.bookmark > p.status span.private .text::after {
  content: 'Private';
}

#outer #main li.bookmark > p.status span.hidden .text::after {
  content: 'Hidden';
}

#outer #main li.bookmark > p.status span.rec .text::before {
  content: '\2022';
  margin-right: 6px;
  font-size: 9px;
  letter-spacing: 0;
  vertical-align: 1px;
  color: #ffb2a4;
  text-shadow: 0 0 4px rgba(255, 90, 80, 0.95), 0 0 9px rgba(223, 40, 60, 0.6);
}

#outer #main li.bookmark > p.status span.rec::before {
  content: none;
}

#outer #main .bookmark div.user.module,
#outer #main li.bookmark div.own.user.module {
  position: relative;
  box-sizing: border-box;
  float: none;
  width: auto;
  margin: 14px 0 0;
  padding: 14px 18px 10px;
  border: 1px solid transparent;
  --fill: #630040;
  --edge: rgba(255, 170, 160, 0.08);
  background: var(--oct), var(--rim);
}

#outer #main .bookmark div.user h5.byline {
  margin: 0 0 6px;
  padding-right: 92px;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main .bookmark div.user h5.byline a {
  color: var(--gold-light);
}

#outer #main .bookmark div.user p.datetime {
  position: absolute;
  top: 14px;
  right: 18px;
  margin: 0;
  color: var(--muted);
  font-size: 9.5px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main .bookmark div.user h6.meta.heading {
  display: inline;
  margin: 0 8px 0 0;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9px;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main .bookmark div.user ul.meta.tags {
  display: inline;
  margin: 0;
  padding: 0;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13.5px;
  line-height: 1.8;
}

#outer #main .bookmark div.user ul.meta.tags li {
  display: inline;
  padding: 0;
}

#outer #main .bookmark div.user ul.meta.tags li::after {
  content: '\2022\200B';
  display: inline;
  margin: 0 5px 0 8px;
  color: #ffb2a4;
  font-size: 9px;
  vertical-align: 2px;
  text-shadow: 0 0 4px rgba(255, 90, 80, 0.95), 0 0 9px rgba(223, 40, 60, 0.6);
}

#outer #main .bookmark div.user ul.meta.tags li:last-child::after {
  content: none;
}

#outer #main .bookmark div.user ul.meta.tags a.tag {
  color: var(--gold-light);
  border: 0;
}

#outer #main .bookmark div.user ul.meta::after {
  content: none;
}

#outer #main .bookmark div.user blockquote.userstuff.notes {
  margin: 8px 0 6px;
  padding: 0 0 0 14px;
  border: 0;
  background: linear-gradient(180deg, rgba(255, 170, 160, 0.55), rgba(255, 150, 140, 0.06)) 0 4px no-repeat;
  background-size: 1px 90%;
  color: #f0d3cc;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 15px;
  font-style: italic;
  line-height: 1.6;
  text-align: left;
}

#outer #main .bookmark div.user ul.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  column-gap: 5px;
  float: none;
  margin: 4px 0 0;
  padding: 0;
}

#outer #main .bookmark div.user ul.actions li {
  margin: 0;
  padding: 0;
}

#outer #main .bookmark div.user ul.actions a {
  padding: 6px 10px 5px;
  font-size: 9.5px;
}

#outer #main .dashboard .own,
#outer #main .own {
  opacity: 1;
}

#outer #footer {
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  float: left;
  width: 100%;
  margin: 40px 0 0;
  padding: 0;
  overflow: hidden;
  background: var(--velvet);
  border: 0;
  color: var(--muted);
  font-size: 14px;
}

#outer #footer::before {
  content: '';
  position: absolute;
  left: 50%;
  bottom: 0;
  width: 1400px;
  height: 520px;
  margin-left: -700px;
  z-index: -1;
  background: radial-gradient(ellipse 46% 62% at 50% 118%, rgba(223, 58, 84, 0.3), rgba(163, 30, 50, 0.1) 55%, rgba(67, 13, 44, 0) 100%);
}

#outer #footer::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: var(--rule-soft);
}

#outer #footer ul.navigation {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  column-gap: 3%;
  float: none;
  clear: both;
  box-sizing: border-box;
  width: 100%;
  max-width: 1100px;
  margin: 0 auto;
  padding: 46px 4% 70px;
  text-align: left;
}

#outer #footer .module,
#outer #footer li.module {
  flex: 1 1 150px;
  max-width: 250px;
  margin: 0 0 22px;
  padding: 0;
}

#outer #footer .heading,
#outer #footer h4.heading {
  display: block;
  margin: 0 0 12px;
  padding: 0 0 9px;
  background: linear-gradient(90deg, rgba(255, 190, 176, 0.75), rgba(255, 150, 140, 0)) 0 100% no-repeat;
  background-size: 60% 1px;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.26em;
  text-transform: uppercase;
}

#outer #footer .menu {
  margin: 0;
  padding: 0;
}

#outer #footer .menu li {
  display: block;
  margin: 0 0 5px;
  padding: 0;
  color: var(--muted);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13.5px;
  line-height: 1.45;
}

#outer #footer a,
#outer #footer button {
  display: inline;
  margin: 0;
  padding: 0;
  background: transparent;
  border: 0;
  border-radius: 0;
  box-shadow: none;
  color: #dcbfb8;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13.5px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.45;
  text-decoration: none;
  text-transform: none;
  cursor: pointer;
}

#outer #footer a:hover,
#outer #footer a:focus,
#outer #footer button:hover,
#outer #footer button:focus {
  color: var(--glint);
  text-decoration: underline;
  text-decoration-color: rgba(255, 115, 138, 0.6);
  text-underline-offset: 0.22em;
}

#outer .notice,
#outer .comment_notice,
#outer .kudos_notice,
#outer ul.notes,
#outer .caution,
#outer .error,
#outer .comment_error,
#outer .kudos_error,
#outer .alert.flash {
  background: var(--velvet-2);
  border: 1px solid rgba(224, 148, 136, 0.5);
  border-left: 3px solid var(--ru-bright);
  border-radius: 0;
  box-shadow: none;
  color: var(--ivory);
}

#outer .caution {
  border-left-color: #e2b53c;
}

#outer .error,
#outer .comment_error,
#outer .kudos_error,
#outer .alert.flash {
  border-left-color: #c02719;
}

#outer .autocomplete div.dropdown ul {
  background: var(--velvet-2);
  border: 1px solid var(--gold);
  box-shadow: 0 10px 18px rgba(0, 0, 0, 0.7);
  color: var(--ivory);
}

#outer .autocomplete .dropdown ul li:hover,
#outer .autocomplete .dropdown li.selected {
  background: #a32f3a;
  color: #ffffff;
}

#modal {
  box-sizing: border-box;
  border: 1px solid transparent;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.16);
  background: var(--oct), var(--rim);
  color: var(--ivory);
  box-shadow: none;
}

#modal .content {
  border-bottom: 1px solid rgba(224, 148, 136, 0.35);
  color: var(--ivory);
}

#modal .footer {
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 11px;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#modal-bg {
  background: rgba(45, 8, 29, 0.82);
}

#ui-datepicker-div {
  background: var(--velvet-2);
  color: var(--ivory);
  border: 1px solid var(--gold);
}

#outer .hidden:not(.narrow-shown):not([style*="display"]),
#outer [hidden],
#outer a.hidden:not([style*="display"]),
#outer .actions a.hidden:not([style*="display"]),
#outer li.hidden:not(.narrow-shown):not([style*="display"]) {
  display: none !important;
}

#outer .landmark,
#outer .landmark.heading {
  font-size: 0;
  line-height: 0;
  height: 0;
  margin: 0;
  padding: 0;
  opacity: 0;
}

#outer #main.dashboard:not(.filtered) {
  display: flow-root;
}

#outer #dashboard,
#outer #dashboard.own {
  margin-left: 3.5%;
}

#outer #main .index:has(> li.blurb)::after {
  content: none;
}

#outer #main .actions span.current,
#outer #main .actions .current,
#outer #main .navigation span.current,
#outer #dashboard span.current,
#outer #dashboard .current {
  background: var(--inner-light);
  text-shadow: 0 1px 2px rgba(60, 0, 10, 0.7);
  border-color: transparent;
  box-shadow: 0 0 18px rgba(223, 58, 84, 0.55), inset 0 1px 0 rgba(255, 220, 210, 0.3);
  color: #fff6f2;
}

#outer #main #stat_chart {
  max-width: 100%;
  overflow: visible;
}

#outer #main #stat_chart > div {
  max-width: 100%;
  overflow-x: auto;
  overflow-y: hidden;
}

:root {
  --forms-alert: #c02719;
  --forms-alert-text: #ff9280;
}

#outer #main form.verbose > fieldset,
#outer #main form.verbose > fieldset::before,
#outer #main form.search > fieldset,
#outer #main form.search > fieldset::before,
#outer #main form.edit_preference > fieldset,
#outer #main form.edit_preference > fieldset::before,
#outer #main form.edit_pseud > dl,
#outer #main form.edit_pseud > dl::before,
#outer #main form.new_pseud > dl,
#outer #main form.new_pseud > dl::before,
#outer #main .post.bookmark form > fieldset,
#outer #main .post.bookmark form > fieldset::before,
#outer #main form.verbose > fieldset > legend,
#outer #main form.edit_preference > fieldset > h4.heading,
#outer #main form:not(.filters) ul.autocomplete li.added,
#outer .autocomplete div.dropdown,
#outer .notice,
#outer .caution,
#outer div.error,
#outer p.error,
#outer .comment_notice,
#outer .kudos_notice,
#outer .comment_error,
#outer .kudos_error,
#outer .alert.flash,
#outer #admin-banner .userstuff,
#tos_prompt .agreement,
#tos_prompt .agreement::before {
  --oct: linear-gradient(var(--fill), var(--fill)) padding-box;
  --rim: linear-gradient(var(--edge), var(--edge)) border-box;
  --fill: var(--band);
  --edge: rgba(255, 170, 160, 0.16);
  --gt: #ff8a9a;
  --gs: #f13a5d;
  --tab: #ff496d;
}

#outer input[type=text]:hover:not(:focus),
#outer input[type=password]:hover:not(:focus),
#outer input[type=email]:hover:not(:focus),
#outer input[type=url]:hover:not(:focus),
#outer input[type=number]:hover:not(:focus),
#outer textarea:hover:not(:focus),
#outer select:hover:not(:focus) {
  border-color: rgba(255, 170, 160, 0.22);
  border-bottom-color: rgba(255, 190, 180, 0.6);
}

#outer input::placeholder,
#outer textarea::placeholder {
  color: #a88c99;
  font-style: italic;
  opacity: 1;
}

#outer input:-webkit-autofill {
  -webkit-text-fill-color: var(--ivory);
  box-shadow: inset 0 0 0 40px var(--well);
}

#outer input:disabled,
#outer textarea:disabled,
#outer select:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

#outer select[multiple] {
  padding: 5px 4px;
  background-image: none;
  cursor: default;
}

#outer select[multiple] option {
  padding: 4px 8px;
  background: transparent;
}

#outer select[multiple] option:checked {
  background: linear-gradient(90deg, rgba(223, 58, 84, 0.6), rgba(223, 58, 84, 0.2));
  color: #ffffff;
}

#outer input[type=date],
#outer input[type=time],
#outer input[type=datetime-local] {
  box-sizing: border-box;
  width: auto;
  padding: 6px 10px;
  background: var(--well);
  border: 1px solid rgba(255, 170, 160, 0.12);
  border-bottom: 1px solid rgba(255, 150, 140, 0.38);
  border-radius: 0;
  box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.6);
  color: var(--ivory);
  color-scheme: dark;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 15px;
}

#outer #main .datetime select {
  width: auto;
  min-width: 0;
  margin: 0 6px 6px 0;
}

#outer #main input.number {
  width: 5em;
}

#outer #main input[type=file] {
  box-sizing: border-box;
  width: 100%;
  max-width: 30em;
  padding: 6px;
  background: var(--well);
  border: 1px dashed rgba(255, 170, 160, 0.4);
  border-radius: 0;
  box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.6);
  color: var(--muted);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14px;
  cursor: pointer;
}

#outer #main input[type=file]::file-selector-button {
  margin: 0 12px 0 0;
  padding: 7px 14px 6px;
  background: var(--soft-pill);
  border: 1px solid rgba(255, 170, 160, 0.1);
  border-radius: 0;
  box-shadow: inset 0 1px 0 rgba(255, 214, 204, 0.08), 0 2px 6px rgba(0, 0, 0, 0.3);
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  cursor: pointer;
}

#outer #main input[type=file]:hover::file-selector-button {
  background: var(--soft-pill-hot);
  border-color: rgba(255, 190, 180, 0.28);
  color: #fff4f0;
}

#outer #main form:not(.filters) input[type=checkbox],
#outer #main form:not(.filters) input[type=radio],
#tos_prompt input[type=checkbox] {
  --gt: #ff8a9a;
  --gs: #f13a5d;
  --tab: #ff496d;
  --ink: rgba(84, 0, 30, 0.9);
  -webkit-appearance: none;
  appearance: none;
  position: relative;
  box-sizing: border-box;
  display: inline-block;
  flex: 0 0 auto;
  width: 17px;
  height: 17px;
  margin: 0 9px 0 0;
  padding: 0;
  vertical-align: -3px;
  border: 1px solid rgba(255, 170, 160, 0.4);
  border-radius: 0;
  background: linear-gradient(180deg, #250517, #4a0631);
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.7);
  color: var(--ink);
  cursor: pointer;
  transition: border-color 0.2s ease, box-shadow 0.25s ease;
}

#outer #main form:not(.filters) input[type=radio] {
  border-radius: 50%;
  background: radial-gradient(circle at 50% 35%, #730f4d, #2d081d 75%);
}

#outer #main form:not(.filters) input[type=checkbox]:not(:checked):hover,
#outer #main form:not(.filters) input[type=radio]:not(:checked):hover,
#tos_prompt input[type=checkbox]:not(:checked):hover {
  border-color: rgba(255, 200, 190, 0.7);
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.7), 0 0 8px rgba(255, 115, 138, 0.35);
}

#outer #main form:not(.filters) input[type=checkbox]:checked,
#tos_prompt input[type=checkbox]:checked {
  border-color: var(--gt);
  background: radial-gradient(circle at 50% 30%, rgba(255, 255, 255, 0.45), rgba(255, 255, 255, 0) 70%), linear-gradient(var(--tab), var(--tab));
  box-shadow: 0 0 10px -1px var(--gs), 0 0 0 1px rgba(0, 0, 0, 0.35);
}

#outer #main form:not(.filters) input[type=checkbox]:checked::after,
#tos_prompt input[type=checkbox]:checked::after {
  content: '\2713';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  color: var(--ink);
  font-family: "Helvetica Neue", Arial, sans-serif;
  font-size: 11px;
  font-weight: 700;
  line-height: 15px;
  text-align: center;
  text-shadow: 0 1px 0 rgba(255, 255, 255, 0.35);
}

#outer #main form:not(.filters) input[type=radio]:checked {
  border-color: var(--gt);
  background: radial-gradient(circle at 38% 32%, rgba(244, 213, 220, 0.95) 0, rgba(244, 213, 220, 0) 28%), radial-gradient(circle at 50% 72%, rgba(255, 115, 138, 0.55), rgba(255, 115, 138, 0) 55%), radial-gradient(circle at 50% 45%, #f43f61 0, #b0313e 55%, #691d23 100%);
  box-shadow: inset 0 0 0 2px #4c0031, 0 0 9px rgba(223, 58, 84, 0.65);
}

#outer #main form:not(.filters) input[value="F/F"],
#outer #main form:not(.filters) input#category_116 {
  --gt: #f08db0;
  --gs: #c23a64;
  --tab: #d4527b;
  --ink: rgba(255, 236, 243, 0.95);
}

#outer #main form:not(.filters) input[value="F/M"],
#outer #main form:not(.filters) input#category_22 {
  --gt: #d2b6f3;
  --gs: #9160cc;
  --tab: #a77ad8;
  --ink: rgba(248, 240, 255, 0.95);
}

#outer #main form:not(.filters) input[value="M/M"],
#outer #main form:not(.filters) input#category_23 {
  --gt: #93b6f5;
  --gs: #3566cf;
  --tab: #4d7ddc;
  --ink: rgba(238, 244, 255, 0.95);
}

#outer #main form:not(.filters) input[value="Other"],
#outer #main form:not(.filters) input#category_24 {
  --gt: #59636a;
  --gs: #252b2f;
  --tab: #30373c;
  --ink: rgba(239, 212, 138, 0.95);
}

#outer #main form:not(.filters) input[value="Choose Not To Use Archive Warnings"],
#outer #main form:not(.filters) input#warning_14 {
  --gt: #f9bc84;
  --gs: #e07a2e;
  --tab: #ea8d44;
  --ink: rgba(55, 20, 0, 0.9);
}

#outer #main form:not(.filters) input[value="No Archive Warnings Apply"],
#outer #main form:not(.filters) input#warning_16 {
  --gt: #ffffff;
  --gs: #dfe9e5;
  --tab: #f2f8f6;
  --ink: rgba(10, 20, 16, 0.8);
}

#outer #main form:not(.filters) dd.warning input:not([value^="Choose"]):not([value^="No "]),
#outer #main form:not(.filters) input#warning_17,
#outer #main form:not(.filters) input#warning_18,
#outer #main form:not(.filters) input#warning_19,
#outer #main form:not(.filters) input#warning_20 {
  --gt: #f27588;
  --gs: #c0223b;
  --tab: #d23a52;
  --ink: rgba(255, 240, 242, 0.95);
}

#outer #main form:not(.filters) input[value="Multi"]:checked,
#outer #main form:not(.filters) input#category_2246:checked {
  background: radial-gradient(circle at 50% 30%, rgba(255, 255, 255, 0.4), rgba(255, 255, 255, 0) 70%), conic-gradient(from 20deg at 50% 50%, #f07aa0, #ffc0b3, #ff6f87, #6fb8f0, #b28af0, #f07aa0);
  --ink: rgba(20, 10, 30, 0.85);
}

#outer #main form:not(.filters) input[type=checkbox] + label,
#outer #main form:not(.filters) input[type=radio] + label {
  padding-left: 0;
}

#outer #main form:not(.filters) li:has(> input[type=checkbox]),
#outer #main form:not(.filters) li:has(> input[type=radio]) {
  padding-left: 26px;
}

#outer #main form:not(.filters) li > input[type=checkbox],
#outer #main form:not(.filters) li > input[type=radio] {
  margin: 0 5px 0 -26px;
}

#outer #main form:not(.filters) dd > input[type=checkbox] + label {
  display: inline-block;
  max-width: 88%;
  vertical-align: top;
}

#outer #main form:not(.filters) label > input[type=radio],
#outer #main form:not(.filters) label > input[type=checkbox] {
  margin-top: 2px;
}

#outer #main form:not(.filters) label:has(> input[type=radio]),
#outer #main form:not(.filters) label:has(> input[type=checkbox]) {
  display: inline-flex;
  align-items: flex-start;
}

#outer #main form:not(.filters) li label,
#outer #main form:not(.filters) dd > label,
#outer #main form:not(.filters) p > label {
  margin-right: 0.4em;
  color: var(--ivory);
  font-size: 15px;
  letter-spacing: 0;
  line-height: 1.45;
  text-transform: none;
  cursor: pointer;
}

#outer #main form:not(.filters) dl {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  column-gap: 20px;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  overflow: visible;
}

#outer #main form:not(.filters) fieldset {
  min-width: 0;
  overflow: visible;
}

#outer #main form:not(.filters) dt {
  box-sizing: border-box;
  flex: 1 0 24%;
  min-width: 11em;
  float: none;
  width: auto;
  margin: 0;
  padding: 11px 0 5px;
  border: 0;
  background: none;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.18em;
  line-height: 1.55;
  text-transform: uppercase;
}

#outer #main form:not(.filters) dt label {
  margin: 0 0.3em 0 0;
  padding: 0;
  color: var(--gold-light);
  cursor: pointer;
}

#outer #main form:not(.filters) dt.landmark {
  padding: 0;
}

#outer #main form:not(.filters) dd {
  box-sizing: border-box;
  flex: 1000 1 64%;
  min-width: 0;
  float: none;
  width: auto;
  margin: 0 0 16px;
  padding: 0;
  color: var(--ivory);
}

#outer #main form:not(.filters) dt:has(> input[type=checkbox]) {
  position: relative;
  top: 2px;
  z-index: 1;
  flex: 0 0 100%;
  height: 0;
  min-width: 0;
  padding: 0;
}

#outer #main form:not(.filters) dt:has(> input[type=checkbox]) + dd {
  flex-basis: 100%;
  padding-left: 27px;
}

#outer #main form:not(.filters) dt > input[type=checkbox] {
  margin: 0;
}

#outer #main form:not(.filters) :where(dd > ul:not(.notes,
.autocomplete),
dd > fieldset > ul:not(.autocomplete)) {
  display: flex;
  flex-wrap: wrap;
  column-gap: 26px;
  margin: 0;
  padding: 2px 0 0;
  list-style: none;
}

#outer #main form:not(.filters) :where(dd > ul:not(.notes,
.autocomplete),
dd > fieldset > ul:not(.autocomplete)) > li {
  flex: 0 1 16em;
  min-width: 0;
  margin: 0 0 7px;
  padding: 0;
}

#outer #main form:not(.filters) dd.notes ul > li {
  flex-basis: 100%;
}

#outer #main form:not(.filters) dt:has(> input[type=checkbox]) + dd > fieldset {
  margin: 10px 0 4px;
  padding: 4px 0 2px 18px;
  border-left: 1px solid rgba(224, 148, 136, 0.3);
}

#outer #main form:not(.filters) dd fieldset {
  margin: 0;
  padding: 0;
}

#outer #main form:not(.filters) dd > p:first-child {
  margin: 0 0 8px;
  padding: 0;
}

#outer #main form:not(.filters) dd fieldset fieldset,
#outer #main form:not(.filters) dd > fieldset:not(.warnings):not(:has(> ul)) {
  margin: 10px 0 4px;
}

#outer #main form.verbose > fieldset,
#outer #main form.search > fieldset,
#outer #main form.edit_preference > fieldset,
#outer #main form.edit_pseud > dl,
#outer #main form.new_pseud > dl,
#outer #main .post.bookmark form > fieldset,
#tos_prompt .agreement {
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  min-width: 0;
  margin: 34px 0 0;
  padding: 26px 4% 20px;
  border: 1px solid transparent;
  border-radius: 0;
  background: var(--glow-top), var(--oct), var(--rim);
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
  overflow: visible;
  --fill: var(--velvet-2);
}

#outer #main form.verbose > fieldset::before,
#outer #main form.search > fieldset::before,
#outer #main form.edit_preference > fieldset::before,
#outer #main form.edit_pseud > dl::before,
#outer #main form.new_pseud > dl::before,
#outer #main .post.bookmark form > fieldset::before,
#tos_prompt .agreement::before {
  content: none;
}

#outer #main form.verbose > fieldset,
#outer #main form.edit_preference > fieldset:has(> h4.heading) {
  padding-top: 38px;
}

#outer #main form > fieldset:focus-within,
#outer #main form > fieldset:has(div.dropdown[style*=block]),
#outer #main form > dl:focus-within {
  z-index: 3;
}

#outer #main form.verbose > fieldset > legend,
#outer #main form.edit_preference > fieldset > h4.heading {
  position: absolute;
  top: 0;
  left: 50%;
  z-index: 1;
  box-sizing: border-box;
  display: block;
  width: max-content;
  height: auto;
  max-width: 86%;
  margin: 0;
  padding: 8px 21px 7px 24px;
  border: 1px solid transparent;
  --fill: var(--velvet);
  background: var(--oct), var(--rim);
  box-shadow: inset 0 1px 0 rgba(255, 190, 180, 0.1);
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 11px;
  font-style: normal;
  font-weight: 500;
  letter-spacing: 0.3em;
  line-height: 1.3;
  text-align: center;
  text-transform: uppercase;
  text-wrap: balance;
  opacity: 1;
  transform: translate(-50%, -50%);
  filter: drop-shadow(0 4px 7px rgba(0, 0, 0, 0.65));
}

#outer #main form.verbose > fieldset > legend::before,
#outer #main form.verbose > fieldset > legend::after,
#outer #main form.edit_preference > fieldset > h4.heading::before,
#outer #main form.edit_preference > fieldset > h4.heading::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 9px;
  width: 4px;
  height: 4px;
  margin-top: -2px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #main form.verbose > fieldset > legend::after,
#outer #main form.edit_preference > fieldset > h4.heading::after {
  left: auto;
  right: 9px;
}

#outer #main form.verbose > fieldset > legend a.help,
#outer #main form.edit_preference > fieldset > h4.heading a.help {
  margin-left: 4px;
}

#outer #main form.verbose fieldset fieldset legend {
  position: static;
  width: auto;
  height: auto;
  margin: 0 0 6px;
  padding: 0;
  background: none;
  border: 0;
  box-shadow: none;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  opacity: 1;
}

#outer #main form.verbose fieldset fieldset legend label {
  color: var(--gold);
  font: inherit;
  letter-spacing: inherit;
  text-transform: uppercase;
}

#outer #main .toggled form,
#outer #main .dynamic form {
  margin: 0;
  padding: 0;
  background: transparent;
  border: 0;
  box-shadow: none;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
}

#outer #main .post.bookmark h4.heading {
  margin: 0 0 10px;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 20px;
  font-style: italic;
}

#outer #main .post.bookmark h4.heading select {
  width: auto;
  min-width: 10em;
  margin: 0 8px 0 0;
  font-size: 14px;
  font-style: normal;
  vertical-align: middle;
}

#outer #main .post.bookmark p.close {
  float: right;
  margin: -14px -2% 0 0;
  padding: 0;
}

#outer #main form:not(.filters) ul.autocomplete {
  position: relative;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 6px;
  box-sizing: border-box;
  width: 100%;
  min-height: 37px;
  margin: 0;
  padding: 3px 5px;
  background: var(--well);
  border: 1px solid rgba(255, 170, 160, 0.12);
  border-bottom: 1px solid rgba(255, 150, 140, 0.38);
  box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.6);
  list-style: none;
  cursor: text;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

#outer #main form:not(.filters) ul.autocomplete:hover {
  border-color: rgba(255, 170, 160, 0.22);
  border-bottom-color: rgba(255, 190, 180, 0.6);
}

#outer #main form:not(.filters) ul.autocomplete:focus-within {
  background: #49062f;
  border-color: rgba(255, 115, 138, 0.45);
  border-bottom-color: var(--facet);
  box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.6), 0 6px 14px -8px rgba(223, 58, 84, 0.9);
  outline: 2px solid var(--facet);
  outline-offset: 2px;
}

#outer #main form:not(.filters) ul.autocomplete li.input {
  position: static;
  flex: 1 1 9em;
  min-width: 7em;
  margin: 0;
  padding: 0;
  border: 0;
}

#outer #main form:not(.filters) ul.autocomplete li.input input {
  display: block;
  width: 100%;
  min-width: 0;
  margin: 0;
  padding: 5px 5px;
  background: transparent;
  border: 0;
  box-shadow: none;
}

#outer #main form:not(.filters) ul.autocomplete li.input input:focus-visible {
  outline: none !important;
}

#outer #main form:not(.filters) ul.autocomplete li.added {
  position: relative;
  display: inline-flex;
  align-items: center;
  flex: 0 1 auto;
  min-width: 0;
  margin: 3px 0;
  padding: 4px 6px 4px 11px;
  border: 1px solid transparent;
  --fill: #6c0029;
  --edge: rgba(255, 170, 160, 0.14);
  background: linear-gradient(180deg, rgba(255, 115, 138, 0.13), rgba(255, 115, 138, 0) 50%, rgba(0, 0, 0, 0.18) 51%, rgba(0, 0, 0, 0)) padding-box, var(--oct), var(--rim);
  box-shadow: none;
  color: var(--ivory);
  font-size: 14px;
  line-height: 1.3;
  overflow-wrap: anywhere;
}

#outer #main form:not(.filters) ul.autocomplete li.added .delete {
  margin: 0 0 0 4px;
  padding: 0;
  background: none;
  border: 0;
  box-shadow: none;
}

#outer #main form:not(.filters) ul.autocomplete li.added .delete a {
  display: inline-block;
  width: 18px;
  height: 18px;
  padding: 0;
  background: none;
  border: 0;
  color: var(--gold-light);
  font-family: "Helvetica Neue", Arial, sans-serif;
  font-size: 15px;
  line-height: 17px;
  text-align: center;
  transition: color 0.2s ease, text-shadow 0.2s ease;
}

#outer #main form:not(.filters) ul.autocomplete li.added .delete a:hover,
#outer #main form:not(.filters) ul.autocomplete li.added .delete a:focus {
  color: var(--forms-alert-text);
  text-shadow: 0 0 8px rgba(255, 115, 95, 0.7);
}

#outer ul.autocomplete {
  position: relative;
}

#outer #main .filters dl:has(.autocomplete) {
  overflow: visible;
}

#outer .autocomplete div.dropdown {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  z-index: 999;
  box-sizing: border-box;
  min-width: 14em;
  max-height: 22em;
  margin: 6px 0 0;
  padding: 9px 0;
  overflow-y: auto;
  border: 1px solid transparent;
  --fill: var(--velvet-2);
  background: var(--oct), var(--rim);
  box-shadow: none;
  color: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  filter: drop-shadow(0 14px 20px rgba(0, 0, 0, 0.75));
  text-align: left;
}

#outer .autocomplete div.dropdown ul {
  display: block;
  width: auto;
  margin: 0;
  padding: 0;
  background: transparent;
  border: 0;
  box-shadow: none;
  list-style: none;
}

#outer .autocomplete div.dropdown li {
  display: block;
  float: none;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 6px 16px 6px 20px;
  background: transparent;
  border: 0;
  color: var(--text);
  font-size: 14.5px;
  line-height: 1.35;
  cursor: pointer;
}

#outer .autocomplete div.dropdown li b,
#outer .autocomplete div.dropdown li strong {
  color: var(--gold-light);
  font-weight: 600;
}

#outer .autocomplete div.dropdown li:hover,
#outer .autocomplete div.dropdown li.selected {
  background: linear-gradient(90deg, rgba(223, 58, 84, 0), rgba(223, 58, 84, 0.34) 14%, rgba(223, 58, 84, 0.34) 86%, rgba(223, 58, 84, 0));
  color: var(--glint);
}

#outer .autocomplete div.dropdown li:hover::before,
#outer .autocomplete div.dropdown li.selected::before {
  content: '';
  display: inline-block;
  width: 4px;
  height: 4px;
  margin: 0 8px 0 -12px;
  vertical-align: 3px;
  background: var(--ember-hot);
  transform: scale(1.6);
}

#outer .autocomplete div.dropdown .notice {
  margin: 0;
  padding: 4px 18px;
  text-align: left;
  background: none;
  border: 0;
  box-shadow: none;
  color: var(--muted);
  font-size: 14px;
  font-style: italic;
}

#outer .autocomplete div.dropdown .notice::before {
  content: none;
}

#outer #main form p.note,
#outer #main form p.notes {
  clear: none;
  max-width: 46em;
  margin: 0 auto 18px;
  padding: 0;
  color: #dcbfb8;
  font-size: 14.5px;
  font-style: italic;
  line-height: 1.6;
  text-align: center;
}

#outer #main form .footnote,
#outer #main form p.footnote {
  display: block;
  float: none;
  margin: 6px 0 0;
  padding: 0;
  color: var(--muted);
  font-size: 13px;
  line-height: 1.5;
}

#outer #main form .important.footnote {
  color: #dcbfb8;
  font-weight: 600;
}

#outer #main form dd p.character_counter,
#outer #main .rtf-html-field p.character_counter {
  float: none;
  clear: none;
  margin: 6px 0 0;
  padding: 0;
  text-align: right;
}

#outer #main form dd p.character_counter span.value,
#outer #main .rtf-html-field p.character_counter span.value {
  color: var(--ivory);
  font-size: 11px;
  font-variant-numeric: tabular-nums;
  letter-spacing: 0.06em;
}

#outer #main p.character_counter:has(> span.value[aria-valuenow^="-"]),
#outer #main p.character_counter span.value[aria-valuenow^="-"] {
  color: var(--forms-alert-text);
}

#outer #main p.character_counter:has(> span.value[aria-valuenow^="-"])::before {
  content: '';
  display: inline-block;
  width: 5px;
  height: 5px;
  margin: 0 8px 0 0;
  vertical-align: 1px;
  background: var(--forms-alert);
  box-shadow: 0 0 6px rgba(255, 94, 75, 0.8);
  transform: none;
  border-radius: 50%;
}

#outer #main a.help.symbol span.symbol,
#outer #main span.symbol.question {
  margin: 0 0 0 7px;
  border-radius: 0;
  box-shadow: none;
  vertical-align: 1px;
  transition: background-color 0.2s ease, color 0.2s ease, box-shadow 0.2s ease;
}

#outer #main a.help.symbol:hover span.symbol,
#outer #main a.help.symbol:focus span.symbol {
  background: rgba(223, 58, 84, 0.35);
  border-color: rgba(255, 200, 190, 0.7);
  box-shadow: 0 0 10px rgba(255, 115, 138, 0.6);
  color: #ffffff;
}

#outer #main a.help.symbol:hover,
#outer #main a.help.symbol:focus {
  background: none;
}

#outer .LV_validation_message.LV_valid,
#outer .LV_validation_message:empty {
  display: none;
}

#outer .LV_validation_message.LV_invalid {
  display: block;
  position: relative;
  float: none;
  margin: 7px 0 0;
  padding: 0 0 0 16px;
  background: none;
  border: 0;
  border-radius: 0;
  box-shadow: none;
  color: var(--forms-alert-text);
  font-size: 14px;
  font-style: italic;
  font-weight: 400;
  line-height: 1.45;
}

#outer .LV_validation_message.LV_invalid::before {
  content: '';
  position: absolute;
  top: 0.55em;
  left: 2px;
  width: 6px;
  height: 6px;
  border: 0;
  background: var(--forms-alert);
  box-shadow: 0 0 6px rgba(255, 94, 75, 0.8);
  transform: none;
  border-radius: 50%;
}

#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field,
#outer #main span.error input,
#outer #main span.error textarea,
#outer #main span.error select {
  border-color: rgba(215, 65, 48, 0.55);
  border-bottom-color: #e14a38;
  box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.6), 0 6px 14px -8px rgba(225, 74, 56, 0.95);
}

#outer #main span.error {
  display: block;
  margin: 0;
  padding: 0;
  background: none;
  border: 0;
  border-radius: 0;
  box-shadow: none;
  color: var(--forms-alert-text);
  font-weight: 400;
}

#outer #main dt span.error {
  display: inline;
}

#outer #main dt span.error label {
  color: var(--forms-alert-text);
}

#outer #main dt span.error label::before {
  content: '';
  display: inline-block;
  width: 5px;
  height: 5px;
  margin: 0 7px 0 1px;
  vertical-align: 2px;
  background: var(--forms-alert);
  box-shadow: 0 0 6px rgba(255, 94, 75, 0.8);
  transform: none;
  border-radius: 50%;
}

#outer #main form:not(.filters,
.new_comment,
.edit_comment) fieldset > ul.actions,
#outer #main form:not(.filters,
.new_comment,
.edit_comment) p.submit,
#outer #main form:not(.filters,
.new_comment,
.edit_comment) dd.submit {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  column-gap: 10px;
  float: none;
  clear: both;
  margin: 12px 0 0;
  padding: 0;
  text-align: center;
}

#outer #main form:not(.filters,
.new_comment,
.edit_comment) fieldset > ul.actions > li {
  display: block;
  margin: 3px 0;
  padding: 0;
}

#outer #main form:not(.filters,
.new_comment,
.edit_comment) p.submit input[type=submit],
#outer #main form:not(.filters,
.new_comment,
.edit_comment) dd.submit input[type=submit],
#outer #main form:not(.filters,
.new_comment,
.edit_comment) ul.actions input[name=post_button],
#tos_prompt #accept_tos {
  min-width: 9.5em;
  margin: 6px 4px;
  padding: 11px 24px 10px;
  background: var(--inner-light);
  border: 1px solid transparent;
  box-shadow: 0 0 18px rgba(223, 58, 84, 0.55), inset 0 1px 0 rgba(255, 220, 210, 0.3);
  color: #fff6f2;
  font-size: 11.5px;
  letter-spacing: 0.24em;
  text-shadow: 0 1px 2px rgba(60, 0, 10, 0.7);
}

#outer #main form:not(.filters,
.new_comment,
.edit_comment) p.submit input[type=submit]:hover,
#outer #main form:not(.filters,
.new_comment,
.edit_comment) p.submit input[type=submit]:focus,
#outer #main form:not(.filters,
.new_comment,
.edit_comment) dd.submit input[type=submit]:hover,
#outer #main form:not(.filters,
.new_comment,
.edit_comment) dd.submit input[type=submit]:focus,
#outer #main form:not(.filters,
.new_comment,
.edit_comment) ul.actions input[name=post_button]:hover,
#outer #main form:not(.filters,
.new_comment,
.edit_comment) ul.actions input[name=post_button]:focus,
#tos_prompt #accept_tos:not([disabled]):hover,
#tos_prompt #accept_tos:not([disabled]):focus {
  background: var(--inner-light-hot);
  box-shadow: 0 0 26px rgba(248, 63, 99, 0.7), inset 0 1px 0 rgba(255, 230, 220, 0.4);
  color: #ffffff;
}

#outer #main form:not(.filters,
.new_comment,
.edit_comment) fieldset > ul.actions a {
  background: transparent;
  border-color: rgba(255, 170, 160, 0.22);
  box-shadow: none;
  color: var(--gold-light);
}

#outer #main form:not(.filters,
.new_comment,
.edit_comment) fieldset > ul.actions a:hover,
#outer #main form:not(.filters,
.new_comment,
.edit_comment) fieldset > ul.actions a:focus {
  background: var(--soft-pill-hot);
  border-color: rgba(255, 190, 180, 0.35);
  box-shadow: 0 0 12px rgba(223, 58, 84, 0.3);
  color: var(--glint);
}

#outer #main .actions label {
  display: inline-flex;
  align-items: center;
  box-sizing: border-box;
  height: auto;
  margin: 3px 0;
  padding: 5px 12px 5px 8px;
  background: var(--soft-pill);
  border: 1px solid rgba(255, 170, 160, 0.1);
  border-radius: 0;
  box-shadow: inset 0 1px 0 rgba(255, 214, 204, 0.08), 0 2px 6px rgba(0, 0, 0, 0.3);
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.18em;
  line-height: 1.35;
  text-transform: uppercase;
  cursor: pointer;
}

#outer #main .actions label:has(input:checked) {
  background: rgba(223, 58, 84, 0.24);
  border-color: rgba(255, 190, 180, 0.4);
  box-shadow: 0 0 12px rgba(223, 58, 84, 0.4);
}

#outer #main form:not(.filters) .actions label > input[type=checkbox] {
  margin: 0 8px 0 0;
}

#outer #main form fieldset > ul.rtf-html-switch.actions {
  column-gap: 0;
  margin: 0 0 6px;
}

#outer #main ul.rtf-html-switch li {
  display: block;
  margin: 0;
  padding: 0;
}

#outer #main ul.rtf-html-switch li + li a {
  margin-left: -1px;
}

#outer #main ul.rtf-html-switch a.current,
#outer #main ul.rtf-html-switch a.current:link,
#outer #main ul.rtf-html-switch a.current:visited {
  background: var(--inner-light);
  border-color: transparent;
  box-shadow: 0 0 18px rgba(223, 58, 84, 0.55), inset 0 1px 0 rgba(255, 220, 210, 0.3);
  color: #fff9f7;
}

#outer #main p.rtf-html-instructions {
  margin: 0 0 12px;
  padding: 6px 0 0;
  color: var(--muted);
  font-size: 14px;
  font-style: italic;
}

#outer .mce-tinymce,
#outer .mce-panel,
#outer .mce-toolbar-grp,
#outer .mce-menubar,
#outer .mce-statusbar {
  background: var(--velvet-2);
  border-color: rgba(224, 148, 136, 0.35);
  background-image: none;
  box-shadow: none;
  color: var(--ivory);
}

#outer .mce-btn,
#outer .mce-btn button {
  background: transparent;
  border-color: transparent;
  box-shadow: none;
  color: var(--gold-light);
  text-shadow: none;
}

#outer .mce-btn:hover,
#outer .mce-btn.mce-active {
  background: rgba(223, 58, 84, 0.3);
  border-color: rgba(224, 148, 136, 0.5);
}

#outer .mce-ico,
#outer .mce-caret,
#outer .mce-path-item,
#outer .mce-wordcount {
  color: var(--gold-light);
}

#outer .tox-tinymce {
  border: 1px solid rgba(224, 148, 136, 0.45);
  border-radius: 0;
}

#outer .tox .tox-editor-header,
#outer .tox .tox-menubar,
#outer .tox .tox-toolbar,
#outer .tox .tox-toolbar__primary,
#outer .tox .tox-statusbar {
  background: var(--velvet-2);
  border-color: rgba(224, 148, 136, 0.3);
  color: var(--gold-light);
}

#outer .tox .tox-tbtn,
#outer .tox .tox-mbtn,
#outer .tox .tox-statusbar a {
  color: var(--gold-light);
}

#outer .tox .tox-tbtn svg {
  fill: var(--gold-light);
}

#outer .tox .tox-tbtn:hover,
#outer .tox .tox-tbtn--enabled {
  background: rgba(223, 58, 84, 0.3);
}

#outer .notice,
#outer .caution,
#outer div.error,
#outer p.error,
#outer .comment_notice,
#outer .kudos_notice,
#outer .comment_error,
#outer .kudos_error,
#outer .alert.flash {
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.12);
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  clear: right;
  margin: 12px 0;
  padding: 11px 20px;
  border: 1px solid transparent;
  border-radius: 0;
  background: var(--oct), var(--rim);
  box-shadow: none;
  color: var(--ivory);
  font-size: 15px;
  font-weight: 400;
  line-height: 1.5;
  text-align: center;
  text-shadow: none;
}

#outer .notice::before,
#outer .caution::before,
#outer div.error::before,
#outer p.error::before,
#outer .comment_notice::before,
#outer .kudos_notice::before,
#outer .comment_error::before,
#outer .kudos_error::before,
#outer .alert.flash::before,
#outer #admin-banner .userstuff::before {
  content: none;
}

#outer #main p.muted.notice {
  display: none;
}

#outer #main div.post.comment p.notice,
#outer #main div.post.comment p.caution {
  padding: 11px 20px;
}

#outer .caution,
#outer #admin-banner.alert .userstuff {
  --gt: #fbe79b;
  --gs: #e2b53c;
  --tab: #edc95a;
  --edge: rgba(226, 181, 60, 0.5);
  --wash: rgba(226, 181, 60, 0.12);
}

#outer div.error,
#outer p.error,
#outer .comment_error,
#outer .kudos_error,
#outer .alert.flash {
  --gt: #f37967;
  --gs: #c02719;
  --tab: #d33e2e;
  --edge: rgba(225, 70, 55, 0.55);
  --fill: #140f10;
}

#outer .notice p,
#outer .caution p,
#outer div.error p {
  margin: 0;
  padding: 0;
}

#outer .notice a,
#outer .caution a,
#outer div.error a,
#outer #admin-banner .userstuff a,
#modal .content a,
#tos_prompt a {
  color: var(--gold-light);
  text-decoration: underline;
  text-decoration-color: rgba(255, 204, 191, 0.45);
  text-underline-offset: 0.2em;
}

#outer #admin-banner .userstuff a:hover,
#outer #admin-banner .userstuff a:focus,
#modal .content a:hover,
#tos_prompt a:hover {
  color: var(--glint);
}

#outer .notice strong,
#outer .caution strong {
  color: var(--gold-light);
  font-weight: 600;
}

#outer div.error h4,
#outer div.error h3 {
  margin: 0 0 6px;
  padding: 0;
  border: 0;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 19px;
  font-style: italic;
  font-weight: 400;
  line-height: 1.3;
}

#outer div.error ul,
#outer .notice ul,
#outer .caution ul {
  display: inline-block;
  margin: 0;
  padding: 0;
  list-style: none;
  text-align: left;
  vertical-align: top;
}

#outer div.error ul li,
#outer .notice ul li,
#outer .caution ul li {
  position: relative;
  margin: 3px 0;
  padding: 0 0 0 16px;
  list-style: none;
}

#outer div.error ul li::before,
#outer .notice ul li::before,
#outer .caution ul li::before {
  content: '';
  position: absolute;
  top: 0.62em;
  left: 2px;
  width: 5px;
  height: 5px;
  background: var(--gs);
  transform: none;
  border-radius: 50%;
  box-shadow: 0 0 6px var(--gs);
}

#outer #main p.required.notice {
  margin: 4px 0 0;
  padding: 0;
  background: none;
  border: 0;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.22em;
  text-align: center;
  text-transform: uppercase;
}

#outer #main p.required.notice::before {
  content: none;
}

#outer #main ul.notes {
  display: block;
  margin: 0 0 10px;
  padding: 0;
  background: none;
  border: 0;
  box-shadow: none;
  color: var(--text);
  list-style: none;
}

#outer #main ul.notes li {
  position: relative;
  margin: 0 0 4px;
  padding: 0 0 0 16px;
  list-style: none;
  font-size: 14.5px;
}

#outer #main ul.notes li::before {
  content: '';
  position: absolute;
  top: 0.62em;
  left: 2px;
  width: 5px;
  height: 5px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #main ul.notes li:has(img.icon) {
  display: flex;
  align-items: flex-end;
  column-gap: 14px;
  margin: 0 0 10px;
  padding: 0;
}

#outer #main ul.notes li:has(img.icon)::before {
  content: none;
}

#outer #main ul.notes li a:has(img.icon) {
  display: block;
  padding: 3px;
  background: var(--velvet);
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.28), 0 6px 14px rgba(0, 0, 0, 0.55);
  line-height: 0;
}

#outer #main ul.notes img.icon {
  display: block;
  width: 72px;
  height: 72px;
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.12);
}

#outer #admin-banner {
  position: relative;
  box-sizing: border-box;
  width: 92%;
  max-width: 1100px;
  margin: 6px auto 14px;
  padding: 0;
  background: none;
  border: 0;
}

#outer #admin-banner .userstuff {
  --fill: var(--band);
  --wash: rgba(223, 58, 84, 0.16);
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  margin: 0;
  padding: 13px 58px;
  border: 1px solid transparent;
  background: radial-gradient(ellipse 50% 90% at 50% 0, var(--wash), transparent 100%) padding-box, var(--oct), var(--rim);
  box-shadow: none;
  color: var(--ivory);
  font-size: 15px;
  line-height: 1.55;
  text-align: center;
}

#outer #admin-banner .userstuff p {
  margin: 0;
  padding: 0;
}

#outer #admin-banner .userstuff strong {
  color: var(--gold-light);
  font-weight: 600;
}

#outer #admin-banner p.submit {
  position: absolute;
  top: 50%;
  right: 16px;
  bottom: auto;
  z-index: 1;
  margin: -13px 0 0;
  padding: 0;
}

#outer #admin-banner .action {
  box-sizing: border-box;
  display: block;
  width: 26px;
  height: 26px;
  margin: 0;
  padding: 0;
  background: var(--soft-pill);
  border: 1px solid rgba(255, 170, 160, 0.1);
  border-radius: 0;
  box-shadow: inset 0 1px 0 rgba(255, 214, 204, 0.08), 0 2px 6px rgba(0, 0, 0, 0.3);
  color: var(--gold-light);
  font-family: "Helvetica Neue", Arial, sans-serif;
  font-size: 16px;
  line-height: 22px;
  text-align: center;
  cursor: pointer;
  transition: background-color 0.2s ease, color 0.2s ease, box-shadow 0.2s ease;
}

#outer #admin-banner .action:hover,
#outer #admin-banner .action:focus {
  background: var(--soft-pill-hot);
  border-color: rgba(255, 190, 180, 0.35);
  box-shadow: 0 0 12px rgba(223, 58, 84, 0.5);
  color: #ffffff;
}

#outer #admin-banner .thermometer-content {
  width: 70%;
  max-width: 520px;
  height: auto;
  margin: 12px auto 4px;
  padding: 0 0 20px;
}

#outer #admin-banner .thermometer .track {
  height: 12px;
  background: var(--well);
  border: 1px solid rgba(255, 170, 160, 0.14);
  border-radius: 0;
  box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.85);
}

#outer #admin-banner .thermometer .progress {
  background: linear-gradient(180deg, #ff8a9a 0%, #f43f61 30%, #b0313e 55%, #df3a54 100%) !important;
  box-shadow: 0 0 12px rgba(223, 58, 84, 0.7), inset 0 0 0 1px rgba(255, 198, 213, 0.3);
}

#outer #admin-banner .thermometer .amount {
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.14em;
  line-height: 12px;
  white-space: nowrap;
}

#outer #admin-banner .thermometer .goal .amount {
  padding-left: 10px;
}

#outer #admin-banner .thermometer .progress .amount {
  top: 17px;
}

#modal {
  width: 92%;
  max-width: 760px;
  padding-bottom: 50px;
  filter: drop-shadow(0 24px 40px rgba(0, 0, 0, 0.8));
}

#modal .content {
  padding: 30px 7% 24px;
  color: var(--text);
  font-size: 15px;
  line-height: 1.6;
}

#modal.tall .content {
  top: 8px;
  right: 6px;
  bottom: 50px;
}

#modal .content > :is(h1,
h2,
.heading):first-child {
  position: relative;
  margin: 0 0 22px;
  padding: 0 0 20px;
  border: 0;
  background: var(--foil);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 30px;
  font-style: italic;
  font-weight: 400;
  line-height: 1.15;
  text-align: center;
  text-wrap: balance;
}

#modal .content > :is(h1,
h2,
.heading):first-child::after,
#tos_prompt h2.heading::after {
  content: '';
  position: absolute;
  bottom: -3px;
  left: 50%;
  width: 160px;
  height: 12px;
  margin-left: -80px;
  background-size: 5px 5px, 40px 12px, 100% 1px;
  background-image: var(--spark-core), var(--spark-halo), var(--rule);
  background-position: 50% 50%, 50% 50%, 0 50%;
  background-repeat: no-repeat;
}

#modal .content h3 {
  display: flex;
  align-items: center;
  column-gap: 12px;
  margin: 26px 0 10px;
  padding: 0;
  border: 0;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.28em;
  text-transform: uppercase;
}

#modal .content h3::after {
  content: '';
  flex: 1 1 auto;
  height: 1px;
  background: linear-gradient(90deg, rgba(255, 176, 164, 0.5), rgba(255, 176, 164, 0));
}

#modal .content h4,
#modal .content h5 {
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-style: italic;
  font-weight: 400;
}

#modal .content p {
  margin: 0 0 0.9em;
}

#modal .content ul,
#modal .content ol {
  margin: 0 0 1em;
  padding: 0 0 0 4px;
}

#modal .content ul > li {
  position: relative;
  margin: 0 0 0.45em;
  padding: 0 0 0 18px;
  list-style: none;
}

#modal .content ul > li::before {
  content: '';
  position: absolute;
  top: 0.66em;
  left: 3px;
  width: 5px;
  height: 5px;
  background: var(--ember);
  transform: scale(1.6);
}

#modal .content ol > li {
  margin: 0 0 0.45em 1.4em;
}

#modal .content dt {
  margin: 14px 0 4px;
  color: var(--gold-light);
}

#modal .content dd {
  margin: 0 0 8px 12px;
}

#modal .content code,
#modal .content kbd,
#modal .content pre {
  color: #efabb9;
  font-family: Menlo, Monaco, Consolas, "Courier New", monospace;
  font-size: 13px;
}

#modal .footer {
  height: 50px;
  padding: 0 18px;
  line-height: 50px;
}

#modal .footer .title {
  display: inline-block;
  max-width: 60%;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  vertical-align: top;
}

#modal .footer .action.modal-closer {
  right: 16px;
  bottom: 11px;
  margin: 0;
}

#modal :focus-visible,
#tos_prompt :focus-visible {
  outline: 2px solid var(--facet);
  outline-offset: 2px;
}

#tos_prompt {
  box-sizing: border-box;
  padding: 0 16px 48px;
  background-color: var(--velvet);
  background-image: radial-gradient(ellipse 900px 520px at 50% -140px, rgba(223, 58, 84, 0.32), rgba(163, 47, 58, 0.1) 46%, rgba(67, 13, 44, 0) 72%), linear-gradient(180deg, #550137 0, var(--velvet) 700px);
  color: var(--ivory);
  scrollbar-color: var(--gold-deep) var(--velvet);
}

#tos_prompt h2.heading {
  position: relative;
  margin: 0 auto 26px;
  padding: 64px 0 26px;
  background: none;
  border: 0;
  text-align: center;
}

#tos_prompt h2.heading::before {
  content: '';
  position: absolute;
  top: 17px;
  left: 50%;
  width: 34px;
  height: 34px;
  margin-left: -17px;
  background: radial-gradient(circle closest-side, #fff4ef 0, rgba(255, 130, 110, 0.95) 22%, rgba(223, 40, 60, 0.45) 55%, rgba(223, 40, 60, 0) 100%);
  box-shadow: none;
}

#tos_prompt h2.heading::after {
  width: 220px;
  margin-left: -110px;
}

#tos_prompt h2.heading span {
  display: inline-block;
  width: auto;
  max-width: 100%;
  padding: 0 0 0 0.3em;
  background: var(--foil);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 25px;
  font-weight: 400;
  letter-spacing: 0.3em;
  line-height: 1.3;
  text-transform: uppercase;
  text-wrap: balance;
  filter: drop-shadow(0 1px 0 rgba(0, 0, 0, 0.85));
}

#tos_prompt .agreement {
  width: 42rem;
  max-width: 100%;
  margin: 0 auto;
  padding: 30px 7% 24px;
}

#tos_prompt p {
  color: var(--text);
  font-size: 16px;
  line-height: 1.7;
}

#tos_prompt p:first-of-type {
  margin: 0 0 14px;
}

#tos_prompt p.confirmation {
  display: flex;
  align-items: flex-start;
  margin: 18px 0 0;
  padding: 16px 0 0;
  background: var(--rule-soft) 0 0 no-repeat;
  background-size: 100% 1px;
}

#tos_prompt p.confirmation input[type=checkbox] {
  margin: 4px 14px 0 0;
}

#tos_prompt p.confirmation label {
  padding: 0;
  color: var(--ivory);
  font-size: 15.5px;
  line-height: 1.6;
  cursor: pointer;
}

#tos_prompt form {
  margin: 0;
}

#tos_prompt p.submit {
  margin: 26px 0 6px;
  padding: 0;
  text-align: center;
}

#tos_prompt #accept_tos {
  box-sizing: border-box;
  display: inline-block;
  height: auto;
  max-width: 100%;
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-weight: 500;
  line-height: 1.4;
  text-align: center;
  text-shadow: 0 1px 0 rgba(0, 0, 0, 0.7);
  text-transform: uppercase;
  white-space: normal;
  cursor: pointer;
  border-radius: 0;
  transition: background-color 0.25s ease, box-shadow 0.25s ease, color 0.25s ease;
}

#tos_prompt #accept_tos[disabled] {
  background: transparent;
  border-color: rgba(208, 188, 197, 0.4);
  box-shadow: inset 0 0 0 3px rgba(208, 188, 197, 0.06);
  color: rgba(221, 207, 213, 0.75);
  text-shadow: none;
  cursor: not-allowed;
}

#outer #main.works-new > h2.heading,
#outer #main.works-edit > h2.heading,
#outer #main.works-search > h2.heading,
#outer #main.preferences-index > h2.heading,
#outer #main.pseuds-update > h2.heading,
#outer #main.pseuds-edit > h2.heading {
  clear: none;
  margin: 18px auto 10px;
  background: var(--foil);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 34px;
  font-style: italic;
  letter-spacing: 0;
  line-height: 1.15;
  text-transform: none;
  text-wrap: balance;
}

#outer #main.preferences-index > ul.navigation.actions,
#outer #main.pseuds-update > ul.navigation.actions,
#outer #main.pseuds-edit > ul.navigation.actions {
  clear: none;
}

#outer #main #work-form {
  max-width: 980px;
  margin: 0 auto;
}

#outer #main #work-form dd.warning ul > li {
  flex: 1 1 15em;
}

#outer #main #work-form dd.category ul > li {
  flex-basis: 8em;
}

#outer #main #work-form fieldset.work.text textarea {
  min-height: 24em;
  font-size: 16px;
  line-height: 1.7;
}

#outer #main #work-form > fieldset:last-of-type > p.notice {
  max-width: 44em;
  margin: 0 auto 8px;
}

#outer #main form.verbose.search,
#outer #main.preferences-index form.edit_preference {
  display: flex;
  flex-wrap: wrap;
  align-items: stretch;
  justify-content: space-between;
  column-gap: 20px;
  float: none;
  width: auto;
}

#outer #main form.verbose.search > fieldset {
  flex: 1 1 34em;
}

#outer #main form.edit_preference > fieldset {
  flex: 1 1 26em;
}

#outer #main form.edit_preference > fieldset:last-of-type {
  flex-basis: 100%;
  margin-top: 18px;
  padding: 0;
  background: none;
}

#outer #main form.edit_preference > fieldset:last-of-type::before {
  content: none;
}

#outer #main form.verbose.search > fieldset:last-of-type {
  display: flex;
  flex-direction: column;
}

#outer #main form.verbose.search > fieldset:last-of-type > p.submit {
  margin-top: auto;
}

#outer #main form#new_work_search > fieldset:first-of-type > p.submit {
  float: right;
  margin: -12px 0 6px 12px;
}

#outer #main form#new_work_search > fieldset:first-of-type > p.submit input[type=submit] {
  min-width: 0;
  margin: 0;
  padding: 8px 16px 7px;
  font-size: 10.5px;
}

#outer #main form.edit_preference > fieldset > ul {
  margin: 0;
  padding: 0;
  list-style: none;
}

#outer #main form.edit_preference > fieldset > ul > li {
  margin: 0 0 9px;
}

#outer #main form.edit_preference dd:has(> span.actions) {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 10px;
}

#outer #main form.edit_preference dd > span.actions {
  flex: 0 0 auto;
  float: none;
  margin: 0;
  padding: 0;
}

#outer #main form.edit_preference dd:has(> span.actions) > select {
  order: -1;
  flex: 1 1 11em;
  min-width: 0;
  margin: 3px 0;
}

#outer #main.series-show dl.series.meta,
#outer #main.series-show dl.series.meta::before,
#outer #main.profile-show dl.meta,
#outer #main.profile-show dl.meta::before,
#outer #main.profile-show .bio.module > blockquote.userstuff,
#outer #main.works-navigate ol.chapter.index,
#outer #main.works-navigate ol.chapter.index::before,
#outer #main.subscriptions-index dl.subscription.index,
#outer #main.subscriptions-index dl.subscription.index::before,
#outer #main.people-search form.search > fieldset,
#outer #main.people-search form.search > fieldset::before,
#outer #main.tags-show div.child.listbox,
#outer #main.tags-show div.child.listbox::before,
#outer #main.readings-index li.reading div.user.module,
#outer #header.collection h2.collections,
#outer #header.collection h2.collections::before,
#outer #main table:not(.userstuff table) {
  --oct: linear-gradient(var(--fill), var(--fill)) padding-box;
  --rim: linear-gradient(var(--edge), var(--edge)) border-box;
  --fill: var(--band);
  --edge: rgba(255, 170, 160, 0.16);
}

#outer #main.series-show dl.series.meta,
#outer #main.profile-show dl.meta,
#outer #main.works-navigate ol.chapter.index,
#outer #main.subscriptions-index dl.subscription.index,
#outer #main.people-search form.search > fieldset,
#outer #main.tags-show div.child.listbox,
#outer #header.collection h2.collections {
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  border: 1px solid transparent;
  border-radius: 0;
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
  overflow: visible;
  background: var(--glow-top), var(--oct), var(--rim);
  --fill: var(--velvet-2);
}

#outer #main.series-show dl.series.meta::before,
#outer #main.profile-show dl.meta::before,
#outer #main.works-navigate ol.chapter.index::before,
#outer #main.subscriptions-index dl.subscription.index::before,
#outer #main.people-search form.search > fieldset::before,
#outer #main.tags-show div.child.listbox::before,
#outer #header.collection h2.collections::before {
  content: none;
}

#outer #main li.bookmark div.recent li.user.short.blurb,
#outer #main.readings-index li.reading div.user.module {
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  border: 1px solid transparent;
  border-radius: 0;
  box-shadow: none;
  --fill: #630040;
  --edge: rgba(255, 170, 160, 0.08);
  background: var(--oct), var(--rim);
}

#outer #main.series-show > h2.heading,
#outer #main.people-search > h2.heading,
#outer #main.collections-index > h2.heading,
#outer #main.subscriptions-index > h2.heading,
#outer #main.readings-index > h2.heading,
#outer #main.skins-index > h2.heading {
  clear: none;
  padding: 0 0 28px;
  background: var(--foil);
  background-size: 100% 1.14em;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 34px;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.14;
  text-transform: none;
  text-wrap: balance;
}

#outer #main.skins-index > h2.heading:empty {
  display: none;
}

#outer #main.collections-index > h3.heading:not(.landmark),
#outer #main.people-search > p {
  margin: -2px 0 12px;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10.5px;
  font-weight: 500;
  letter-spacing: 0.3em;
  line-height: 1.6;
  text-align: center;
  text-transform: uppercase;
}

#outer #main.people-search > p strong {
  font-weight: 500;
}

#outer #main.skins-index > ul.actions,
#outer #main.collections-show .listbox > ul.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  column-gap: 8px;
  float: none;
  clear: none;
  margin: 6px 0 10px;
  padding: 0;
}

#outer #main.skins-index > ul.navigation.actions,
#outer #main.subscriptions-index > ul.navigation.actions,
#outer #main.readings-index > ul.navigation.actions {
  clear: none;
}

#outer #main.skins-index > ul.actions li,
#outer #main.collections-show .listbox > ul.actions li {
  margin: 0;
  padding: 0;
}

#outer #main .status span.rec,
#outer #main .status span.public,
#outer #main .status span.private,
#outer #main .status span.hidden {
  background: none;
}

#outer #main li.bookmark .status span.public,
#outer #main li.user.short .status span.public {
  display: none;
}

#outer #main li.bookmark .status span.private,
#outer #main li.bookmark .status span.hidden {
  display: inline-block;
  position: static;
  width: auto;
  height: auto;
  box-shadow: none;
  transform: none;
}

#outer #main li.bookmark p.status span.hidden,
#outer #main li.user.short p.status span.hidden {
  display: inline-block !important;
}

#outer #main li.bookmark.blurb:has(> div.recent) {
  flex-basis: 100%;
}

#outer #main li.bookmark div.recent {
  position: relative;
  clear: none;
  margin: 16px 0 0;
  padding: 18px 0 0;
  background: var(--rule-soft) 0 0 no-repeat;
  background-size: 100% 1px;
}

#outer #main li.bookmark div.recent::before {
  content: '';
  position: absolute;
  top: -3px;
  left: 50%;
  width: 6px;
  height: 6px;
  margin-left: -3px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #main li.bookmark div.recent ul.bookmark.index {
  display: flex;
  flex-wrap: wrap;
  column-gap: 12px;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
}

#outer #main li.bookmark div.recent li.user.short.blurb {
  display: block;
  flex: 1 1 15em;
  min-width: 0;
  margin: 0 0 12px;
  padding: 11px 14px 10px;
  filter: none;
  color: var(--text);
}

#outer #main li.bookmark div.recent li.user.short.blurb::before,
#outer #main li.bookmark div.recent li.user.short.blurb::after {
  content: none;
}

#outer #main li.bookmark div.recent li.own.user.short.blurb {
  --edge: rgba(255, 170, 160, 0.12);
}

#outer #main li.bookmark div.recent li.user.short.blurb:hover {
  filter: none;
  --edge: rgba(255, 170, 160, 0.16);
}

#outer #main li.bookmark div.recent li.user.short div.header.module {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  column-gap: 8px;
  min-height: 0;
  margin: 0 0 6px;
  padding: 0 0 7px;
  background: var(--rule-soft) 0 100% no-repeat;
  background-size: 100% 1px;
}

#outer #main li.bookmark div.recent li.user.short div.header.module::before,
#outer #main li.bookmark div.recent li.user.short div.header.module::after {
  content: none;
}

#outer #main li.bookmark div.recent li.user.short h5.byline {
  order: 3;
  flex: 1 1 100%;
  min-width: 0;
  margin: 0;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.18em;
  line-height: 1.6;
  text-transform: uppercase;
}

#outer #main li.bookmark div.recent li.user.short h5.byline a {
  color: var(--gold-light);
  font-size: 10.5px;
}

#outer #main li.bookmark div.recent li.user.short h5.byline a:hover {
  color: var(--glint);
}

#outer #main li.bookmark div.recent li.user.short .header p.datetime {
  order: 2;
  position: static;
  margin: 0 0 0 auto;
  color: var(--muted);
  font-size: 9px;
  letter-spacing: 0.18em;
  white-space: nowrap;
}

#outer #main li.bookmark div.recent li.user.short p.status {
  order: 1;
  position: static;
  display: block;
  width: auto;
  margin: 0;
  line-height: 1;
}

#outer #main li.bookmark div.recent li.user.short .status span.rec,
#outer #main li.bookmark div.recent li.user.short .status span.private,
#outer #main li.bookmark div.recent li.user.short .status span.hidden,
#outer #main ol.bookmark > li.user.short .status span.rec,
#outer #main ol.bookmark > li.user.short .status span.private,
#outer #main ol.bookmark > li.user.short .status span.hidden {
  display: inline-flex;
  align-items: center;
  width: auto;
  height: auto;
  background: none;
  box-shadow: none;
  transform: none;
}

#outer #main li.bookmark div.recent li.user.short .status span.rec::before,
#outer #main ol.bookmark > li.user.short .status span.rec::before {
  content: '';
  display: block;
  width: 5px;
  height: 5px;
  margin: 0 1px 0 2px;
  background: var(--ember-hot);
  transform: scale(1.6);
}

#outer #main li.bookmark div.recent li.user.short .status span.rec .text,
#outer #main li.bookmark div.recent li.user.short .status span.private .text,
#outer #main li.bookmark div.recent li.user.short .status span.hidden .text,
#outer #main ol.bookmark > li.user.short .status span.rec .text,
#outer #main ol.bookmark > li.user.short .status span.private .text,
#outer #main ol.bookmark > li.user.short .status span.hidden .text {
  position: static;
  display: inline;
  width: auto;
  height: auto;
  margin: 0 0 0 7px;
  padding: 0;
  overflow: visible;
  clip: auto;
  border: 0;
  background: none;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9px;
  font-weight: 600;
  letter-spacing: 0.2em;
  line-height: 1.4;
  text-transform: uppercase;
}

#outer #main li.bookmark div.recent li.user.short .status span.private .text,
#outer #main li.bookmark div.recent li.user.short .status span.hidden .text,
#outer #main ol.bookmark > li.user.short .status span.private .text,
#outer #main ol.bookmark > li.user.short .status span.hidden .text {
  margin: 0;
  color: var(--mauve);
  font-weight: 500;
}

#outer #main ol.bookmark > li.user.short.blurb {
  flex: 1 1 34%;
  min-width: 300px;
}

#outer #main ol.bookmark:has(> li.user.short.blurb)::after {
  content: '';
  display: block;
  flex: 1 1 34%;
  min-width: 300px;
  height: 0;
  margin: 0;
  padding: 0;
  visibility: hidden;
}

#outer #main ol.bookmark > li.user.short.blurb div.header.module {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 14px;
  min-height: 0;
  margin: 0 0 12px;
  padding: 0 0 16px;
}

#outer #main ol.bookmark > li.user.short.blurb h5.byline {
  order: 1;
  flex: 0 1 auto;
  min-width: 0;
  margin: 0;
  padding: 0;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.2em;
  line-height: 1.6;
  text-transform: uppercase;
}

#outer #main ol.bookmark > li.user.short.blurb h5.byline a {
  margin-left: 4px;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 22px;
  font-style: italic;
  letter-spacing: 0;
  line-height: 1.2;
  text-transform: none;
  transition: color 0.2s ease;
}

#outer #main ol.bookmark > li.user.short.blurb h5.byline a:hover,
#outer #main ol.bookmark > li.user.short.blurb h5.byline a:focus {
  color: var(--glint);
}

#outer #main ol.bookmark > li.user.short.blurb p.status {
  order: 2;
  position: static;
  display: block;
  width: auto;
  margin: 0;
  line-height: 1;
}

#outer #main ol.bookmark > li.user.short.blurb p.status a {
  display: inline;
  width: auto;
  height: auto;
  border: 0;
}

#outer #main li.bookmark div.recent li.user.short h6.meta.heading,
#outer #main ol.bookmark > li.user.short h6.meta.heading,
#outer #main .bookmark div.user h6.meta.heading {
  display: inline;
  margin: 0 8px 0 0;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9px;
  font-weight: 500;
  letter-spacing: 0.2em;
  line-height: 1.8;
  text-transform: uppercase;
}

#outer #main .bookmark ul.meta + h6.meta.heading::before {
  content: '\A';
  white-space: pre;
}

#outer #main li.bookmark div.recent li.user.short ul.meta,
#outer #main ol.bookmark > li.user.short ul.meta,
#outer #main .bookmark div.user ul.meta {
  display: inline;
  margin: 0;
  padding: 0;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13.5px;
  line-height: 1.8;
}

#outer #main li.bookmark div.recent li.user.short ul.meta li,
#outer #main ol.bookmark > li.user.short ul.meta li,
#outer #main .bookmark div.user ul.meta li {
  display: inline;
  margin: 0;
  padding: 0;
}

#outer #main li.bookmark div.recent li.user.short ul.meta li::after,
#outer #main ol.bookmark > li.user.short ul.meta li::after,
#outer #main .bookmark div.user ul.meta li::after {
  content: '\2022\200B';
  display: inline;
  margin: 0 5px 0 8px;
  color: #ffb2a4;
  font-size: 9px;
  vertical-align: 2px;
  text-shadow: 0 0 4px rgba(255, 90, 80, 0.95), 0 0 9px rgba(223, 40, 60, 0.6);
}

#outer #main li.bookmark div.recent li.user.short ul.meta li:last-child::after,
#outer #main ol.bookmark > li.user.short ul.meta li:last-child::after,
#outer #main .bookmark div.user ul.meta li:last-child::after {
  content: none;
}

#outer #main li.bookmark div.recent li.user.short ul.meta a,
#outer #main ol.bookmark > li.user.short ul.meta a,
#outer #main .bookmark div.user ul.meta a {
  color: var(--gold-light);
  border: 0;
}

#outer #main li.bookmark div.recent li.user.short ul.meta a:hover,
#outer #main ol.bookmark > li.user.short ul.meta a:hover,
#outer #main .bookmark div.user ul.meta a:hover {
  color: var(--glint);
}

#outer #main li.bookmark div.recent li.user.short blockquote.userstuff,
#outer #main ol.bookmark > li.user.short blockquote.userstuff {
  margin: 7px 0 4px;
  padding: 0 0 0 13px;
  border: 0;
  background: linear-gradient(180deg, rgba(255, 170, 160, 0.55), rgba(255, 150, 140, 0.06)) 0 4px no-repeat;
  background-size: 1px 90%;
  color: #f0d3cc;
  font-size: 14.5px;
  font-style: italic;
  line-height: 1.55;
}

#outer #main li.bookmark div.recent li.user.short blockquote.userstuff p,
#outer #main ol.bookmark > li.user.short blockquote.userstuff p {
  margin: 0 0 0.5em;
}

#outer #main li.bookmark div.recent li.user.short blockquote.userstuff p:last-child,
#outer #main ol.bookmark > li.user.short blockquote.userstuff p:last-child {
  margin: 0;
}

#outer #main li.bookmark div.recent li.user.short > ul.actions,
#outer #main ol.bookmark > li.user.short > ul.actions {
  justify-content: flex-end;
  column-gap: 5px;
  margin: 0;
  padding: 6px 0 0;
}

#outer #main li.bookmark div.recent li.user.short > ul.actions a,
#outer #main ol.bookmark > li.user.short > ul.actions a,
#outer #main.readings-index li.reading div.user.module input[type=submit] {
  padding: 6px 10px 5px;
  font-size: 9.5px;
  letter-spacing: 0.16em;
}

#outer #main li.bookmark.blurb > ul.actions:last-child {
  margin: 2px 0 0;
}

#outer #main li.blurb > p.notice {
  position: relative;
  margin: 10px 0 0;
  padding: 0 0 0 20px;
  text-align: left;
  border: 0;
  background: none;
  color: var(--mauve);
  font-size: 13.5px;
  font-style: italic;
  line-height: 1.5;
}

#outer #main li.blurb > p.notice::before {
  content: '';
  position: absolute;
  top: 7px;
  left: 3px;
  width: 5px;
  height: 5px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #main.series-show dl.series.meta {
  display: grid;
  grid-template-columns: auto 1fr;
  column-gap: 4%;
  float: none;
  clear: both;
  max-width: 860px;
  margin: 22px auto 30px;
  padding: 34px 5% 24px 3%;
}

#outer #main.series-show dl.series.meta::before {
  top: 6px;
  left: 6px;
  right: 6px;
  bottom: 6px;
}

#outer #main.series-show dl.series.meta::after {
  content: none;
}

#outer #main.series-show dl.series.meta > dt,
#outer #main.series-show dl.series.meta > dd,
#outer #main.profile-show dl.meta > dt,
#outer #main.profile-show dl.meta > dd {
  float: none;
  width: auto;
  min-width: 0;
  max-width: 100%;
  margin: 0;
  padding: 7px 0;
  border: 0;
  overflow-wrap: break-word;
}

#outer #main.series-show dl.series.meta > dt,
#outer #main.profile-show dl.meta > dt {
  padding-top: 10px;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.16em;
  line-height: 1.5;
  text-align: right;
  text-transform: uppercase;
  white-space: nowrap;
}

#outer #main.series-show dl.series.meta > dd,
#outer #main.profile-show dl.meta > dd {
  color: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14.5px;
  line-height: 1.55;
  font-variant-numeric: lining-nums;
  background: var(--rule-soft) 0 100% no-repeat;
  background-size: 100% 1px;
}

#outer #main.series-show dl.series.meta > dd:last-of-type,
#outer #main.profile-show dl.meta > dd:last-of-type {
  background: none;
}

#outer #main.series-show dl.series.meta dd a,
#outer #main.profile-show dl.meta dd a {
  color: var(--gold-light);
}

#outer #main.series-show dl.series.meta dd a:hover,
#outer #main.profile-show dl.meta dd a:hover {
  color: var(--glint);
}

#outer #main.series-show dl.series.meta dd blockquote.userstuff {
  margin: 0;
  padding: 0;
  border: 0;
  color: #e3c5bd;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 15.5px;
  line-height: 1.65;
}

#outer #main.series-show dl.series.meta dd blockquote.userstuff p {
  margin: 0 0 0.6em;
}

#outer #main.series-show dl.series.meta dd blockquote.userstuff p:last-child {
  margin: 0;
}

#outer #main.series-show dl.series.meta dl.stats {
  display: block;
  margin: 0;
  padding: 0;
  background: none;
  text-align: left;
  white-space: normal;
}

#outer #main.series-show dl.series.meta dl.stats dt {
  font-size: 8.5px;
}

#outer #main.series-show dl.series.meta dl.stats dt::before {
  content: none;
}

#outer #main.series-show dl.series.meta dl.stats dd {
  margin-left: 5px;
  font-size: 14px;
}

#outer #main.series-show dl.series.meta dl.stats dd::after {
  letter-spacing: 1.3em;
}

#outer #main.works-navigate > h2.heading {
  padding-bottom: 30px;
}

#outer #main.works-navigate > h2.heading > a:first-of-type {
  display: block;
  margin: 8px 0 4px;
  background: var(--foil);
  background-size: 100% 1.14em;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 36px;
  font-style: italic;
  letter-spacing: 0;
  line-height: 1.14;
  text-transform: none;
  text-wrap: balance;
}

#outer #main.works-navigate > h2.heading > a:first-of-type:hover {
  -webkit-text-fill-color: var(--glint);
}

#outer #main.works-navigate > h2.heading > a[rel=author] {
  color: var(--gold-light);
}

#outer #main.works-navigate ol.chapter.index {
  float: none;
  width: auto;
  max-width: 720px;
  margin: 12px auto 34px;
  padding: 24px 6% 22px;
  list-style: none;
}

#outer #main.works-navigate ol.chapter.index li {
  display: flex;
  align-items: baseline;
  column-gap: 12px;
  margin: 0;
  padding: 8px 0 7px;
}

#outer #main.works-navigate ol.chapter.index li::after {
  content: '';
  order: 2;
  flex: 1 1 20px;
  min-width: 20px;
  height: 3px;
  background: radial-gradient(circle at 1.5px 1.5px, rgba(224, 148, 136, 0.7) 0, rgba(224, 148, 136, 0.7) 0.8px, rgba(224, 148, 136, 0) 1.3px) 0 0 repeat-x;
  background-size: 6px 3px;
}

#outer #main.works-navigate ol.chapter.index li > a {
  order: 1;
  flex: 0 1 auto;
  min-width: 0;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 19px;
  font-style: italic;
  line-height: 1.3;
  transition: color 0.2s ease;
}

#outer #main.works-navigate ol.chapter.index li > a::before {
  content: '';
  display: inline-block;
  width: 5px;
  height: 5px;
  margin: 0 14px 0 2px;
  vertical-align: 4px;
  background: var(--ember);
  transform: scale(1.6);
  transition: background 0.2s ease;
}

#outer #main.works-navigate ol.chapter.index li > a:visited {
  color: #e6c9c2;
}

#outer #main.works-navigate ol.chapter.index li > a:hover,
#outer #main.works-navigate ol.chapter.index li > a:focus {
  color: var(--glint);
}

#outer #main.works-navigate ol.chapter.index li > a:hover::before {
  background: var(--ember-hot);
}

#outer #main.works-navigate ol.chapter.index li > .datetime {
  order: 3;
  flex: 0 0 auto;
  color: var(--muted);
  font-size: 10px;
  letter-spacing: 0.14em;
  white-space: nowrap;
}

#outer #main.profile-show .user.profile > h3.heading {
  position: relative;
  margin: 26px 0 10px;
  padding: 0 0 22px;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 26px;
  font-style: italic;
  font-weight: 400;
  line-height: 1.2;
  text-align: center;
  text-wrap: balance;
}

#outer #main.profile-show .user.profile > h3.heading::after {
  content: '';
  position: absolute;
  bottom: 2px;
  left: 50%;
  width: 150px;
  height: 11px;
  margin-left: -75px;
  background-size: 4px 4px, 34px 10px, 150px 1px;
  background-image: var(--spark-core), var(--spark-halo), var(--rule);
  background-position: 73px 3.5px, 58px 0.5px, 0px 5px;
  background-repeat: no-repeat;
}

#outer #main.profile-show div.wrapper {
  margin: 0;
  padding: 0;
}

#outer #main.profile-show dl.meta {
  display: grid;
  grid-template-columns: auto 1fr;
  column-gap: 5%;
  float: none;
  clear: none;
  max-width: 640px;
  margin: 16px auto 28px;
  padding: 24px 6% 18px 4%;
}

#outer #main.profile-show .bio.module {
  float: none;
  max-width: 820px;
  margin: 0 auto 10px;
  padding: 0;
}

#outer #main.profile-show .bio.module > h3.heading {
  display: flex;
  align-items: center;
  column-gap: 14px;
  margin: 8px 0 12px;
  padding: 0;
  border: 0;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.34em;
  text-transform: uppercase;
}

#outer #main.profile-show .bio.module > h3.heading::before,
#outer #main.profile-show .bio.module > h3.heading::after {
  content: '';
  flex: 1 1 auto;
  height: 1px;
  background: linear-gradient(90deg, rgba(255, 176, 164, 0), rgba(255, 176, 164, 0.6));
}

#outer #main.profile-show .bio.module > h3.heading::after {
  background: linear-gradient(90deg, rgba(255, 176, 164, 0.6), rgba(255, 176, 164, 0));
}

#outer #main.profile-show .bio.module > blockquote.userstuff {
  position: relative;
  box-sizing: border-box;
  margin: 0;
  padding: 30px 7% 26px;
  border: 1px solid transparent;
  --fill: #540536;
  --edge: rgba(255, 170, 160, 0.12);
  background: radial-gradient(ellipse 300px 150px at 50% 0, rgba(223, 58, 84, 0.13), rgba(223, 58, 84, 0) 100%), var(--oct), var(--rim);
  color: var(--text);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 16.5px;
  line-height: 1.75;
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
}

#outer #main.profile-show .bio.module > blockquote.userstuff p {
  margin: 0 0 0.9em;
}

#outer #main.profile-show .bio.module > blockquote.userstuff p:last-child {
  margin: 0;
}

#outer #main li.picture.blurb div.header.module > div.icon,
#outer #main li.pseud.blurb div.header.module > div.icon,
#outer #main li.blurb div.mystery.header > div.icon {
  position: absolute;
  top: 0;
  left: 0;
  float: none;
  box-sizing: border-box;
  width: 56px;
  height: 56px;
  margin: 0;
  padding: 3px;
  border: 0;
  background: var(--velvet);
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.28), 0 6px 14px rgba(0, 0, 0, 0.55);
}

#outer #main li.picture.blurb div.header.module > div.icon a,
#outer #main li.picture.blurb div.header.module > div.icon img,
#outer #main li.pseud.blurb div.header.module > div.icon a,
#outer #main li.pseud.blurb div.header.module > div.icon img {
  position: static;
  display: block;
  width: 50px;
  height: 50px;
  margin: 0;
  border: 0;
}

#outer #main li.picture.blurb div.header.module > div.icon img,
#outer #main li.pseud.blurb div.header.module > div.icon img {
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.12);
}

#outer #main li.picture.blurb div.header.module > div.icon:empty,
#outer #main li.blurb div.mystery.header > div.icon:empty {
  background: radial-gradient(circle closest-side, rgba(255, 214, 200, 0.9) 0, rgba(255, 110, 90, 0.55) 16%, rgba(223, 40, 60, 0.16) 50%, rgba(223, 40, 60, 0) 100%) content-box, linear-gradient(180deg, #5f003e, #4c0c32) content-box, var(--velvet) border-box;
  background-repeat: no-repeat;
}

#outer #header #greeting img.icon[src*="icon_user"],
#outer #main .comment div.icon img.icon[src*="icon_user"],
#outer #main div.primary.header.module > p.icon img[src*="icon_user"],
#outer #main ul.notes img.icon[src*="icon_user"],
#outer #main li.picture.blurb div.header.module > div.icon img[src*="icon_user"],
#outer #main li.pseud.blurb div.header.module > div.icon img[src*="icon_user"] {
  box-sizing: border-box;
  background: radial-gradient(circle closest-side, rgba(255, 214, 200, 0.9) 0, rgba(255, 110, 90, 0.55) 16%, rgba(223, 40, 60, 0.16) 50%, rgba(223, 40, 60, 0) 100%), linear-gradient(180deg, #5f003e, #4c0c32);
  background-repeat: no-repeat;
}

#outer #header #greeting img.icon[src*="icon_user"] {
  padding: 0 0 0 26px;
}

#outer #main .comment div.icon img.icon[src*="icon_user"],
#outer #main li.picture.blurb div.header.module > div.icon img[src*="icon_user"],
#outer #main li.pseud.blurb div.header.module > div.icon img[src*="icon_user"] {
  padding: 0 0 0 50px;
}

#outer #main div.primary.header.module > p.icon img[src*="icon_user"] {
  padding: 0 0 0 88px;
}

#outer #main ul.notes img.icon[src*="icon_user"] {
  padding: 0 0 0 72px;
}

#outer #main li.picture.blurb div.header.module,
#outer #main li.pseud.blurb div.header.module {
  border-bottom: 0;
}

#outer #main li.blurb div.mystery.header h4.heading {
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 21px;
  font-style: italic;
  letter-spacing: 0;
  text-transform: none;
}

#outer #main li.picture.blurb h4.heading > span.name {
  color: var(--muted);
  letter-spacing: 0.1em;
  text-transform: none;
}

#outer #main.skins-index > p.notes {
  float: none;
  clear: none;
  max-width: 44em;
  margin: 12px auto 4px;
  padding: 0;
  color: var(--mauve);
  font-size: 14.5px;
  font-style: italic;
  line-height: 1.6;
  text-align: center;
}

#outer #main.skins-index > ul.actions {
  margin: 14px 0 6px;
}

#outer #main li.skins.blurb div.header.module p {
  margin-left: 0;
}

#outer #main li.skins.blurb p.status {
  position: relative;
  margin: 5px 0 0;
  padding: 0 0 0 16px;
  border: 0;
  background: none;
  color: #ffc5b8;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13px;
  font-style: italic;
  line-height: 1.45;
}

#outer #main li.skins.blurb p.status::before {
  content: '';
  position: absolute;
  top: 6px;
  left: 2px;
  width: 5px;
  height: 5px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #main li.skins.blurb p.status.declined {
  color: #f2ab9f;
}

#outer #main li.skins.blurb blockquote.summary:not(:has(p)) {
  color: var(--muted);
  font-style: italic;
}

#outer #main li.skins.blurb:has(input[value="Stop Using"]) {
  --edge: rgba(255, 200, 190, 0.4);
  filter: drop-shadow(0 0 14px rgba(223, 58, 84, 0.3));
}

#outer #main li.skins.blurb:has(input[value="Stop Using"])::after {
  opacity: 1;
  transform: translateY(0);
}

#outer #main li.skins.blurb > ul.actions li,
#outer #main li.collection.blurb > ul.actions li,
#outer #main li.bookmark.blurb > ul.actions li,
#outer #main li.blurb > ul.actions form {
  margin: 0;
  padding: 0;
}

#outer #main.people-search form.search {
  float: none;
  clear: both;
  max-width: 820px;
  margin: 14px auto 24px;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}

#outer #main.people-search form.search > fieldset {
  margin: 0;
  padding: 24px 5% 18px;
}

#outer #main.people-search form.search dl {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 18px;
  float: none;
  margin: 0;
  padding: 0;
}

#outer #main.people-search form.search dt,
#outer #main.people-search form.search dd {
  float: none;
  clear: none;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 7px 0;
  border: 0;
  background: none;
}

#outer #main.people-search form.search dt {
  flex: 1 1 150px;
  padding-bottom: 2px;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.2em;
  line-height: 1.5;
  text-transform: uppercase;
}

#outer #main.people-search form.search dd {
  flex: 1 1 62%;
}

#outer #main.people-search form.search dt label {
  color: var(--gold);
}

#outer #main.people-search form.search dd input[type=text] {
  width: 100%;
}

#outer #main.people-search form.search p.submit {
  float: none;
  margin: 10px 0 0;
  padding: 0;
  text-align: right;
}

#outer #main li.pseud.blurb h5.heading {
  margin: 4px 0 0;
  color: var(--muted);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13px;
  font-style: normal;
  font-weight: 400;
  line-height: 1.5;
}

#outer #main li.pseud.blurb h5.heading a {
  color: var(--gold-light);
}

#outer #main li.pseud.blurb h5.heading a:hover {
  color: var(--glint);
}

#outer #main li.pseud.blurb > blockquote.userstuff {
  margin: 10px 0 0;
  padding: 0;
  border: 0;
  color: #e3c5bd;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14.5px;
  line-height: 1.6;
  text-align: left;
}

#outer #main li.pseud.blurb > blockquote.userstuff p {
  margin: 0 0 0.5em;
}

#outer #main li.pseud.blurb > blockquote.userstuff p:empty {
  display: none;
}

#outer #main li.collection.blurb h5.tags.heading {
  margin: 2px 0 0;
  color: var(--blush);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14px;
  font-style: italic;
  font-weight: 400;
  line-height: 1.4;
}

#outer #main li.collection.blurb h5.tags.heading a.tag {
  color: var(--blush);
  border: 0;
  background: none;
}

#outer #main li.collection.blurb h5.tags.heading a.tag:hover {
  color: var(--glint);
}

#outer #main li.collection.blurb > p.type {
  margin: 4px 0 12px;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.18em;
  line-height: 1.7;
  text-transform: uppercase;
}

#outer #main ol.pagination li.gap {
  width: 30px;
  height: 34px;
  margin: 4px 0;
  overflow: hidden;
  background: radial-gradient(circle at 7px 17px, rgba(255, 205, 192, 0.95) 0, rgba(255, 130, 115, 0.45) 1.3px, rgba(255, 130, 115, 0) 3px), radial-gradient(circle at 15px 17px, rgba(255, 205, 192, 0.95) 0, rgba(255, 130, 115, 0.45) 1.3px, rgba(255, 130, 115, 0) 3px), radial-gradient(circle at 23px 17px, rgba(255, 205, 192, 0.95) 0, rgba(255, 130, 115, 0.45) 1.3px, rgba(255, 130, 115, 0) 3px);
  color: transparent;
  font-size: 0;
}

#outer #header.collection h2.collections {
  order: 4;
  align-self: center;
  clear: none;
  max-width: 92%;
  margin: 16px auto 0;
  padding: 13px 40px 12px;
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 24px;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0.01em;
  line-height: 1.25;
  text-align: center;
  text-shadow: 0 1px 0 rgba(0, 0, 0, 0.85), 0 0 16px rgba(255, 204, 191, 0.28);
  text-wrap: balance;
}

#outer #main.collections-show div.primary.header.module {
  padding: 22px 26px 18px;
}

#outer #main.collections-show div.primary.header.module > div.icon {
  position: static;
  order: 1;
  flex: 0 0 auto;
  box-sizing: border-box;
  width: 96px;
  height: 96px;
  margin: 0;
  padding: 4px;
  background: var(--velvet);
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.28), 0 6px 14px rgba(0, 0, 0, 0.55);
}

#outer #main.collections-show div.primary.header.module > div.icon img {
  position: static;
  display: block;
  width: 88px;
  height: 88px;
  border: 0;
  box-shadow: 0 0 0 1px rgba(255, 170, 160, 0.12);
}

#outer #main.collections-show div.primary.header.module > h2.heading {
  flex-basis: 12em;
  font-size: 30px;
}

#outer #main.collections-show div.primary.header.module > blockquote.userstuff,
#outer #main.collections-show div.primary.header.module > p.type {
  order: 4;
  flex: 1 1 100%;
  clear: none;
  margin: 14px 0 0;
  padding: 0;
  border: 0;
}

#outer #main.collections-show div.primary.header.module > blockquote.userstuff {
  color: #e3c5bd;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 15px;
  line-height: 1.6;
}

#outer #main.collections-show div.primary.header.module > blockquote.userstuff p {
  margin: 0 0 0.5em;
}

#outer #main.collections-show div.primary.header.module > p.type {
  order: 5;
  margin: 4px 0 0;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.18em;
  text-transform: uppercase;
}

#outer #main.collections-show div.primary.header.module > ul.navigation.actions {
  order: 6;
  flex: 1 1 100%;
  margin: 12px 0 0;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 18px;
  float: none;
  max-width: 900px;
  margin: 18px auto 30px;
  padding: 16px 4% 16px;
}

#outer #main.subscriptions-index dl.subscription.index > dt {
  flex: 1 1 55%;
  min-width: 0;
  float: none;
  width: auto;
  margin: 0;
  padding: 13px 0 12px;
  border: 0;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.18em;
  line-height: 1.7;
  text-transform: uppercase;
}

#outer #main.subscriptions-index dl.subscription.index > dt::before {
  content: '';
  position: absolute;
  left: 4%;
  right: 4%;
  height: 1px;
  margin-top: -13px;
  background: var(--rule-soft);
}

#outer #main.subscriptions-index dl.subscription.index > dt:first-of-type::before {
  content: none;
}

#outer #main.subscriptions-index dl.subscription.index > dt > a:first-child {
  margin: 0 8px 0 0;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 19px;
  font-style: italic;
  letter-spacing: 0;
  line-height: 1.3;
  text-transform: none;
}

#outer #main.subscriptions-index dl.subscription.index > dt > a:first-child:hover {
  color: var(--glint);
}

#outer #main.subscriptions-index dl.subscription.index > dt > a[rel=author] {
  color: var(--gold-light);
}

#outer #main.subscriptions-index dl.subscription.index > dt > a[rel=author]:hover {
  color: var(--glint);
}

#outer #main.subscriptions-index dl.subscription.index > dd {
  flex: 0 1 auto;
  min-width: 0;
  float: none;
  clear: none;
  width: auto;
  margin: 0 0 0 auto;
  padding: 8px 0;
  background: none;
  overflow: visible;
}

#outer #main.subscriptions-index dl.subscription.index > dd::after {
  content: none;
}

#outer #main.subscriptions-index dl.subscription.index form,
#outer #main.subscriptions-index dl.subscription.index fieldset {
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}

#outer #main.subscriptions-index dl.subscription.index input[type=submit] {
  max-width: 100%;
  margin: 0;
  padding: 7px 12px 6px;
  font-size: 9.5px;
  letter-spacing: 0.14em;
  white-space: normal;
}

#outer #main.readings-index li.reading div.user.module {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  column-gap: 10px;
  float: none;
  width: auto;
  margin: 14px 0 0;
  padding: 9px 12px 9px 16px;
}

#outer #main.readings-index li.reading h4.viewed.heading {
  flex: 1 1 13em;
  min-width: 0;
  margin: 0;
  padding: 2px 0;
  background: none;
  color: var(--text);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13.5px;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.5;
  text-transform: none;
}

#outer #main.readings-index li.reading h4.viewed.heading > span {
  margin: 0 6px 0 0;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9px;
  font-style: normal;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main.readings-index li.reading div.user.module ul.actions {
  flex: 0 0 auto;
  float: none;
  margin: 0 0 0 auto;
  padding: 0;
}

#outer #main.readings-index li.reading div.user.module ul.actions li,
#outer #main.readings-index li.reading div.user.module form {
  display: inline;
  margin: 0;
  padding: 0;
}

#outer #main.readings-index li.deleted.blurb {
  justify-content: center;
}

#outer #main.readings-index li.deleted div.user.module {
  flex-direction: column;
  justify-content: center;
  margin: 0;
  padding: 58px 0 0;
  background: radial-gradient(circle closest-side, rgba(255, 214, 200, 0.4) 0, rgba(223, 58, 84, 0.25) 40%, rgba(223, 58, 84, 0) 100%) 50% 2px no-repeat;
  background-size: 44px 44px;
  border: 0;
  text-align: center;
}

#outer #main.readings-index li.deleted h4.viewed.heading {
  flex: 0 0 auto;
  margin: 0 0 10px;
  color: var(--mauve);
}

#outer #main.readings-index li.deleted div.user.module ul.actions {
  margin: 0;
}

#outer #main.tags-show div.primary.header.module > div.icon {
  display: none;
}

#outer #main.tags-show .tag.profile > p {
  max-width: 50em;
  margin: 0 auto 18px;
  padding: 0;
  color: var(--mauve);
  font-size: 15px;
  font-style: italic;
  line-height: 1.65;
  text-align: center;
}

#outer #main.tags-show .tag.profile > p a {
  color: var(--gold-light);
  font-style: normal;
}

#outer #main.tags-show .tag.profile > p a:hover {
  color: var(--glint);
}

#outer #main.tags-show ul.tags.commas {
  margin: 0;
  padding: 0 0 4px;
  background: none;
  box-shadow: none;
  line-height: 1.85;
  text-align: center;
}

#outer #main.tags-show ul.tags.commas li {
  display: inline;
  margin: 0;
  padding: 0;
}

#outer #main.tags-show ul.tags.commas li::after {
  content: '\2022\200B';
  display: inline;
  margin: 0 6px 0 9px;
  color: #ffb2a4;
  font-size: 9px;
  vertical-align: 2px;
  text-shadow: 0 0 4px rgba(255, 90, 80, 0.95), 0 0 9px rgba(223, 40, 60, 0.6);
}

#outer #main.tags-show ul.tags.commas li:last-child::after {
  content: none;
}

#outer #main.tags-show .listbox a.tag {
  padding: 0;
  border: 0;
  background: none;
  color: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14.5px;
  line-height: 1.85;
}

#outer #main.tags-show .listbox a.tag:hover {
  color: var(--glint);
  text-decoration: underline;
  text-decoration-color: rgba(255, 115, 138, 0.6);
  text-underline-offset: 0.22em;
}

#outer #main.tags-show .relationships.listbox a.tag {
  color: var(--gold-light);
  font-weight: 600;
}

#outer #main.tags-show .freeforms.listbox a.tag {
  color: var(--mauve);
}

#outer #main.tags-show ul.tags.tree {
  margin: 0 auto;
  padding: 0 0 4px;
  max-width: 40em;
  background: none;
  box-shadow: none;
}

#outer #main.tags-show ul.tags.tree li {
  display: block;
  margin: 0;
  padding: 1px 0;
}

#outer #main.tags-show ul.tags.tree ul.tags.tree {
  position: relative;
  margin: 0 0 0 4px;
  padding: 0 0 0 22px;
  background: linear-gradient(180deg, rgba(255, 170, 160, 0.55), rgba(255, 150, 140, 0.15)) 0 0 no-repeat;
  background-size: 1px 100%;
}

#outer #main.tags-show ul.tags.tree a.tag::before {
  content: '';
  display: inline-block;
  width: 5px;
  height: 5px;
  margin: 0 12px 0 1px;
  vertical-align: 3px;
  background: var(--ember);
  transform: scale(1.6);
}

#outer #main.tags-show ul.tags.tree ul.tags.tree a.tag::before {
  width: 20px;
  height: 5px;
  margin: 0 9px 0 -22px;
  vertical-align: 4px;
  background: radial-gradient(circle at 17px 2.5px, rgba(255, 230, 220, 1) 0, rgba(255, 110, 90, 0.8) 1.4px, rgba(223, 40, 60, 0) 3.4px) 0 0 no-repeat, linear-gradient(rgba(255, 170, 160, 0.45), rgba(255, 170, 160, 0.45)) 0 2px no-repeat;
  background-size: 20px 5px, 15px 1px;
  box-shadow: none;
  transform: none;
}

#outer #main.tags-show div.child.listbox {
  margin: 10px 0 18px;
  padding: 22px 4% 14px;
}

#outer #main.tags-show .listbox > h3.heading {
  line-height: 1.6;
  text-align: center;
}

#outer #main.tags-show div.child.listbox > h3.heading {
  margin-top: 0;
}

#outer #main.tags-show div.child.listbox > .listbox {
  margin: 0 0 12px;
}

#outer #main.tags-show div.child.listbox > .listbox > h4.heading {
  display: block;
  margin: 6px 0 4px;
  padding: 0;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.26em;
  text-align: center;
  text-transform: uppercase;
}

#outer #main table:not(.userstuff table) {
  box-sizing: border-box;
  width: 100%;
  margin: 14px 0 22px;
  border: 1px solid transparent;
  border-collapse: separate;
  border-spacing: 0;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.12);
  background: var(--oct), var(--rim);
  color: var(--text);
  box-shadow: 0 8px 22px rgba(20, 0, 10, 0.3), inset 0 1px 0 rgba(255, 190, 180, 0.08);
}

#outer #main table:not(.userstuff table) thead,
#outer #main table:not(.userstuff table) tfoot,
#outer #main table:not(.userstuff table) tbody tr {
  border: 0;
}

#outer #main table:not(.userstuff table) th,
#outer #main table:not(.userstuff table) thead td {
  padding: 12px 8px 9px;
  overflow-wrap: anywhere;
  border: 0;
  border-bottom: 1px solid rgba(224, 148, 136, 0.55);
  background: none;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.14em;
  line-height: 1.5;
  text-align: left;
  text-transform: uppercase;
  vertical-align: bottom;
}

#outer #main table:not(.userstuff table) td,
#outer #main table:not(.userstuff table) tbody th {
  padding: 9px 8px;
  overflow-wrap: anywhere;
  border: 0;
  border-bottom: 1px solid rgba(224, 148, 136, 0.14);
  background: none;
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  color: var(--text);
  font-size: 14px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.5;
  text-align: left;
  text-transform: none;
  vertical-align: top;
  font-variant-numeric: lining-nums tabular-nums;
}

#outer #main table:not(.userstuff table) tbody tr:last-child td,
#outer #main table:not(.userstuff table) tbody tr:last-child th {
  border-bottom: 0;
}

#outer #main table:not(.userstuff table) tr:hover {
  border: 0;
  background: rgba(223, 58, 84, 0.09);
}

#outer #main table:not(.userstuff table) tfoot td {
  border-top: 1px solid rgba(224, 148, 136, 0.4);
  color: var(--muted);
}

#outer #main .splash .news li.post,
#outer #main .splash .news li.post .header::before,
#outer #main .splash li.reading div.user.module,
#outer #main .splash .social li a .resp-sharing-button,
#outer #main.stats-index dl.statistics,
#outer #main.stats-index dl.statistics::before,
#outer #main.stats-index #stat_chart::before,
#outer #main.stats-index #stat_chart::after,
#outer #main.stats-index ul.statistics > li.fandom,
#outer #main.stats-index ul.statistics:not(:has(> li.fandom)) {
  --oct: linear-gradient(var(--fill), var(--fill)) padding-box;
  --rim: linear-gradient(var(--edge), var(--edge)) border-box;
  --fill: var(--band);
  --edge: rgba(255, 170, 160, 0.16);
}

#outer #main .splash {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  column-gap: 44px;
  max-width: 1180px;
  margin: 0 auto;
  padding: 10px 0 0;
}

#outer #main .splash > * {
  flex: 0 0 100%;
  min-width: 0;
  order: 6;
}

#outer #main .splash > .favorite,
#outer #main .splash > .browse {
  flex: 1 1 440px;
  order: 1;
}

#outer #main .splash > .messages {
  flex: 1 1 440px;
  order: 2;
}

#outer #main .splash > .readings {
  order: 3;
}

#outer #main .splash > .news {
  order: 4;
}

#outer #main .splash > .social {
  order: 5;
}

#outer #main .splash > .module,
#outer #main .splash .module .module {
  float: none;
  clear: none;
  width: auto;
  margin: 0 0 40px;
  padding: 0;
  background: transparent;
  border: 0;
  box-shadow: none;
}

#outer #main .splash .module .module {
  margin: 0;
}

#outer #main .splash > .module {
  position: relative;
  z-index: 0;
}

#outer #main .splash > .module::before {
  content: '';
  position: absolute;
  top: -40px;
  left: 8%;
  right: 8%;
  height: 330px;
  z-index: -1;
  background-image: radial-gradient(50% 100% at 50% 100%, rgba(223, 58, 84, 0.11), rgba(223, 58, 84, 0.106) 10%, rgba(223, 58, 84, 0.094) 20%, rgba(223, 58, 84, 0.076) 30%, rgba(223, 58, 84, 0.056) 40%, rgba(223, 58, 84, 0.036) 50%, rgba(223, 58, 84, 0.02) 60%, rgba(223, 58, 84, 0.009) 70%, rgba(223, 58, 84, 0.003) 80%, rgba(223, 58, 84, 0) 90%), radial-gradient(50% 100% at 50% 0, rgba(223, 58, 84, 0.11), rgba(223, 58, 84, 0.106) 10%, rgba(223, 58, 84, 0.094) 20%, rgba(223, 58, 84, 0.076) 30%, rgba(223, 58, 84, 0.056) 40%, rgba(223, 58, 84, 0.036) 50%, rgba(223, 58, 84, 0.02) 60%, rgba(223, 58, 84, 0.009) 70%, rgba(223, 58, 84, 0.003) 80%, rgba(223, 58, 84, 0) 90%);
  background-size: 100% 40px, 100% 290px;
  background-position: 0 0, 0 40px;
  background-repeat: no-repeat;
}

#outer #main .splash .module > h3.heading {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  column-gap: 16px;
  margin: 0 0 6px;
  padding: 0;
  border: 0;
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 30px;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.25;
  text-transform: none;
}

#outer #main .splash .module > h3.heading:not(:has(span.title)),
#outer #main .splash .module > h3.heading span.title {
  order: 1;
  background: var(--foil);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

#outer #main .splash .module > h3.heading::after {
  content: '';
  order: 2;
  flex: 1 1 40px;
  height: 11px;
  background: linear-gradient(90deg, rgba(255, 176, 164, 0.6), rgba(255, 176, 164, 0.2) 94%, rgba(255, 176, 164, 0)) left 0 top 5px no-repeat, var(--ember) right 0 top 0 no-repeat;
  background-size: 100% 1px, 11px 11px;
}

#outer #main .splash .module > h3.heading span.link {
  order: 3;
  float: none;
  margin: 0 0 0 auto;
}

#outer #main .splash .module > h3.heading span.link a {
  display: inline-block;
  padding: 6px 0;
  color: var(--gold-light);
  -webkit-text-fill-color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10.5px;
  font-style: normal;
  font-weight: 500;
  letter-spacing: 0.22em;
  line-height: 1.4;
  text-transform: uppercase;
  transition: color 0.2s ease;
}

#outer #main .splash .module > h3.heading span.link a::after {
  content: '\203A';
  margin-left: 7px;
  font-size: 15px;
  line-height: 1;
}

#outer #main .splash .module > h3.heading span.link a:hover,
#outer #main .splash .module > h3.heading span.link a:focus {
  color: var(--glint);
  -webkit-text-fill-color: var(--glint);
}

#outer #main .splash .module > p.note {
  margin: 0 0 16px;
  padding: 0;
  color: var(--muted);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14.5px;
  font-style: italic;
  line-height: 1.5;
}

#outer #main .splash .module > p.note a {
  color: var(--gold-light);
}

#outer #main .splash .module > p.note a:hover {
  color: var(--glint);
}

#outer #main .splash .favorite ul,
#outer #main .splash .browse ul {
  display: block;
  float: none;
  box-sizing: border-box;
  width: auto;
  margin: 10px 0 0;
  padding: 0;
  border: 0;
  background: none;
  column-width: 220px;
  column-gap: 34px;
}

#outer #main .splash .favorite li,
#outer #main .splash .browse li {
  display: block;
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
  border: 0;
  border-bottom: 1px solid rgba(224, 148, 136, 0.24);
  background: none;
  page-break-inside: avoid;
}

#outer #main .splash .favorite li a,
#outer #main .splash .browse li a {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  column-gap: 14px;
  padding: 13px 4px 12px 2px;
  border: 0;
  background: none;
  box-shadow: none;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 19px;
  font-style: italic;
  line-height: 1.3;
  transition: color 0.2s ease;
}

#outer #main .splash .favorite li a::before,
#outer #main .splash .browse li a::before {
  content: none;
}

#outer #main .splash .favorite li a::after,
#outer #main .splash .browse li a::after {
  content: '\203A';
  flex: 0 0 auto;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 18px;
  font-style: normal;
  line-height: 1;
  transition: transform 0.25s ease, color 0.2s ease;
}

#outer #main .splash .favorite li a:hover,
#outer #main .splash .favorite li a:focus,
#outer #main .splash .browse li a:hover,
#outer #main .splash .browse li a:focus {
  background: linear-gradient(90deg, rgba(223, 58, 84, 0.16), rgba(223, 58, 84, 0));
  color: var(--glint);
}

#outer #main .splash .favorite li a:hover::after,
#outer #main .splash .favorite li a:focus::after,
#outer #main .splash .browse li a:hover::after,
#outer #main .splash .browse li a:focus::after {
  color: var(--gold-light);
  transform: translateX(4px);
}

#outer #main .splash .news ul.news {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: stretch;
  column-gap: 18px;
  float: none;
  margin: 18px 0 0;
  padding: 0;
}

#outer #main .splash .news li.post {
  flex: 1 1 260px;
  max-width: 560px;
  min-width: 0;
  box-sizing: border-box;
  display: flex;
  flex-direction: column;
  position: relative;
  z-index: 0;
  margin: 0 0 18px;
  padding: 24px 22px 20px;
  border: 1px solid transparent;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.12);
  background: var(--glow-top), var(--oct), var(--rim);
  transition: filter 0.4s ease;
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
}

#outer #main .splash .news li.post:hover {
  --edge: rgba(255, 170, 160, 0.16);
  filter: drop-shadow(0 10px 18px rgba(223, 58, 84, 0.18));
}

#outer #main .splash .news li.post .header {
  float: none;
  position: static;
  min-height: 58px;
  margin: 0 0 12px;
  padding: 0 0 14px 68px;
  background: var(--rule-soft) 0 100% no-repeat;
  background-size: 100% 1px;
}

#outer #main .splash .news li.post .header::before {
  content: '';
  position: absolute;
  top: 24px;
  left: 22px;
  width: 52px;
  height: 56px;
  box-sizing: border-box;
  border: 1px solid transparent;
  --fill: #651823;
  --edge: rgba(255, 170, 160, 0.16);
  background: radial-gradient(ellipse 70% 50% at 50% 0, rgba(255, 115, 138, 0.3), rgba(255, 115, 138, 0) 100%), var(--oct), var(--rim);
  filter: drop-shadow(0 3px 6px rgba(0, 0, 0, 0.6));
}

#outer #main .splash .news li.post h4.heading {
  margin: 0;
  padding: 0;
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 20px;
  font-style: italic;
  font-weight: 400;
  line-height: 1.22;
  text-wrap: balance;
}

#outer #main .splash .news li.post h4.heading a {
  color: var(--ivory);
  transition: color 0.2s ease;
}

#outer #main .splash .news li.post h4.heading a:visited {
  color: #e6c9c2;
}

#outer #main .splash .news li.post h4.heading a:hover,
#outer #main .splash .news li.post h4.heading a:focus {
  color: var(--glint);
}

#outer #main .splash .news p.meta {
  margin: 6px 0 0;
  padding: 0;
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.16em;
  line-height: 1.6;
  text-transform: uppercase;
}

#outer #main .splash .news p.meta .published {
  font-size: 0;
  letter-spacing: 0;
}

#outer #main .splash .news p.meta .published > * {
  margin: 0 7px 0 0;
  border: 0;
  color: var(--muted);
  font-size: 10px;
  letter-spacing: 0.16em;
  text-decoration: none;
  cursor: default;
}

#outer #main .splash .news p.meta .published .date,
#outer #main .splash .news p.meta .published .month {
  position: absolute;
  left: 22px;
  width: 52px;
  margin: 0;
  text-align: center;
}

#outer #main .splash .news p.meta .published .date {
  top: 31px;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 25px;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.6);
}

#outer #main .splash .news p.meta .published .month {
  top: 60px;
  color: var(--gold-light);
  font-size: 9px;
  letter-spacing: 0.24em;
  text-indent: 0.24em;
  line-height: 1.2;
}

#outer #main .splash .news p.meta .published .time {
  margin-right: 5px;
}

#outer #main .splash .news p.meta .comments {
  position: absolute;
  left: 22px;
  bottom: 21px;
  color: var(--gold);
  font-size: 9.5px;
  letter-spacing: 0.18em;
}

#outer #main .splash .news p.meta .comments a {
  display: inline-block;
  margin-left: 4px;
  padding: 2px 7px 1px;
  border: 1px solid rgba(255, 170, 160, 0.1);
  background: var(--soft-pill);
  color: var(--gold-light);
  font-size: 10px;
  letter-spacing: 0.1em;
  transition: color 0.2s ease, box-shadow 0.2s ease;
}

#outer #main .splash .news p.meta .comments a:hover,
#outer #main .splash .news p.meta .comments a:focus {
  color: var(--glint);
  box-shadow: 0 0 10px rgba(223, 58, 84, 0.7);
}

#outer #main .splash .news blockquote.userstuff {
  flex: 1 1 auto;
  float: none;
  width: auto;
  margin: 0 0 14px;
  padding: 0;
  border: 0;
  color: var(--text);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14.5px;
  line-height: 1.62;
}

#outer #main .splash .news blockquote.userstuff p {
  margin: 0 0 0.6em;
}

#outer #main .splash .news p.jump {
  margin: 0;
  padding: 0;
  text-align: right;
}

#outer #main .splash .news p.jump a {
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.2em;
  line-height: 1.6;
  text-transform: uppercase;
  transition: color 0.2s ease;
}

#outer #main .splash .news p.jump a:hover,
#outer #main .splash .news p.jump a:focus {
  color: var(--glint);
  text-decoration: underline;
  text-decoration-color: rgba(255, 115, 138, 0.6);
  text-underline-offset: 0.3em;
}

#outer #main .splash .readings ol.reading.index {
  justify-content: center;
  float: none;
  margin: 16px 0 0;
}

#outer #main .splash li.reading div.user.module {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  column-gap: 10px;
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  float: none;
  clear: both;
  width: auto;
  margin: 14px 0 0;
  padding: 9px 12px 9px 16px;
  border: 1px solid transparent;
  --fill: #630040;
  --edge: rgba(255, 170, 160, 0.08);
  background: var(--oct), var(--rim);
}

#outer #main .splash li.reading h4.viewed {
  flex: 1 1 13em;
  min-width: 0;
  margin: 0;
  padding: 2px 0;
  background: none;
  color: var(--text);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13.5px;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.5;
  text-transform: none;
}

#outer #main .splash li.reading h4.viewed span {
  margin-right: 6px;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9px;
  font-style: normal;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

#outer #main .splash li.reading div.user ul.actions {
  float: none;
  margin: 0 0 0 auto;
  padding: 0;
}

#outer #main .splash li.reading div.user ul.actions li {
  margin: 0;
  padding: 0;
}

#outer #main .splash li.reading div.user input[type=submit] {
  padding: 6px 10px 5px;
  font-size: 9.5px;
}

#outer #main .splash ul.abbreviated.comment {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: stretch;
  column-gap: 16px;
  margin: 16px 0 0;
  padding: 0;
}

#outer #main .splash ul.abbreviated.comment::after {
  content: none;
}

#outer #main .splash ul.abbreviated.comment > li.comment {
  flex: 1 1 300px;
  max-width: 580px;
  min-width: 0;
  padding-bottom: 54px;
}

#outer #main .splash ul.abbreviated.comment > li.comment > ul.actions {
  position: absolute;
  left: 20px;
  right: 22px;
  bottom: 14px;
}

#outer #main .splash .social ul {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-start;
  column-gap: 14px;
  margin: 6px 0 0;
  padding: 0;
  text-align: center;
}

#outer #main .splash .social li {
  display: block;
  margin: 5px 0;
  padding: 0;
}

#outer #main .splash .social li a {
  display: block;
  margin: 0;
  padding: 0;
  background: none;
  border: 0;
  color: var(--ivory);
  text-decoration: none;
}

#outer #main .splash .social li a .resp-sharing-button {
  display: flex;
  align-items: center;
  column-gap: 11px;
  margin: 0;
  padding: 6px 18px 6px 7px;
  border: 1px solid transparent;
  border-radius: 0;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.12);
  background: var(--oct), var(--rim);
  color: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14.5px;
  font-style: italic;
  line-height: 1.3;
  text-align: left;
  transition: color 0.2s ease, filter 0.3s ease;
}

#outer #main .splash .social .resp-sharing-button__icon {
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 22px;
  height: 22px;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}

#outer #main .splash .social .resp-sharing-button__icon svg {
  display: block;
  width: 18px;
  height: 18px;
  margin: 0;
  fill: var(--gold-light);
  stroke: none;
}

#outer #main .splash .social li a:hover .resp-sharing-button,
#outer #main .splash .social li a:focus .resp-sharing-button {
  --fill: #681524;
  --edge: rgba(255, 200, 190, 0.4);
  color: var(--glint);
  filter: drop-shadow(0 0 10px rgba(223, 58, 84, 0.45));
}

#outer #main.users-show .listbox .index:has(> li.blurb)::after {
  content: none;
}

#outer #main.stats-index:not(.filtered) {
  display: flex;
  flex-wrap: wrap;
  align-items: stretch;
  column-gap: 40px;
}

#outer #main.stats-index > * {
  flex: 0 0 100%;
  order: 5;
  min-width: 0;
}

#outer #main.stats-index > .landmark {
  position: absolute;
}

#outer #main.stats-index > noscript {
  order: 4;
}

#outer #main.stats-index > div.flash,
#outer #main.stats-index > h2.heading,
#outer #main.stats-index > ul.navigation:first-of-type,
#outer #main.stats-index > ol.year.actions,
#outer #main.stats-index > h3.heading:not(.landmark) {
  order: 1;
}

#outer #main.stats-index > div.wrapper,
#outer #main.stats-index > #stat_chart {
  order: 3;
}

#outer #main.stats-index > h3.heading:not(.landmark),
#outer #main.stats-index > div.wrapper,
#outer #main.stats-index > #stat_chart,
#outer #main.stats-index > div.actions.module,
#outer #main.stats-index::before,
#outer #main.stats-index::after {
  flex: 1 1 40%;
  min-width: 300px;
}

#outer #main.stats-index::before,
#outer #main.stats-index::after {
  content: '';
  display: block;
  height: 0;
  margin: 0;
  padding: 0;
  font-size: 0;
  clear: none;
  visibility: hidden;
}

#outer #main.stats-index::before {
  order: 2;
}

#outer #main.stats-index::after {
  order: 4;
}

#outer #main.stats-index > h2.heading,
#outer #main.inbox-show > h2.heading {
  clear: none;
  margin: 18px auto 10px;
  padding: 0 0 28px;
  color: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 34px;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.15;
  text-transform: none;
  text-wrap: balance;
  background: var(--foil);
  background-size: 100% 1.15em;
  background-repeat: repeat-y;
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}

#outer #main.stats-index ol.year.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  column-gap: 8px;
  float: none;
  margin: 6px 0 4px;
  padding: 0;
}

#outer #main.stats-index ol.year.actions li {
  margin: 0;
  padding: 0;
}

#outer #main.stats-index ol.year.actions a,
#outer #main.stats-index ol.year.actions span.current {
  padding: 6px 14px 5px;
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 16px;
  font-weight: 400;
  letter-spacing: 0.06em;
  line-height: 1.3;
  text-transform: none;
}

#outer #main.stats-index ol.year.actions span.current {
  font-style: italic;
}

#outer #main.stats-index > h3.heading:not(.landmark) {
  display: flex;
  align-items: center;
  column-gap: 14px;
  margin: 26px 0 16px;
  padding: 0;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 12px;
  font-weight: 500;
  letter-spacing: 0.34em;
  line-height: 1.4;
  text-transform: uppercase;
}

#outer #main.stats-index > h3.heading:not(.landmark)::before,
#outer #main.stats-index > h3.heading:not(.landmark)::after {
  content: '';
  flex: 1 1 auto;
  height: 7px;
  background: linear-gradient(90deg, rgba(255, 176, 164, 0), rgba(255, 176, 164, 0.6)) 0 3px no-repeat;
  background-size: 100% 1px;
}

#outer #main.stats-index > h3.heading:not(.landmark)::after {
  background: linear-gradient(90deg, rgba(255, 176, 164, 0.6), rgba(255, 176, 164, 0)) 0 3px no-repeat;
  background-size: 100% 1px;
}

#outer #main.stats-index div.wrapper {
  display: flex;
  float: none;
  margin: 0 0 24px;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}

#outer #main.stats-index dl.statistics {
  flex: 1 1 auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-content: center;
  align-items: flex-start;
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  min-width: 0;
  margin: 0;
  padding: 40px 5% 26px;
  border: 1px solid transparent;
  background: var(--glow-top), var(--oct), var(--rim);
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
  overflow: visible;
  clear: none;
  --fill: var(--velvet-2);
}

#outer #main.stats-index dl.statistics::before {
  content: none;
}

#outer #main.stats-index dl.statistics::after {
  content: none;
}

#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dd {
  float: none;
  clear: none;
  width: auto;
  min-width: 0;
  margin: 0;
  padding: 7px 0;
  border: 0;
  background: none;
}

#outer #main.stats-index dl.statistics dt {
  box-sizing: border-box;
  display: block;
  order: 3;
  flex: 0 0 128px;
  width: 128px;
  margin: 0 8px 16px;
  padding: 44px 4px 0;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 0;
  font-weight: 500;
  line-height: 1.35;
  text-align: center;
  text-transform: uppercase;
}

#outer #main.stats-index dl.statistics dt::before {
  font-size: 8.5px;
  letter-spacing: 0.16em;
}

#outer #main.stats-index dl.statistics dt.user.subscriptions::before {
  content: 'User subscriptions';
}

#outer #main.stats-index dl.statistics dt.kudos::before {
  content: 'Kudos';
}

#outer #main.stats-index dl.statistics dt.comment::before {
  content: 'Comment threads';
}

#outer #main.stats-index dl.statistics dt.bookmarks::before {
  content: 'Bookmarks';
}

#outer #main.stats-index dl.statistics dt.subscriptions:not(.user)::before {
  content: 'Subscriptions';
}

#outer #main.stats-index dl.statistics dt.words::before {
  content: 'Word count';
}

#outer #main.stats-index dl.statistics dt.hits::before {
  content: 'Hits';
}

#outer #main.stats-index dl.statistics dd {
  box-sizing: border-box;
  order: 3;
  flex: 0 0 128px;
  width: 128px;
  margin: 0 8px 0 -136px;
  padding: 4px 4px 0;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 29px;
  font-variant-numeric: lining-nums tabular-nums;
  line-height: 1.1;
  text-align: center;
  white-space: nowrap;
}

#outer #main.stats-index dl.statistics dd.hits {
  order: 1;
  flex: 0 0 100%;
  width: auto;
  margin: 0;
  padding: 0 0 2px;
  background: var(--foil);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  font-size: 66px;
  font-style: italic;
  line-height: 1.05;
}

#outer #main.stats-index dl.statistics dt.hits {
  order: 2;
  flex: 0 0 100%;
  width: auto;
  margin: 0 0 22px;
  padding: 10px 0 22px;
  background: var(--rule) 50% 100% no-repeat;
  background-size: 56% 1px;
  color: var(--gold-light);
}

#outer #main.stats-index dl.statistics dt.hits::before {
  font-size: 11px;
  letter-spacing: 0.44em;
}

#outer #main.stats-index #stat_chart {
  display: flex;
  flex-direction: column;
  justify-content: center;
  position: relative;
  z-index: 0;
  box-sizing: border-box;
  margin: 0 0 24px;
  padding: 0;
  min-height: 332px;
  border: 0 solid transparent;
  border-width: 18px 9px 14px;
  background: none;
  box-shadow: none;
}

#outer #main.stats-index #stat_chart::before,
#outer #main.stats-index #stat_chart::after {
  content: '';
  position: absolute;
  z-index: -1;
  border: 1px solid transparent;
  background: var(--oct), var(--rim);
}

#outer #main.stats-index #stat_chart::before {
  top: -18px;
  left: -9px;
  right: -9px;
  bottom: -14px;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.16);
  background: var(--glow-top), var(--oct), var(--rim);
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
}

#outer #main.stats-index #stat_chart::after {
  top: -13px;
  left: -4px;
  right: -4px;
  bottom: -9px;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.08);
  background: radial-gradient(ellipse 60% 55% at 50% 100%, rgba(223, 58, 84, 0.16), rgba(223, 58, 84, 0) 100%);
  border: 0;
}

#outer #main.stats-index #stat_chart > div {
  width: 100%;
}

#outer #main.stats-index #stat_chart div[dir=ltr] {
  margin: 0 auto;
}

#outer #main #stat_chart svg > rect {
  fill: transparent;
}

#outer #main #stat_chart svg text {
  fill: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
}

#outer #main #stat_chart svg > g:first-of-type text {
  fill: var(--gold-light);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 17px;
  font-style: italic;
  font-weight: 400;
}

#outer #main #stat_chart svg text[text-anchor="middle"] {
  fill: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13px;
  font-style: italic;
}

#outer #main #stat_chart svg text[text-anchor="end"] {
  fill: var(--muted);
  font-size: 11px;
}

#outer #main #stat_chart svg g[clip-path] rect {
  fill: #cf374b;
  stroke: var(--gold-light);
  stroke-width: 1px;
  transition: fill 0.3s ease;
}

#outer #main #stat_chart svg g[clip-path] rect:hover {
  fill: #f83f63;
}

#outer #main #stat_chart svg rect[fill$="993333"] {
  fill: #cf374b;
  stroke: var(--gold-light);
  stroke-width: 1px;
}

#outer #main #stat_chart svg g[clip-path] rect[height="1"],
#outer #main #stat_chart svg g[clip-path] rect[height="1"]:hover {
  fill: rgba(224, 148, 136, 0.2);
  stroke: none;
}

#outer #main #stat_chart svg g[clip-path] rect[fill$="333333"],
#outer #main #stat_chart svg g[clip-path] rect[fill$="333333"]:hover {
  fill: var(--gold);
  stroke: none;
}

#outer #main #stat_chart svg > g:last-child path[fill$="000000"] {
  fill: #000000;
}

#outer #main #stat_chart svg > g:last-child path[fill$="ffffff"] {
  fill: var(--velvet-2);
  stroke: var(--gold);
  stroke-width: 1px;
}

#outer #main #stat_chart svg > g:last-child text {
  fill: var(--ivory);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 13.5px;
  font-style: normal;
}

#outer #main #stat_chart svg > g:last-child text[font-weight=bold] {
  fill: var(--gold-light);
}

#outer #main.stats-index div.actions.module {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  column-gap: 24px;
  float: none;
  margin: 0 0 18px;
  padding: 12px 0 10px;
  background: var(--rule) 0 0 no-repeat, var(--rule) 0 100% no-repeat;
  background-size: 100% 1px, 100% 1px;
}

#outer #main.stats-index ul.sorting.actions,
#outer #main.stats-index ul.view.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  column-gap: 6px;
  float: none;
  margin: 0;
  padding: 0;
}

#outer #main.stats-index ul.sorting.actions li,
#outer #main.stats-index ul.view.actions li {
  margin: 0;
  padding: 0;
}

#outer #main.stats-index ul.sorting.actions h4.heading {
  display: block;
  margin: 0 6px 0 0;
  padding: 0;
  color: var(--gold);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 10px;
  font-weight: 500;
  letter-spacing: 0.24em;
  text-transform: uppercase;
}

#outer #main.stats-index ul.sorting.actions a,
#outer #main.stats-index ul.view.actions a,
#outer #main.stats-index ul.view.actions span.current {
  padding: 6px 10px 5px;
  font-size: 9.5px;
}

#outer #main.stats-index ul.statistics.index {
  float: none;
  margin: 0;
  padding: 0;
  background: none;
  box-shadow: none;
}

#outer #main.stats-index ul.statistics > li.fandom,
#outer #main.stats-index ul.statistics:not(:has(> li.fandom)) {
  position: relative;
  box-sizing: border-box;
  margin: 0 0 18px;
  padding: 18px 26px 10px;
  border: 1px solid transparent;
  --fill: var(--velvet-2);
  --edge: rgba(255, 170, 160, 0.12);
  background: var(--glow-top), var(--oct), var(--rim);
  overflow: visible;
  box-shadow: 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
}

#outer #main.stats-index ul.statistics > li.fandom > h5.heading {
  display: flex;
  align-items: center;
  column-gap: 12px;
  margin: 0 0 6px;
  padding: 0 0 12px;
  background: var(--rule-soft) 0 100% no-repeat;
  background-size: 100% 1px;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 23px;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.25;
  text-transform: none;
}

#outer #main.stats-index ul.statistics > li.fandom > h5.heading::before {
  content: none;
}

#outer #main.stats-index li.fandom ul.index {
  float: none;
  margin: 0;
  padding: 0;
  background: none;
  box-shadow: none;
}

#outer #main.stats-index ul.statistics li:not(.fandom),
#outer #main.stats-index ul.statistics li:not(.fandom):nth-of-type(even) {
  margin: 0;
  padding: 11px 0 10px;
  background: none;
}

#outer #main.stats-index ul.statistics li:not(.fandom) + li {
  border-top: 1px dotted rgba(224, 148, 136, 0.3);
}

#outer #main.stats-index ul.statistics li:not(.fandom) > dl {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  column-gap: 18px;
  margin: 0;
  padding: 0;
}

#outer #main.stats-index ul.statistics li:not(.fandom) > dl > dt,
#outer #main.stats-index ul.statistics li:not(.fandom) > dl > dd {
  float: none;
  width: auto;
  margin: 0;
  padding: 0;
}

#outer #main.stats-index ul.statistics li:not(.fandom) > dl > dt {
  flex: 1 1 200px;
  min-width: 0;
  color: var(--muted);
}

#outer #main.stats-index ul.statistics li:not(.fandom) > dl > dt a {
  margin-right: 8px;
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 18px;
  font-style: italic;
  line-height: 1.3;
  transition: color 0.2s ease;
}

#outer #main.stats-index ul.statistics li:not(.fandom) > dl > dt a:hover,
#outer #main.stats-index ul.statistics li:not(.fandom) > dl > dt a:focus {
  color: var(--glint);
}

#outer #main.stats-index ul.statistics li:not(.fandom) > dl > dt .words {
  color: var(--muted);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  white-space: nowrap;
}

#outer #main.stats-index ul.statistics li:not(.fandom) > dl > dd {
  flex: 0 1 auto;
  min-width: 0;
}

#outer #main.stats-index ul.statistics dl.stats {
  margin: 6px 0 2px;
  padding: 0;
  background: none;
  text-align: left;
  white-space: normal;
  font-size: 0;
  line-height: 0;
}

#outer #main.stats-index ul.statistics dl.stats dt {
  --oct: linear-gradient(var(--fill), var(--fill)) padding-box;
  --rim: linear-gradient(var(--edge), var(--edge)) border-box;
  --fill: var(--velvet);
  --edge: rgba(255, 170, 160, 0.08);
  box-sizing: border-box;
  display: inline-block;
  width: 92px;
  height: 62px;
  margin: 3px;
  padding: 38px 4px 0;
  border: 1px solid transparent;
  background: var(--oct), var(--rim);
  font-size: 0;
  line-height: 1.3;
  text-align: center;
  vertical-align: top;
}

#outer #main.stats-index ul.statistics dl.stats dt::before {
  content: none;
  display: inline;
  width: auto;
  height: auto;
  margin: 0;
  background: none;
  transform: none;
  font-size: 7.5px;
  letter-spacing: 0.16em;
  line-height: 1.3;
  vertical-align: baseline;
}

#outer #main.stats-index ul.statistics dl.stats dt.subscriptions::before {
  content: 'Subscriptions';
}

#outer #main.stats-index ul.statistics dl.stats dt.hits::before {
  content: 'Hits';
}

#outer #main.stats-index ul.statistics dl.stats dt.kudos::before {
  content: 'Kudos';
}

#outer #main.stats-index ul.statistics dl.stats dt.comments::before {
  content: 'Comment threads';
}

#outer #main.stats-index ul.statistics dl.stats dt.bookmarks::before {
  content: 'Bookmarks';
}

#outer #main.stats-index ul.statistics dl.stats dd {
  box-sizing: border-box;
  display: inline-block;
  width: 92px;
  margin: 3px 3px 3px -95px;
  padding: 9px 2px 0;
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 22px;
  line-height: 1.1;
  text-align: center;
  vertical-align: top;
}

#outer #main.stats-index ul.statistics dl.stats dd::after {
  content: none;
}

#outer #main.inbox-show:not(.filtered) {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: flex-start;
}

#outer #main.inbox-show::after {
  content: none;
}

#outer #main.inbox-show > * {
  flex: 0 0 100%;
  min-width: 0;
}

#outer #main.inbox-show > form.inbox,
#outer #main.inbox-show > form.filters {
  flex: 0 1 auto;
}

#outer #main.inbox-show > p.narrow-shown {
  flex: 0 0 auto;
  margin-left: auto;
}

#outer #main.inbox-show > #reply-to-comment {
  order: 1;
}

#outer #main.inbox-show > form.inbox {
  order: 2;
}

#outer #main.inbox-show > form.filters {
  order: 3;
}

#outer #main.inbox-show > div.clear {
  order: 4;
}

#outer #main #reply-to-comment {
  position: relative;
  z-index: 1;
  clear: both;
  float: none;
  box-sizing: border-box;
  width: auto;
  margin: 0;
  padding: 0;
  border: 0;
  background: none;
  box-shadow: none;
}

#outer #main #reply-to-comment #comment_cancel {
  cursor: pointer;
}

#outer #main.inbox-show form.inbox {
  overflow: visible;
}

#outer #main.inbox-show form.inbox fieldset {
  margin: 0;
  padding: 0;
}

#outer #main.inbox-show ol.comment.index {
  float: none;
  margin: 0;
  padding: 0;
}

#outer #main #inbox-filters dt:not(.landmark) {
  margin: 14px 0 4px;
  padding: 13px 0 0;
  background: var(--rule-soft) 0 0 no-repeat;
  background-size: 100% 1px;
}

#outer #main #inbox-filters dl > dt:first-child {
  margin-top: 0;
  padding-top: 0;
  background: none;
}

#outer #main #inbox-filters dd ul {
  margin: 0;
  padding: 0;
}

#outer #main #inbox-filters dd li {
  display: block;
  margin: 0;
  padding: 0;
}

#outer #main #inbox-filters dd label {
  display: flex;
  align-items: center;
  margin: 0;
  padding: 4px 0;
  color: var(--text);
  font-family: "Iowan Old Style", Palatino, "Palatino Linotype", "Book Antiqua", Georgia, serif;
  font-size: 14px;
  line-height: 1.35;
  cursor: pointer;
}

#outer #main #inbox-filters dd label:hover {
  color: var(--glint);
}

#outer #main #inbox-filters .indicator::before {
  margin: 0 10px 0 0;
  vertical-align: middle;
}

#outer #main #inbox-filters dd.submit {
  margin: 16px 0 4px;
}

#outer #main.inbox-show form.inbox fieldset.actions {
  display: block;
  float: none;
  clear: both;
  margin: 0 0 16px;
  padding: 10px 4px 9px;
  background: var(--rule) 0 0 no-repeat, var(--rule) 0 100% no-repeat;
  background-size: 100% 1px, 100% 1px;
}

#outer #main.inbox-show form.inbox fieldset.comments + fieldset.actions {
  margin: 4px 0 0;
}

#outer #main.inbox-show form.inbox fieldset.actions ul {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  column-gap: 7px;
  margin: 0;
  padding: 0;
}

#outer #main.inbox-show form.inbox fieldset.actions li {
  margin: 0;
  padding: 0;
}

#outer #main.inbox-show fieldset.actions a.check_all,
#outer #main.inbox-show fieldset.actions a.check_none {
  display: inline-flex;
  align-items: center;
  column-gap: 7px;
  margin: 3px 4px;
  padding: 6px 4px;
  background: none;
  border: 0;
  box-shadow: none;
  color: var(--gold-light);
  cursor: pointer;
}

#outer #main.inbox-show fieldset.actions a.check_all::before,
#outer #main.inbox-show fieldset.actions a.check_none::before {
  content: '';
  width: 9px;
  height: 9px;
  border: 1px solid rgba(255, 170, 160, 0.45);
  box-shadow: inset 0 0 0 2px var(--velvet);
}

#outer #main.inbox-show fieldset.actions a.check_all::before {
  background: var(--ru-bright);
}

#outer #main.inbox-show fieldset.actions a.check_all:hover,
#outer #main.inbox-show fieldset.actions a.check_none:hover {
  background: none;
  box-shadow: none;
  color: var(--glint);
}

#outer #main.inbox-show fieldset.actions li:nth-child(2) {
  margin-right: 10px;
}

#outer #main.inbox-show li.comment,
#outer #main .splash li.comment {
  opacity: 1;
}

#outer #main.inbox-show li.comment.read {
  --fill: #481031;
  --edge: rgba(255, 170, 160, 0.08);
}

#outer #main.inbox-show li.comment.unread,
#outer #main .splash li.comment.unread {
  --fill: #5a023a;
  --edge: rgba(255, 170, 160, 0.16);
  background: radial-gradient(ellipse 44% 90px at 50% 0, rgba(223, 58, 84, 0.22), rgba(223, 58, 84, 0) 100%), var(--oct), var(--rim);
}

#outer #main.inbox-show li.comment h4.byline a[href*="/comments/"],
#outer #main .splash li.comment h4.byline a[href*="/comments/"] {
  color: var(--ivory);
  font-family: Didot, "Bodoni 72", "Bodoni MT", Georgia, serif;
  font-size: 16px;
  font-style: italic;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.3;
  text-transform: none;
}

#outer #main.inbox-show li.comment h4.byline a[href*="/comments/"]:hover,
#outer #main .splash li.comment h4.byline a[href*="/comments/"]:hover {
  color: var(--glint);
}

#outer #main.inbox-show li.comment h4.byline .unreviewed,
#outer #main .splash li.comment h4.byline .unreviewed {
  padding: 1px 6px;
  border: 1px solid rgba(238, 162, 178, 0.5);
  background: transparent;
  color: var(--topaz);
  font-size: 9px;
  letter-spacing: 0.16em;
}

#outer #main.inbox-show li.comment ul.actions,
#outer #main .splash li.comment ul.actions {
  align-items: center;
  margin: 6px 0 0;
}

#outer #main.inbox-show li.comment ul.actions input[type=submit],
#outer #main .splash li.comment ul.actions input[type=submit],
#outer #main.inbox-show li.comment ul.actions a,
#outer #main .splash li.comment ul.actions a {
  margin: 3px 0;
  padding: 6px 10px 5px;
  font-size: 9.5px;
}

#outer #main.inbox-show li.comment ul.actions li:has(> .unread),
#outer #main.inbox-show li.comment ul.actions li:has(> .replied) {
  margin-right: auto;
}

#outer #main.inbox-show li.comment span.unread,
#outer #main.inbox-show li.comment span.replied {
  display: inline-flex;
  align-items: center;
  column-gap: 8px;
  width: auto;
  height: auto;
  margin: 3px 0;
  padding: 4px 2px;
  background: none;
  border: 0;
  border-radius: 0;
  box-shadow: none;
  color: var(--facet);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.22em;
  line-height: 1.4;
  text-transform: uppercase;
}

#outer #main.inbox-show li.comment span.unread::before {
  content: '';
  width: 6px;
  height: 6px;
  background: var(--ember-hot);
  transform: scale(1.6);
}

#outer #main.inbox-show li.comment span.replied {
  color: var(--gold-light);
  font-size: 11px;
}

#outer #main.inbox-show li.comment span.replied::after {
  content: 'Replied';
  color: var(--muted);
  font-size: 9.5px;
}

#outer #main.inbox-show li.comment ul.actions label {
  display: inline-flex;
  align-items: center;
  column-gap: 7px;
  height: auto;
  margin: 3px 0;
  padding: 5px 10px 4px 8px;
  background: transparent;
  border: 1px solid rgba(224, 148, 136, 0.45);
  border-radius: 0;
  box-shadow: none;
  color: var(--gold-light);
  font-family: Futura, "Avenir Next", "Century Gothic", "Trebuchet MS", sans-serif;
  font-size: 9.5px;
  font-weight: 500;
  letter-spacing: 0.18em;
  line-height: 1.4;
  text-transform: uppercase;
  cursor: pointer;
  transition: color 0.2s ease, border-color 0.2s ease, background 0.2s ease;
}

#outer #main.inbox-show li.comment ul.actions label:hover {
  border-color: var(--gold-light);
  color: var(--glint);
}

#outer #main.inbox-show li.comment ul.actions label input[type=checkbox] {
  margin: 0;
}

#outer #main.inbox-show li.comment:has(input[type=checkbox]:checked) {
  --edge: rgba(255, 115, 138, 0.6);
  box-shadow: 0 0 20px rgba(223, 58, 84, 0.35), 0 10px 30px rgba(20, 0, 10, 0.35), inset 0 1px 0 rgba(255, 190, 180, 0.1);
}

#outer #main.inbox-show li.comment ul.actions label:has(input:checked) {
  background: rgba(223, 58, 84, 0.22);
  border-color: var(--facet);
  color: #ffffff;
}

#outer .required-tags span.rating,
#outer .required-tags span.category,
#outer .required-tags span.warnings,
#outer .required-tags span.iswip,
#outer .required-tags span.external-work {
  --g-sym: radial-gradient(circle closest-side, rgba(255, 255, 255, 0.95) 0, rgba(255, 255, 255, 0.55) 16%, rgba(255, 255, 255, 0) 38%), radial-gradient(circle closest-side, var(--tc) 0, var(--tc) 24%, transparent 62%), radial-gradient(circle closest-side, var(--tc) 0, transparent 100%);
}

#outer .required-tags span.rating-notrated,
#outer .required-tags span.category-none,
#outer .required-tags span.warning-no {
  --tc: #efe2de;
}

#outer .required-tags span.rating-general-audience {
  --tc: #a1ea13;
}

#outer .required-tags span.rating-teen {
  --tc: #f5f713;
}

#outer .required-tags span.rating-mature {
  --tc: #f59a13;
}

#outer .required-tags span.rating-explicit {
  --tc: #d61213;
}

#outer .required-tags span.category-femslash {
  --tc: #e61214;
}

#outer .required-tags span.category-het {
  --tc: #b9125f;
}

#outer .required-tags span.category-slash {
  --tc: #1153e5;
}

#outer .required-tags span.category-gen {
  --tc: #a1ea13;
}

#outer .required-tags span.category-multi {
  --ta: #ebf813;
  --tb: #db12ae;
  --tcc: #1153e5;
  --td: #e61214;
  --g-sym: radial-gradient(circle at 15px 15px, #ffffff 0, var(--ta) 2.5px, var(--ta) 4px, transparent 12px), radial-gradient(circle at 29px 15px, #ffffff 0, var(--tb) 2.5px, var(--tb) 4px, transparent 12px), radial-gradient(circle at 29px 29px, #ffffff 0, var(--tcc) 2.5px, var(--tcc) 4px, transparent 12px), radial-gradient(circle at 15px 29px, #ffffff 0, var(--td) 2.5px, var(--td) 4px, transparent 12px);
}

#outer .required-tags span.category-other {
  --tc: #8f7f8b;
}

#outer .required-tags span.warning-yes {
  --tc: #d61213;
}

#outer .required-tags span.warning-choosenotto {
  --tc: #f5b914;
}

#outer .required-tags span.external-work {
  --tc: #11acfa;
}

#outer .required-tags span.complete-yes {
  --tc: #a1ea13;
}

#outer .required-tags span.complete-no {
  --tc: #d61213;
}