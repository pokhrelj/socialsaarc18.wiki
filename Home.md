`
<!DOCTYPE html>
<html>
<head><meta charset="utf-8" />
<title>saarc18ana_resp_to_challenge</title><script src="https://cdnjs.cloudflare.com/ajax/libs/require.js/2.1.10/require.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.0.3/jquery.min.js"></script>

<style type="text/css">
    /*!
*
* Twitter Bootstrap
*
*/
/*!
 * Bootstrap v3.3.7 (http://getbootstrap.com)
 * Copyright 2011-2016 Twitter, Inc.
 * Licensed under MIT (https://github.com/twbs/bootstrap/blob/master/LICENSE)
 */
/*! normalize.css v3.0.3 | MIT License | github.com/necolas/normalize.css */
html {
  font-family: sans-serif;
  -ms-text-size-adjust: 100%;
  -webkit-text-size-adjust: 100%;
}
body {
  margin: 0;
}
article,
aside,
details,
figcaption,
figure,
footer,
header,
hgroup,
main,
menu,
nav,
section,
summary {
  display: block;
}
audio,
canvas,
progress,
video {
  display: inline-block;
  vertical-align: baseline;
}
audio:not([controls]) {
  display: none;
  height: 0;
}
[hidden],
template {
  display: none;
}
a {
  background-color: transparent;
}
a:active,
a:hover {
  outline: 0;
}
abbr[title] {
  border-bottom: 1px dotted;
}
b,
strong {
  font-weight: bold;
}
dfn {
  font-style: italic;
}
h1 {
  font-size: 2em;
  margin: 0.67em 0;
}
mark {
  background: #ff0;
  color: #000;
}
small {
  font-size: 80%;
}
sub,
sup {
  font-size: 75%;
  line-height: 0;
  position: relative;
  vertical-align: baseline;
}
sup {
  top: -0.5em;
}
sub {
  bottom: -0.25em;
}
img {
  border: 0;
}
svg:not(:root) {
  overflow: hidden;
}
figure {
  margin: 1em 40px;
}
hr {
  box-sizing: content-box;
  height: 0;
}
pre {
  overflow: auto;
}
code,
kbd,
pre,
samp {
  font-family: monospace, monospace;
  font-size: 1em;
}
button,
input,
optgroup,
select,
textarea {
  color: inherit;
  font: inherit;
  margin: 0;
}
button {
  overflow: visible;
}
button,
select {
  text-transform: none;
}
button,
html input[type="button"],
input[type="reset"],
input[type="submit"] {
  -webkit-appearance: button;
  cursor: pointer;
}
button[disabled],
html input[disabled] {
  cursor: default;
}
button::-moz-focus-inner,
input::-moz-focus-inner {
  border: 0;
  padding: 0;
}
input {
  line-height: normal;
}
input[type="checkbox"],
input[type="radio"] {
  box-sizing: border-box;
  padding: 0;
}
input[type="number"]::-webkit-inner-spin-button,
input[type="number"]::-webkit-outer-spin-button {
  height: auto;
}
input[type="search"] {
  -webkit-appearance: textfield;
  box-sizing: content-box;
}
input[type="search"]::-webkit-search-cancel-button,
input[type="search"]::-webkit-search-decoration {
  -webkit-appearance: none;
}
fieldset {
  border: 1px solid #c0c0c0;
  margin: 0 2px;
  padding: 0.35em 0.625em 0.75em;
}
legend {
  border: 0;
  padding: 0;
}
textarea {
  overflow: auto;
}
optgroup {
  font-weight: bold;
}
table {
  border-collapse: collapse;
  border-spacing: 0;
}
td,
th {
  padding: 0;
}
/*! Source: https://github.com/h5bp/html5-boilerplate/blob/master/src/css/main.css */
@media print {
  *,
  *:before,
  *:after {
    background: transparent !important;
    color: #000 !important;
    box-shadow: none !important;
    text-shadow: none !important;
  }
  a,
  a:visited {
    text-decoration: underline;
  }
  a[href]:after {
    content: " (" attr(href) ")";
  }
  abbr[title]:after {
    content: " (" attr(title) ")";
  }
  a[href^="#"]:after,
  a[href^="javascript:"]:after {
    content: "";
  }
  pre,
  blockquote {
    border: 1px solid #999;
    page-break-inside: avoid;
  }
  thead {
    display: table-header-group;
  }
  tr,
  img {
    page-break-inside: avoid;
  }
  img {
    max-width: 100% !important;
  }
  p,
  h2,
  h3 {
    orphans: 3;
    widows: 3;
  }
  h2,
  h3 {
    page-break-after: avoid;
  }
  .navbar {
    display: none;
  }
  .btn > .caret,
  .dropup > .btn > .caret {
    border-top-color: #000 !important;
  }
  .label {
    border: 1px solid #000;
  }
  .table {
    border-collapse: collapse !important;
  }
  .table td,
  .table th {
    background-color: #fff !important;
  }
  .table-bordered th,
  .table-bordered td {
    border: 1px solid #ddd !important;
  }
}
@font-face {
  font-family: 'Glyphicons Halflings';
  src: url('../components/bootstrap/fonts/glyphicons-halflings-regular.eot');
  src: url('../components/bootstrap/fonts/glyphicons-halflings-regular.eot?#iefix') format('embedded-opentype'), url('../components/bootstrap/fonts/glyphicons-halflings-regular.woff2') format('woff2'), url('../components/bootstrap/fonts/glyphicons-halflings-regular.woff') format('woff'), url('../components/bootstrap/fonts/glyphicons-halflings-regular.ttf') format('truetype'), url('../components/bootstrap/fonts/glyphicons-halflings-regular.svg#glyphicons_halflingsregular') format('svg');
}
.glyphicon {
  position: relative;
  top: 1px;
  display: inline-block;
  font-family: 'Glyphicons Halflings';
  font-style: normal;
  font-weight: normal;
  line-height: 1;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
.glyphicon-asterisk:before {
  content: "\002a";
}
.glyphicon-plus:before {
  content: "\002b";
}
.glyphicon-euro:before,
.glyphicon-eur:before {
  content: "\20ac";
}
.glyphicon-minus:before {
  content: "\2212";
}
.glyphicon-cloud:before {
  content: "\2601";
}
.glyphicon-envelope:before {
  content: "\2709";
}
.glyphicon-pencil:before {
  content: "\270f";
}
.glyphicon-glass:before {
  content: "\e001";
}
.glyphicon-music:before {
  content: "\e002";
}
.glyphicon-search:before {
  content: "\e003";
}
.glyphicon-heart:before {
  content: "\e005";
}
.glyphicon-star:before {
  content: "\e006";
}
.glyphicon-star-empty:before {
  content: "\e007";
}
.glyphicon-user:before {
  content: "\e008";
}
.glyphicon-film:before {
  content: "\e009";
}
.glyphicon-th-large:before {
  content: "\e010";
}
.glyphicon-th:before {
  content: "\e011";
}
.glyphicon-th-list:before {
  content: "\e012";
}
.glyphicon-ok:before {
  content: "\e013";
}
.glyphicon-remove:before {
  content: "\e014";
}
.glyphicon-zoom-in:before {
  content: "\e015";
}
.glyphicon-zoom-out:before {
  content: "\e016";
}
.glyphicon-off:before {
  content: "\e017";
}
.glyphicon-signal:before {
  content: "\e018";
}
.glyphicon-cog:before {
  content: "\e019";
}
.glyphicon-trash:before {
  content: "\e020";
}
.glyphicon-home:before {
  content: "\e021";
}
.glyphicon-file:before {
  content: "\e022";
}
.glyphicon-time:before {
  content: "\e023";
}
.glyphicon-road:before {
  content: "\e024";
}
.glyphicon-download-alt:before {
  content: "\e025";
}
.glyphicon-download:before {
  content: "\e026";
}
.glyphicon-upload:before {
  content: "\e027";
}
.glyphicon-inbox:before {
  content: "\e028";
}
.glyphicon-play-circle:before {
  content: "\e029";
}
.glyphicon-repeat:before {
  content: "\e030";
}
.glyphicon-refresh:before {
  content: "\e031";
}
.glyphicon-list-alt:before {
  content: "\e032";
}
.glyphicon-lock:before {
  content: "\e033";
}
.glyphicon-flag:before {
  content: "\e034";
}
.glyphicon-headphones:before {
  content: "\e035";
}
.glyphicon-volume-off:before {
  content: "\e036";
}
.glyphicon-volume-down:before {
  content: "\e037";
}
.glyphicon-volume-up:before {
  content: "\e038";
}
.glyphicon-qrcode:before {
  content: "\e039";
}
.glyphicon-barcode:before {
  content: "\e040";
}
.glyphicon-tag:before {
  content: "\e041";
}
.glyphicon-tags:before {
  content: "\e042";
}
.glyphicon-book:before {
  content: "\e043";
}
.glyphicon-bookmark:before {
  content: "\e044";
}
.glyphicon-print:before {
  content: "\e045";
}
.glyphicon-camera:before {
  content: "\e046";
}
.glyphicon-font:before {
  content: "\e047";
}
.glyphicon-bold:before {
  content: "\e048";
}
.glyphicon-italic:before {
  content: "\e049";
}
.glyphicon-text-height:before {
  content: "\e050";
}
.glyphicon-text-width:before {
  content: "\e051";
}
.glyphicon-align-left:before {
  content: "\e052";
}
.glyphicon-align-center:before {
  content: "\e053";
}
.glyphicon-align-right:before {
  content: "\e054";
}
.glyphicon-align-justify:before {
  content: "\e055";
}
.glyphicon-list:before {
  content: "\e056";
}
.glyphicon-indent-left:before {
  content: "\e057";
}
.glyphicon-indent-right:before {
  content: "\e058";
}
.glyphicon-facetime-video:before {
  content: "\e059";
}
.glyphicon-picture:before {
  content: "\e060";
}
.glyphicon-map-marker:before {
  content: "\e062";
}
.glyphicon-adjust:before {
  content: "\e063";
}
.glyphicon-tint:before {
  content: "\e064";
}
.glyphicon-edit:before {
  content: "\e065";
}
.glyphicon-share:before {
  content: "\e066";
}
.glyphicon-check:before {
  content: "\e067";
}
.glyphicon-move:before {
  content: "\e068";
}
.glyphicon-step-backward:before {
  content: "\e069";
}
.glyphicon-fast-backward:before {
  content: "\e070";
}
.glyphicon-backward:before {
  content: "\e071";
}
.glyphicon-play:before {
  content: "\e072";
}
.glyphicon-pause:before {
  content: "\e073";
}
.glyphicon-stop:before {
  content: "\e074";
}
.glyphicon-forward:before {
  content: "\e075";
}
.glyphicon-fast-forward:before {
  content: "\e076";
}
.glyphicon-step-forward:before {
  content: "\e077";
}
.glyphicon-eject:before {
  content: "\e078";
}
.glyphicon-chevron-left:before {
  content: "\e079";
}
.glyphicon-chevron-right:before {
  content: "\e080";
}
.glyphicon-plus-sign:before {
  content: "\e081";
}
.glyphicon-minus-sign:before {
  content: "\e082";
}
.glyphicon-remove-sign:before {
  content: "\e083";
}
.glyphicon-ok-sign:before {
  content: "\e084";
}
.glyphicon-question-sign:before {
  content: "\e085";
}
.glyphicon-info-sign:before {
  content: "\e086";
}
.glyphicon-screenshot:before {
  content: "\e087";
}
.glyphicon-remove-circle:before {
  content: "\e088";
}
.glyphicon-ok-circle:before {
  content: "\e089";
}
.glyphicon-ban-circle:before {
  content: "\e090";
}
.glyphicon-arrow-left:before {
  content: "\e091";
}
.glyphicon-arrow-right:before {
  content: "\e092";
}
.glyphicon-arrow-up:before {
  content: "\e093";
}
.glyphicon-arrow-down:before {
  content: "\e094";
}
.glyphicon-share-alt:before {
  content: "\e095";
}
.glyphicon-resize-full:before {
  content: "\e096";
}
.glyphicon-resize-small:before {
  content: "\e097";
}
.glyphicon-exclamation-sign:before {
  content: "\e101";
}
.glyphicon-gift:before {
  content: "\e102";
}
.glyphicon-leaf:before {
  content: "\e103";
}
.glyphicon-fire:before {
  content: "\e104";
}
.glyphicon-eye-open:before {
  content: "\e105";
}
.glyphicon-eye-close:before {
  content: "\e106";
}
.glyphicon-warning-sign:before {
  content: "\e107";
}
.glyphicon-plane:before {
  content: "\e108";
}
.glyphicon-calendar:before {
  content: "\e109";
}
.glyphicon-random:before {
  content: "\e110";
}
.glyphicon-comment:before {
  content: "\e111";
}
.glyphicon-magnet:before {
  content: "\e112";
}
.glyphicon-chevron-up:before {
  content: "\e113";
}
.glyphicon-chevron-down:before {
  content: "\e114";
}
.glyphicon-retweet:before {
  content: "\e115";
}
.glyphicon-shopping-cart:before {
  content: "\e116";
}
.glyphicon-folder-close:before {
  content: "\e117";
}
.glyphicon-folder-open:before {
  content: "\e118";
}
.glyphicon-resize-vertical:before {
  content: "\e119";
}
.glyphicon-resize-horizontal:before {
  content: "\e120";
}
.glyphicon-hdd:before {
  content: "\e121";
}
.glyphicon-bullhorn:before {
  content: "\e122";
}
.glyphicon-bell:before {
  content: "\e123";
}
.glyphicon-certificate:before {
  content: "\e124";
}
.glyphicon-thumbs-up:before {
  content: "\e125";
}
.glyphicon-thumbs-down:before {
  content: "\e126";
}
.glyphicon-hand-right:before {
  content: "\e127";
}
.glyphicon-hand-left:before {
  content: "\e128";
}
.glyphicon-hand-up:before {
  content: "\e129";
}
.glyphicon-hand-down:before {
  content: "\e130";
}
.glyphicon-circle-arrow-right:before {
  content: "\e131";
}
.glyphicon-circle-arrow-left:before {
  content: "\e132";
}
.glyphicon-circle-arrow-up:before {
  content: "\e133";
}
.glyphicon-circle-arrow-down:before {
  content: "\e134";
}
.glyphicon-globe:before {
  content: "\e135";
}
.glyphicon-wrench:before {
  content: "\e136";
}
.glyphicon-tasks:before {
  content: "\e137";
}
.glyphicon-filter:before {
  content: "\e138";
}
.glyphicon-briefcase:before {
  content: "\e139";
}
.glyphicon-fullscreen:before {
  content: "\e140";
}
.glyphicon-dashboard:before {
  content: "\e141";
}
.glyphicon-paperclip:before {
  content: "\e142";
}
.glyphicon-heart-empty:before {
  content: "\e143";
}
.glyphicon-link:before {
  content: "\e144";
}
.glyphicon-phone:before {
  content: "\e145";
}
.glyphicon-pushpin:before {
  content: "\e146";
}
.glyphicon-usd:before {
  content: "\e148";
}
.glyphicon-gbp:before {
  content: "\e149";
}
.glyphicon-sort:before {
  content: "\e150";
}
.glyphicon-sort-by-alphabet:before {
  content: "\e151";
}
.glyphicon-sort-by-alphabet-alt:before {
  content: "\e152";
}
.glyphicon-sort-by-order:before {
  content: "\e153";
}
.glyphicon-sort-by-order-alt:before {
  content: "\e154";
}
.glyphicon-sort-by-attributes:before {
  content: "\e155";
}
.glyphicon-sort-by-attributes-alt:before {
  content: "\e156";
}
.glyphicon-unchecked:before {
  content: "\e157";
}
.glyphicon-expand:before {
  content: "\e158";
}
.glyphicon-collapse-down:before {
  content: "\e159";
}
.glyphicon-collapse-up:before {
  content: "\e160";
}
.glyphicon-log-in:before {
  content: "\e161";
}
.glyphicon-flash:before {
  content: "\e162";
}
.glyphicon-log-out:before {
  content: "\e163";
}
.glyphicon-new-window:before {
  content: "\e164";
}
.glyphicon-record:before {
  content: "\e165";
}
.glyphicon-save:before {
  content: "\e166";
}
.glyphicon-open:before {
  content: "\e167";
}
.glyphicon-saved:before {
  content: "\e168";
}
.glyphicon-import:before {
  content: "\e169";
}
.glyphicon-export:before {
  content: "\e170";
}
.glyphicon-send:before {
  content: "\e171";
}
.glyphicon-floppy-disk:before {
  content: "\e172";
}
.glyphicon-floppy-saved:before {
  content: "\e173";
}
.glyphicon-floppy-remove:before {
  content: "\e174";
}
.glyphicon-floppy-save:before {
  content: "\e175";
}
.glyphicon-floppy-open:before {
  content: "\e176";
}
.glyphicon-credit-card:before {
  content: "\e177";
}
.glyphicon-transfer:before {
  content: "\e178";
}
.glyphicon-cutlery:before {
  content: "\e179";
}
.glyphicon-header:before {
  content: "\e180";
}
.glyphicon-compressed:before {
  content: "\e181";
}
.glyphicon-earphone:before {
  content: "\e182";
}
.glyphicon-phone-alt:before {
  content: "\e183";
}
.glyphicon-tower:before {
  content: "\e184";
}
.glyphicon-stats:before {
  content: "\e185";
}
.glyphicon-sd-video:before {
  content: "\e186";
}
.glyphicon-hd-video:before {
  content: "\e187";
}
.glyphicon-subtitles:before {
  content: "\e188";
}
.glyphicon-sound-stereo:before {
  content: "\e189";
}
.glyphicon-sound-dolby:before {
  content: "\e190";
}
.glyphicon-sound-5-1:before {
  content: "\e191";
}
.glyphicon-sound-6-1:before {
  content: "\e192";
}
.glyphicon-sound-7-1:before {
  content: "\e193";
}
.glyphicon-copyright-mark:before {
  content: "\e194";
}
.glyphicon-registration-mark:before {
  content: "\e195";
}
.glyphicon-cloud-download:before {
  content: "\e197";
}
.glyphicon-cloud-upload:before {
  content: "\e198";
}
.glyphicon-tree-conifer:before {
  content: "\e199";
}
.glyphicon-tree-deciduous:before {
  content: "\e200";
}
.glyphicon-cd:before {
  content: "\e201";
}
.glyphicon-save-file:before {
  content: "\e202";
}
.glyphicon-open-file:before {
  content: "\e203";
}
.glyphicon-level-up:before {
  content: "\e204";
}
.glyphicon-copy:before {
  content: "\e205";
}
.glyphicon-paste:before {
  content: "\e206";
}
.glyphicon-alert:before {
  content: "\e209";
}
.glyphicon-equalizer:before {
  content: "\e210";
}
.glyphicon-king:before {
  content: "\e211";
}
.glyphicon-queen:before {
  content: "\e212";
}
.glyphicon-pawn:before {
  content: "\e213";
}
.glyphicon-bishop:before {
  content: "\e214";
}
.glyphicon-knight:before {
  content: "\e215";
}
.glyphicon-baby-formula:before {
  content: "\e216";
}
.glyphicon-tent:before {
  content: "\26fa";
}
.glyphicon-blackboard:before {
  content: "\e218";
}
.glyphicon-bed:before {
  content: "\e219";
}
.glyphicon-apple:before {
  content: "\f8ff";
}
.glyphicon-erase:before {
  content: "\e221";
}
.glyphicon-hourglass:before {
  content: "\231b";
}
.glyphicon-lamp:before {
  content: "\e223";
}
.glyphicon-duplicate:before {
  content: "\e224";
}
.glyphicon-piggy-bank:before {
  content: "\e225";
}
.glyphicon-scissors:before {
  content: "\e226";
}
.glyphicon-bitcoin:before {
  content: "\e227";
}
.glyphicon-btc:before {
  content: "\e227";
}
.glyphicon-xbt:before {
  content: "\e227";
}
.glyphicon-yen:before {
  content: "\00a5";
}
.glyphicon-jpy:before {
  content: "\00a5";
}
.glyphicon-ruble:before {
  content: "\20bd";
}
.glyphicon-rub:before {
  content: "\20bd";
}
.glyphicon-scale:before {
  content: "\e230";
}
.glyphicon-ice-lolly:before {
  content: "\e231";
}
.glyphicon-ice-lolly-tasted:before {
  content: "\e232";
}
.glyphicon-education:before {
  content: "\e233";
}
.glyphicon-option-horizontal:before {
  content: "\e234";
}
.glyphicon-option-vertical:before {
  content: "\e235";
}
.glyphicon-menu-hamburger:before {
  content: "\e236";
}
.glyphicon-modal-window:before {
  content: "\e237";
}
.glyphicon-oil:before {
  content: "\e238";
}
.glyphicon-grain:before {
  content: "\e239";
}
.glyphicon-sunglasses:before {
  content: "\e240";
}
.glyphicon-text-size:before {
  content: "\e241";
}
.glyphicon-text-color:before {
  content: "\e242";
}
.glyphicon-text-background:before {
  content: "\e243";
}
.glyphicon-object-align-top:before {
  content: "\e244";
}
.glyphicon-object-align-bottom:before {
  content: "\e245";
}
.glyphicon-object-align-horizontal:before {
  content: "\e246";
}
.glyphicon-object-align-left:before {
  content: "\e247";
}
.glyphicon-object-align-vertical:before {
  content: "\e248";
}
.glyphicon-object-align-right:before {
  content: "\e249";
}
.glyphicon-triangle-right:before {
  content: "\e250";
}
.glyphicon-triangle-left:before {
  content: "\e251";
}
.glyphicon-triangle-bottom:before {
  content: "\e252";
}
.glyphicon-triangle-top:before {
  content: "\e253";
}
.glyphicon-console:before {
  content: "\e254";
}
.glyphicon-superscript:before {
  content: "\e255";
}
.glyphicon-subscript:before {
  content: "\e256";
}
.glyphicon-menu-left:before {
  content: "\e257";
}
.glyphicon-menu-right:before {
  content: "\e258";
}
.glyphicon-menu-down:before {
  content: "\e259";
}
.glyphicon-menu-up:before {
  content: "\e260";
}
* {
  -webkit-box-sizing: border-box;
  -moz-box-sizing: border-box;
  box-sizing: border-box;
}
*:before,
*:after {
  -webkit-box-sizing: border-box;
  -moz-box-sizing: border-box;
  box-sizing: border-box;
}
html {
  font-size: 10px;
  -webkit-tap-highlight-color: rgba(0, 0, 0, 0);
}
body {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
  font-size: 13px;
  line-height: 1.42857143;
  color: #000;
  background-color: #fff;
}
input,
button,
select,
textarea {
  font-family: inherit;
  font-size: inherit;
  line-height: inherit;
}
a {
  color: #337ab7;
  text-decoration: none;
}
a:hover,
a:focus {
  color: #23527c;
  text-decoration: underline;
}
a:focus {
  outline: 5px auto -webkit-focus-ring-color;
  outline-offset: -2px;
}
figure {
  margin: 0;
}
img {
  vertical-align: middle;
}
.img-responsive,
.thumbnail > img,
.thumbnail a > img,
.carousel-inner > .item > img,
.carousel-inner > .item > a > img {
  display: block;
  max-width: 100%;
  height: auto;
}
.img-rounded {
  border-radius: 3px;
}
.img-thumbnail {
  padding: 4px;
  line-height: 1.42857143;
  background-color: #fff;
  border: 1px solid #ddd;
  border-radius: 2px;
  -webkit-transition: all 0.2s ease-in-out;
  -o-transition: all 0.2s ease-in-out;
  transition: all 0.2s ease-in-out;
  display: inline-block;
  max-width: 100%;
  height: auto;
}
.img-circle {
  border-radius: 50%;
}
hr {
  margin-top: 18px;
  margin-bottom: 18px;
  border: 0;
  border-top: 1px solid #eeeeee;
}
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  margin: -1px;
  padding: 0;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  border: 0;
}
.sr-only-focusable:active,
.sr-only-focusable:focus {
  position: static;
  width: auto;
  height: auto;
  margin: 0;
  overflow: visible;
  clip: auto;
}
[role="button"] {
  cursor: pointer;
}
h1,
h2,
h3,
h4,
h5,
h6,
.h1,
.h2,
.h3,
.h4,
.h5,
.h6 {
  font-family: inherit;
  font-weight: 500;
  line-height: 1.1;
  color: inherit;
}
h1 small,
h2 small,
h3 small,
h4 small,
h5 small,
h6 small,
.h1 small,
.h2 small,
.h3 small,
.h4 small,
.h5 small,
.h6 small,
h1 .small,
h2 .small,
h3 .small,
h4 .small,
h5 .small,
h6 .small,
.h1 .small,
.h2 .small,
.h3 .small,
.h4 .small,
.h5 .small,
.h6 .small {
  font-weight: normal;
  line-height: 1;
  color: #777777;
}
h1,
.h1,
h2,
.h2,
h3,
.h3 {
  margin-top: 18px;
  margin-bottom: 9px;
}
h1 small,
.h1 small,
h2 small,
.h2 small,
h3 small,
.h3 small,
h1 .small,
.h1 .small,
h2 .small,
.h2 .small,
h3 .small,
.h3 .small {
  font-size: 65%;
}
h4,
.h4,
h5,
.h5,
h6,
.h6 {
  margin-top: 9px;
  margin-bottom: 9px;
}
h4 small,
.h4 small,
h5 small,
.h5 small,
h6 small,
.h6 small,
h4 .small,
.h4 .small,
h5 .small,
.h5 .small,
h6 .small,
.h6 .small {
  font-size: 75%;
}
h1,
.h1 {
  font-size: 33px;
}
h2,
.h2 {
  font-size: 27px;
}
h3,
.h3 {
  font-size: 23px;
}
h4,
.h4 {
  font-size: 17px;
}
h5,
.h5 {
  font-size: 13px;
}
h6,
.h6 {
  font-size: 12px;
}
p {
  margin: 0 0 9px;
}
.lead {
  margin-bottom: 18px;
  font-size: 14px;
  font-weight: 300;
  line-height: 1.4;
}
@media (min-width: 768px) {
  .lead {
    font-size: 19.5px;
  }
}
small,
.small {
  font-size: 92%;
}
mark,
.mark {
  background-color: #fcf8e3;
  padding: .2em;
}
.text-left {
  text-align: left;
}
.text-right {
  text-align: right;
}
.text-center {
  text-align: center;
}
.text-justify {
  text-align: justify;
}
.text-nowrap {
  white-space: nowrap;
}
.text-lowercase {
  text-transform: lowercase;
}
.text-uppercase {
  text-transform: uppercase;
}
.text-capitalize {
  text-transform: capitalize;
}
.text-muted {
  color: #777777;
}
.text-primary {
  color: #337ab7;
}
a.text-primary:hover,
a.text-primary:focus {
  color: #286090;
}
.text-success {
  color: #3c763d;
}
a.text-success:hover,
a.text-success:focus {
  color: #2b542c;
}
.text-info {
  color: #31708f;
}
a.text-info:hover,
a.text-info:focus {
  color: #245269;
}
.text-warning {
  color: #8a6d3b;
}
a.text-warning:hover,
a.text-warning:focus {
  color: #66512c;
}
.text-danger {
  color: #a94442;
}
a.text-danger:hover,
a.text-danger:focus {
  color: #843534;
}
.bg-primary {
  color: #fff;
  background-color: #337ab7;
}
a.bg-primary:hover,
a.bg-primary:focus {
  background-color: #286090;
}
.bg-success {
  background-color: #dff0d8;
}
a.bg-success:hover,
a.bg-success:focus {
  background-color: #c1e2b3;
}
.bg-info {
  background-color: #d9edf7;
}
a.bg-info:hover,
a.bg-info:focus {
  background-color: #afd9ee;
}
.bg-warning {
  background-color: #fcf8e3;
}
a.bg-warning:hover,
a.bg-warning:focus {
  background-color: #f7ecb5;
}
.bg-danger {
  background-color: #f2dede;
}
a.bg-danger:hover,
a.bg-danger:focus {
  background-color: #e4b9b9;
}
.page-header {
  padding-bottom: 8px;
  margin: 36px 0 18px;
  border-bottom: 1px solid #eeeeee;
}
ul,
ol {
  margin-top: 0;
  margin-bottom: 9px;
}
ul ul,
ol ul,
ul ol,
ol ol {
  margin-bottom: 0;
}
.list-unstyled {
  padding-left: 0;
  list-style: none;
}
.list-inline {
  padding-left: 0;
  list-style: none;
  margin-left: -5px;
}
.list-inline > li {
  display: inline-block;
  padding-left: 5px;
  padding-right: 5px;
}
dl {
  margin-top: 0;
  margin-bottom: 18px;
}
dt,
dd {
  line-height: 1.42857143;
}
dt {
  font-weight: bold;
}
dd {
  margin-left: 0;
}
@media (min-width: 541px) {
  .dl-horizontal dt {
    float: left;
    width: 160px;
    clear: left;
    text-align: right;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }
  .dl-horizontal dd {
    margin-left: 180px;
  }
}
abbr[title],
abbr[data-original-title] {
  cursor: help;
  border-bottom: 1px dotted #777777;
}
.initialism {
  font-size: 90%;
  text-transform: uppercase;
}
blockquote {
  padding: 9px 18px;
  margin: 0 0 18px;
  font-size: inherit;
  border-left: 5px solid #eeeeee;
}
blockquote p:last-child,
blockquote ul:last-child,
blockquote ol:last-child {
  margin-bottom: 0;
}
blockquote footer,
blockquote small,
blockquote .small {
  display: block;
  font-size: 80%;
  line-height: 1.42857143;
  color: #777777;
}
blockquote footer:before,
blockquote small:before,
blockquote .small:before {
  content: '\2014 \00A0';
}
.blockquote-reverse,
blockquote.pull-right {
  padding-right: 15px;
  padding-left: 0;
  border-right: 5px solid #eeeeee;
  border-left: 0;
  text-align: right;
}
.blockquote-reverse footer:before,
blockquote.pull-right footer:before,
.blockquote-reverse small:before,
blockquote.pull-right small:before,
.blockquote-reverse .small:before,
blockquote.pull-right .small:before {
  content: '';
}
.blockquote-reverse footer:after,
blockquote.pull-right footer:after,
.blockquote-reverse small:after,
blockquote.pull-right small:after,
.blockquote-reverse .small:after,
blockquote.pull-right .small:after {
  content: '\00A0 \2014';
}
address {
  margin-bottom: 18px;
  font-style: normal;
  line-height: 1.42857143;
}
code,
kbd,
pre,
samp {
  font-family: monospace;
}
code {
  padding: 2px 4px;
  font-size: 90%;
  color: #c7254e;
  background-color: #f9f2f4;
  border-radius: 2px;
}
kbd {
  padding: 2px 4px;
  font-size: 90%;
  color: #888;
  background-color: transparent;
  border-radius: 1px;
  box-shadow: inset 0 -1px 0 rgba(0, 0, 0, 0.25);
}
kbd kbd {
  padding: 0;
  font-size: 100%;
  font-weight: bold;
  box-shadow: none;
}
pre {
  display: block;
  padding: 8.5px;
  margin: 0 0 9px;
  font-size: 12px;
  line-height: 1.42857143;
  word-break: break-all;
  word-wrap: break-word;
  color: #333333;
  background-color: #f5f5f5;
  border: 1px solid #ccc;
  border-radius: 2px;
}
pre code {
  padding: 0;
  font-size: inherit;
  color: inherit;
  white-space: pre-wrap;
  background-color: transparent;
  border-radius: 0;
}
.pre-scrollable {
  max-height: 340px;
  overflow-y: scroll;
}
.container {
  margin-right: auto;
  margin-left: auto;
  padding-left: 0px;
  padding-right: 0px;
}
@media (min-width: 768px) {
  .container {
    width: 768px;
  }
}
@media (min-width: 992px) {
  .container {
    width: 940px;
  }
}
@media (min-width: 1200px) {
  .container {
    width: 1140px;
  }
}
.container-fluid {
  margin-right: auto;
  margin-left: auto;
  padding-left: 0px;
  padding-right: 0px;
}
.row {
  margin-left: 0px;
  margin-right: 0px;
}
.col-xs-1, .col-sm-1, .col-md-1, .col-lg-1, .col-xs-2, .col-sm-2, .col-md-2, .col-lg-2, .col-xs-3, .col-sm-3, .col-md-3, .col-lg-3, .col-xs-4, .col-sm-4, .col-md-4, .col-lg-4, .col-xs-5, .col-sm-5, .col-md-5, .col-lg-5, .col-xs-6, .col-sm-6, .col-md-6, .col-lg-6, .col-xs-7, .col-sm-7, .col-md-7, .col-lg-7, .col-xs-8, .col-sm-8, .col-md-8, .col-lg-8, .col-xs-9, .col-sm-9, .col-md-9, .col-lg-9, .col-xs-10, .col-sm-10, .col-md-10, .col-lg-10, .col-xs-11, .col-sm-11, .col-md-11, .col-lg-11, .col-xs-12, .col-sm-12, .col-md-12, .col-lg-12 {
  position: relative;
  min-height: 1px;
  padding-left: 0px;
  padding-right: 0px;
}
.col-xs-1, .col-xs-2, .col-xs-3, .col-xs-4, .col-xs-5, .col-xs-6, .col-xs-7, .col-xs-8, .col-xs-9, .col-xs-10, .col-xs-11, .col-xs-12 {
  float: left;
}
.col-xs-12 {
  width: 100%;
}
.col-xs-11 {
  width: 91.66666667%;
}
.col-xs-10 {
  width: 83.33333333%;
}
.col-xs-9 {
  width: 75%;
}
.col-xs-8 {
  width: 66.66666667%;
}
.col-xs-7 {
  width: 58.33333333%;
}
.col-xs-6 {
  width: 50%;
}
.col-xs-5 {
  width: 41.66666667%;
}
.col-xs-4 {
  width: 33.33333333%;
}
.col-xs-3 {
  width: 25%;
}
.col-xs-2 {
  width: 16.66666667%;
}
.col-xs-1 {
  width: 8.33333333%;
}
.col-xs-pull-12 {
  right: 100%;
}
.col-xs-pull-11 {
  right: 91.66666667%;
}
.col-xs-pull-10 {
  right: 83.33333333%;
}
.col-xs-pull-9 {
  right: 75%;
}
.col-xs-pull-8 {
  right: 66.66666667%;
}
.col-xs-pull-7 {
  right: 58.33333333%;
}
.col-xs-pull-6 {
  right: 50%;
}
.col-xs-pull-5 {
  right: 41.66666667%;
}
.col-xs-pull-4 {
  right: 33.33333333%;
}
.col-xs-pull-3 {
  right: 25%;
}
.col-xs-pull-2 {
  right: 16.66666667%;
}
.col-xs-pull-1 {
  right: 8.33333333%;
}
.col-xs-pull-0 {
  right: auto;
}
.col-xs-push-12 {
  left: 100%;
}
.col-xs-push-11 {
  left: 91.66666667%;
}
.col-xs-push-10 {
  left: 83.33333333%;
}
.col-xs-push-9 {
  left: 75%;
}
.col-xs-push-8 {
  left: 66.66666667%;
}
.col-xs-push-7 {
  left: 58.33333333%;
}
.col-xs-push-6 {
  left: 50%;
}
.col-xs-push-5 {
  left: 41.66666667%;
}
.col-xs-push-4 {
  left: 33.33333333%;
}
.col-xs-push-3 {
  left: 25%;
}
.col-xs-push-2 {
  left: 16.66666667%;
}
.col-xs-push-1 {
  left: 8.33333333%;
}
.col-xs-push-0 {
  left: auto;
}
.col-xs-offset-12 {
  margin-left: 100%;
}
.col-xs-offset-11 {
  margin-left: 91.66666667%;
}
.col-xs-offset-10 {
  margin-left: 83.33333333%;
}
.col-xs-offset-9 {
  margin-left: 75%;
}
.col-xs-offset-8 {
  margin-left: 66.66666667%;
}
.col-xs-offset-7 {
  margin-left: 58.33333333%;
}
.col-xs-offset-6 {
  margin-left: 50%;
}
.col-xs-offset-5 {
  margin-left: 41.66666667%;
}
.col-xs-offset-4 {
  margin-left: 33.33333333%;
}
.col-xs-offset-3 {
  margin-left: 25%;
}
.col-xs-offset-2 {
  margin-left: 16.66666667%;
}
.col-xs-offset-1 {
  margin-left: 8.33333333%;
}
.col-xs-offset-0 {
  margin-left: 0%;
}
@media (min-width: 768px) {
  .col-sm-1, .col-sm-2, .col-sm-3, .col-sm-4, .col-sm-5, .col-sm-6, .col-sm-7, .col-sm-8, .col-sm-9, .col-sm-10, .col-sm-11, .col-sm-12 {
    float: left;
  }
  .col-sm-12 {
    width: 100%;
  }
  .col-sm-11 {
    width: 91.66666667%;
  }
  .col-sm-10 {
    width: 83.33333333%;
  }
  .col-sm-9 {
    width: 75%;
  }
  .col-sm-8 {
    width: 66.66666667%;
  }
  .col-sm-7 {
    width: 58.33333333%;
  }
  .col-sm-6 {
    width: 50%;
  }
  .col-sm-5 {
    width: 41.66666667%;
  }
  .col-sm-4 {
    width: 33.33333333%;
  }
  .col-sm-3 {
    width: 25%;
  }
  .col-sm-2 {
    width: 16.66666667%;
  }
  .col-sm-1 {
    width: 8.33333333%;
  }
  .col-sm-pull-12 {
    right: 100%;
  }
  .col-sm-pull-11 {
    right: 91.66666667%;
  }
  .col-sm-pull-10 {
    right: 83.33333333%;
  }
  .col-sm-pull-9 {
    right: 75%;
  }
  .col-sm-pull-8 {
    right: 66.66666667%;
  }
  .col-sm-pull-7 {
    right: 58.33333333%;
  }
  .col-sm-pull-6 {
    right: 50%;
  }
  .col-sm-pull-5 {
    right: 41.66666667%;
  }
  .col-sm-pull-4 {
    right: 33.33333333%;
  }
  .col-sm-pull-3 {
    right: 25%;
  }
  .col-sm-pull-2 {
    right: 16.66666667%;
  }
  .col-sm-pull-1 {
    right: 8.33333333%;
  }
  .col-sm-pull-0 {
    right: auto;
  }
  .col-sm-push-12 {
    left: 100%;
  }
  .col-sm-push-11 {
    left: 91.66666667%;
  }
  .col-sm-push-10 {
    left: 83.33333333%;
  }
  .col-sm-push-9 {
    left: 75%;
  }
  .col-sm-push-8 {
    left: 66.66666667%;
  }
  .col-sm-push-7 {
    left: 58.33333333%;
  }
  .col-sm-push-6 {
    left: 50%;
  }
  .col-sm-push-5 {
    left: 41.66666667%;
  }
  .col-sm-push-4 {
    left: 33.33333333%;
  }
  .col-sm-push-3 {
    left: 25%;
  }
  .col-sm-push-2 {
    left: 16.66666667%;
  }
  .col-sm-push-1 {
    left: 8.33333333%;
  }
  .col-sm-push-0 {
    left: auto;
  }
  .col-sm-offset-12 {
    margin-left: 100%;
  }
  .col-sm-offset-11 {
    margin-left: 91.66666667%;
  }
  .col-sm-offset-10 {
    margin-left: 83.33333333%;
  }
  .col-sm-offset-9 {
    margin-left: 75%;
  }
  .col-sm-offset-8 {
    margin-left: 66.66666667%;
  }
  .col-sm-offset-7 {
    margin-left: 58.33333333%;
  }
  .col-sm-offset-6 {
    margin-left: 50%;
  }
  .col-sm-offset-5 {
    margin-left: 41.66666667%;
  }
  .col-sm-offset-4 {
    margin-left: 33.33333333%;
  }
  .col-sm-offset-3 {
    margin-left: 25%;
  }
  .col-sm-offset-2 {
    margin-left: 16.66666667%;
  }
  .col-sm-offset-1 {
    margin-left: 8.33333333%;
  }
  .col-sm-offset-0 {
    margin-left: 0%;
  }
}
@media (min-width: 992px) {
  .col-md-1, .col-md-2, .col-md-3, .col-md-4, .col-md-5, .col-md-6, .col-md-7, .col-md-8, .col-md-9, .col-md-10, .col-md-11, .col-md-12 {
    float: left;
  }
  .col-md-12 {
    width: 100%;
  }
  .col-md-11 {
    width: 91.66666667%;
  }
  .col-md-10 {
    width: 83.33333333%;
  }
  .col-md-9 {
    width: 75%;
  }
  .col-md-8 {
    width: 66.66666667%;
  }
  .col-md-7 {
    width: 58.33333333%;
  }
  .col-md-6 {
    width: 50%;
  }
  .col-md-5 {
    width: 41.66666667%;
  }
  .col-md-4 {
    width: 33.33333333%;
  }
  .col-md-3 {
    width: 25%;
  }
  .col-md-2 {
    width: 16.66666667%;
  }
  .col-md-1 {
    width: 8.33333333%;
  }
  .col-md-pull-12 {
    right: 100%;
  }
  .col-md-pull-11 {
    right: 91.66666667%;
  }
  .col-md-pull-10 {
    right: 83.33333333%;
  }
  .col-md-pull-9 {
    right: 75%;
  }
  .col-md-pull-8 {
    right: 66.66666667%;
  }
  .col-md-pull-7 {
    right: 58.33333333%;
  }
  .col-md-pull-6 {
    right: 50%;
  }
  .col-md-pull-5 {
    right: 41.66666667%;
  }
  .col-md-pull-4 {
    right: 33.33333333%;
  }
  .col-md-pull-3 {
    right: 25%;
  }
  .col-md-pull-2 {
    right: 16.66666667%;
  }
  .col-md-pull-1 {
    right: 8.33333333%;
  }
  .col-md-pull-0 {
    right: auto;
  }
  .col-md-push-12 {
    left: 100%;
  }
  .col-md-push-11 {
    left: 91.66666667%;
  }
  .col-md-push-10 {
    left: 83.33333333%;
  }
  .col-md-push-9 {
    left: 75%;
  }
  .col-md-push-8 {
    left: 66.66666667%;
  }
  .col-md-push-7 {
    left: 58.33333333%;
  }
  .col-md-push-6 {
    left: 50%;
  }
  .col-md-push-5 {
    left: 41.66666667%;
  }
  .col-md-push-4 {
    left: 33.33333333%;
  }
  .col-md-push-3 {
    left: 25%;
  }
  .col-md-push-2 {
    left: 16.66666667%;
  }
  .col-md-push-1 {
    left: 8.33333333%;
  }
  .col-md-push-0 {
    left: auto;
  }
  .col-md-offset-12 {
    margin-left: 100%;
  }
  .col-md-offset-11 {
    margin-left: 91.66666667%;
  }
  .col-md-offset-10 {
    margin-left: 83.33333333%;
  }
  .col-md-offset-9 {
    margin-left: 75%;
  }
  .col-md-offset-8 {
    margin-left: 66.66666667%;
  }
  .col-md-offset-7 {
    margin-left: 58.33333333%;
  }
  .col-md-offset-6 {
    margin-left: 50%;
  }
  .col-md-offset-5 {
    margin-left: 41.66666667%;
  }
  .col-md-offset-4 {
    margin-left: 33.33333333%;
  }
  .col-md-offset-3 {
    margin-left: 25%;
  }
  .col-md-offset-2 {
    margin-left: 16.66666667%;
  }
  .col-md-offset-1 {
    margin-left: 8.33333333%;
  }
  .col-md-offset-0 {
    margin-left: 0%;
  }
}
@media (min-width: 1200px) {
  .col-lg-1, .col-lg-2, .col-lg-3, .col-lg-4, .col-lg-5, .col-lg-6, .col-lg-7, .col-lg-8, .col-lg-9, .col-lg-10, .col-lg-11, .col-lg-12 {
    float: left;
  }
  .col-lg-12 {
    width: 100%;
  }
  .col-lg-11 {
    width: 91.66666667%;
  }
  .col-lg-10 {
    width: 83.33333333%;
  }
  .col-lg-9 {
    width: 75%;
  }
  .col-lg-8 {
    width: 66.66666667%;
  }
  .col-lg-7 {
    width: 58.33333333%;
  }
  .col-lg-6 {
    width: 50%;
  }
  .col-lg-5 {
    width: 41.66666667%;
  }
  .col-lg-4 {
    width: 33.33333333%;
  }
  .col-lg-3 {
    width: 25%;
  }
  .col-lg-2 {
    width: 16.66666667%;
  }
  .col-lg-1 {
    width: 8.33333333%;
  }
  .col-lg-pull-12 {
    right: 100%;
  }
  .col-lg-pull-11 {
    right: 91.66666667%;
  }
  .col-lg-pull-10 {
    right: 83.33333333%;
  }
  .col-lg-pull-9 {
    right: 75%;
  }
  .col-lg-pull-8 {
    right: 66.66666667%;
  }
  .col-lg-pull-7 {
    right: 58.33333333%;
  }
  .col-lg-pull-6 {
    right: 50%;
  }
  .col-lg-pull-5 {
    right: 41.66666667%;
  }
  .col-lg-pull-4 {
    right: 33.33333333%;
  }
  .col-lg-pull-3 {
    right: 25%;
  }
  .col-lg-pull-2 {
    right: 16.66666667%;
  }
  .col-lg-pull-1 {
    right: 8.33333333%;
  }
  .col-lg-pull-0 {
    right: auto;
  }
  .col-lg-push-12 {
    left: 100%;
  }
  .col-lg-push-11 {
    left: 91.66666667%;
  }
  .col-lg-push-10 {
    left: 83.33333333%;
  }
  .col-lg-push-9 {
    left: 75%;
  }
  .col-lg-push-8 {
    left: 66.66666667%;
  }
  .col-lg-push-7 {
    left: 58.33333333%;
  }
  .col-lg-push-6 {
    left: 50%;
  }
  .col-lg-push-5 {
    left: 41.66666667%;
  }
  .col-lg-push-4 {
    left: 33.33333333%;
  }
  .col-lg-push-3 {
    left: 25%;
  }
  .col-lg-push-2 {
    left: 16.66666667%;
  }
  .col-lg-push-1 {
    left: 8.33333333%;
  }
  .col-lg-push-0 {
    left: auto;
  }
  .col-lg-offset-12 {
    margin-left: 100%;
  }
  .col-lg-offset-11 {
    margin-left: 91.66666667%;
  }
  .col-lg-offset-10 {
    margin-left: 83.33333333%;
  }
  .col-lg-offset-9 {
    margin-left: 75%;
  }
  .col-lg-offset-8 {
    margin-left: 66.66666667%;
  }
  .col-lg-offset-7 {
    margin-left: 58.33333333%;
  }
  .col-lg-offset-6 {
    margin-left: 50%;
  }
  .col-lg-offset-5 {
    margin-left: 41.66666667%;
  }
  .col-lg-offset-4 {
    margin-left: 33.33333333%;
  }
  .col-lg-offset-3 {
    margin-left: 25%;
  }
  .col-lg-offset-2 {
    margin-left: 16.66666667%;
  }
  .col-lg-offset-1 {
    margin-left: 8.33333333%;
  }
  .col-lg-offset-0 {
    margin-left: 0%;
  }
}
table {
  background-color: transparent;
}
caption {
  padding-top: 8px;
  padding-bottom: 8px;
  color: #777777;
  text-align: left;
}
th {
  text-align: left;
}
.table {
  width: 100%;
  max-width: 100%;
  margin-bottom: 18px;
}
.table > thead > tr > th,
.table > tbody > tr > th,
.table > tfoot > tr > th,
.table > thead > tr > td,
.table > tbody > tr > td,
.table > tfoot > tr > td {
  padding: 8px;
  line-height: 1.42857143;
  vertical-align: top;
  border-top: 1px solid #ddd;
}
.table > thead > tr > th {
  vertical-align: bottom;
  border-bottom: 2px solid #ddd;
}
.table > caption + thead > tr:first-child > th,
.table > colgroup + thead > tr:first-child > th,
.table > thead:first-child > tr:first-child > th,
.table > caption + thead > tr:first-child > td,
.table > colgroup + thead > tr:first-child > td,
.table > thead:first-child > tr:first-child > td {
  border-top: 0;
}
.table > tbody + tbody {
  border-top: 2px solid #ddd;
}
.table .table {
  background-color: #fff;
}
.table-condensed > thead > tr > th,
.table-condensed > tbody > tr > th,
.table-condensed > tfoot > tr > th,
.table-condensed > thead > tr > td,
.table-condensed > tbody > tr > td,
.table-condensed > tfoot > tr > td {
  padding: 5px;
}
.table-bordered {
  border: 1px solid #ddd;
}
.table-bordered > thead > tr > th,
.table-bordered > tbody > tr > th,
.table-bordered > tfoot > tr > th,
.table-bordered > thead > tr > td,
.table-bordered > tbody > tr > td,
.table-bordered > tfoot > tr > td {
  border: 1px solid #ddd;
}
.table-bordered > thead > tr > th,
.table-bordered > thead > tr > td {
  border-bottom-width: 2px;
}
.table-striped > tbody > tr:nth-of-type(odd) {
  background-color: #f9f9f9;
}
.table-hover > tbody > tr:hover {
  background-color: #f5f5f5;
}
table col[class*="col-"] {
  position: static;
  float: none;
  display: table-column;
}
table td[class*="col-"],
table th[class*="col-"] {
  position: static;
  float: none;
  display: table-cell;
}
.table > thead > tr > td.active,
.table > tbody > tr > td.active,
.table > tfoot > tr > td.active,
.table > thead > tr > th.active,
.table > tbody > tr > th.active,
.table > tfoot > tr > th.active,
.table > thead > tr.active > td,
.table > tbody > tr.active > td,
.table > tfoot > tr.active > td,
.table > thead > tr.active > th,
.table > tbody > tr.active > th,
.table > tfoot > tr.active > th {
  background-color: #f5f5f5;
}
.table-hover > tbody > tr > td.active:hover,
.table-hover > tbody > tr > th.active:hover,
.table-hover > tbody > tr.active:hover > td,
.table-hover > tbody > tr:hover > .active,
.table-hover > tbody > tr.active:hover > th {
  background-color: #e8e8e8;
}
.table > thead > tr > td.success,
.table > tbody > tr > td.success,
.table > tfoot > tr > td.success,
.table > thead > tr > th.success,
.table > tbody > tr > th.success,
.table > tfoot > tr > th.success,
.table > thead > tr.success > td,
.table > tbody > tr.success > td,
.table > tfoot > tr.success > td,
.table > thead > tr.success > th,
.table > tbody > tr.success > th,
.table > tfoot > tr.success > th {
  background-color: #dff0d8;
}
.table-hover > tbody > tr > td.success:hover,
.table-hover > tbody > tr > th.success:hover,
.table-hover > tbody > tr.success:hover > td,
.table-hover > tbody > tr:hover > .success,
.table-hover > tbody > tr.success:hover > th {
  background-color: #d0e9c6;
}
.table > thead > tr > td.info,
.table > tbody > tr > td.info,
.table > tfoot > tr > td.info,
.table > thead > tr > th.info,
.table > tbody > tr > th.info,
.table > tfoot > tr > th.info,
.table > thead > tr.info > td,
.table > tbody > tr.info > td,
.table > tfoot > tr.info > td,
.table > thead > tr.info > th,
.table > tbody > tr.info > th,
.table > tfoot > tr.info > th {
  background-color: #d9edf7;
}
.table-hover > tbody > tr > td.info:hover,
.table-hover > tbody > tr > th.info:hover,
.table-hover > tbody > tr.info:hover > td,
.table-hover > tbody > tr:hover > .info,
.table-hover > tbody > tr.info:hover > th {
  background-color: #c4e3f3;
}
.table > thead > tr > td.warning,
.table > tbody > tr > td.warning,
.table > tfoot > tr > td.warning,
.table > thead > tr > th.warning,
.table > tbody > tr > th.warning,
.table > tfoot > tr > th.warning,
.table > thead > tr.warning > td,
.table > tbody > tr.warning > td,
.table > tfoot > tr.warning > td,
.table > thead > tr.warning > th,
.table > tbody > tr.warning > th,
.table > tfoot > tr.warning > th {
  background-color: #fcf8e3;
}
.table-hover > tbody > tr > td.warning:hover,
.table-hover > tbody > tr > th.warning:hover,
.table-hover > tbody > tr.warning:hover > td,
.table-hover > tbody > tr:hover > .warning,
.table-hover > tbody > tr.warning:hover > th {
  background-color: #faf2cc;
}
.table > thead > tr > td.danger,
.table > tbody > tr > td.danger,
.table > tfoot > tr > td.danger,
.table > thead > tr > th.danger,
.table > tbody > tr > th.danger,
.table > tfoot > tr > th.danger,
.table > thead > tr.danger > td,
.table > tbody > tr.danger > td,
.table > tfoot > tr.danger > td,
.table > thead > tr.danger > th,
.table > tbody > tr.danger > th,
.table > tfoot > tr.danger > th {
  background-color: #f2dede;
}
.table-hover > tbody > tr > td.danger:hover,
.table-hover > tbody > tr > th.danger:hover,
.table-hover > tbody > tr.danger:hover > td,
.table-hover > tbody > tr:hover > .danger,
.table-hover > tbody > tr.danger:hover > th {
  background-color: #ebcccc;
}
.table-responsive {
  overflow-x: auto;
  min-height: 0.01%;
}
@media screen and (max-width: 767px) {
  .table-responsive {
    width: 100%;
    margin-bottom: 13.5px;
    overflow-y: hidden;
    -ms-overflow-style: -ms-autohiding-scrollbar;
    border: 1px solid #ddd;
  }
  .table-responsive > .table {
    margin-bottom: 0;
  }
  .table-responsive > .table > thead > tr > th,
  .table-responsive > .table > tbody > tr > th,
  .table-responsive > .table > tfoot > tr > th,
  .table-responsive > .table > thead > tr > td,
  .table-responsive > .table > tbody > tr > td,
  .table-responsive > .table > tfoot > tr > td {
    white-space: nowrap;
  }
  .table-responsive > .table-bordered {
    border: 0;
  }
  .table-responsive > .table-bordered > thead > tr > th:first-child,
  .table-responsive > .table-bordered > tbody > tr > th:first-child,
  .table-responsive > .table-bordered > tfoot > tr > th:first-child,
  .table-responsive > .table-bordered > thead > tr > td:first-child,
  .table-responsive > .table-bordered > tbody > tr > td:first-child,
  .table-responsive > .table-bordered > tfoot > tr > td:first-child {
    border-left: 0;
  }
  .table-responsive > .table-bordered > thead > tr > th:last-child,
  .table-responsive > .table-bordered > tbody > tr > th:last-child,
  .table-responsive > .table-bordered > tfoot > tr > th:last-child,
  .table-responsive > .table-bordered > thead > tr > td:last-child,
  .table-responsive > .table-bordered > tbody > tr > td:last-child,
  .table-responsive > .table-bordered > tfoot > tr > td:last-child {
    border-right: 0;
  }
  .table-responsive > .table-bordered > tbody > tr:last-child > th,
  .table-responsive > .table-bordered > tfoot > tr:last-child > th,
  .table-responsive > .table-bordered > tbody > tr:last-child > td,
  .table-responsive > .table-bordered > tfoot > tr:last-child > td {
    border-bottom: 0;
  }
}
fieldset {
  padding: 0;
  margin: 0;
  border: 0;
  min-width: 0;
}
legend {
  display: block;
  width: 100%;
  padding: 0;
  margin-bottom: 18px;
  font-size: 19.5px;
  line-height: inherit;
  color: #333333;
  border: 0;
  border-bottom: 1px solid #e5e5e5;
}
label {
  display: inline-block;
  max-width: 100%;
  margin-bottom: 5px;
  font-weight: bold;
}
input[type="search"] {
  -webkit-box-sizing: border-box;
  -moz-box-sizing: border-box;
  box-sizing: border-box;
}
input[type="radio"],
input[type="checkbox"] {
  margin: 4px 0 0;
  margin-top: 1px \9;
  line-height: normal;
}
input[type="file"] {
  display: block;
}
input[type="range"] {
  display: block;
  width: 100%;
}
select[multiple],
select[size] {
  height: auto;
}
input[type="file"]:focus,
input[type="radio"]:focus,
input[type="checkbox"]:focus {
  outline: 5px auto -webkit-focus-ring-color;
  outline-offset: -2px;
}
output {
  display: block;
  padding-top: 7px;
  font-size: 13px;
  line-height: 1.42857143;
  color: #555555;
}
.form-control {
  display: block;
  width: 100%;
  height: 32px;
  padding: 6px 12px;
  font-size: 13px;
  line-height: 1.42857143;
  color: #555555;
  background-color: #fff;
  background-image: none;
  border: 1px solid #ccc;
  border-radius: 2px;
  -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075);
  box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075);
  -webkit-transition: border-color ease-in-out .15s, box-shadow ease-in-out .15s;
  -o-transition: border-color ease-in-out .15s, box-shadow ease-in-out .15s;
  transition: border-color ease-in-out .15s, box-shadow ease-in-out .15s;
}
.form-control:focus {
  border-color: #66afe9;
  outline: 0;
  -webkit-box-shadow: inset 0 1px 1px rgba(0,0,0,.075), 0 0 8px rgba(102, 175, 233, 0.6);
  box-shadow: inset 0 1px 1px rgba(0,0,0,.075), 0 0 8px rgba(102, 175, 233, 0.6);
}
.form-control::-moz-placeholder {
  color: #999;
  opacity: 1;
}
.form-control:-ms-input-placeholder {
  color: #999;
}
.form-control::-webkit-input-placeholder {
  color: #999;
}
.form-control::-ms-expand {
  border: 0;
  background-color: transparent;
}
.form-control[disabled],
.form-control[readonly],
fieldset[disabled] .form-control {
  background-color: #eeeeee;
  opacity: 1;
}
.form-control[disabled],
fieldset[disabled] .form-control {
  cursor: not-allowed;
}
textarea.form-control {
  height: auto;
}
input[type="search"] {
  -webkit-appearance: none;
}
@media screen and (-webkit-min-device-pixel-ratio: 0) {
  input[type="date"].form-control,
  input[type="time"].form-control,
  input[type="datetime-local"].form-control,
  input[type="month"].form-control {
    line-height: 32px;
  }
  input[type="date"].input-sm,
  input[type="time"].input-sm,
  input[type="datetime-local"].input-sm,
  input[type="month"].input-sm,
  .input-group-sm input[type="date"],
  .input-group-sm input[type="time"],
  .input-group-sm input[type="datetime-local"],
  .input-group-sm input[type="month"] {
    line-height: 30px;
  }
  input[type="date"].input-lg,
  input[type="time"].input-lg,
  input[type="datetime-local"].input-lg,
  input[type="month"].input-lg,
  .input-group-lg input[type="date"],
  .input-group-lg input[type="time"],
  .input-group-lg input[type="datetime-local"],
  .input-group-lg input[type="month"] {
    line-height: 45px;
  }
}
.form-group {
  margin-bottom: 15px;
}
.radio,
.checkbox {
  position: relative;
  display: block;
  margin-top: 10px;
  margin-bottom: 10px;
}
.radio label,
.checkbox label {
  min-height: 18px;
  padding-left: 20px;
  margin-bottom: 0;
  font-weight: normal;
  cursor: pointer;
}
.radio input[type="radio"],
.radio-inline input[type="radio"],
.checkbox input[type="checkbox"],
.checkbox-inline input[type="checkbox"] {
  position: absolute;
  margin-left: -20px;
  margin-top: 4px \9;
}
.radio + .radio,
.checkbox + .checkbox {
  margin-top: -5px;
}
.radio-inline,
.checkbox-inline {
  position: relative;
  display: inline-block;
  padding-left: 20px;
  margin-bottom: 0;
  vertical-align: middle;
  font-weight: normal;
  cursor: pointer;
}
.radio-inline + .radio-inline,
.checkbox-inline + .checkbox-inline {
  margin-top: 0;
  margin-left: 10px;
}
input[type="radio"][disabled],
input[type="checkbox"][disabled],
input[type="radio"].disabled,
input[type="checkbox"].disabled,
fieldset[disabled] input[type="radio"],
fieldset[disabled] input[type="checkbox"] {
  cursor: not-allowed;
}
.radio-inline.disabled,
.checkbox-inline.disabled,
fieldset[disabled] .radio-inline,
fieldset[disabled] .checkbox-inline {
  cursor: not-allowed;
}
.radio.disabled label,
.checkbox.disabled label,
fieldset[disabled] .radio label,
fieldset[disabled] .checkbox label {
  cursor: not-allowed;
}
.form-control-static {
  padding-top: 7px;
  padding-bottom: 7px;
  margin-bottom: 0;
  min-height: 31px;
}
.form-control-static.input-lg,
.form-control-static.input-sm {
  padding-left: 0;
  padding-right: 0;
}
.input-sm {
  height: 30px;
  padding: 5px 10px;
  font-size: 12px;
  line-height: 1.5;
  border-radius: 1px;
}
select.input-sm {
  height: 30px;
  line-height: 30px;
}
textarea.input-sm,
select[multiple].input-sm {
  height: auto;
}
.form-group-sm .form-control {
  height: 30px;
  padding: 5px 10px;
  font-size: 12px;
  line-height: 1.5;
  border-radius: 1px;
}
.form-group-sm select.form-control {
  height: 30px;
  line-height: 30px;
}
.form-group-sm textarea.form-control,
.form-group-sm select[multiple].form-control {
  height: auto;
}
.form-group-sm .form-control-static {
  height: 30px;
  min-height: 30px;
  padding: 6px 10px;
  font-size: 12px;
  line-height: 1.5;
}
.input-lg {
  height: 45px;
  padding: 10px 16px;
  font-size: 17px;
  line-height: 1.3333333;
  border-radius: 3px;
}
select.input-lg {
  height: 45px;
  line-height: 45px;
}
textarea.input-lg,
select[multiple].input-lg {
  height: auto;
}
.form-group-lg .form-control {
  height: 45px;
  padding: 10px 16px;
  font-size: 17px;
  line-height: 1.3333333;
  border-radius: 3px;
}
.form-group-lg select.form-control {
  height: 45px;
  line-height: 45px;
}
.form-group-lg textarea.form-control,
.form-group-lg select[multiple].form-control {
  height: auto;
}
.form-group-lg .form-control-static {
  height: 45px;
  min-height: 35px;
  padding: 11px 16px;
  font-size: 17px;
  line-height: 1.3333333;
}
.has-feedback {
  position: relative;
}
.has-feedback .form-control {
  padding-right: 40px;
}
.form-control-feedback {
  position: absolute;
  top: 0;
  right: 0;
  z-index: 2;
  display: block;
  width: 32px;
  height: 32px;
  line-height: 32px;
  text-align: center;
  pointer-events: none;
}
.input-lg + .form-control-feedback,
.input-group-lg + .form-control-feedback,
.form-group-lg .form-control + .form-control-feedback {
  width: 45px;
  height: 45px;
  line-height: 45px;
}
.input-sm + .form-control-feedback,
.input-group-sm + .form-control-feedback,
.form-group-sm .form-control + .form-control-feedback {
  width: 30px;
  height: 30px;
  line-height: 30px;
}
.has-success .help-block,
.has-success .control-label,
.has-success .radio,
.has-success .checkbox,
.has-success .radio-inline,
.has-success .checkbox-inline,
.has-success.radio label,
.has-success.checkbox label,
.has-success.radio-inline label,
.has-success.checkbox-inline label {
  color: #3c763d;
}
.has-success .form-control {
  border-color: #3c763d;
  -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075);
  box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075);
}
.has-success .form-control:focus {
  border-color: #2b542c;
  -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075), 0 0 6px #67b168;
  box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075), 0 0 6px #67b168;
}
.has-success .input-group-addon {
  color: #3c763d;
  border-color: #3c763d;
  background-color: #dff0d8;
}
.has-success .form-control-feedback {
  color: #3c763d;
}
.has-warning .help-block,
.has-warning .control-label,
.has-warning .radio,
.has-warning .checkbox,
.has-warning .radio-inline,
.has-warning .checkbox-inline,
.has-warning.radio label,
.has-warning.checkbox label,
.has-warning.radio-inline label,
.has-warning.checkbox-inline label {
  color: #8a6d3b;
}
.has-warning .form-control {
  border-color: #8a6d3b;
  -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075);
  box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075);
}
.has-warning .form-control:focus {
  border-color: #66512c;
  -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075), 0 0 6px #c0a16b;
  box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075), 0 0 6px #c0a16b;
}
.has-warning .input-group-addon {
  color: #8a6d3b;
  border-color: #8a6d3b;
  background-color: #fcf8e3;
}
.has-warning .form-control-feedback {
  color: #8a6d3b;
}
.has-error .help-block,
.has-error .control-label,
.has-error .radio,
.has-error .checkbox,
.has-error .radio-inline,
.has-error .checkbox-inline,
.has-error.radio label,
.has-error.checkbox label,
.has-error.radio-inline label,
.has-error.checkbox-inline label {
  color: #a94442;
}
.has-error .form-control {
  border-color: #a94442;
  -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075);
  box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075);
}
.has-error .form-control:focus {
  border-color: #843534;
  -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075), 0 0 6px #ce8483;
  box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075), 0 0 6px #ce8483;
}
.has-error .input-group-addon {
  color: #a94442;
  border-color: #a94442;
  background-color: #f2dede;
}
.has-error .form-control-feedback {
  color: #a94442;
}
.has-feedback label ~ .form-control-feedback {
  top: 23px;
}
.has-feedback label.sr-only ~ .form-control-feedback {
  top: 0;
}
.help-block {
  display: block;
  margin-top: 5px;
  margin-bottom: 10px;
  color: #404040;
}
@media (min-width: 768px) {
  .form-inline .form-group {
    display: inline-block;
    margin-bottom: 0;
    vertical-align: middle;
  }
  .form-inline .form-control {
    display: inline-block;
    width: auto;
    vertical-align: middle;
  }
  .form-inline .form-control-static {
    display: inline-block;
  }
  .form-inline .input-group {
    display: inline-table;
    vertical-align: middle;
  }
  .form-inline .input-group .input-group-addon,
  .form-inline .input-group .input-group-btn,
  .form-inline .input-group .form-control {
    width: auto;
  }
  .form-inline .input-group > .form-control {
    width: 100%;
  }
  .form-inline .control-label {
    margin-bottom: 0;
    vertical-align: middle;
  }
  .form-inline .radio,
  .form-inline .checkbox {
    display: inline-block;
    margin-top: 0;
    margin-bottom: 0;
    vertical-align: middle;
  }
  .form-inline .radio label,
  .form-inline .checkbox label {
    padding-left: 0;
  }
  .form-inline .radio input[type="radio"],
  .form-inline .checkbox input[type="checkbox"] {
    position: relative;
    margin-left: 0;
  }
  .form-inline .has-feedback .form-control-feedback {
    top: 0;
  }
}
.form-horizontal .radio,
.form-horizontal .checkbox,
.form-horizontal .radio-inline,
.form-horizontal .checkbox-inline {
  margin-top: 0;
  margin-bottom: 0;
  padding-top: 7px;
}
.form-horizontal .radio,
.form-horizontal .checkbox {
  min-height: 25px;
}
.form-horizontal .form-group {
  margin-left: 0px;
  margin-right: 0px;
}
@media (min-width: 768px) {
  .form-horizontal .control-label {
    text-align: right;
    margin-bottom: 0;
    padding-top: 7px;
  }
}
.form-horizontal .has-feedback .form-control-feedback {
  right: 0px;
}
@media (min-width: 768px) {
  .form-horizontal .form-group-lg .control-label {
    padding-top: 11px;
    font-size: 17px;
  }
}
@media (min-width: 768px) {
  .form-horizontal .form-group-sm .control-label {
    padding-top: 6px;
    font-size: 12px;
  }
}
.btn {
  display: inline-block;
  margin-bottom: 0;
  font-weight: normal;
  text-align: center;
  vertical-align: middle;
  touch-action: manipulation;
  cursor: pointer;
  background-image: none;
  border: 1px solid transparent;
  white-space: nowrap;
  padding: 6px 12px;
  font-size: 13px;
  line-height: 1.42857143;
  border-radius: 2px;
  -webkit-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
}
.btn:focus,
.btn:active:focus,
.btn.active:focus,
.btn.focus,
.btn:active.focus,
.btn.active.focus {
  outline: 5px auto -webkit-focus-ring-color;
  outline-offset: -2px;
}
.btn:hover,
.btn:focus,
.btn.focus {
  color: #333;
  text-decoration: none;
}
.btn:active,
.btn.active {
  outline: 0;
  background-image: none;
  -webkit-box-shadow: inset 0 3px 5px rgba(0, 0, 0, 0.125);
  box-shadow: inset 0 3px 5px rgba(0, 0, 0, 0.125);
}
.btn.disabled,
.btn[disabled],
fieldset[disabled] .btn {
  cursor: not-allowed;
  opacity: 0.65;
  filter: alpha(opacity=65);
  -webkit-box-shadow: none;
  box-shadow: none;
}
a.btn.disabled,
fieldset[disabled] a.btn {
  pointer-events: none;
}
.btn-default {
  color: #333;
  background-color: #fff;
  border-color: #ccc;
}
.btn-default:focus,
.btn-default.focus {
  color: #333;
  background-color: #e6e6e6;
  border-color: #8c8c8c;
}
.btn-default:hover {
  color: #333;
  background-color: #e6e6e6;
  border-color: #adadad;
}
.btn-default:active,
.btn-default.active,
.open > .dropdown-toggle.btn-default {
  color: #333;
  background-color: #e6e6e6;
  border-color: #adadad;
}
.btn-default:active:hover,
.btn-default.active:hover,
.open > .dropdown-toggle.btn-default:hover,
.btn-default:active:focus,
.btn-default.active:focus,
.open > .dropdown-toggle.btn-default:focus,
.btn-default:active.focus,
.btn-default.active.focus,
.open > .dropdown-toggle.btn-default.focus {
  color: #333;
  background-color: #d4d4d4;
  border-color: #8c8c8c;
}
.btn-default:active,
.btn-default.active,
.open > .dropdown-toggle.btn-default {
  background-image: none;
}
.btn-default.disabled:hover,
.btn-default[disabled]:hover,
fieldset[disabled] .btn-default:hover,
.btn-default.disabled:focus,
.btn-default[disabled]:focus,
fieldset[disabled] .btn-default:focus,
.btn-default.disabled.focus,
.btn-default[disabled].focus,
fieldset[disabled] .btn-default.focus {
  background-color: #fff;
  border-color: #ccc;
}
.btn-default .badge {
  color: #fff;
  background-color: #333;
}
.btn-primary {
  color: #fff;
  background-color: #337ab7;
  border-color: #2e6da4;
}
.btn-primary:focus,
.btn-primary.focus {
  color: #fff;
  background-color: #286090;
  border-color: #122b40;
}
.btn-primary:hover {
  color: #fff;
  background-color: #286090;
  border-color: #204d74;
}
.btn-primary:active,
.btn-primary.active,
.open > .dropdown-toggle.btn-primary {
  color: #fff;
  background-color: #286090;
  border-color: #204d74;
}
.btn-primary:active:hover,
.btn-primary.active:hover,
.open > .dropdown-toggle.btn-primary:hover,
.btn-primary:active:focus,
.btn-primary.active:focus,
.open > .dropdown-toggle.btn-primary:focus,
.btn-primary:active.focus,
.btn-primary.active.focus,
.open > .dropdown-toggle.btn-primary.focus {
  color: #fff;
  background-color: #204d74;
  border-color: #122b40;
}
.btn-primary:active,
.btn-primary.active,
.open > .dropdown-toggle.btn-primary {
  background-image: none;
}
.btn-primary.disabled:hover,
.btn-primary[disabled]:hover,
fieldset[disabled] .btn-primary:hover,
.btn-primary.disabled:focus,
.btn-primary[disabled]:focus,
fieldset[disabled] .btn-primary:focus,
.btn-primary.disabled.focus,
.btn-primary[disabled].focus,
fieldset[disabled] .btn-primary.focus {
  background-color: #337ab7;
  border-color: #2e6da4;
}
.btn-primary .badge {
  color: #337ab7;
  background-color: #fff;
}
.btn-success {
  color: #fff;
  background-color: #5cb85c;
  border-color: #4cae4c;
}
.btn-success:focus,
.btn-success.focus {
  color: #fff;
  background-color: #449d44;
  border-color: #255625;
}
.btn-success:hover {
  color: #fff;
  background-color: #449d44;
  border-color: #398439;
}
.btn-success:active,
.btn-success.active,
.open > .dropdown-toggle.btn-success {
  color: #fff;
  background-color: #449d44;
  border-color: #398439;
}
.btn-success:active:hover,
.btn-success.active:hover,
.open > .dropdown-toggle.btn-success:hover,
.btn-success:active:focus,
.btn-success.active:focus,
.open > .dropdown-toggle.btn-success:focus,
.btn-success:active.focus,
.btn-success.active.focus,
.open > .dropdown-toggle.btn-success.focus {
  color: #fff;
  background-color: #398439;
  border-color: #255625;
}
.btn-success:active,
.btn-success.active,
.open > .dropdown-toggle.btn-success {
  background-image: none;
}
.btn-success.disabled:hover,
.btn-success[disabled]:hover,
fieldset[disabled] .btn-success:hover,
.btn-success.disabled:focus,
.btn-success[disabled]:focus,
fieldset[disabled] .btn-success:focus,
.btn-success.disabled.focus,
.btn-success[disabled].focus,
fieldset[disabled] .btn-success.focus {
  background-color: #5cb85c;
  border-color: #4cae4c;
}
.btn-success .badge {
  color: #5cb85c;
  background-color: #fff;
}
.btn-info {
  color: #fff;
  background-color: #5bc0de;
  border-color: #46b8da;
}
.btn-info:focus,
.btn-info.focus {
  color: #fff;
  background-color: #31b0d5;
  border-color: #1b6d85;
}
.btn-info:hover {
  color: #fff;
  background-color: #31b0d5;
  border-color: #269abc;
}
.btn-info:active,
.btn-info.active,
.open > .dropdown-toggle.btn-info {
  color: #fff;
  background-color: #31b0d5;
  border-color: #269abc;
}
.btn-info:active:hover,
.btn-info.active:hover,
.open > .dropdown-toggle.btn-info:hover,
.btn-info:active:focus,
.btn-info.active:focus,
.open > .dropdown-toggle.btn-info:focus,
.btn-info:active.focus,
.btn-info.active.focus,
.open > .dropdown-toggle.btn-info.focus {
  color: #fff;
  background-color: #269abc;
  border-color: #1b6d85;
}
.btn-info:active,
.btn-info.active,
.open > .dropdown-toggle.btn-info {
  background-image: none;
}
.btn-info.disabled:hover,
.btn-info[disabled]:hover,
fieldset[disabled] .btn-info:hover,
.btn-info.disabled:focus,
.btn-info[disabled]:focus,
fieldset[disabled] .btn-info:focus,
.btn-info.disabled.focus,
.btn-info[disabled].focus,
fieldset[disabled] .btn-info.focus {
  background-color: #5bc0de;
  border-color: #46b8da;
}
.btn-info .badge {
  color: #5bc0de;
  background-color: #fff;
}
.btn-warning {
  color: #fff;
  background-color: #f0ad4e;
  border-color: #eea236;
}
.btn-warning:focus,
.btn-warning.focus {
  color: #fff;
  background-color: #ec971f;
  border-color: #985f0d;
}
.btn-warning:hover {
  color: #fff;
  background-color: #ec971f;
  border-color: #d58512;
}
.btn-warning:active,
.btn-warning.active,
.open > .dropdown-toggle.btn-warning {
  color: #fff;
  background-color: #ec971f;
  border-color: #d58512;
}
.btn-warning:active:hover,
.btn-warning.active:hover,
.open > .dropdown-toggle.btn-warning:hover,
.btn-warning:active:focus,
.btn-warning.active:focus,
.open > .dropdown-toggle.btn-warning:focus,
.btn-warning:active.focus,
.btn-warning.active.focus,
.open > .dropdown-toggle.btn-warning.focus {
  color: #fff;
  background-color: #d58512;
  border-color: #985f0d;
}
.btn-warning:active,
.btn-warning.active,
.open > .dropdown-toggle.btn-warning {
  background-image: none;
}
.btn-warning.disabled:hover,
.btn-warning[disabled]:hover,
fieldset[disabled] .btn-warning:hover,
.btn-warning.disabled:focus,
.btn-warning[disabled]:focus,
fieldset[disabled] .btn-warning:focus,
.btn-warning.disabled.focus,
.btn-warning[disabled].focus,
fieldset[disabled] .btn-warning.focus {
  background-color: #f0ad4e;
  border-color: #eea236;
}
.btn-warning .badge {
  color: #f0ad4e;
  background-color: #fff;
}
.btn-danger {
  color: #fff;
  background-color: #d9534f;
  border-color: #d43f3a;
}
.btn-danger:focus,
.btn-danger.focus {
  color: #fff;
  background-color: #c9302c;
  border-color: #761c19;
}
.btn-danger:hover {
  color: #fff;
  background-color: #c9302c;
  border-color: #ac2925;
}
.btn-danger:active,
.btn-danger.active,
.open > .dropdown-toggle.btn-danger {
  color: #fff;
  background-color: #c9302c;
  border-color: #ac2925;
}
.btn-danger:active:hover,
.btn-danger.active:hover,
.open > .dropdown-toggle.btn-danger:hover,
.btn-danger:active:focus,
.btn-danger.active:focus,
.open > .dropdown-toggle.btn-danger:focus,
.btn-danger:active.focus,
.btn-danger.active.focus,
.open > .dropdown-toggle.btn-danger.focus {
  color: #fff;
  background-color: #ac2925;
  border-color: #761c19;
}
.btn-danger:active,
.btn-danger.active,
.open > .dropdown-toggle.btn-danger {
  background-image: none;
}
.btn-danger.disabled:hover,
.btn-danger[disabled]:hover,
fieldset[disabled] .btn-danger:hover,
.btn-danger.disabled:focus,
.btn-danger[disabled]:focus,
fieldset[disabled] .btn-danger:focus,
.btn-danger.disabled.focus,
.btn-danger[disabled].focus,
fieldset[disabled] .btn-danger.focus {
  background-color: #d9534f;
  border-color: #d43f3a;
}
.btn-danger .badge {
  color: #d9534f;
  background-color: #fff;
}
.btn-link {
  color: #337ab7;
  font-weight: normal;
  border-radius: 0;
}
.btn-link,
.btn-link:active,
.btn-link.active,
.btn-link[disabled],
fieldset[disabled] .btn-link {
  background-color: transparent;
  -webkit-box-shadow: none;
  box-shadow: none;
}
.btn-link,
.btn-link:hover,
.btn-link:focus,
.btn-link:active {
  border-color: transparent;
}
.btn-link:hover,
.btn-link:focus {
  color: #23527c;
  text-decoration: underline;
  background-color: transparent;
}
.btn-link[disabled]:hover,
fieldset[disabled] .btn-link:hover,
.btn-link[disabled]:focus,
fieldset[disabled] .btn-link:focus {
  color: #777777;
  text-decoration: none;
}
.btn-lg,
.btn-group-lg > .btn {
  padding: 10px 16px;
  font-size: 17px;
  line-height: 1.3333333;
  border-radius: 3px;
}
.btn-sm,
.btn-group-sm > .btn {
  padding: 5px 10px;
  font-size: 12px;
  line-height: 1.5;
  border-radius: 1px;
}
.btn-xs,
.btn-group-xs > .btn {
  padding: 1px 5px;
  font-size: 12px;
  line-height: 1.5;
  border-radius: 1px;
}
.btn-block {
  display: block;
  width: 100%;
}
.btn-block + .btn-block {
  margin-top: 5px;
}
input[type="submit"].btn-block,
input[type="reset"].btn-block,
input[type="button"].btn-block {
  width: 100%;
}
.fade {
  opacity: 0;
  -webkit-transition: opacity 0.15s linear;
  -o-transition: opacity 0.15s linear;
  transition: opacity 0.15s linear;
}
.fade.in {
  opacity: 1;
}
.collapse {
  display: none;
}
.collapse.in {
  display: block;
}
tr.collapse.in {
  display: table-row;
}
tbody.collapse.in {
  display: table-row-group;
}
.collapsing {
  position: relative;
  height: 0;
  overflow: hidden;
  -webkit-transition-property: height, visibility;
  transition-property: height, visibility;
  -webkit-transition-duration: 0.35s;
  transition-duration: 0.35s;
  -webkit-transition-timing-function: ease;
  transition-timing-function: ease;
}
.caret {
  display: inline-block;
  width: 0;
  height: 0;
  margin-left: 2px;
  vertical-align: middle;
  border-top: 4px dashed;
  border-top: 4px solid \9;
  border-right: 4px solid transparent;
  border-left: 4px solid transparent;
}
.dropup,
.dropdown {
  position: relative;
}
.dropdown-toggle:focus {
  outline: 0;
}
.dropdown-menu {
  position: absolute;
  top: 100%;
  left: 0;
  z-index: 1000;
  display: none;
  float: left;
  min-width: 160px;
  padding: 5px 0;
  margin: 2px 0 0;
  list-style: none;
  font-size: 13px;
  text-align: left;
  background-color: #fff;
  border: 1px solid #ccc;
  border: 1px solid rgba(0, 0, 0, 0.15);
  border-radius: 2px;
  -webkit-box-shadow: 0 6px 12px rgba(0, 0, 0, 0.175);
  box-shadow: 0 6px 12px rgba(0, 0, 0, 0.175);
  background-clip: padding-box;
}
.dropdown-menu.pull-right {
  right: 0;
  left: auto;
}
.dropdown-menu .divider {
  height: 1px;
  margin: 8px 0;
  overflow: hidden;
  background-color: #e5e5e5;
}
.dropdown-menu > li > a {
  display: block;
  padding: 3px 20px;
  clear: both;
  font-weight: normal;
  line-height: 1.42857143;
  color: #333333;
  white-space: nowrap;
}
.dropdown-menu > li > a:hover,
.dropdown-menu > li > a:focus {
  text-decoration: none;
  color: #262626;
  background-color: #f5f5f5;
}
.dropdown-menu > .active > a,
.dropdown-menu > .active > a:hover,
.dropdown-menu > .active > a:focus {
  color: #fff;
  text-decoration: none;
  outline: 0;
  background-color: #337ab7;
}
.dropdown-menu > .disabled > a,
.dropdown-menu > .disabled > a:hover,
.dropdown-menu > .disabled > a:focus {
  color: #777777;
}
.dropdown-menu > .disabled > a:hover,
.dropdown-menu > .disabled > a:focus {
  text-decoration: none;
  background-color: transparent;
  background-image: none;
  filter: progid:DXImageTransform.Microsoft.gradient(enabled = false);
  cursor: not-allowed;
}
.open > .dropdown-menu {
  display: block;
}
.open > a {
  outline: 0;
}
.dropdown-menu-right {
  left: auto;
  right: 0;
}
.dropdown-menu-left {
  left: 0;
  right: auto;
}
.dropdown-header {
  display: block;
  padding: 3px 20px;
  font-size: 12px;
  line-height: 1.42857143;
  color: #777777;
  white-space: nowrap;
}
.dropdown-backdrop {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  top: 0;
  z-index: 990;
}
.pull-right > .dropdown-menu {
  right: 0;
  left: auto;
}
.dropup .caret,
.navbar-fixed-bottom .dropdown .caret {
  border-top: 0;
  border-bottom: 4px dashed;
  border-bottom: 4px solid \9;
  content: "";
}
.dropup .dropdown-menu,
.navbar-fixed-bottom .dropdown .dropdown-menu {
  top: auto;
  bottom: 100%;
  margin-bottom: 2px;
}
@media (min-width: 541px) {
  .navbar-right .dropdown-menu {
    left: auto;
    right: 0;
  }
  .navbar-right .dropdown-menu-left {
    left: 0;
    right: auto;
  }
}
.btn-group,
.btn-group-vertical {
  position: relative;
  display: inline-block;
  vertical-align: middle;
}
.btn-group > .btn,
.btn-group-vertical > .btn {
  position: relative;
  float: left;
}
.btn-group > .btn:hover,
.btn-group-vertical > .btn:hover,
.btn-group > .btn:focus,
.btn-group-vertical > .btn:focus,
.btn-group > .btn:active,
.btn-group-vertical > .btn:active,
.btn-group > .btn.active,
.btn-group-vertical > .btn.active {
  z-index: 2;
}
.btn-group .btn + .btn,
.btn-group .btn + .btn-group,
.btn-group .btn-group + .btn,
.btn-group .btn-group + .btn-group {
  margin-left: -1px;
}
.btn-toolbar {
  margin-left: -5px;
}
.btn-toolbar .btn,
.btn-toolbar .btn-group,
.btn-toolbar .input-group {
  float: left;
}
.btn-toolbar > .btn,
.btn-toolbar > .btn-group,
.btn-toolbar > .input-group {
  margin-left: 5px;
}
.btn-group > .btn:not(:first-child):not(:last-child):not(.dropdown-toggle) {
  border-radius: 0;
}
.btn-group > .btn:first-child {
  margin-left: 0;
}
.btn-group > .btn:first-child:not(:last-child):not(.dropdown-toggle) {
  border-bottom-right-radius: 0;
  border-top-right-radius: 0;
}
.btn-group > .btn:last-child:not(:first-child),
.btn-group > .dropdown-toggle:not(:first-child) {
  border-bottom-left-radius: 0;
  border-top-left-radius: 0;
}
.btn-group > .btn-group {
  float: left;
}
.btn-group > .btn-group:not(:first-child):not(:last-child) > .btn {
  border-radius: 0;
}
.btn-group > .btn-group:first-child:not(:last-child) > .btn:last-child,
.btn-group > .btn-group:first-child:not(:last-child) > .dropdown-toggle {
  border-bottom-right-radius: 0;
  border-top-right-radius: 0;
}
.btn-group > .btn-group:last-child:not(:first-child) > .btn:first-child {
  border-bottom-left-radius: 0;
  border-top-left-radius: 0;
}
.btn-group .dropdown-toggle:active,
.btn-group.open .dropdown-toggle {
  outline: 0;
}
.btn-group > .btn + .dropdown-toggle {
  padding-left: 8px;
  padding-right: 8px;
}
.btn-group > .btn-lg + .dropdown-toggle {
  padding-left: 12px;
  padding-right: 12px;
}
.btn-group.open .dropdown-toggle {
  -webkit-box-shadow: inset 0 3px 5px rgba(0, 0, 0, 0.125);
  box-shadow: inset 0 3px 5px rgba(0, 0, 0, 0.125);
}
.btn-group.open .dropdown-toggle.btn-link {
  -webkit-box-shadow: none;
  box-shadow: none;
}
.btn .caret {
  margin-left: 0;
}
.btn-lg .caret {
  border-width: 5px 5px 0;
  border-bottom-width: 0;
}
.dropup .btn-lg .caret {
  border-width: 0 5px 5px;
}
.btn-group-vertical > .btn,
.btn-group-vertical > .btn-group,
.btn-group-vertical > .btn-group > .btn {
  display: block;
  float: none;
  width: 100%;
  max-width: 100%;
}
.btn-group-vertical > .btn-group > .btn {
  float: none;
}
.btn-group-vertical > .btn + .btn,
.btn-group-vertical > .btn + .btn-group,
.btn-group-vertical > .btn-group + .btn,
.btn-group-vertical > .btn-group + .btn-group {
  margin-top: -1px;
  margin-left: 0;
}
.btn-group-vertical > .btn:not(:first-child):not(:last-child) {
  border-radius: 0;
}
.btn-group-vertical > .btn:first-child:not(:last-child) {
  border-top-right-radius: 2px;
  border-top-left-radius: 2px;
  border-bottom-right-radius: 0;
  border-bottom-left-radius: 0;
}
.btn-group-vertical > .btn:last-child:not(:first-child) {
  border-top-right-radius: 0;
  border-top-left-radius: 0;
  border-bottom-right-radius: 2px;
  border-bottom-left-radius: 2px;
}
.btn-group-vertical > .btn-group:not(:first-child):not(:last-child) > .btn {
  border-radius: 0;
}
.btn-group-vertical > .btn-group:first-child:not(:last-child) > .btn:last-child,
.btn-group-vertical > .btn-group:first-child:not(:last-child) > .dropdown-toggle {
  border-bottom-right-radius: 0;
  border-bottom-left-radius: 0;
}
.btn-group-vertical > .btn-group:last-child:not(:first-child) > .btn:first-child {
  border-top-right-radius: 0;
  border-top-left-radius: 0;
}
.btn-group-justified {
  display: table;
  width: 100%;
  table-layout: fixed;
  border-collapse: separate;
}
.btn-group-justified > .btn,
.btn-group-justified > .btn-group {
  float: none;
  display: table-cell;
  width: 1%;
}
.btn-group-justified > .btn-group .btn {
  width: 100%;
}
.btn-group-justified > .btn-group .dropdown-menu {
  left: auto;
}
[data-toggle="buttons"] > .btn input[type="radio"],
[data-toggle="buttons"] > .btn-group > .btn input[type="radio"],
[data-toggle="buttons"] > .btn input[type="checkbox"],
[data-toggle="buttons"] > .btn-group > .btn input[type="checkbox"] {
  position: absolute;
  clip: rect(0, 0, 0, 0);
  pointer-events: none;
}
.input-group {
  position: relative;
  display: table;
  border-collapse: separate;
}
.input-group[class*="col-"] {
  float: none;
  padding-left: 0;
  padding-right: 0;
}
.input-group .form-control {
  position: relative;
  z-index: 2;
  float: left;
  width: 100%;
  margin-bottom: 0;
}
.input-group .form-control:focus {
  z-index: 3;
}
.input-group-lg > .form-control,
.input-group-lg > .input-group-addon,
.input-group-lg > .input-group-btn > .btn {
  height: 45px;
  padding: 10px 16px;
  font-size: 17px;
  line-height: 1.3333333;
  border-radius: 3px;
}
select.input-group-lg > .form-control,
select.input-group-lg > .input-group-addon,
select.input-group-lg > .input-group-btn > .btn {
  height: 45px;
  line-height: 45px;
}
textarea.input-group-lg > .form-control,
textarea.input-group-lg > .input-group-addon,
textarea.input-group-lg > .input-group-btn > .btn,
select[multiple].input-group-lg > .form-control,
select[multiple].input-group-lg > .input-group-addon,
select[multiple].input-group-lg > .input-group-btn > .btn {
  height: auto;
}
.input-group-sm > .form-control,
.input-group-sm > .input-group-addon,
.input-group-sm > .input-group-btn > .btn {
  height: 30px;
  padding: 5px 10px;
  font-size: 12px;
  line-height: 1.5;
  border-radius: 1px;
}
select.input-group-sm > .form-control,
select.input-group-sm > .input-group-addon,
select.input-group-sm > .input-group-btn > .btn {
  height: 30px;
  line-height: 30px;
}
textarea.input-group-sm > .form-control,
textarea.input-group-sm > .input-group-addon,
textarea.input-group-sm > .input-group-btn > .btn,
select[multiple].input-group-sm > .form-control,
select[multiple].input-group-sm > .input-group-addon,
select[multiple].input-group-sm > .input-group-btn > .btn {
  height: auto;
}
.input-group-addon,
.input-group-btn,
.input-group .form-control {
  display: table-cell;
}
.input-group-addon:not(:first-child):not(:last-child),
.input-group-btn:not(:first-child):not(:last-child),
.input-group .form-control:not(:first-child):not(:last-child) {
  border-radius: 0;
}
.input-group-addon,
.input-group-btn {
  width: 1%;
  white-space: nowrap;
  vertical-align: middle;
}
.input-group-addon {
  padding: 6px 12px;
  font-size: 13px;
  font-weight: normal;
  line-height: 1;
  color: #555555;
  text-align: center;
  background-color: #eeeeee;
  border: 1px solid #ccc;
  border-radius: 2px;
}
.input-group-addon.input-sm {
  padding: 5px 10px;
  font-size: 12px;
  border-radius: 1px;
}
.input-group-addon.input-lg {
  padding: 10px 16px;
  font-size: 17px;
  border-radius: 3px;
}
.input-group-addon input[type="radio"],
.input-group-addon input[type="checkbox"] {
  margin-top: 0;
}
.input-group .form-control:first-child,
.input-group-addon:first-child,
.input-group-btn:first-child > .btn,
.input-group-btn:first-child > .btn-group > .btn,
.input-group-btn:first-child > .dropdown-toggle,
.input-group-btn:last-child > .btn:not(:last-child):not(.dropdown-toggle),
.input-group-btn:last-child > .btn-group:not(:last-child) > .btn {
  border-bottom-right-radius: 0;
  border-top-right-radius: 0;
}
.input-group-addon:first-child {
  border-right: 0;
}
.input-group .form-control:last-child,
.input-group-addon:last-child,
.input-group-btn:last-child > .btn,
.input-group-btn:last-child > .btn-group > .btn,
.input-group-btn:last-child > .dropdown-toggle,
.input-group-btn:first-child > .btn:not(:first-child),
.input-group-btn:first-child > .btn-group:not(:first-child) > .btn {
  border-bottom-left-radius: 0;
  border-top-left-radius: 0;
}
.input-group-addon:last-child {
  border-left: 0;
}
.input-group-btn {
  position: relative;
  font-size: 0;
  white-space: nowrap;
}
.input-group-btn > .btn {
  position: relative;
}
.input-group-btn > .btn + .btn {
  margin-left: -1px;
}
.input-group-btn > .btn:hover,
.input-group-btn > .btn:focus,
.input-group-btn > .btn:active {
  z-index: 2;
}
.input-group-btn:first-child > .btn,
.input-group-btn:first-child > .btn-group {
  margin-right: -1px;
}
.input-group-btn:last-child > .btn,
.input-group-btn:last-child > .btn-group {
  z-index: 2;
  margin-left: -1px;
}
.nav {
  margin-bottom: 0;
  padding-left: 0;
  list-style: none;
}
.nav > li {
  position: relative;
  display: block;
}
.nav > li > a {
  position: relative;
  display: block;
  padding: 10px 15px;
}
.nav > li > a:hover,
.nav > li > a:focus {
  text-decoration: none;
  background-color: #eeeeee;
}
.nav > li.disabled > a {
  color: #777777;
}
.nav > li.disabled > a:hover,
.nav > li.disabled > a:focus {
  color: #777777;
  text-decoration: none;
  background-color: transparent;
  cursor: not-allowed;
}
.nav .open > a,
.nav .open > a:hover,
.nav .open > a:focus {
  background-color: #eeeeee;
  border-color: #337ab7;
}
.nav .nav-divider {
  height: 1px;
  margin: 8px 0;
  overflow: hidden;
  background-color: #e5e5e5;
}
.nav > li > a > img {
  max-width: none;
}
.nav-tabs {
  border-bottom: 1px solid #ddd;
}
.nav-tabs > li {
  float: left;
  margin-bottom: -1px;
}
.nav-tabs > li > a {
  margin-right: 2px;
  line-height: 1.42857143;
  border: 1px solid transparent;
  border-radius: 2px 2px 0 0;
}
.nav-tabs > li > a:hover {
  border-color: #eeeeee #eeeeee #ddd;
}
.nav-tabs > li.active > a,
.nav-tabs > li.active > a:hover,
.nav-tabs > li.active > a:focus {
  color: #555555;
  background-color: #fff;
  border: 1px solid #ddd;
  border-bottom-color: transparent;
  cursor: default;
}
.nav-tabs.nav-justified {
  width: 100%;
  border-bottom: 0;
}
.nav-tabs.nav-justified > li {
  float: none;
}
.nav-tabs.nav-justified > li > a {
  text-align: center;
  margin-bottom: 5px;
}
.nav-tabs.nav-justified > .dropdown .dropdown-menu {
  top: auto;
  left: auto;
}
@media (min-width: 768px) {
  .nav-tabs.nav-justified > li {
    display: table-cell;
    width: 1%;
  }
  .nav-tabs.nav-justified > li > a {
    margin-bottom: 0;
  }
}
.nav-tabs.nav-justified > li > a {
  margin-right: 0;
  border-radius: 2px;
}
.nav-tabs.nav-justified > .active > a,
.nav-tabs.nav-justified > .active > a:hover,
.nav-tabs.nav-justified > .active > a:focus {
  border: 1px solid #ddd;
}
@media (min-width: 768px) {
  .nav-tabs.nav-justified > li > a {
    border-bottom: 1px solid #ddd;
    border-radius: 2px 2px 0 0;
  }
  .nav-tabs.nav-justified > .active > a,
  .nav-tabs.nav-justified > .active > a:hover,
  .nav-tabs.nav-justified > .active > a:focus {
    border-bottom-color: #fff;
  }
}
.nav-pills > li {
  float: left;
}
.nav-pills > li > a {
  border-radius: 2px;
}
.nav-pills > li + li {
  margin-left: 2px;
}
.nav-pills > li.active > a,
.nav-pills > li.active > a:hover,
.nav-pills > li.active > a:focus {
  color: #fff;
  background-color: #337ab7;
}
.nav-stacked > li {
  float: none;
}
.nav-stacked > li + li {
  margin-top: 2px;
  margin-left: 0;
}
.nav-justified {
  width: 100%;
}
.nav-justified > li {
  float: none;
}
.nav-justified > li > a {
  text-align: center;
  margin-bottom: 5px;
}
.nav-justified > .dropdown .dropdown-menu {
  top: auto;
  left: auto;
}
@media (min-width: 768px) {
  .nav-justified > li {
    display: table-cell;
    width: 1%;
  }
  .nav-justified > li > a {
    margin-bottom: 0;
  }
}
.nav-tabs-justified {
  border-bottom: 0;
}
.nav-tabs-justified > li > a {
  margin-right: 0;
  border-radius: 2px;
}
.nav-tabs-justified > .active > a,
.nav-tabs-justified > .active > a:hover,
.nav-tabs-justified > .active > a:focus {
  border: 1px solid #ddd;
}
@media (min-width: 768px) {
  .nav-tabs-justified > li > a {
    border-bottom: 1px solid #ddd;
    border-radius: 2px 2px 0 0;
  }
  .nav-tabs-justified > .active > a,
  .nav-tabs-justified > .active > a:hover,
  .nav-tabs-justified > .active > a:focus {
    border-bottom-color: #fff;
  }
}
.tab-content > .tab-pane {
  display: none;
}
.tab-content > .active {
  display: block;
}
.nav-tabs .dropdown-menu {
  margin-top: -1px;
  border-top-right-radius: 0;
  border-top-left-radius: 0;
}
.navbar {
  position: relative;
  min-height: 30px;
  margin-bottom: 18px;
  border: 1px solid transparent;
}
@media (min-width: 541px) {
  .navbar {
    border-radius: 2px;
  }
}
@media (min-width: 541px) {
  .navbar-header {
    float: left;
  }
}
.navbar-collapse {
  overflow-x: visible;
  padding-right: 0px;
  padding-left: 0px;
  border-top: 1px solid transparent;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1);
  -webkit-overflow-scrolling: touch;
}
.navbar-collapse.in {
  overflow-y: auto;
}
@media (min-width: 541px) {
  .navbar-collapse {
    width: auto;
    border-top: 0;
    box-shadow: none;
  }
  .navbar-collapse.collapse {
    display: block !important;
    height: auto !important;
    padding-bottom: 0;
    overflow: visible !important;
  }
  .navbar-collapse.in {
    overflow-y: visible;
  }
  .navbar-fixed-top .navbar-collapse,
  .navbar-static-top .navbar-collapse,
  .navbar-fixed-bottom .navbar-collapse {
    padding-left: 0;
    padding-right: 0;
  }
}
.navbar-fixed-top .navbar-collapse,
.navbar-fixed-bottom .navbar-collapse {
  max-height: 340px;
}
@media (max-device-width: 540px) and (orientation: landscape) {
  .navbar-fixed-top .navbar-collapse,
  .navbar-fixed-bottom .navbar-collapse {
    max-height: 200px;
  }
}
.container > .navbar-header,
.container-fluid > .navbar-header,
.container > .navbar-collapse,
.container-fluid > .navbar-collapse {
  margin-right: 0px;
  margin-left: 0px;
}
@media (min-width: 541px) {
  .container > .navbar-header,
  .container-fluid > .navbar-header,
  .container > .navbar-collapse,
  .container-fluid > .navbar-collapse {
    margin-right: 0;
    margin-left: 0;
  }
}
.navbar-static-top {
  z-index: 1000;
  border-width: 0 0 1px;
}
@media (min-width: 541px) {
  .navbar-static-top {
    border-radius: 0;
  }
}
.navbar-fixed-top,
.navbar-fixed-bottom {
  position: fixed;
  right: 0;
  left: 0;
  z-index: 1030;
}
@media (min-width: 541px) {
  .navbar-fixed-top,
  .navbar-fixed-bottom {
    border-radius: 0;
  }
}
.navbar-fixed-top {
  top: 0;
  border-width: 0 0 1px;
}
.navbar-fixed-bottom {
  bottom: 0;
  margin-bottom: 0;
  border-width: 1px 0 0;
}
.navbar-brand {
  float: left;
  padding: 6px 0px;
  font-size: 17px;
  line-height: 18px;
  height: 30px;
}
.navbar-brand:hover,
.navbar-brand:focus {
  text-decoration: none;
}
.navbar-brand > img {
  display: block;
}
@media (min-width: 541px) {
  .navbar > .container .navbar-brand,
  .navbar > .container-fluid .navbar-brand {
    margin-left: 0px;
  }
}
.navbar-toggle {
  position: relative;
  float: right;
  margin-right: 0px;
  padding: 9px 10px;
  margin-top: -2px;
  margin-bottom: -2px;
  background-color: transparent;
  background-image: none;
  border: 1px solid transparent;
  border-radius: 2px;
}
.navbar-toggle:focus {
  outline: 0;
}
.navbar-toggle .icon-bar {
  display: block;
  width: 22px;
  height: 2px;
  border-radius: 1px;
}
.navbar-toggle .icon-bar + .icon-bar {
  margin-top: 4px;
}
@media (min-width: 541px) {
  .navbar-toggle {
    display: none;
  }
}
.navbar-nav {
  margin: 3px 0px;
}
.navbar-nav > li > a {
  padding-top: 10px;
  padding-bottom: 10px;
  line-height: 18px;
}
@media (max-width: 540px) {
  .navbar-nav .open .dropdown-menu {
    position: static;
    float: none;
    width: auto;
    margin-top: 0;
    background-color: transparent;
    border: 0;
    box-shadow: none;
  }
  .navbar-nav .open .dropdown-menu > li > a,
  .navbar-nav .open .dropdown-menu .dropdown-header {
    padding: 5px 15px 5px 25px;
  }
  .navbar-nav .open .dropdown-menu > li > a {
    line-height: 18px;
  }
  .navbar-nav .open .dropdown-menu > li > a:hover,
  .navbar-nav .open .dropdown-menu > li > a:focus {
    background-image: none;
  }
}
@media (min-width: 541px) {
  .navbar-nav {
    float: left;
    margin: 0;
  }
  .navbar-nav > li {
    float: left;
  }
  .navbar-nav > li > a {
    padding-top: 6px;
    padding-bottom: 6px;
  }
}
.navbar-form {
  margin-left: 0px;
  margin-right: 0px;
  padding: 10px 0px;
  border-top: 1px solid transparent;
  border-bottom: 1px solid transparent;
  -webkit-box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1), 0 1px 0 rgba(255, 255, 255, 0.1);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1), 0 1px 0 rgba(255, 255, 255, 0.1);
  margin-top: -1px;
  margin-bottom: -1px;
}
@media (min-width: 768px) {
  .navbar-form .form-group {
    display: inline-block;
    margin-bottom: 0;
    vertical-align: middle;
  }
  .navbar-form .form-control {
    display: inline-block;
    width: auto;
    vertical-align: middle;
  }
  .navbar-form .form-control-static {
    display: inline-block;
  }
  .navbar-form .input-group {
    display: inline-table;
    vertical-align: middle;
  }
  .navbar-form .input-group .input-group-addon,
  .navbar-form .input-group .input-group-btn,
  .navbar-form .input-group .form-control {
    width: auto;
  }
  .navbar-form .input-group > .form-control {
    width: 100%;
  }
  .navbar-form .control-label {
    margin-bottom: 0;
    vertical-align: middle;
  }
  .navbar-form .radio,
  .navbar-form .checkbox {
    display: inline-block;
    margin-top: 0;
    margin-bottom: 0;
    vertical-align: middle;
  }
  .navbar-form .radio label,
  .navbar-form .checkbox label {
    padding-left: 0;
  }
  .navbar-form .radio input[type="radio"],
  .navbar-form .checkbox input[type="checkbox"] {
    position: relative;
    margin-left: 0;
  }
  .navbar-form .has-feedback .form-control-feedback {
    top: 0;
  }
}
@media (max-width: 540px) {
  .navbar-form .form-group {
    margin-bottom: 5px;
  }
  .navbar-form .form-group:last-child {
    margin-bottom: 0;
  }
}
@media (min-width: 541px) {
  .navbar-form {
    width: auto;
    border: 0;
    margin-left: 0;
    margin-right: 0;
    padding-top: 0;
    padding-bottom: 0;
    -webkit-box-shadow: none;
    box-shadow: none;
  }
}
.navbar-nav > li > .dropdown-menu {
  margin-top: 0;
  border-top-right-radius: 0;
  border-top-left-radius: 0;
}
.navbar-fixed-bottom .navbar-nav > li > .dropdown-menu {
  margin-bottom: 0;
  border-top-right-radius: 2px;
  border-top-left-radius: 2px;
  border-bottom-right-radius: 0;
  border-bottom-left-radius: 0;
}
.navbar-btn {
  margin-top: -1px;
  margin-bottom: -1px;
}
.navbar-btn.btn-sm {
  margin-top: 0px;
  margin-bottom: 0px;
}
.navbar-btn.btn-xs {
  margin-top: 4px;
  margin-bottom: 4px;
}
.navbar-text {
  margin-top: 6px;
  margin-bottom: 6px;
}
@media (min-width: 541px) {
  .navbar-text {
    float: left;
    margin-left: 0px;
    margin-right: 0px;
  }
}
@media (min-width: 541px) {
  .navbar-left {
    float: left !important;
    float: left;
  }
  .navbar-right {
    float: right !important;
    float: right;
    margin-right: 0px;
  }
  .navbar-right ~ .navbar-right {
    margin-right: 0;
  }
}
.navbar-default {
  background-color: #f8f8f8;
  border-color: #e7e7e7;
}
.navbar-default .navbar-brand {
  color: #777;
}
.navbar-default .navbar-brand:hover,
.navbar-default .navbar-brand:focus {
  color: #5e5e5e;
  background-color: transparent;
}
.navbar-default .navbar-text {
  color: #777;
}
.navbar-default .navbar-nav > li > a {
  color: #777;
}
.navbar-default .navbar-nav > li > a:hover,
.navbar-default .navbar-nav > li > a:focus {
  color: #333;
  background-color: transparent;
}
.navbar-default .navbar-nav > .active > a,
.navbar-default .navbar-nav > .active > a:hover,
.navbar-default .navbar-nav > .active > a:focus {
  color: #555;
  background-color: #e7e7e7;
}
.navbar-default .navbar-nav > .disabled > a,
.navbar-default .navbar-nav > .disabled > a:hover,
.navbar-default .navbar-nav > .disabled > a:focus {
  color: #ccc;
  background-color: transparent;
}
.navbar-default .navbar-toggle {
  border-color: #ddd;
}
.navbar-default .navbar-toggle:hover,
.navbar-default .navbar-toggle:focus {
  background-color: #ddd;
}
.navbar-default .navbar-toggle .icon-bar {
  background-color: #888;
}
.navbar-default .navbar-collapse,
.navbar-default .navbar-form {
  border-color: #e7e7e7;
}
.navbar-default .navbar-nav > .open > a,
.navbar-default .navbar-nav > .open > a:hover,
.navbar-default .navbar-nav > .open > a:focus {
  background-color: #e7e7e7;
  color: #555;
}
@media (max-width: 540px) {
  .navbar-default .navbar-nav .open .dropdown-menu > li > a {
    color: #777;
  }
  .navbar-default .navbar-nav .open .dropdown-menu > li > a:hover,
  .navbar-default .navbar-nav .open .dropdown-menu > li > a:focus {
    color: #333;
    background-color: transparent;
  }
  .navbar-default .navbar-nav .open .dropdown-menu > .active > a,
  .navbar-default .navbar-nav .open .dropdown-menu > .active > a:hover,
  .navbar-default .navbar-nav .open .dropdown-menu > .active > a:focus {
    color: #555;
    background-color: #e7e7e7;
  }
  .navbar-default .navbar-nav .open .dropdown-menu > .disabled > a,
  .navbar-default .navbar-nav .open .dropdown-menu > .disabled > a:hover,
  .navbar-default .navbar-nav .open .dropdown-menu > .disabled > a:focus {
    color: #ccc;
    background-color: transparent;
  }
}
.navbar-default .navbar-link {
  color: #777;
}
.navbar-default .navbar-link:hover {
  color: #333;
}
.navbar-default .btn-link {
  color: #777;
}
.navbar-default .btn-link:hover,
.navbar-default .btn-link:focus {
  color: #333;
}
.navbar-default .btn-link[disabled]:hover,
fieldset[disabled] .navbar-default .btn-link:hover,
.navbar-default .btn-link[disabled]:focus,
fieldset[disabled] .navbar-default .btn-link:focus {
  color: #ccc;
}
.navbar-inverse {
  background-color: #222;
  border-color: #080808;
}
.navbar-inverse .navbar-brand {
  color: #9d9d9d;
}
.navbar-inverse .navbar-brand:hover,
.navbar-inverse .navbar-brand:focus {
  color: #fff;
  background-color: transparent;
}
.navbar-inverse .navbar-text {
  color: #9d9d9d;
}
.navbar-inverse .navbar-nav > li > a {
  color: #9d9d9d;
}
.navbar-inverse .navbar-nav > li > a:hover,
.navbar-inverse .navbar-nav > li > a:focus {
  color: #fff;
  background-color: transparent;
}
.navbar-inverse .navbar-nav > .active > a,
.navbar-inverse .navbar-nav > .active > a:hover,
.navbar-inverse .navbar-nav > .active > a:focus {
  color: #fff;
  background-color: #080808;
}
.navbar-inverse .navbar-nav > .disabled > a,
.navbar-inverse .navbar-nav > .disabled > a:hover,
.navbar-inverse .navbar-nav > .disabled > a:focus {
  color: #444;
  background-color: transparent;
}
.navbar-inverse .navbar-toggle {
  border-color: #333;
}
.navbar-inverse .navbar-toggle:hover,
.navbar-inverse .navbar-toggle:focus {
  background-color: #333;
}
.navbar-inverse .navbar-toggle .icon-bar {
  background-color: #fff;
}
.navbar-inverse .navbar-collapse,
.navbar-inverse .navbar-form {
  border-color: #101010;
}
.navbar-inverse .navbar-nav > .open > a,
.navbar-inverse .navbar-nav > .open > a:hover,
.navbar-inverse .navbar-nav > .open > a:focus {
  background-color: #080808;
  color: #fff;
}
@media (max-width: 540px) {
  .navbar-inverse .navbar-nav .open .dropdown-menu > .dropdown-header {
    border-color: #080808;
  }
  .navbar-inverse .navbar-nav .open .dropdown-menu .divider {
    background-color: #080808;
  }
  .navbar-inverse .navbar-nav .open .dropdown-menu > li > a {
    color: #9d9d9d;
  }
  .navbar-inverse .navbar-nav .open .dropdown-menu > li > a:hover,
  .navbar-inverse .navbar-nav .open .dropdown-menu > li > a:focus {
    color: #fff;
    background-color: transparent;
  }
  .navbar-inverse .navbar-nav .open .dropdown-menu > .active > a,
  .navbar-inverse .navbar-nav .open .dropdown-menu > .active > a:hover,
  .navbar-inverse .navbar-nav .open .dropdown-menu > .active > a:focus {
    color: #fff;
    background-color: #080808;
  }
  .navbar-inverse .navbar-nav .open .dropdown-menu > .disabled > a,
  .navbar-inverse .navbar-nav .open .dropdown-menu > .disabled > a:hover,
  .navbar-inverse .navbar-nav .open .dropdown-menu > .disabled > a:focus {
    color: #444;
    background-color: transparent;
  }
}
.navbar-inverse .navbar-link {
  color: #9d9d9d;
}
.navbar-inverse .navbar-link:hover {
  color: #fff;
}
.navbar-inverse .btn-link {
  color: #9d9d9d;
}
.navbar-inverse .btn-link:hover,
.navbar-inverse .btn-link:focus {
  color: #fff;
}
.navbar-inverse .btn-link[disabled]:hover,
fieldset[disabled] .navbar-inverse .btn-link:hover,
.navbar-inverse .btn-link[disabled]:focus,
fieldset[disabled] .navbar-inverse .btn-link:focus {
  color: #444;
}
.breadcrumb {
  padding: 8px 15px;
  margin-bottom: 18px;
  list-style: none;
  background-color: #f5f5f5;
  border-radius: 2px;
}
.breadcrumb > li {
  display: inline-block;
}
.breadcrumb > li + li:before {
  content: "/\00a0";
  padding: 0 5px;
  color: #5e5e5e;
}
.breadcrumb > .active {
  color: #777777;
}
.pagination {
  display: inline-block;
  padding-left: 0;
  margin: 18px 0;
  border-radius: 2px;
}
.pagination > li {
  display: inline;
}
.pagination > li > a,
.pagination > li > span {
  position: relative;
  float: left;
  padding: 6px 12px;
  line-height: 1.42857143;
  text-decoration: none;
  color: #337ab7;
  background-color: #fff;
  border: 1px solid #ddd;
  margin-left: -1px;
}
.pagination > li:first-child > a,
.pagination > li:first-child > span {
  margin-left: 0;
  border-bottom-left-radius: 2px;
  border-top-left-radius: 2px;
}
.pagination > li:last-child > a,
.pagination > li:last-child > span {
  border-bottom-right-radius: 2px;
  border-top-right-radius: 2px;
}
.pagination > li > a:hover,
.pagination > li > span:hover,
.pagination > li > a:focus,
.pagination > li > span:focus {
  z-index: 2;
  color: #23527c;
  background-color: #eeeeee;
  border-color: #ddd;
}
.pagination > .active > a,
.pagination > .active > span,
.pagination > .active > a:hover,
.pagination > .active > span:hover,
.pagination > .active > a:focus,
.pagination > .active > span:focus {
  z-index: 3;
  color: #fff;
  background-color: #337ab7;
  border-color: #337ab7;
  cursor: default;
}
.pagination > .disabled > span,
.pagination > .disabled > span:hover,
.pagination > .disabled > span:focus,
.pagination > .disabled > a,
.pagination > .disabled > a:hover,
.pagination > .disabled > a:focus {
  color: #777777;
  background-color: #fff;
  border-color: #ddd;
  cursor: not-allowed;
}
.pagination-lg > li > a,
.pagination-lg > li > span {
  padding: 10px 16px;
  font-size: 17px;
  line-height: 1.3333333;
}
.pagination-lg > li:first-child > a,
.pagination-lg > li:first-child > span {
  border-bottom-left-radius: 3px;
  border-top-left-radius: 3px;
}
.pagination-lg > li:last-child > a,
.pagination-lg > li:last-child > span {
  border-bottom-right-radius: 3px;
  border-top-right-radius: 3px;
}
.pagination-sm > li > a,
.pagination-sm > li > span {
  padding: 5px 10px;
  font-size: 12px;
  line-height: 1.5;
}
.pagination-sm > li:first-child > a,
.pagination-sm > li:first-child > span {
  border-bottom-left-radius: 1px;
  border-top-left-radius: 1px;
}
.pagination-sm > li:last-child > a,
.pagination-sm > li:last-child > span {
  border-bottom-right-radius: 1px;
  border-top-right-radius: 1px;
}
.pager {
  padding-left: 0;
  margin: 18px 0;
  list-style: none;
  text-align: center;
}
.pager li {
  display: inline;
}
.pager li > a,
.pager li > span {
  display: inline-block;
  padding: 5px 14px;
  background-color: #fff;
  border: 1px solid #ddd;
  border-radius: 15px;
}
.pager li > a:hover,
.pager li > a:focus {
  text-decoration: none;
  background-color: #eeeeee;
}
.pager .next > a,
.pager .next > span {
  float: right;
}
.pager .previous > a,
.pager .previous > span {
  float: left;
}
.pager .disabled > a,
.pager .disabled > a:hover,
.pager .disabled > a:focus,
.pager .disabled > span {
  color: #777777;
  background-color: #fff;
  cursor: not-allowed;
}
.label {
  display: inline;
  padding: .2em .6em .3em;
  font-size: 75%;
  font-weight: bold;
  line-height: 1;
  color: #fff;
  text-align: center;
  white-space: nowrap;
  vertical-align: baseline;
  border-radius: .25em;
}
a.label:hover,
a.label:focus {
  color: #fff;
  text-decoration: none;
  cursor: pointer;
}
.label:empty {
  display: none;
}
.btn .label {
  position: relative;
  top: -1px;
}
.label-default {
  background-color: #777777;
}
.label-default[href]:hover,
.label-default[href]:focus {
  background-color: #5e5e5e;
}
.label-primary {
  background-color: #337ab7;
}
.label-primary[href]:hover,
.label-primary[href]:focus {
  background-color: #286090;
}
.label-success {
  background-color: #5cb85c;
}
.label-success[href]:hover,
.label-success[href]:focus {
  background-color: #449d44;
}
.label-info {
  background-color: #5bc0de;
}
.label-info[href]:hover,
.label-info[href]:focus {
  background-color: #31b0d5;
}
.label-warning {
  background-color: #f0ad4e;
}
.label-warning[href]:hover,
.label-warning[href]:focus {
  background-color: #ec971f;
}
.label-danger {
  background-color: #d9534f;
}
.label-danger[href]:hover,
.label-danger[href]:focus {
  background-color: #c9302c;
}
.badge {
  display: inline-block;
  min-width: 10px;
  padding: 3px 7px;
  font-size: 12px;
  font-weight: bold;
  color: #fff;
  line-height: 1;
  vertical-align: middle;
  white-space: nowrap;
  text-align: center;
  background-color: #777777;
  border-radius: 10px;
}
.badge:empty {
  display: none;
}
.btn .badge {
  position: relative;
  top: -1px;
}
.btn-xs .badge,
.btn-group-xs > .btn .badge {
  top: 0;
  padding: 1px 5px;
}
a.badge:hover,
a.badge:focus {
  color: #fff;
  text-decoration: none;
  cursor: pointer;
}
.list-group-item.active > .badge,
.nav-pills > .active > a > .badge {
  color: #337ab7;
  background-color: #fff;
}
.list-group-item > .badge {
  float: right;
}
.list-group-item > .badge + .badge {
  margin-right: 5px;
}
.nav-pills > li > a > .badge {
  margin-left: 3px;
}
.jumbotron {
  padding-top: 30px;
  padding-bottom: 30px;
  margin-bottom: 30px;
  color: inherit;
  background-color: #eeeeee;
}
.jumbotron h1,
.jumbotron .h1 {
  color: inherit;
}
.jumbotron p {
  margin-bottom: 15px;
  font-size: 20px;
  font-weight: 200;
}
.jumbotron > hr {
  border-top-color: #d5d5d5;
}
.container .jumbotron,
.container-fluid .jumbotron {
  border-radius: 3px;
  padding-left: 0px;
  padding-right: 0px;
}
.jumbotron .container {
  max-width: 100%;
}
@media screen and (min-width: 768px) {
  .jumbotron {
    padding-top: 48px;
    padding-bottom: 48px;
  }
  .container .jumbotron,
  .container-fluid .jumbotron {
    padding-left: 60px;
    padding-right: 60px;
  }
  .jumbotron h1,
  .jumbotron .h1 {
    font-size: 59px;
  }
}
.thumbnail {
  display: block;
  padding: 4px;
  margin-bottom: 18px;
  line-height: 1.42857143;
  background-color: #fff;
  border: 1px solid #ddd;
  border-radius: 2px;
  -webkit-transition: border 0.2s ease-in-out;
  -o-transition: border 0.2s ease-in-out;
  transition: border 0.2s ease-in-out;
}
.thumbnail > img,
.thumbnail a > img {
  margin-left: auto;
  margin-right: auto;
}
a.thumbnail:hover,
a.thumbnail:focus,
a.thumbnail.active {
  border-color: #337ab7;
}
.thumbnail .caption {
  padding: 9px;
  color: #000;
}
.alert {
  padding: 15px;
  margin-bottom: 18px;
  border: 1px solid transparent;
  border-radius: 2px;
}
.alert h4 {
  margin-top: 0;
  color: inherit;
}
.alert .alert-link {
  font-weight: bold;
}
.alert > p,
.alert > ul {
  margin-bottom: 0;
}
.alert > p + p {
  margin-top: 5px;
}
.alert-dismissable,
.alert-dismissible {
  padding-right: 35px;
}
.alert-dismissable .close,
.alert-dismissible .close {
  position: relative;
  top: -2px;
  right: -21px;
  color: inherit;
}
.alert-success {
  background-color: #dff0d8;
  border-color: #d6e9c6;
  color: #3c763d;
}
.alert-success hr {
  border-top-color: #c9e2b3;
}
.alert-success .alert-link {
  color: #2b542c;
}
.alert-info {
  background-color: #d9edf7;
  border-color: #bce8f1;
  color: #31708f;
}
.alert-info hr {
  border-top-color: #a6e1ec;
}
.alert-info .alert-link {
  color: #245269;
}
.alert-warning {
  background-color: #fcf8e3;
  border-color: #faebcc;
  color: #8a6d3b;
}
.alert-warning hr {
  border-top-color: #f7e1b5;
}
.alert-warning .alert-link {
  color: #66512c;
}
.alert-danger {
  background-color: #f2dede;
  border-color: #ebccd1;
  color: #a94442;
}
.alert-danger hr {
  border-top-color: #e4b9c0;
}
.alert-danger .alert-link {
  color: #843534;
}
@-webkit-keyframes progress-bar-stripes {
  from {
    background-position: 40px 0;
  }
  to {
    background-position: 0 0;
  }
}
@keyframes progress-bar-stripes {
  from {
    background-position: 40px 0;
  }
  to {
    background-position: 0 0;
  }
}
.progress {
  overflow: hidden;
  height: 18px;
  margin-bottom: 18px;
  background-color: #f5f5f5;
  border-radius: 2px;
  -webkit-box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.1);
  box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.1);
}
.progress-bar {
  float: left;
  width: 0%;
  height: 100%;
  font-size: 12px;
  line-height: 18px;
  color: #fff;
  text-align: center;
  background-color: #337ab7;
  -webkit-box-shadow: inset 0 -1px 0 rgba(0, 0, 0, 0.15);
  box-shadow: inset 0 -1px 0 rgba(0, 0, 0, 0.15);
  -webkit-transition: width 0.6s ease;
  -o-transition: width 0.6s ease;
  transition: width 0.6s ease;
}
.progress-striped .progress-bar,
.progress-bar-striped {
  background-image: -webkit-linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-image: -o-linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-image: linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-size: 40px 40px;
}
.progress.active .progress-bar,
.progress-bar.active {
  -webkit-animation: progress-bar-stripes 2s linear infinite;
  -o-animation: progress-bar-stripes 2s linear infinite;
  animation: progress-bar-stripes 2s linear infinite;
}
.progress-bar-success {
  background-color: #5cb85c;
}
.progress-striped .progress-bar-success {
  background-image: -webkit-linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-image: -o-linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-image: linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
}
.progress-bar-info {
  background-color: #5bc0de;
}
.progress-striped .progress-bar-info {
  background-image: -webkit-linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-image: -o-linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-image: linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
}
.progress-bar-warning {
  background-color: #f0ad4e;
}
.progress-striped .progress-bar-warning {
  background-image: -webkit-linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-image: -o-linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-image: linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
}
.progress-bar-danger {
  background-color: #d9534f;
}
.progress-striped .progress-bar-danger {
  background-image: -webkit-linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-image: -o-linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
  background-image: linear-gradient(45deg, rgba(255, 255, 255, 0.15) 25%, transparent 25%, transparent 50%, rgba(255, 255, 255, 0.15) 50%, rgba(255, 255, 255, 0.15) 75%, transparent 75%, transparent);
}
.media {
  margin-top: 15px;
}
.media:first-child {
  margin-top: 0;
}
.media,
.media-body {
  zoom: 1;
  overflow: hidden;
}
.media-body {
  width: 10000px;
}
.media-object {
  display: block;
}
.media-object.img-thumbnail {
  max-width: none;
}
.media-right,
.media > .pull-right {
  padding-left: 10px;
}
.media-left,
.media > .pull-left {
  padding-right: 10px;
}
.media-left,
.media-right,
.media-body {
  display: table-cell;
  vertical-align: top;
}
.media-middle {
  vertical-align: middle;
}
.media-bottom {
  vertical-align: bottom;
}
.media-heading {
  margin-top: 0;
  margin-bottom: 5px;
}
.media-list {
  padding-left: 0;
  list-style: none;
}
.list-group {
  margin-bottom: 20px;
  padding-left: 0;
}
.list-group-item {
  position: relative;
  display: block;
  padding: 10px 15px;
  margin-bottom: -1px;
  background-color: #fff;
  border: 1px solid #ddd;
}
.list-group-item:first-child {
  border-top-right-radius: 2px;
  border-top-left-radius: 2px;
}
.list-group-item:last-child {
  margin-bottom: 0;
  border-bottom-right-radius: 2px;
  border-bottom-left-radius: 2px;
}
a.list-group-item,
button.list-group-item {
  color: #555;
}
a.list-group-item .list-group-item-heading,
button.list-group-item .list-group-item-heading {
  color: #333;
}
a.list-group-item:hover,
button.list-group-item:hover,
a.list-group-item:focus,
button.list-group-item:focus {
  text-decoration: none;
  color: #555;
  background-color: #f5f5f5;
}
button.list-group-item {
  width: 100%;
  text-align: left;
}
.list-group-item.disabled,
.list-group-item.disabled:hover,
.list-group-item.disabled:focus {
  background-color: #eeeeee;
  color: #777777;
  cursor: not-allowed;
}
.list-group-item.disabled .list-group-item-heading,
.list-group-item.disabled:hover .list-group-item-heading,
.list-group-item.disabled:focus .list-group-item-heading {
  color: inherit;
}
.list-group-item.disabled .list-group-item-text,
.list-group-item.disabled:hover .list-group-item-text,
.list-group-item.disabled:focus .list-group-item-text {
  color: #777777;
}
.list-group-item.active,
.list-group-item.active:hover,
.list-group-item.active:focus {
  z-index: 2;
  color: #fff;
  background-color: #337ab7;
  border-color: #337ab7;
}
.list-group-item.active .list-group-item-heading,
.list-group-item.active:hover .list-group-item-heading,
.list-group-item.active:focus .list-group-item-heading,
.list-group-item.active .list-group-item-heading > small,
.list-group-item.active:hover .list-group-item-heading > small,
.list-group-item.active:focus .list-group-item-heading > small,
.list-group-item.active .list-group-item-heading > .small,
.list-group-item.active:hover .list-group-item-heading > .small,
.list-group-item.active:focus .list-group-item-heading > .small {
  color: inherit;
}
.list-group-item.active .list-group-item-text,
.list-group-item.active:hover .list-group-item-text,
.list-group-item.active:focus .list-group-item-text {
  color: #c7ddef;
}
.list-group-item-success {
  color: #3c763d;
  background-color: #dff0d8;
}
a.list-group-item-success,
button.list-group-item-success {
  color: #3c763d;
}
a.list-group-item-success .list-group-item-heading,
button.list-group-item-success .list-group-item-heading {
  color: inherit;
}
a.list-group-item-success:hover,
button.list-group-item-success:hover,
a.list-group-item-success:focus,
button.list-group-item-success:focus {
  color: #3c763d;
  background-color: #d0e9c6;
}
a.list-group-item-success.active,
button.list-group-item-success.active,
a.list-group-item-success.active:hover,
button.list-group-item-success.active:hover,
a.list-group-item-success.active:focus,
button.list-group-item-success.active:focus {
  color: #fff;
  background-color: #3c763d;
  border-color: #3c763d;
}
.list-group-item-info {
  color: #31708f;
  background-color: #d9edf7;
}
a.list-group-item-info,
button.list-group-item-info {
  color: #31708f;
}
a.list-group-item-info .list-group-item-heading,
button.list-group-item-info .list-group-item-heading {
  color: inherit;
}
a.list-group-item-info:hover,
button.list-group-item-info:hover,
a.list-group-item-info:focus,
button.list-group-item-info:focus {
  color: #31708f;
  background-color: #c4e3f3;
}
a.list-group-item-info.active,
button.list-group-item-info.active,
a.list-group-item-info.active:hover,
button.list-group-item-info.active:hover,
a.list-group-item-info.active:focus,
button.list-group-item-info.active:focus {
  color: #fff;
  background-color: #31708f;
  border-color: #31708f;
}
.list-group-item-warning {
  color: #8a6d3b;
  background-color: #fcf8e3;
}
a.list-group-item-warning,
button.list-group-item-warning {
  color: #8a6d3b;
}
a.list-group-item-warning .list-group-item-heading,
button.list-group-item-warning .list-group-item-heading {
  color: inherit;
}
a.list-group-item-warning:hover,
button.list-group-item-warning:hover,
a.list-group-item-warning:focus,
button.list-group-item-warning:focus {
  color: #8a6d3b;
  background-color: #faf2cc;
}
a.list-group-item-warning.active,
button.list-group-item-warning.active,
a.list-group-item-warning.active:hover,
button.list-group-item-warning.active:hover,
a.list-group-item-warning.active:focus,
button.list-group-item-warning.active:focus {
  color: #fff;
  background-color: #8a6d3b;
  border-color: #8a6d3b;
}
.list-group-item-danger {
  color: #a94442;
  background-color: #f2dede;
}
a.list-group-item-danger,
button.list-group-item-danger {
  color: #a94442;
}
a.list-group-item-danger .list-group-item-heading,
button.list-group-item-danger .list-group-item-heading {
  color: inherit;
}
a.list-group-item-danger:hover,
button.list-group-item-danger:hover,
a.list-group-item-danger:focus,
button.list-group-item-danger:focus {
  color: #a94442;
  background-color: #ebcccc;
}
a.list-group-item-danger.active,
button.list-group-item-danger.active,
a.list-group-item-danger.active:hover,
button.list-group-item-danger.active:hover,
a.list-group-item-danger.active:focus,
button.list-group-item-danger.active:focus {
  color: #fff;
  background-color: #a94442;
  border-color: #a94442;
}
.list-group-item-heading {
  margin-top: 0;
  margin-bottom: 5px;
}
.list-group-item-text {
  margin-bottom: 0;
  line-height: 1.3;
}
.panel {
  margin-bottom: 18px;
  background-color: #fff;
  border: 1px solid transparent;
  border-radius: 2px;
  -webkit-box-shadow: 0 1px 1px rgba(0, 0, 0, 0.05);
  box-shadow: 0 1px 1px rgba(0, 0, 0, 0.05);
}
.panel-body {
  padding: 15px;
}
.panel-heading {
  padding: 10px 15px;
  border-bottom: 1px solid transparent;
  border-top-right-radius: 1px;
  border-top-left-radius: 1px;
}
.panel-heading > .dropdown .dropdown-toggle {
  color: inherit;
}
.panel-title {
  margin-top: 0;
  margin-bottom: 0;
  font-size: 15px;
  color: inherit;
}
.panel-title > a,
.panel-title > small,
.panel-title > .small,
.panel-title > small > a,
.panel-title > .small > a {
  color: inherit;
}
.panel-footer {
  padding: 10px 15px;
  background-color: #f5f5f5;
  border-top: 1px solid #ddd;
  border-bottom-right-radius: 1px;
  border-bottom-left-radius: 1px;
}
.panel > .list-group,
.panel > .panel-collapse > .list-group {
  margin-bottom: 0;
}
.panel > .list-group .list-group-item,
.panel > .panel-collapse > .list-group .list-group-item {
  border-width: 1px 0;
  border-radius: 0;
}
.panel > .list-group:first-child .list-group-item:first-child,
.panel > .panel-collapse > .list-group:first-child .list-group-item:first-child {
  border-top: 0;
  border-top-right-radius: 1px;
  border-top-left-radius: 1px;
}
.panel > .list-group:last-child .list-group-item:last-child,
.panel > .panel-collapse > .list-group:last-child .list-group-item:last-child {
  border-bottom: 0;
  border-bottom-right-radius: 1px;
  border-bottom-left-radius: 1px;
}
.panel > .panel-heading + .panel-collapse > .list-group .list-group-item:first-child {
  border-top-right-radius: 0;
  border-top-left-radius: 0;
}
.panel-heading + .list-group .list-group-item:first-child {
  border-top-width: 0;
}
.list-group + .panel-footer {
  border-top-width: 0;
}
.panel > .table,
.panel > .table-responsive > .table,
.panel > .panel-collapse > .table {
  margin-bottom: 0;
}
.panel > .table caption,
.panel > .table-responsive > .table caption,
.panel > .panel-collapse > .table caption {
  padding-left: 15px;
  padding-right: 15px;
}
.panel > .table:first-child,
.panel > .table-responsive:first-child > .table:first-child {
  border-top-right-radius: 1px;
  border-top-left-radius: 1px;
}
.panel > .table:first-child > thead:first-child > tr:first-child,
.panel > .table-responsive:first-child > .table:first-child > thead:first-child > tr:first-child,
.panel > .table:first-child > tbody:first-child > tr:first-child,
.panel > .table-responsive:first-child > .table:first-child > tbody:first-child > tr:first-child {
  border-top-left-radius: 1px;
  border-top-right-radius: 1px;
}
.panel > .table:first-child > thead:first-child > tr:first-child td:first-child,
.panel > .table-responsive:first-child > .table:first-child > thead:first-child > tr:first-child td:first-child,
.panel > .table:first-child > tbody:first-child > tr:first-child td:first-child,
.panel > .table-responsive:first-child > .table:first-child > tbody:first-child > tr:first-child td:first-child,
.panel > .table:first-child > thead:first-child > tr:first-child th:first-child,
.panel > .table-responsive:first-child > .table:first-child > thead:first-child > tr:first-child th:first-child,
.panel > .table:first-child > tbody:first-child > tr:first-child th:first-child,
.panel > .table-responsive:first-child > .table:first-child > tbody:first-child > tr:first-child th:first-child {
  border-top-left-radius: 1px;
}
.panel > .table:first-child > thead:first-child > tr:first-child td:last-child,
.panel > .table-responsive:first-child > .table:first-child > thead:first-child > tr:first-child td:last-child,
.panel > .table:first-child > tbody:first-child > tr:first-child td:last-child,
.panel > .table-responsive:first-child > .table:first-child > tbody:first-child > tr:first-child td:last-child,
.panel > .table:first-child > thead:first-child > tr:first-child th:last-child,
.panel > .table-responsive:first-child > .table:first-child > thead:first-child > tr:first-child th:last-child,
.panel > .table:first-child > tbody:first-child > tr:first-child th:last-child,
.panel > .table-responsive:first-child > .table:first-child > tbody:first-child > tr:first-child th:last-child {
  border-top-right-radius: 1px;
}
.panel > .table:last-child,
.panel > .table-responsive:last-child > .table:last-child {
  border-bottom-right-radius: 1px;
  border-bottom-left-radius: 1px;
}
.panel > .table:last-child > tbody:last-child > tr:last-child,
.panel > .table-responsive:last-child > .table:last-child > tbody:last-child > tr:last-child,
.panel > .table:last-child > tfoot:last-child > tr:last-child,
.panel > .table-responsive:last-child > .table:last-child > tfoot:last-child > tr:last-child {
  border-bottom-left-radius: 1px;
  border-bottom-right-radius: 1px;
}
.panel > .table:last-child > tbody:last-child > tr:last-child td:first-child,
.panel > .table-responsive:last-child > .table:last-child > tbody:last-child > tr:last-child td:first-child,
.panel > .table:last-child > tfoot:last-child > tr:last-child td:first-child,
.panel > .table-responsive:last-child > .table:last-child > tfoot:last-child > tr:last-child td:first-child,
.panel > .table:last-child > tbody:last-child > tr:last-child th:first-child,
.panel > .table-responsive:last-child > .table:last-child > tbody:last-child > tr:last-child th:first-child,
.panel > .table:last-child > tfoot:last-child > tr:last-child th:first-child,
.panel > .table-responsive:last-child > .table:last-child > tfoot:last-child > tr:last-child th:first-child {
  border-bottom-left-radius: 1px;
}
.panel > .table:last-child > tbody:last-child > tr:last-child td:last-child,
.panel > .table-responsive:last-child > .table:last-child > tbody:last-child > tr:last-child td:last-child,
.panel > .table:last-child > tfoot:last-child > tr:last-child td:last-child,
.panel > .table-responsive:last-child > .table:last-child > tfoot:last-child > tr:last-child td:last-child,
.panel > .table:last-child > tbody:last-child > tr:last-child th:last-child,
.panel > .table-responsive:last-child > .table:last-child > tbody:last-child > tr:last-child th:last-child,
.panel > .table:last-child > tfoot:last-child > tr:last-child th:last-child,
.panel > .table-responsive:last-child > .table:last-child > tfoot:last-child > tr:last-child th:last-child {
  border-bottom-right-radius: 1px;
}
.panel > .panel-body + .table,
.panel > .panel-body + .table-responsive,
.panel > .table + .panel-body,
.panel > .table-responsive + .panel-body {
  border-top: 1px solid #ddd;
}
.panel > .table > tbody:first-child > tr:first-child th,
.panel > .table > tbody:first-child > tr:first-child td {
  border-top: 0;
}
.panel > .table-bordered,
.panel > .table-responsive > .table-bordered {
  border: 0;
}
.panel > .table-bordered > thead > tr > th:first-child,
.panel > .table-responsive > .table-bordered > thead > tr > th:first-child,
.panel > .table-bordered > tbody > tr > th:first-child,
.panel > .table-responsive > .table-bordered > tbody > tr > th:first-child,
.panel > .table-bordered > tfoot > tr > th:first-child,
.panel > .table-responsive > .table-bordered > tfoot > tr > th:first-child,
.panel > .table-bordered > thead > tr > td:first-child,
.panel > .table-responsive > .table-bordered > thead > tr > td:first-child,
.panel > .table-bordered > tbody > tr > td:first-child,
.panel > .table-responsive > .table-bordered > tbody > tr > td:first-child,
.panel > .table-bordered > tfoot > tr > td:first-child,
.panel > .table-responsive > .table-bordered > tfoot > tr > td:first-child {
  border-left: 0;
}
.panel > .table-bordered > thead > tr > th:last-child,
.panel > .table-responsive > .table-bordered > thead > tr > th:last-child,
.panel > .table-bordered > tbody > tr > th:last-child,
.panel > .table-responsive > .table-bordered > tbody > tr > th:last-child,
.panel > .table-bordered > tfoot > tr > th:last-child,
.panel > .table-responsive > .table-bordered > tfoot > tr > th:last-child,
.panel > .table-bordered > thead > tr > td:last-child,
.panel > .table-responsive > .table-bordered > thead > tr > td:last-child,
.panel > .table-bordered > tbody > tr > td:last-child,
.panel > .table-responsive > .table-bordered > tbody > tr > td:last-child,
.panel > .table-bordered > tfoot > tr > td:last-child,
.panel > .table-responsive > .table-bordered > tfoot > tr > td:last-child {
  border-right: 0;
}
.panel > .table-bordered > thead > tr:first-child > td,
.panel > .table-responsive > .table-bordered > thead > tr:first-child > td,
.panel > .table-bordered > tbody > tr:first-child > td,
.panel > .table-responsive > .table-bordered > tbody > tr:first-child > td,
.panel > .table-bordered > thead > tr:first-child > th,
.panel > .table-responsive > .table-bordered > thead > tr:first-child > th,
.panel > .table-bordered > tbody > tr:first-child > th,
.panel > .table-responsive > .table-bordered > tbody > tr:first-child > th {
  border-bottom: 0;
}
.panel > .table-bordered > tbody > tr:last-child > td,
.panel > .table-responsive > .table-bordered > tbody > tr:last-child > td,
.panel > .table-bordered > tfoot > tr:last-child > td,
.panel > .table-responsive > .table-bordered > tfoot > tr:last-child > td,
.panel > .table-bordered > tbody > tr:last-child > th,
.panel > .table-responsive > .table-bordered > tbody > tr:last-child > th,
.panel > .table-bordered > tfoot > tr:last-child > th,
.panel > .table-responsive > .table-bordered > tfoot > tr:last-child > th {
  border-bottom: 0;
}
.panel > .table-responsive {
  border: 0;
  margin-bottom: 0;
}
.panel-group {
  margin-bottom: 18px;
}
.panel-group .panel {
  margin-bottom: 0;
  border-radius: 2px;
}
.panel-group .panel + .panel {
  margin-top: 5px;
}
.panel-group .panel-heading {
  border-bottom: 0;
}
.panel-group .panel-heading + .panel-collapse > .panel-body,
.panel-group .panel-heading + .panel-collapse > .list-group {
  border-top: 1px solid #ddd;
}
.panel-group .panel-footer {
  border-top: 0;
}
.panel-group .panel-footer + .panel-collapse .panel-body {
  border-bottom: 1px solid #ddd;
}
.panel-default {
  border-color: #ddd;
}
.panel-default > .panel-heading {
  color: #333333;
  background-color: #f5f5f5;
  border-color: #ddd;
}
.panel-default > .panel-heading + .panel-collapse > .panel-body {
  border-top-color: #ddd;
}
.panel-default > .panel-heading .badge {
  color: #f5f5f5;
  background-color: #333333;
}
.panel-default > .panel-footer + .panel-collapse > .panel-body {
  border-bottom-color: #ddd;
}
.panel-primary {
  border-color: #337ab7;
}
.panel-primary > .panel-heading {
  color: #fff;
  background-color: #337ab7;
  border-color: #337ab7;
}
.panel-primary > .panel-heading + .panel-collapse > .panel-body {
  border-top-color: #337ab7;
}
.panel-primary > .panel-heading .badge {
  color: #337ab7;
  background-color: #fff;
}
.panel-primary > .panel-footer + .panel-collapse > .panel-body {
  border-bottom-color: #337ab7;
}
.panel-success {
  border-color: #d6e9c6;
}
.panel-success > .panel-heading {
  color: #3c763d;
  background-color: #dff0d8;
  border-color: #d6e9c6;
}
.panel-success > .panel-heading + .panel-collapse > .panel-body {
  border-top-color: #d6e9c6;
}
.panel-success > .panel-heading .badge {
  color: #dff0d8;
  background-color: #3c763d;
}
.panel-success > .panel-footer + .panel-collapse > .panel-body {
  border-bottom-color: #d6e9c6;
}
.panel-info {
  border-color: #bce8f1;
}
.panel-info > .panel-heading {
  color: #31708f;
  background-color: #d9edf7;
  border-color: #bce8f1;
}
.panel-info > .panel-heading + .panel-collapse > .panel-body {
  border-top-color: #bce8f1;
}
.panel-info > .panel-heading .badge {
  color: #d9edf7;
  background-color: #31708f;
}
.panel-info > .panel-footer + .panel-collapse > .panel-body {
  border-bottom-color: #bce8f1;
}
.panel-warning {
  border-color: #faebcc;
}
.panel-warning > .panel-heading {
  color: #8a6d3b;
  background-color: #fcf8e3;
  border-color: #faebcc;
}
.panel-warning > .panel-heading + .panel-collapse > .panel-body {
  border-top-color: #faebcc;
}
.panel-warning > .panel-heading .badge {
  color: #fcf8e3;
  background-color: #8a6d3b;
}
.panel-warning > .panel-footer + .panel-collapse > .panel-body {
  border-bottom-color: #faebcc;
}
.panel-danger {
  border-color: #ebccd1;
}
.panel-danger > .panel-heading {
  color: #a94442;
  background-color: #f2dede;
  border-color: #ebccd1;
}
.panel-danger > .panel-heading + .panel-collapse > .panel-body {
  border-top-color: #ebccd1;
}
.panel-danger > .panel-heading .badge {
  color: #f2dede;
  background-color: #a94442;
}
.panel-danger > .panel-footer + .panel-collapse > .panel-body {
  border-bottom-color: #ebccd1;
}
.embed-responsive {
  position: relative;
  display: block;
  height: 0;
  padding: 0;
  overflow: hidden;
}
.embed-responsive .embed-responsive-item,
.embed-responsive iframe,
.embed-responsive embed,
.embed-responsive object,
.embed-responsive video {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  height: 100%;
  width: 100%;
  border: 0;
}
.embed-responsive-16by9 {
  padding-bottom: 56.25%;
}
.embed-responsive-4by3 {
  padding-bottom: 75%;
}
.well {
  min-height: 20px;
  padding: 19px;
  margin-bottom: 20px;
  background-color: #f5f5f5;
  border: 1px solid #e3e3e3;
  border-radius: 2px;
  -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.05);
  box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.05);
}
.well blockquote {
  border-color: #ddd;
  border-color: rgba(0, 0, 0, 0.15);
}
.well-lg {
  padding: 24px;
  border-radius: 3px;
}
.well-sm {
  padding: 9px;
  border-radius: 1px;
}
.close {
  float: right;
  font-size: 19.5px;
  font-weight: bold;
  line-height: 1;
  color: #000;
  text-shadow: 0 1px 0 #fff;
  opacity: 0.2;
  filter: alpha(opacity=20);
}
.close:hover,
.close:focus {
  color: #000;
  text-decoration: none;
  cursor: pointer;
  opacity: 0.5;
  filter: alpha(opacity=50);
}
button.close {
  padding: 0;
  cursor: pointer;
  background: transparent;
  border: 0;
  -webkit-appearance: none;
}
.modal-open {
  overflow: hidden;
}
.modal {
  display: none;
  overflow: hidden;
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 1050;
  -webkit-overflow-scrolling: touch;
  outline: 0;
}
.modal.fade .modal-dialog {
  -webkit-transform: translate(0, -25%);
  -ms-transform: translate(0, -25%);
  -o-transform: translate(0, -25%);
  transform: translate(0, -25%);
  -webkit-transition: -webkit-transform 0.3s ease-out;
  -moz-transition: -moz-transform 0.3s ease-out;
  -o-transition: -o-transform 0.3s ease-out;
  transition: transform 0.3s ease-out;
}
.modal.in .modal-dialog {
  -webkit-transform: translate(0, 0);
  -ms-transform: translate(0, 0);
  -o-transform: translate(0, 0);
  transform: translate(0, 0);
}
.modal-open .modal {
  overflow-x: hidden;
  overflow-y: auto;
}
.modal-dialog {
  position: relative;
  width: auto;
  margin: 10px;
}
.modal-content {
  position: relative;
  background-color: #fff;
  border: 1px solid #999;
  border: 1px solid rgba(0, 0, 0, 0.2);
  border-radius: 3px;
  -webkit-box-shadow: 0 3px 9px rgba(0, 0, 0, 0.5);
  box-shadow: 0 3px 9px rgba(0, 0, 0, 0.5);
  background-clip: padding-box;
  outline: 0;
}
.modal-backdrop {
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  z-index: 1040;
  background-color: #000;
}
.modal-backdrop.fade {
  opacity: 0;
  filter: alpha(opacity=0);
}
.modal-backdrop.in {
  opacity: 0.5;
  filter: alpha(opacity=50);
}
.modal-header {
  padding: 15px;
  border-bottom: 1px solid #e5e5e5;
}
.modal-header .close {
  margin-top: -2px;
}
.modal-title {
  margin: 0;
  line-height: 1.42857143;
}
.modal-body {
  position: relative;
  padding: 15px;
}
.modal-footer {
  padding: 15px;
  text-align: right;
  border-top: 1px solid #e5e5e5;
}
.modal-footer .btn + .btn {
  margin-left: 5px;
  margin-bottom: 0;
}
.modal-footer .btn-group .btn + .btn {
  margin-left: -1px;
}
.modal-footer .btn-block + .btn-block {
  margin-left: 0;
}
.modal-scrollbar-measure {
  position: absolute;
  top: -9999px;
  width: 50px;
  height: 50px;
  overflow: scroll;
}
@media (min-width: 768px) {
  .modal-dialog {
    width: 600px;
    margin: 30px auto;
  }
  .modal-content {
    -webkit-box-shadow: 0 5px 15px rgba(0, 0, 0, 0.5);
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.5);
  }
  .modal-sm {
    width: 300px;
  }
}
@media (min-width: 992px) {
  .modal-lg {
    width: 900px;
  }
}
.tooltip {
  position: absolute;
  z-index: 1070;
  display: block;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
  font-style: normal;
  font-weight: normal;
  letter-spacing: normal;
  line-break: auto;
  line-height: 1.42857143;
  text-align: left;
  text-align: start;
  text-decoration: none;
  text-shadow: none;
  text-transform: none;
  white-space: normal;
  word-break: normal;
  word-spacing: normal;
  word-wrap: normal;
  font-size: 12px;
  opacity: 0;
  filter: alpha(opacity=0);
}
.tooltip.in {
  opacity: 0.9;
  filter: alpha(opacity=90);
}
.tooltip.top {
  margin-top: -3px;
  padding: 5px 0;
}
.tooltip.right {
  margin-left: 3px;
  padding: 0 5px;
}
.tooltip.bottom {
  margin-top: 3px;
  padding: 5px 0;
}
.tooltip.left {
  margin-left: -3px;
  padding: 0 5px;
}
.tooltip-inner {
  max-width: 200px;
  padding: 3px 8px;
  color: #fff;
  text-align: center;
  background-color: #000;
  border-radius: 2px;
}
.tooltip-arrow {
  position: absolute;
  width: 0;
  height: 0;
  border-color: transparent;
  border-style: solid;
}
.tooltip.top .tooltip-arrow {
  bottom: 0;
  left: 50%;
  margin-left: -5px;
  border-width: 5px 5px 0;
  border-top-color: #000;
}
.tooltip.top-left .tooltip-arrow {
  bottom: 0;
  right: 5px;
  margin-bottom: -5px;
  border-width: 5px 5px 0;
  border-top-color: #000;
}
.tooltip.top-right .tooltip-arrow {
  bottom: 0;
  left: 5px;
  margin-bottom: -5px;
  border-width: 5px 5px 0;
  border-top-color: #000;
}
.tooltip.right .tooltip-arrow {
  top: 50%;
  left: 0;
  margin-top: -5px;
  border-width: 5px 5px 5px 0;
  border-right-color: #000;
}
.tooltip.left .tooltip-arrow {
  top: 50%;
  right: 0;
  margin-top: -5px;
  border-width: 5px 0 5px 5px;
  border-left-color: #000;
}
.tooltip.bottom .tooltip-arrow {
  top: 0;
  left: 50%;
  margin-left: -5px;
  border-width: 0 5px 5px;
  border-bottom-color: #000;
}
.tooltip.bottom-left .tooltip-arrow {
  top: 0;
  right: 5px;
  margin-top: -5px;
  border-width: 0 5px 5px;
  border-bottom-color: #000;
}
.tooltip.bottom-right .tooltip-arrow {
  top: 0;
  left: 5px;
  margin-top: -5px;
  border-width: 0 5px 5px;
  border-bottom-color: #000;
}
.popover {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 1060;
  display: none;
  max-width: 276px;
  padding: 1px;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
  font-style: normal;
  font-weight: normal;
  letter-spacing: normal;
  line-break: auto;
  line-height: 1.42857143;
  text-align: left;
  text-align: start;
  text-decoration: none;
  text-shadow: none;
  text-transform: none;
  white-space: normal;
  word-break: normal;
  word-spacing: normal;
  word-wrap: normal;
  font-size: 13px;
  background-color: #fff;
  background-clip: padding-box;
  border: 1px solid #ccc;
  border: 1px solid rgba(0, 0, 0, 0.2);
  border-radius: 3px;
  -webkit-box-shadow: 0 5px 10px rgba(0, 0, 0, 0.2);
  box-shadow: 0 5px 10px rgba(0, 0, 0, 0.2);
}
.popover.top {
  margin-top: -10px;
}
.popover.right {
  margin-left: 10px;
}
.popover.bottom {
  margin-top: 10px;
}
.popover.left {
  margin-left: -10px;
}
.popover-title {
  margin: 0;
  padding: 8px 14px;
  font-size: 13px;
  background-color: #f7f7f7;
  border-bottom: 1px solid #ebebeb;
  border-radius: 2px 2px 0 0;
}
.popover-content {
  padding: 9px 14px;
}
.popover > .arrow,
.popover > .arrow:after {
  position: absolute;
  display: block;
  width: 0;
  height: 0;
  border-color: transparent;
  border-style: solid;
}
.popover > .arrow {
  border-width: 11px;
}
.popover > .arrow:after {
  border-width: 10px;
  content: "";
}
.popover.top > .arrow {
  left: 50%;
  margin-left: -11px;
  border-bottom-width: 0;
  border-top-color: #999999;
  border-top-color: rgba(0, 0, 0, 0.25);
  bottom: -11px;
}
.popover.top > .arrow:after {
  content: " ";
  bottom: 1px;
  margin-left: -10px;
  border-bottom-width: 0;
  border-top-color: #fff;
}
.popover.right > .arrow {
  top: 50%;
  left: -11px;
  margin-top: -11px;
  border-left-width: 0;
  border-right-color: #999999;
  border-right-color: rgba(0, 0, 0, 0.25);
}
.popover.right > .arrow:after {
  content: " ";
  left: 1px;
  bottom: -10px;
  border-left-width: 0;
  border-right-color: #fff;
}
.popover.bottom > .arrow {
  left: 50%;
  margin-left: -11px;
  border-top-width: 0;
  border-bottom-color: #999999;
  border-bottom-color: rgba(0, 0, 0, 0.25);
  top: -11px;
}
.popover.bottom > .arrow:after {
  content: " ";
  top: 1px;
  margin-left: -10px;
  border-top-width: 0;
  border-bottom-color: #fff;
}
.popover.left > .arrow {
  top: 50%;
  right: -11px;
  margin-top: -11px;
  border-right-width: 0;
  border-left-color: #999999;
  border-left-color: rgba(0, 0, 0, 0.25);
}
.popover.left > .arrow:after {
  content: " ";
  right: 1px;
  border-right-width: 0;
  border-left-color: #fff;
  bottom: -10px;
}
.carousel {
  position: relative;
}
.carousel-inner {
  position: relative;
  overflow: hidden;
  width: 100%;
}
.carousel-inner > .item {
  display: none;
  position: relative;
  -webkit-transition: 0.6s ease-in-out left;
  -o-transition: 0.6s ease-in-out left;
  transition: 0.6s ease-in-out left;
}
.carousel-inner > .item > img,
.carousel-inner > .item > a > img {
  line-height: 1;
}
@media all and (transform-3d), (-webkit-transform-3d) {
  .carousel-inner > .item {
    -webkit-transition: -webkit-transform 0.6s ease-in-out;
    -moz-transition: -moz-transform 0.6s ease-in-out;
    -o-transition: -o-transform 0.6s ease-in-out;
    transition: transform 0.6s ease-in-out;
    -webkit-backface-visibility: hidden;
    -moz-backface-visibility: hidden;
    backface-visibility: hidden;
    -webkit-perspective: 1000px;
    -moz-perspective: 1000px;
    perspective: 1000px;
  }
  .carousel-inner > .item.next,
  .carousel-inner > .item.active.right {
    -webkit-transform: translate3d(100%, 0, 0);
    transform: translate3d(100%, 0, 0);
    left: 0;
  }
  .carousel-inner > .item.prev,
  .carousel-inner > .item.active.left {
    -webkit-transform: translate3d(-100%, 0, 0);
    transform: translate3d(-100%, 0, 0);
    left: 0;
  }
  .carousel-inner > .item.next.left,
  .carousel-inner > .item.prev.right,
  .carousel-inner > .item.active {
    -webkit-transform: translate3d(0, 0, 0);
    transform: translate3d(0, 0, 0);
    left: 0;
  }
}
.carousel-inner > .active,
.carousel-inner > .next,
.carousel-inner > .prev {
  display: block;
}
.carousel-inner > .active {
  left: 0;
}
.carousel-inner > .next,
.carousel-inner > .prev {
  position: absolute;
  top: 0;
  width: 100%;
}
.carousel-inner > .next {
  left: 100%;
}
.carousel-inner > .prev {
  left: -100%;
}
.carousel-inner > .next.left,
.carousel-inner > .prev.right {
  left: 0;
}
.carousel-inner > .active.left {
  left: -100%;
}
.carousel-inner > .active.right {
  left: 100%;
}
.carousel-control {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 15%;
  opacity: 0.5;
  filter: alpha(opacity=50);
  font-size: 20px;
  color: #fff;
  text-align: center;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.6);
  background-color: rgba(0, 0, 0, 0);
}
.carousel-control.left {
  background-image: -webkit-linear-gradient(left, rgba(0, 0, 0, 0.5) 0%, rgba(0, 0, 0, 0.0001) 100%);
  background-image: -o-linear-gradient(left, rgba(0, 0, 0, 0.5) 0%, rgba(0, 0, 0, 0.0001) 100%);
  background-image: linear-gradient(to right, rgba(0, 0, 0, 0.5) 0%, rgba(0, 0, 0, 0.0001) 100%);
  background-repeat: repeat-x;
  filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='#80000000', endColorstr='#00000000', GradientType=1);
}
.carousel-control.right {
  left: auto;
  right: 0;
  background-image: -webkit-linear-gradient(left, rgba(0, 0, 0, 0.0001) 0%, rgba(0, 0, 0, 0.5) 100%);
  background-image: -o-linear-gradient(left, rgba(0, 0, 0, 0.0001) 0%, rgba(0, 0, 0, 0.5) 100%);
  background-image: linear-gradient(to right, rgba(0, 0, 0, 0.0001) 0%, rgba(0, 0, 0, 0.5) 100%);
  background-repeat: repeat-x;
  filter: progid:DXImageTransform.Microsoft.gradient(startColorstr='#00000000', endColorstr='#80000000', GradientType=1);
}
.carousel-control:hover,
.carousel-control:focus {
  outline: 0;
  color: #fff;
  text-decoration: none;
  opacity: 0.9;
  filter: alpha(opacity=90);
}
.carousel-control .icon-prev,
.carousel-control .icon-next,
.carousel-control .glyphicon-chevron-left,
.carousel-control .glyphicon-chevron-right {
  position: absolute;
  top: 50%;
  margin-top: -10px;
  z-index: 5;
  display: inline-block;
}
.carousel-control .icon-prev,
.carousel-control .glyphicon-chevron-left {
  left: 50%;
  margin-left: -10px;
}
.carousel-control .icon-next,
.carousel-control .glyphicon-chevron-right {
  right: 50%;
  margin-right: -10px;
}
.carousel-control .icon-prev,
.carousel-control .icon-next {
  width: 20px;
  height: 20px;
  line-height: 1;
  font-family: serif;
}
.carousel-control .icon-prev:before {
  content: '\2039';
}
.carousel-control .icon-next:before {
  content: '\203a';
}
.carousel-indicators {
  position: absolute;
  bottom: 10px;
  left: 50%;
  z-index: 15;
  width: 60%;
  margin-left: -30%;
  padding-left: 0;
  list-style: none;
  text-align: center;
}
.carousel-indicators li {
  display: inline-block;
  width: 10px;
  height: 10px;
  margin: 1px;
  text-indent: -999px;
  border: 1px solid #fff;
  border-radius: 10px;
  cursor: pointer;
  background-color: #000 \9;
  background-color: rgba(0, 0, 0, 0);
}
.carousel-indicators .active {
  margin: 0;
  width: 12px;
  height: 12px;
  background-color: #fff;
}
.carousel-caption {
  position: absolute;
  left: 15%;
  right: 15%;
  bottom: 20px;
  z-index: 10;
  padding-top: 20px;
  padding-bottom: 20px;
  color: #fff;
  text-align: center;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.6);
}
.carousel-caption .btn {
  text-shadow: none;
}
@media screen and (min-width: 768px) {
  .carousel-control .glyphicon-chevron-left,
  .carousel-control .glyphicon-chevron-right,
  .carousel-control .icon-prev,
  .carousel-control .icon-next {
    width: 30px;
    height: 30px;
    margin-top: -10px;
    font-size: 30px;
  }
  .carousel-control .glyphicon-chevron-left,
  .carousel-control .icon-prev {
    margin-left: -10px;
  }
  .carousel-control .glyphicon-chevron-right,
  .carousel-control .icon-next {
    margin-right: -10px;
  }
  .carousel-caption {
    left: 20%;
    right: 20%;
    padding-bottom: 30px;
  }
  .carousel-indicators {
    bottom: 20px;
  }
}
.clearfix:before,
.clearfix:after,
.dl-horizontal dd:before,
.dl-horizontal dd:after,
.container:before,
.container:after,
.container-fluid:before,
.container-fluid:after,
.row:before,
.row:after,
.form-horizontal .form-group:before,
.form-horizontal .form-group:after,
.btn-toolbar:before,
.btn-toolbar:after,
.btn-group-vertical > .btn-group:before,
.btn-group-vertical > .btn-group:after,
.nav:before,
.nav:after,
.navbar:before,
.navbar:after,
.navbar-header:before,
.navbar-header:after,
.navbar-collapse:before,
.navbar-collapse:after,
.pager:before,
.pager:after,
.panel-body:before,
.panel-body:after,
.modal-header:before,
.modal-header:after,
.modal-footer:before,
.modal-footer:after,
.item_buttons:before,
.item_buttons:after {
  content: " ";
  display: table;
}
.clearfix:after,
.dl-horizontal dd:after,
.container:after,
.container-fluid:after,
.row:after,
.form-horizontal .form-group:after,
.btn-toolbar:after,
.btn-group-vertical > .btn-group:after,
.nav:after,
.navbar:after,
.navbar-header:after,
.navbar-collapse:after,
.pager:after,
.panel-body:after,
.modal-header:after,
.modal-footer:after,
.item_buttons:after {
  clear: both;
}
.center-block {
  display: block;
  margin-left: auto;
  margin-right: auto;
}
.pull-right {
  float: right !important;
}
.pull-left {
  float: left !important;
}
.hide {
  display: none !important;
}
.show {
  display: block !important;
}
.invisible {
  visibility: hidden;
}
.text-hide {
  font: 0/0 a;
  color: transparent;
  text-shadow: none;
  background-color: transparent;
  border: 0;
}
.hidden {
  display: none !important;
}
.affix {
  position: fixed;
}
@-ms-viewport {
  width: device-width;
}
.visible-xs,
.visible-sm,
.visible-md,
.visible-lg {
  display: none !important;
}
.visible-xs-block,
.visible-xs-inline,
.visible-xs-inline-block,
.visible-sm-block,
.visible-sm-inline,
.visible-sm-inline-block,
.visible-md-block,
.visible-md-inline,
.visible-md-inline-block,
.visible-lg-block,
.visible-lg-inline,
.visible-lg-inline-block {
  display: none !important;
}
@media (max-width: 767px) {
  .visible-xs {
    display: block !important;
  }
  table.visible-xs {
    display: table !important;
  }
  tr.visible-xs {
    display: table-row !important;
  }
  th.visible-xs,
  td.visible-xs {
    display: table-cell !important;
  }
}
@media (max-width: 767px) {
  .visible-xs-block {
    display: block !important;
  }
}
@media (max-width: 767px) {
  .visible-xs-inline {
    display: inline !important;
  }
}
@media (max-width: 767px) {
  .visible-xs-inline-block {
    display: inline-block !important;
  }
}
@media (min-width: 768px) and (max-width: 991px) {
  .visible-sm {
    display: block !important;
  }
  table.visible-sm {
    display: table !important;
  }
  tr.visible-sm {
    display: table-row !important;
  }
  th.visible-sm,
  td.visible-sm {
    display: table-cell !important;
  }
}
@media (min-width: 768px) and (max-width: 991px) {
  .visible-sm-block {
    display: block !important;
  }
}
@media (min-width: 768px) and (max-width: 991px) {
  .visible-sm-inline {
    display: inline !important;
  }
}
@media (min-width: 768px) and (max-width: 991px) {
  .visible-sm-inline-block {
    display: inline-block !important;
  }
}
@media (min-width: 992px) and (max-width: 1199px) {
  .visible-md {
    display: block !important;
  }
  table.visible-md {
    display: table !important;
  }
  tr.visible-md {
    display: table-row !important;
  }
  th.visible-md,
  td.visible-md {
    display: table-cell !important;
  }
}
@media (min-width: 992px) and (max-width: 1199px) {
  .visible-md-block {
    display: block !important;
  }
}
@media (min-width: 992px) and (max-width: 1199px) {
  .visible-md-inline {
    display: inline !important;
  }
}
@media (min-width: 992px) and (max-width: 1199px) {
  .visible-md-inline-block {
    display: inline-block !important;
  }
}
@media (min-width: 1200px) {
  .visible-lg {
    display: block !important;
  }
  table.visible-lg {
    display: table !important;
  }
  tr.visible-lg {
    display: table-row !important;
  }
  th.visible-lg,
  td.visible-lg {
    display: table-cell !important;
  }
}
@media (min-width: 1200px) {
  .visible-lg-block {
    display: block !important;
  }
}
@media (min-width: 1200px) {
  .visible-lg-inline {
    display: inline !important;
  }
}
@media (min-width: 1200px) {
  .visible-lg-inline-block {
    display: inline-block !important;
  }
}
@media (max-width: 767px) {
  .hidden-xs {
    display: none !important;
  }
}
@media (min-width: 768px) and (max-width: 991px) {
  .hidden-sm {
    display: none !important;
  }
}
@media (min-width: 992px) and (max-width: 1199px) {
  .hidden-md {
    display: none !important;
  }
}
@media (min-width: 1200px) {
  .hidden-lg {
    display: none !important;
  }
}
.visible-print {
  display: none !important;
}
@media print {
  .visible-print {
    display: block !important;
  }
  table.visible-print {
    display: table !important;
  }
  tr.visible-print {
    display: table-row !important;
  }
  th.visible-print,
  td.visible-print {
    display: table-cell !important;
  }
}
.visible-print-block {
  display: none !important;
}
@media print {
  .visible-print-block {
    display: block !important;
  }
}
.visible-print-inline {
  display: none !important;
}
@media print {
  .visible-print-inline {
    display: inline !important;
  }
}
.visible-print-inline-block {
  display: none !important;
}
@media print {
  .visible-print-inline-block {
    display: inline-block !important;
  }
}
@media print {
  .hidden-print {
    display: none !important;
  }
}
/*!
*
* Font Awesome
*
*/
/*!
 *  Font Awesome 4.2.0 by @davegandy - http://fontawesome.io - @fontawesome
 *  License - http://fontawesome.io/license (Font: SIL OFL 1.1, CSS: MIT License)
 */
/* FONT PATH
 * -------------------------- */
@font-face {
  font-family: 'FontAwesome';
  src: url('../components/font-awesome/fonts/fontawesome-webfont.eot?v=4.2.0');
  src: url('../components/font-awesome/fonts/fontawesome-webfont.eot?#iefix&v=4.2.0') format('embedded-opentype'), url('../components/font-awesome/fonts/fontawesome-webfont.woff?v=4.2.0') format('woff'), url('../components/font-awesome/fonts/fontawesome-webfont.ttf?v=4.2.0') format('truetype'), url('../components/font-awesome/fonts/fontawesome-webfont.svg?v=4.2.0#fontawesomeregular') format('svg');
  font-weight: normal;
  font-style: normal;
}
.fa {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
/* makes the font 33% larger relative to the icon container */
.fa-lg {
  font-size: 1.33333333em;
  line-height: 0.75em;
  vertical-align: -15%;
}
.fa-2x {
  font-size: 2em;
}
.fa-3x {
  font-size: 3em;
}
.fa-4x {
  font-size: 4em;
}
.fa-5x {
  font-size: 5em;
}
.fa-fw {
  width: 1.28571429em;
  text-align: center;
}
.fa-ul {
  padding-left: 0;
  margin-left: 2.14285714em;
  list-style-type: none;
}
.fa-ul > li {
  position: relative;
}
.fa-li {
  position: absolute;
  left: -2.14285714em;
  width: 2.14285714em;
  top: 0.14285714em;
  text-align: center;
}
.fa-li.fa-lg {
  left: -1.85714286em;
}
.fa-border {
  padding: .2em .25em .15em;
  border: solid 0.08em #eee;
  border-radius: .1em;
}
.pull-right {
  float: right;
}
.pull-left {
  float: left;
}
.fa.pull-left {
  margin-right: .3em;
}
.fa.pull-right {
  margin-left: .3em;
}
.fa-spin {
  -webkit-animation: fa-spin 2s infinite linear;
  animation: fa-spin 2s infinite linear;
}
@-webkit-keyframes fa-spin {
  0% {
    -webkit-transform: rotate(0deg);
    transform: rotate(0deg);
  }
  100% {
    -webkit-transform: rotate(359deg);
    transform: rotate(359deg);
  }
}
@keyframes fa-spin {
  0% {
    -webkit-transform: rotate(0deg);
    transform: rotate(0deg);
  }
  100% {
    -webkit-transform: rotate(359deg);
    transform: rotate(359deg);
  }
}
.fa-rotate-90 {
  filter: progid:DXImageTransform.Microsoft.BasicImage(rotation=1);
  -webkit-transform: rotate(90deg);
  -ms-transform: rotate(90deg);
  transform: rotate(90deg);
}
.fa-rotate-180 {
  filter: progid:DXImageTransform.Microsoft.BasicImage(rotation=2);
  -webkit-transform: rotate(180deg);
  -ms-transform: rotate(180deg);
  transform: rotate(180deg);
}
.fa-rotate-270 {
  filter: progid:DXImageTransform.Microsoft.BasicImage(rotation=3);
  -webkit-transform: rotate(270deg);
  -ms-transform: rotate(270deg);
  transform: rotate(270deg);
}
.fa-flip-horizontal {
  filter: progid:DXImageTransform.Microsoft.BasicImage(rotation=0, mirror=1);
  -webkit-transform: scale(-1, 1);
  -ms-transform: scale(-1, 1);
  transform: scale(-1, 1);
}
.fa-flip-vertical {
  filter: progid:DXImageTransform.Microsoft.BasicImage(rotation=2, mirror=1);
  -webkit-transform: scale(1, -1);
  -ms-transform: scale(1, -1);
  transform: scale(1, -1);
}
:root .fa-rotate-90,
:root .fa-rotate-180,
:root .fa-rotate-270,
:root .fa-flip-horizontal,
:root .fa-flip-vertical {
  filter: none;
}
.fa-stack {
  position: relative;
  display: inline-block;
  width: 2em;
  height: 2em;
  line-height: 2em;
  vertical-align: middle;
}
.fa-stack-1x,
.fa-stack-2x {
  position: absolute;
  left: 0;
  width: 100%;
  text-align: center;
}
.fa-stack-1x {
  line-height: inherit;
}
.fa-stack-2x {
  font-size: 2em;
}
.fa-inverse {
  color: #fff;
}
/* Font Awesome uses the Unicode Private Use Area (PUA) to ensure screen
   readers do not read off random characters that represent icons */
.fa-glass:before {
  content: "\f000";
}
.fa-music:before {
  content: "\f001";
}
.fa-search:before {
  content: "\f002";
}
.fa-envelope-o:before {
  content: "\f003";
}
.fa-heart:before {
  content: "\f004";
}
.fa-star:before {
  content: "\f005";
}
.fa-star-o:before {
  content: "\f006";
}
.fa-user:before {
  content: "\f007";
}
.fa-film:before {
  content: "\f008";
}
.fa-th-large:before {
  content: "\f009";
}
.fa-th:before {
  content: "\f00a";
}
.fa-th-list:before {
  content: "\f00b";
}
.fa-check:before {
  content: "\f00c";
}
.fa-remove:before,
.fa-close:before,
.fa-times:before {
  content: "\f00d";
}
.fa-search-plus:before {
  content: "\f00e";
}
.fa-search-minus:before {
  content: "\f010";
}
.fa-power-off:before {
  content: "\f011";
}
.fa-signal:before {
  content: "\f012";
}
.fa-gear:before,
.fa-cog:before {
  content: "\f013";
}
.fa-trash-o:before {
  content: "\f014";
}
.fa-home:before {
  content: "\f015";
}
.fa-file-o:before {
  content: "\f016";
}
.fa-clock-o:before {
  content: "\f017";
}
.fa-road:before {
  content: "\f018";
}
.fa-download:before {
  content: "\f019";
}
.fa-arrow-circle-o-down:before {
  content: "\f01a";
}
.fa-arrow-circle-o-up:before {
  content: "\f01b";
}
.fa-inbox:before {
  content: "\f01c";
}
.fa-play-circle-o:before {
  content: "\f01d";
}
.fa-rotate-right:before,
.fa-repeat:before {
  content: "\f01e";
}
.fa-refresh:before {
  content: "\f021";
}
.fa-list-alt:before {
  content: "\f022";
}
.fa-lock:before {
  content: "\f023";
}
.fa-flag:before {
  content: "\f024";
}
.fa-headphones:before {
  content: "\f025";
}
.fa-volume-off:before {
  content: "\f026";
}
.fa-volume-down:before {
  content: "\f027";
}
.fa-volume-up:before {
  content: "\f028";
}
.fa-qrcode:before {
  content: "\f029";
}
.fa-barcode:before {
  content: "\f02a";
}
.fa-tag:before {
  content: "\f02b";
}
.fa-tags:before {
  content: "\f02c";
}
.fa-book:before {
  content: "\f02d";
}
.fa-bookmark:before {
  content: "\f02e";
}
.fa-print:before {
  content: "\f02f";
}
.fa-camera:before {
  content: "\f030";
}
.fa-font:before {
  content: "\f031";
}
.fa-bold:before {
  content: "\f032";
}
.fa-italic:before {
  content: "\f033";
}
.fa-text-height:before {
  content: "\f034";
}
.fa-text-width:before {
  content: "\f035";
}
.fa-align-left:before {
  content: "\f036";
}
.fa-align-center:before {
  content: "\f037";
}
.fa-align-right:before {
  content: "\f038";
}
.fa-align-justify:before {
  content: "\f039";
}
.fa-list:before {
  content: "\f03a";
}
.fa-dedent:before,
.fa-outdent:before {
  content: "\f03b";
}
.fa-indent:before {
  content: "\f03c";
}
.fa-video-camera:before {
  content: "\f03d";
}
.fa-photo:before,
.fa-image:before,
.fa-picture-o:before {
  content: "\f03e";
}
.fa-pencil:before {
  content: "\f040";
}
.fa-map-marker:before {
  content: "\f041";
}
.fa-adjust:before {
  content: "\f042";
}
.fa-tint:before {
  content: "\f043";
}
.fa-edit:before,
.fa-pencil-square-o:before {
  content: "\f044";
}
.fa-share-square-o:before {
  content: "\f045";
}
.fa-check-square-o:before {
  content: "\f046";
}
.fa-arrows:before {
  content: "\f047";
}
.fa-step-backward:before {
  content: "\f048";
}
.fa-fast-backward:before {
  content: "\f049";
}
.fa-backward:before {
  content: "\f04a";
}
.fa-play:before {
  content: "\f04b";
}
.fa-pause:before {
  content: "\f04c";
}
.fa-stop:before {
  content: "\f04d";
}
.fa-forward:before {
  content: "\f04e";
}
.fa-fast-forward:before {
  content: "\f050";
}
.fa-step-forward:before {
  content: "\f051";
}
.fa-eject:before {
  content: "\f052";
}
.fa-chevron-left:before {
  content: "\f053";
}
.fa-chevron-right:before {
  content: "\f054";
}
.fa-plus-circle:before {
  content: "\f055";
}
.fa-minus-circle:before {
  content: "\f056";
}
.fa-times-circle:before {
  content: "\f057";
}
.fa-check-circle:before {
  content: "\f058";
}
.fa-question-circle:before {
  content: "\f059";
}
.fa-info-circle:before {
  content: "\f05a";
}
.fa-crosshairs:before {
  content: "\f05b";
}
.fa-times-circle-o:before {
  content: "\f05c";
}
.fa-check-circle-o:before {
  content: "\f05d";
}
.fa-ban:before {
  content: "\f05e";
}
.fa-arrow-left:before {
  content: "\f060";
}
.fa-arrow-right:before {
  content: "\f061";
}
.fa-arrow-up:before {
  content: "\f062";
}
.fa-arrow-down:before {
  content: "\f063";
}
.fa-mail-forward:before,
.fa-share:before {
  content: "\f064";
}
.fa-expand:before {
  content: "\f065";
}
.fa-compress:before {
  content: "\f066";
}
.fa-plus:before {
  content: "\f067";
}
.fa-minus:before {
  content: "\f068";
}
.fa-asterisk:before {
  content: "\f069";
}
.fa-exclamation-circle:before {
  content: "\f06a";
}
.fa-gift:before {
  content: "\f06b";
}
.fa-leaf:before {
  content: "\f06c";
}
.fa-fire:before {
  content: "\f06d";
}
.fa-eye:before {
  content: "\f06e";
}
.fa-eye-slash:before {
  content: "\f070";
}
.fa-warning:before,
.fa-exclamation-triangle:before {
  content: "\f071";
}
.fa-plane:before {
  content: "\f072";
}
.fa-calendar:before {
  content: "\f073";
}
.fa-random:before {
  content: "\f074";
}
.fa-comment:before {
  content: "\f075";
}
.fa-magnet:before {
  content: "\f076";
}
.fa-chevron-up:before {
  content: "\f077";
}
.fa-chevron-down:before {
  content: "\f078";
}
.fa-retweet:before {
  content: "\f079";
}
.fa-shopping-cart:before {
  content: "\f07a";
}
.fa-folder:before {
  content: "\f07b";
}
.fa-folder-open:before {
  content: "\f07c";
}
.fa-arrows-v:before {
  content: "\f07d";
}
.fa-arrows-h:before {
  content: "\f07e";
}
.fa-bar-chart-o:before,
.fa-bar-chart:before {
  content: "\f080";
}
.fa-twitter-square:before {
  content: "\f081";
}
.fa-facebook-square:before {
  content: "\f082";
}
.fa-camera-retro:before {
  content: "\f083";
}
.fa-key:before {
  content: "\f084";
}
.fa-gears:before,
.fa-cogs:before {
  content: "\f085";
}
.fa-comments:before {
  content: "\f086";
}
.fa-thumbs-o-up:before {
  content: "\f087";
}
.fa-thumbs-o-down:before {
  content: "\f088";
}
.fa-star-half:before {
  content: "\f089";
}
.fa-heart-o:before {
  content: "\f08a";
}
.fa-sign-out:before {
  content: "\f08b";
}
.fa-linkedin-square:before {
  content: "\f08c";
}
.fa-thumb-tack:before {
  content: "\f08d";
}
.fa-external-link:before {
  content: "\f08e";
}
.fa-sign-in:before {
  content: "\f090";
}
.fa-trophy:before {
  content: "\f091";
}
.fa-github-square:before {
  content: "\f092";
}
.fa-upload:before {
  content: "\f093";
}
.fa-lemon-o:before {
  content: "\f094";
}
.fa-phone:before {
  content: "\f095";
}
.fa-square-o:before {
  content: "\f096";
}
.fa-bookmark-o:before {
  content: "\f097";
}
.fa-phone-square:before {
  content: "\f098";
}
.fa-twitter:before {
  content: "\f099";
}
.fa-facebook:before {
  content: "\f09a";
}
.fa-github:before {
  content: "\f09b";
}
.fa-unlock:before {
  content: "\f09c";
}
.fa-credit-card:before {
  content: "\f09d";
}
.fa-rss:before {
  content: "\f09e";
}
.fa-hdd-o:before {
  content: "\f0a0";
}
.fa-bullhorn:before {
  content: "\f0a1";
}
.fa-bell:before {
  content: "\f0f3";
}
.fa-certificate:before {
  content: "\f0a3";
}
.fa-hand-o-right:before {
  content: "\f0a4";
}
.fa-hand-o-left:before {
  content: "\f0a5";
}
.fa-hand-o-up:before {
  content: "\f0a6";
}
.fa-hand-o-down:before {
  content: "\f0a7";
}
.fa-arrow-circle-left:before {
  content: "\f0a8";
}
.fa-arrow-circle-right:before {
  content: "\f0a9";
}
.fa-arrow-circle-up:before {
  content: "\f0aa";
}
.fa-arrow-circle-down:before {
  content: "\f0ab";
}
.fa-globe:before {
  content: "\f0ac";
}
.fa-wrench:before {
  content: "\f0ad";
}
.fa-tasks:before {
  content: "\f0ae";
}
.fa-filter:before {
  content: "\f0b0";
}
.fa-briefcase:before {
  content: "\f0b1";
}
.fa-arrows-alt:before {
  content: "\f0b2";
}
.fa-group:before,
.fa-users:before {
  content: "\f0c0";
}
.fa-chain:before,
.fa-link:before {
  content: "\f0c1";
}
.fa-cloud:before {
  content: "\f0c2";
}
.fa-flask:before {
  content: "\f0c3";
}
.fa-cut:before,
.fa-scissors:before {
  content: "\f0c4";
}
.fa-copy:before,
.fa-files-o:before {
  content: "\f0c5";
}
.fa-paperclip:before {
  content: "\f0c6";
}
.fa-save:before,
.fa-floppy-o:before {
  content: "\f0c7";
}
.fa-square:before {
  content: "\f0c8";
}
.fa-navicon:before,
.fa-reorder:before,
.fa-bars:before {
  content: "\f0c9";
}
.fa-list-ul:before {
  content: "\f0ca";
}
.fa-list-ol:before {
  content: "\f0cb";
}
.fa-strikethrough:before {
  content: "\f0cc";
}
.fa-underline:before {
  content: "\f0cd";
}
.fa-table:before {
  content: "\f0ce";
}
.fa-magic:before {
  content: "\f0d0";
}
.fa-truck:before {
  content: "\f0d1";
}
.fa-pinterest:before {
  content: "\f0d2";
}
.fa-pinterest-square:before {
  content: "\f0d3";
}
.fa-google-plus-square:before {
  content: "\f0d4";
}
.fa-google-plus:before {
  content: "\f0d5";
}
.fa-money:before {
  content: "\f0d6";
}
.fa-caret-down:before {
  content: "\f0d7";
}
.fa-caret-up:before {
  content: "\f0d8";
}
.fa-caret-left:before {
  content: "\f0d9";
}
.fa-caret-right:before {
  content: "\f0da";
}
.fa-columns:before {
  content: "\f0db";
}
.fa-unsorted:before,
.fa-sort:before {
  content: "\f0dc";
}
.fa-sort-down:before,
.fa-sort-desc:before {
  content: "\f0dd";
}
.fa-sort-up:before,
.fa-sort-asc:before {
  content: "\f0de";
}
.fa-envelope:before {
  content: "\f0e0";
}
.fa-linkedin:before {
  content: "\f0e1";
}
.fa-rotate-left:before,
.fa-undo:before {
  content: "\f0e2";
}
.fa-legal:before,
.fa-gavel:before {
  content: "\f0e3";
}
.fa-dashboard:before,
.fa-tachometer:before {
  content: "\f0e4";
}
.fa-comment-o:before {
  content: "\f0e5";
}
.fa-comments-o:before {
  content: "\f0e6";
}
.fa-flash:before,
.fa-bolt:before {
  content: "\f0e7";
}
.fa-sitemap:before {
  content: "\f0e8";
}
.fa-umbrella:before {
  content: "\f0e9";
}
.fa-paste:before,
.fa-clipboard:before {
  content: "\f0ea";
}
.fa-lightbulb-o:before {
  content: "\f0eb";
}
.fa-exchange:before {
  content: "\f0ec";
}
.fa-cloud-download:before {
  content: "\f0ed";
}
.fa-cloud-upload:before {
  content: "\f0ee";
}
.fa-user-md:before {
  content: "\f0f0";
}
.fa-stethoscope:before {
  content: "\f0f1";
}
.fa-suitcase:before {
  content: "\f0f2";
}
.fa-bell-o:before {
  content: "\f0a2";
}
.fa-coffee:before {
  content: "\f0f4";
}
.fa-cutlery:before {
  content: "\f0f5";
}
.fa-file-text-o:before {
  content: "\f0f6";
}
.fa-building-o:before {
  content: "\f0f7";
}
.fa-hospital-o:before {
  content: "\f0f8";
}
.fa-ambulance:before {
  content: "\f0f9";
}
.fa-medkit:before {
  content: "\f0fa";
}
.fa-fighter-jet:before {
  content: "\f0fb";
}
.fa-beer:before {
  content: "\f0fc";
}
.fa-h-square:before {
  content: "\f0fd";
}
.fa-plus-square:before {
  content: "\f0fe";
}
.fa-angle-double-left:before {
  content: "\f100";
}
.fa-angle-double-right:before {
  content: "\f101";
}
.fa-angle-double-up:before {
  content: "\f102";
}
.fa-angle-double-down:before {
  content: "\f103";
}
.fa-angle-left:before {
  content: "\f104";
}
.fa-angle-right:before {
  content: "\f105";
}
.fa-angle-up:before {
  content: "\f106";
}
.fa-angle-down:before {
  content: "\f107";
}
.fa-desktop:before {
  content: "\f108";
}
.fa-laptop:before {
  content: "\f109";
}
.fa-tablet:before {
  content: "\f10a";
}
.fa-mobile-phone:before,
.fa-mobile:before {
  content: "\f10b";
}
.fa-circle-o:before {
  content: "\f10c";
}
.fa-quote-left:before {
  content: "\f10d";
}
.fa-quote-right:before {
  content: "\f10e";
}
.fa-spinner:before {
  content: "\f110";
}
.fa-circle:before {
  content: "\f111";
}
.fa-mail-reply:before,
.fa-reply:before {
  content: "\f112";
}
.fa-github-alt:before {
  content: "\f113";
}
.fa-folder-o:before {
  content: "\f114";
}
.fa-folder-open-o:before {
  content: "\f115";
}
.fa-smile-o:before {
  content: "\f118";
}
.fa-frown-o:before {
  content: "\f119";
}
.fa-meh-o:before {
  content: "\f11a";
}
.fa-gamepad:before {
  content: "\f11b";
}
.fa-keyboard-o:before {
  content: "\f11c";
}
.fa-flag-o:before {
  content: "\f11d";
}
.fa-flag-checkered:before {
  content: "\f11e";
}
.fa-terminal:before {
  content: "\f120";
}
.fa-code:before {
  content: "\f121";
}
.fa-mail-reply-all:before,
.fa-reply-all:before {
  content: "\f122";
}
.fa-star-half-empty:before,
.fa-star-half-full:before,
.fa-star-half-o:before {
  content: "\f123";
}
.fa-location-arrow:before {
  content: "\f124";
}
.fa-crop:before {
  content: "\f125";
}
.fa-code-fork:before {
  content: "\f126";
}
.fa-unlink:before,
.fa-chain-broken:before {
  content: "\f127";
}
.fa-question:before {
  content: "\f128";
}
.fa-info:before {
  content: "\f129";
}
.fa-exclamation:before {
  content: "\f12a";
}
.fa-superscript:before {
  content: "\f12b";
}
.fa-subscript:before {
  content: "\f12c";
}
.fa-eraser:before {
  content: "\f12d";
}
.fa-puzzle-piece:before {
  content: "\f12e";
}
.fa-microphone:before {
  content: "\f130";
}
.fa-microphone-slash:before {
  content: "\f131";
}
.fa-shield:before {
  content: "\f132";
}
.fa-calendar-o:before {
  content: "\f133";
}
.fa-fire-extinguisher:before {
  content: "\f134";
}
.fa-rocket:before {
  content: "\f135";
}
.fa-maxcdn:before {
  content: "\f136";
}
.fa-chevron-circle-left:before {
  content: "\f137";
}
.fa-chevron-circle-right:before {
  content: "\f138";
}
.fa-chevron-circle-up:before {
  content: "\f139";
}
.fa-chevron-circle-down:before {
  content: "\f13a";
}
.fa-html5:before {
  content: "\f13b";
}
.fa-css3:before {
  content: "\f13c";
}
.fa-anchor:before {
  content: "\f13d";
}
.fa-unlock-alt:before {
  content: "\f13e";
}
.fa-bullseye:before {
  content: "\f140";
}
.fa-ellipsis-h:before {
  content: "\f141";
}
.fa-ellipsis-v:before {
  content: "\f142";
}
.fa-rss-square:before {
  content: "\f143";
}
.fa-play-circle:before {
  content: "\f144";
}
.fa-ticket:before {
  content: "\f145";
}
.fa-minus-square:before {
  content: "\f146";
}
.fa-minus-square-o:before {
  content: "\f147";
}
.fa-level-up:before {
  content: "\f148";
}
.fa-level-down:before {
  content: "\f149";
}
.fa-check-square:before {
  content: "\f14a";
}
.fa-pencil-square:before {
  content: "\f14b";
}
.fa-external-link-square:before {
  content: "\f14c";
}
.fa-share-square:before {
  content: "\f14d";
}
.fa-compass:before {
  content: "\f14e";
}
.fa-toggle-down:before,
.fa-caret-square-o-down:before {
  content: "\f150";
}
.fa-toggle-up:before,
.fa-caret-square-o-up:before {
  content: "\f151";
}
.fa-toggle-right:before,
.fa-caret-square-o-right:before {
  content: "\f152";
}
.fa-euro:before,
.fa-eur:before {
  content: "\f153";
}
.fa-gbp:before {
  content: "\f154";
}
.fa-dollar:before,
.fa-usd:before {
  content: "\f155";
}
.fa-rupee:before,
.fa-inr:before {
  content: "\f156";
}
.fa-cny:before,
.fa-rmb:before,
.fa-yen:before,
.fa-jpy:before {
  content: "\f157";
}
.fa-ruble:before,
.fa-rouble:before,
.fa-rub:before {
  content: "\f158";
}
.fa-won:before,
.fa-krw:before {
  content: "\f159";
}
.fa-bitcoin:before,
.fa-btc:before {
  content: "\f15a";
}
.fa-file:before {
  content: "\f15b";
}
.fa-file-text:before {
  content: "\f15c";
}
.fa-sort-alpha-asc:before {
  content: "\f15d";
}
.fa-sort-alpha-desc:before {
  content: "\f15e";
}
.fa-sort-amount-asc:before {
  content: "\f160";
}
.fa-sort-amount-desc:before {
  content: "\f161";
}
.fa-sort-numeric-asc:before {
  content: "\f162";
}
.fa-sort-numeric-desc:before {
  content: "\f163";
}
.fa-thumbs-up:before {
  content: "\f164";
}
.fa-thumbs-down:before {
  content: "\f165";
}
.fa-youtube-square:before {
  content: "\f166";
}
.fa-youtube:before {
  content: "\f167";
}
.fa-xing:before {
  content: "\f168";
}
.fa-xing-square:before {
  content: "\f169";
}
.fa-youtube-play:before {
  content: "\f16a";
}
.fa-dropbox:before {
  content: "\f16b";
}
.fa-stack-overflow:before {
  content: "\f16c";
}
.fa-instagram:before {
  content: "\f16d";
}
.fa-flickr:before {
  content: "\f16e";
}
.fa-adn:before {
  content: "\f170";
}
.fa-bitbucket:before {
  content: "\f171";
}
.fa-bitbucket-square:before {
  content: "\f172";
}
.fa-tumblr:before {
  content: "\f173";
}
.fa-tumblr-square:before {
  content: "\f174";
}
.fa-long-arrow-down:before {
  content: "\f175";
}
.fa-long-arrow-up:before {
  content: "\f176";
}
.fa-long-arrow-left:before {
  content: "\f177";
}
.fa-long-arrow-right:before {
  content: "\f178";
}
.fa-apple:before {
  content: "\f179";
}
.fa-windows:before {
  content: "\f17a";
}
.fa-android:before {
  content: "\f17b";
}
.fa-linux:before {
  content: "\f17c";
}
.fa-dribbble:before {
  content: "\f17d";
}
.fa-skype:before {
  content: "\f17e";
}
.fa-foursquare:before {
  content: "\f180";
}
.fa-trello:before {
  content: "\f181";
}
.fa-female:before {
  content: "\f182";
}
.fa-male:before {
  content: "\f183";
}
.fa-gittip:before {
  content: "\f184";
}
.fa-sun-o:before {
  content: "\f185";
}
.fa-moon-o:before {
  content: "\f186";
}
.fa-archive:before {
  content: "\f187";
}
.fa-bug:before {
  content: "\f188";
}
.fa-vk:before {
  content: "\f189";
}
.fa-weibo:before {
  content: "\f18a";
}
.fa-renren:before {
  content: "\f18b";
}
.fa-pagelines:before {
  content: "\f18c";
}
.fa-stack-exchange:before {
  content: "\f18d";
}
.fa-arrow-circle-o-right:before {
  content: "\f18e";
}
.fa-arrow-circle-o-left:before {
  content: "\f190";
}
.fa-toggle-left:before,
.fa-caret-square-o-left:before {
  content: "\f191";
}
.fa-dot-circle-o:before {
  content: "\f192";
}
.fa-wheelchair:before {
  content: "\f193";
}
.fa-vimeo-square:before {
  content: "\f194";
}
.fa-turkish-lira:before,
.fa-try:before {
  content: "\f195";
}
.fa-plus-square-o:before {
  content: "\f196";
}
.fa-space-shuttle:before {
  content: "\f197";
}
.fa-slack:before {
  content: "\f198";
}
.fa-envelope-square:before {
  content: "\f199";
}
.fa-wordpress:before {
  content: "\f19a";
}
.fa-openid:before {
  content: "\f19b";
}
.fa-institution:before,
.fa-bank:before,
.fa-university:before {
  content: "\f19c";
}
.fa-mortar-board:before,
.fa-graduation-cap:before {
  content: "\f19d";
}
.fa-yahoo:before {
  content: "\f19e";
}
.fa-google:before {
  content: "\f1a0";
}
.fa-reddit:before {
  content: "\f1a1";
}
.fa-reddit-square:before {
  content: "\f1a2";
}
.fa-stumbleupon-circle:before {
  content: "\f1a3";
}
.fa-stumbleupon:before {
  content: "\f1a4";
}
.fa-delicious:before {
  content: "\f1a5";
}
.fa-digg:before {
  content: "\f1a6";
}
.fa-pied-piper:before {
  content: "\f1a7";
}
.fa-pied-piper-alt:before {
  content: "\f1a8";
}
.fa-drupal:before {
  content: "\f1a9";
}
.fa-joomla:before {
  content: "\f1aa";
}
.fa-language:before {
  content: "\f1ab";
}
.fa-fax:before {
  content: "\f1ac";
}
.fa-building:before {
  content: "\f1ad";
}
.fa-child:before {
  content: "\f1ae";
}
.fa-paw:before {
  content: "\f1b0";
}
.fa-spoon:before {
  content: "\f1b1";
}
.fa-cube:before {
  content: "\f1b2";
}
.fa-cubes:before {
  content: "\f1b3";
}
.fa-behance:before {
  content: "\f1b4";
}
.fa-behance-square:before {
  content: "\f1b5";
}
.fa-steam:before {
  content: "\f1b6";
}
.fa-steam-square:before {
  content: "\f1b7";
}
.fa-recycle:before {
  content: "\f1b8";
}
.fa-automobile:before,
.fa-car:before {
  content: "\f1b9";
}
.fa-cab:before,
.fa-taxi:before {
  content: "\f1ba";
}
.fa-tree:before {
  content: "\f1bb";
}
.fa-spotify:before {
  content: "\f1bc";
}
.fa-deviantart:before {
  content: "\f1bd";
}
.fa-soundcloud:before {
  content: "\f1be";
}
.fa-database:before {
  content: "\f1c0";
}
.fa-file-pdf-o:before {
  content: "\f1c1";
}
.fa-file-word-o:before {
  content: "\f1c2";
}
.fa-file-excel-o:before {
  content: "\f1c3";
}
.fa-file-powerpoint-o:before {
  content: "\f1c4";
}
.fa-file-photo-o:before,
.fa-file-picture-o:before,
.fa-file-image-o:before {
  content: "\f1c5";
}
.fa-file-zip-o:before,
.fa-file-archive-o:before {
  content: "\f1c6";
}
.fa-file-sound-o:before,
.fa-file-audio-o:before {
  content: "\f1c7";
}
.fa-file-movie-o:before,
.fa-file-video-o:before {
  content: "\f1c8";
}
.fa-file-code-o:before {
  content: "\f1c9";
}
.fa-vine:before {
  content: "\f1ca";
}
.fa-codepen:before {
  content: "\f1cb";
}
.fa-jsfiddle:before {
  content: "\f1cc";
}
.fa-life-bouy:before,
.fa-life-buoy:before,
.fa-life-saver:before,
.fa-support:before,
.fa-life-ring:before {
  content: "\f1cd";
}
.fa-circle-o-notch:before {
  content: "\f1ce";
}
.fa-ra:before,
.fa-rebel:before {
  content: "\f1d0";
}
.fa-ge:before,
.fa-empire:before {
  content: "\f1d1";
}
.fa-git-square:before {
  content: "\f1d2";
}
.fa-git:before {
  content: "\f1d3";
}
.fa-hacker-news:before {
  content: "\f1d4";
}
.fa-tencent-weibo:before {
  content: "\f1d5";
}
.fa-qq:before {
  content: "\f1d6";
}
.fa-wechat:before,
.fa-weixin:before {
  content: "\f1d7";
}
.fa-send:before,
.fa-paper-plane:before {
  content: "\f1d8";
}
.fa-send-o:before,
.fa-paper-plane-o:before {
  content: "\f1d9";
}
.fa-history:before {
  content: "\f1da";
}
.fa-circle-thin:before {
  content: "\f1db";
}
.fa-header:before {
  content: "\f1dc";
}
.fa-paragraph:before {
  content: "\f1dd";
}
.fa-sliders:before {
  content: "\f1de";
}
.fa-share-alt:before {
  content: "\f1e0";
}
.fa-share-alt-square:before {
  content: "\f1e1";
}
.fa-bomb:before {
  content: "\f1e2";
}
.fa-soccer-ball-o:before,
.fa-futbol-o:before {
  content: "\f1e3";
}
.fa-tty:before {
  content: "\f1e4";
}
.fa-binoculars:before {
  content: "\f1e5";
}
.fa-plug:before {
  content: "\f1e6";
}
.fa-slideshare:before {
  content: "\f1e7";
}
.fa-twitch:before {
  content: "\f1e8";
}
.fa-yelp:before {
  content: "\f1e9";
}
.fa-newspaper-o:before {
  content: "\f1ea";
}
.fa-wifi:before {
  content: "\f1eb";
}
.fa-calculator:before {
  content: "\f1ec";
}
.fa-paypal:before {
  content: "\f1ed";
}
.fa-google-wallet:before {
  content: "\f1ee";
}
.fa-cc-visa:before {
  content: "\f1f0";
}
.fa-cc-mastercard:before {
  content: "\f1f1";
}
.fa-cc-discover:before {
  content: "\f1f2";
}
.fa-cc-amex:before {
  content: "\f1f3";
}
.fa-cc-paypal:before {
  content: "\f1f4";
}
.fa-cc-stripe:before {
  content: "\f1f5";
}
.fa-bell-slash:before {
  content: "\f1f6";
}
.fa-bell-slash-o:before {
  content: "\f1f7";
}
.fa-trash:before {
  content: "\f1f8";
}
.fa-copyright:before {
  content: "\f1f9";
}
.fa-at:before {
  content: "\f1fa";
}
.fa-eyedropper:before {
  content: "\f1fb";
}
.fa-paint-brush:before {
  content: "\f1fc";
}
.fa-birthday-cake:before {
  content: "\f1fd";
}
.fa-area-chart:before {
  content: "\f1fe";
}
.fa-pie-chart:before {
  content: "\f200";
}
.fa-line-chart:before {
  content: "\f201";
}
.fa-lastfm:before {
  content: "\f202";
}
.fa-lastfm-square:before {
  content: "\f203";
}
.fa-toggle-off:before {
  content: "\f204";
}
.fa-toggle-on:before {
  content: "\f205";
}
.fa-bicycle:before {
  content: "\f206";
}
.fa-bus:before {
  content: "\f207";
}
.fa-ioxhost:before {
  content: "\f208";
}
.fa-angellist:before {
  content: "\f209";
}
.fa-cc:before {
  content: "\f20a";
}
.fa-shekel:before,
.fa-sheqel:before,
.fa-ils:before {
  content: "\f20b";
}
.fa-meanpath:before {
  content: "\f20c";
}
/*!
*
* IPython base
*
*/
.modal.fade .modal-dialog {
  -webkit-transform: translate(0, 0);
  -ms-transform: translate(0, 0);
  -o-transform: translate(0, 0);
  transform: translate(0, 0);
}
code {
  color: #000;
}
pre {
  font-size: inherit;
  line-height: inherit;
}
label {
  font-weight: normal;
}
/* Make the page background atleast 100% the height of the view port */
/* Make the page itself atleast 70% the height of the view port */
.border-box-sizing {
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
}
.corner-all {
  border-radius: 2px;
}
.no-padding {
  padding: 0px;
}
/* Flexible box model classes */
/* Taken from Alex Russell http://infrequently.org/2009/08/css-3-progress/ */
/* This file is a compatability layer.  It allows the usage of flexible box 
model layouts accross multiple browsers, including older browsers.  The newest,
universal implementation of the flexible box model is used when available (see
`Modern browsers` comments below).  Browsers that are known to implement this 
new spec completely include:

    Firefox 28.0+
    Chrome 29.0+
    Internet Explorer 11+ 
    Opera 17.0+

Browsers not listed, including Safari, are supported via the styling under the
`Old browsers` comments below.
*/
.hbox {
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: horizontal;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: horizontal;
  -moz-box-align: stretch;
  display: box;
  box-orient: horizontal;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: row;
  align-items: stretch;
}
.hbox > * {
  /* Old browsers */
  -webkit-box-flex: 0;
  -moz-box-flex: 0;
  box-flex: 0;
  /* Modern browsers */
  flex: none;
}
.vbox {
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: vertical;
  -moz-box-align: stretch;
  display: box;
  box-orient: vertical;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: column;
  align-items: stretch;
}
.vbox > * {
  /* Old browsers */
  -webkit-box-flex: 0;
  -moz-box-flex: 0;
  box-flex: 0;
  /* Modern browsers */
  flex: none;
}
.hbox.reverse,
.vbox.reverse,
.reverse {
  /* Old browsers */
  -webkit-box-direction: reverse;
  -moz-box-direction: reverse;
  box-direction: reverse;
  /* Modern browsers */
  flex-direction: row-reverse;
}
.hbox.box-flex0,
.vbox.box-flex0,
.box-flex0 {
  /* Old browsers */
  -webkit-box-flex: 0;
  -moz-box-flex: 0;
  box-flex: 0;
  /* Modern browsers */
  flex: none;
  width: auto;
}
.hbox.box-flex1,
.vbox.box-flex1,
.box-flex1 {
  /* Old browsers */
  -webkit-box-flex: 1;
  -moz-box-flex: 1;
  box-flex: 1;
  /* Modern browsers */
  flex: 1;
}
.hbox.box-flex,
.vbox.box-flex,
.box-flex {
  /* Old browsers */
  /* Old browsers */
  -webkit-box-flex: 1;
  -moz-box-flex: 1;
  box-flex: 1;
  /* Modern browsers */
  flex: 1;
}
.hbox.box-flex2,
.vbox.box-flex2,
.box-flex2 {
  /* Old browsers */
  -webkit-box-flex: 2;
  -moz-box-flex: 2;
  box-flex: 2;
  /* Modern browsers */
  flex: 2;
}
.box-group1 {
  /*  Deprecated */
  -webkit-box-flex-group: 1;
  -moz-box-flex-group: 1;
  box-flex-group: 1;
}
.box-group2 {
  /* Deprecated */
  -webkit-box-flex-group: 2;
  -moz-box-flex-group: 2;
  box-flex-group: 2;
}
.hbox.start,
.vbox.start,
.start {
  /* Old browsers */
  -webkit-box-pack: start;
  -moz-box-pack: start;
  box-pack: start;
  /* Modern browsers */
  justify-content: flex-start;
}
.hbox.end,
.vbox.end,
.end {
  /* Old browsers */
  -webkit-box-pack: end;
  -moz-box-pack: end;
  box-pack: end;
  /* Modern browsers */
  justify-content: flex-end;
}
.hbox.center,
.vbox.center,
.center {
  /* Old browsers */
  -webkit-box-pack: center;
  -moz-box-pack: center;
  box-pack: center;
  /* Modern browsers */
  justify-content: center;
}
.hbox.baseline,
.vbox.baseline,
.baseline {
  /* Old browsers */
  -webkit-box-pack: baseline;
  -moz-box-pack: baseline;
  box-pack: baseline;
  /* Modern browsers */
  justify-content: baseline;
}
.hbox.stretch,
.vbox.stretch,
.stretch {
  /* Old browsers */
  -webkit-box-pack: stretch;
  -moz-box-pack: stretch;
  box-pack: stretch;
  /* Modern browsers */
  justify-content: stretch;
}
.hbox.align-start,
.vbox.align-start,
.align-start {
  /* Old browsers */
  -webkit-box-align: start;
  -moz-box-align: start;
  box-align: start;
  /* Modern browsers */
  align-items: flex-start;
}
.hbox.align-end,
.vbox.align-end,
.align-end {
  /* Old browsers */
  -webkit-box-align: end;
  -moz-box-align: end;
  box-align: end;
  /* Modern browsers */
  align-items: flex-end;
}
.hbox.align-center,
.vbox.align-center,
.align-center {
  /* Old browsers */
  -webkit-box-align: center;
  -moz-box-align: center;
  box-align: center;
  /* Modern browsers */
  align-items: center;
}
.hbox.align-baseline,
.vbox.align-baseline,
.align-baseline {
  /* Old browsers */
  -webkit-box-align: baseline;
  -moz-box-align: baseline;
  box-align: baseline;
  /* Modern browsers */
  align-items: baseline;
}
.hbox.align-stretch,
.vbox.align-stretch,
.align-stretch {
  /* Old browsers */
  -webkit-box-align: stretch;
  -moz-box-align: stretch;
  box-align: stretch;
  /* Modern browsers */
  align-items: stretch;
}
div.error {
  margin: 2em;
  text-align: center;
}
div.error > h1 {
  font-size: 500%;
  line-height: normal;
}
div.error > p {
  font-size: 200%;
  line-height: normal;
}
div.traceback-wrapper {
  text-align: left;
  max-width: 800px;
  margin: auto;
}
/**
 * Primary styles
 *
 * Author: Jupyter Development Team
 */
body {
  background-color: #fff;
  /* This makes sure that the body covers the entire window and needs to
       be in a different element than the display: box in wrapper below */
  position: absolute;
  left: 0px;
  right: 0px;
  top: 0px;
  bottom: 0px;
  overflow: visible;
}
body > #header {
  /* Initially hidden to prevent FLOUC */
  display: none;
  background-color: #fff;
  /* Display over codemirror */
  position: relative;
  z-index: 100;
}
body > #header #header-container {
  padding-bottom: 5px;
  padding-top: 5px;
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
}
body > #header .header-bar {
  width: 100%;
  height: 1px;
  background: #e7e7e7;
  margin-bottom: -1px;
}
@media print {
  body > #header {
    display: none !important;
  }
}
#header-spacer {
  width: 100%;
  visibility: hidden;
}
@media print {
  #header-spacer {
    display: none;
  }
}
#ipython_notebook {
  padding-left: 0px;
  padding-top: 1px;
  padding-bottom: 1px;
}
@media (max-width: 991px) {
  #ipython_notebook {
    margin-left: 10px;
  }
}
[dir="rtl"] #ipython_notebook {
  float: right !important;
}
#noscript {
  width: auto;
  padding-top: 16px;
  padding-bottom: 16px;
  text-align: center;
  font-size: 22px;
  color: red;
  font-weight: bold;
}
#ipython_notebook img {
  height: 28px;
}
#site {
  width: 100%;
  display: none;
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
  overflow: auto;
}
@media print {
  #site {
    height: auto !important;
  }
}
/* Smaller buttons */
.ui-button .ui-button-text {
  padding: 0.2em 0.8em;
  font-size: 77%;
}
input.ui-button {
  padding: 0.3em 0.9em;
}
span#login_widget {
  float: right;
}
span#login_widget > .button,
#logout {
  color: #333;
  background-color: #fff;
  border-color: #ccc;
}
span#login_widget > .button:focus,
#logout:focus,
span#login_widget > .button.focus,
#logout.focus {
  color: #333;
  background-color: #e6e6e6;
  border-color: #8c8c8c;
}
span#login_widget > .button:hover,
#logout:hover {
  color: #333;
  background-color: #e6e6e6;
  border-color: #adadad;
}
span#login_widget > .button:active,
#logout:active,
span#login_widget > .button.active,
#logout.active,
.open > .dropdown-togglespan#login_widget > .button,
.open > .dropdown-toggle#logout {
  color: #333;
  background-color: #e6e6e6;
  border-color: #adadad;
}
span#login_widget > .button:active:hover,
#logout:active:hover,
span#login_widget > .button.active:hover,
#logout.active:hover,
.open > .dropdown-togglespan#login_widget > .button:hover,
.open > .dropdown-toggle#logout:hover,
span#login_widget > .button:active:focus,
#logout:active:focus,
span#login_widget > .button.active:focus,
#logout.active:focus,
.open > .dropdown-togglespan#login_widget > .button:focus,
.open > .dropdown-toggle#logout:focus,
span#login_widget > .button:active.focus,
#logout:active.focus,
span#login_widget > .button.active.focus,
#logout.active.focus,
.open > .dropdown-togglespan#login_widget > .button.focus,
.open > .dropdown-toggle#logout.focus {
  color: #333;
  background-color: #d4d4d4;
  border-color: #8c8c8c;
}
span#login_widget > .button:active,
#logout:active,
span#login_widget > .button.active,
#logout.active,
.open > .dropdown-togglespan#login_widget > .button,
.open > .dropdown-toggle#logout {
  background-image: none;
}
span#login_widget > .button.disabled:hover,
#logout.disabled:hover,
span#login_widget > .button[disabled]:hover,
#logout[disabled]:hover,
fieldset[disabled] span#login_widget > .button:hover,
fieldset[disabled] #logout:hover,
span#login_widget > .button.disabled:focus,
#logout.disabled:focus,
span#login_widget > .button[disabled]:focus,
#logout[disabled]:focus,
fieldset[disabled] span#login_widget > .button:focus,
fieldset[disabled] #logout:focus,
span#login_widget > .button.disabled.focus,
#logout.disabled.focus,
span#login_widget > .button[disabled].focus,
#logout[disabled].focus,
fieldset[disabled] span#login_widget > .button.focus,
fieldset[disabled] #logout.focus {
  background-color: #fff;
  border-color: #ccc;
}
span#login_widget > .button .badge,
#logout .badge {
  color: #fff;
  background-color: #333;
}
.nav-header {
  text-transform: none;
}
#header > span {
  margin-top: 10px;
}
.modal_stretch .modal-dialog {
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: vertical;
  -moz-box-align: stretch;
  display: box;
  box-orient: vertical;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: column;
  align-items: stretch;
  min-height: 80vh;
}
.modal_stretch .modal-dialog .modal-body {
  max-height: calc(100vh - 200px);
  overflow: auto;
  flex: 1;
}
@media (min-width: 768px) {
  .modal .modal-dialog {
    width: 700px;
  }
}
@media (min-width: 768px) {
  select.form-control {
    margin-left: 12px;
    margin-right: 12px;
  }
}
/*!
*
* IPython auth
*
*/
.center-nav {
  display: inline-block;
  margin-bottom: -4px;
}
/*!
*
* IPython tree view
*
*/
/* We need an invisible input field on top of the sentense*/
/* "Drag file onto the list ..." */
.alternate_upload {
  background-color: none;
  display: inline;
}
.alternate_upload.form {
  padding: 0;
  margin: 0;
}
.alternate_upload input.fileinput {
  text-align: center;
  vertical-align: middle;
  display: inline;
  opacity: 0;
  z-index: 2;
  width: 12ex;
  margin-right: -12ex;
}
.alternate_upload .btn-upload {
  height: 22px;
}
/**
 * Primary styles
 *
 * Author: Jupyter Development Team
 */
[dir="rtl"] #tabs li {
  float: right;
}
ul#tabs {
  margin-bottom: 4px;
}
[dir="rtl"] ul#tabs {
  margin-right: 0px;
}
ul#tabs a {
  padding-top: 6px;
  padding-bottom: 4px;
}
ul.breadcrumb a:focus,
ul.breadcrumb a:hover {
  text-decoration: none;
}
ul.breadcrumb i.icon-home {
  font-size: 16px;
  margin-right: 4px;
}
ul.breadcrumb span {
  color: #5e5e5e;
}
.list_toolbar {
  padding: 4px 0 4px 0;
  vertical-align: middle;
}
.list_toolbar .tree-buttons {
  padding-top: 1px;
}
[dir="rtl"] .list_toolbar .tree-buttons {
  float: left !important;
}
[dir="rtl"] .list_toolbar .pull-right {
  padding-top: 1px;
  float: left !important;
}
[dir="rtl"] .list_toolbar .pull-left {
  float: right !important;
}
.dynamic-buttons {
  padding-top: 3px;
  display: inline-block;
}
.list_toolbar [class*="span"] {
  min-height: 24px;
}
.list_header {
  font-weight: bold;
  background-color: #EEE;
}
.list_placeholder {
  font-weight: bold;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 7px;
  padding-right: 7px;
}
.list_container {
  margin-top: 4px;
  margin-bottom: 20px;
  border: 1px solid #ddd;
  border-radius: 2px;
}
.list_container > div {
  border-bottom: 1px solid #ddd;
}
.list_container > div:hover .list-item {
  background-color: red;
}
.list_container > div:last-child {
  border: none;
}
.list_item:hover .list_item {
  background-color: #ddd;
}
.list_item a {
  text-decoration: none;
}
.list_item:hover {
  background-color: #fafafa;
}
.list_header > div,
.list_item > div {
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 7px;
  padding-right: 7px;
  line-height: 22px;
}
.list_header > div input,
.list_item > div input {
  margin-right: 7px;
  margin-left: 14px;
  vertical-align: baseline;
  line-height: 22px;
  position: relative;
  top: -1px;
}
.list_header > div .item_link,
.list_item > div .item_link {
  margin-left: -1px;
  vertical-align: baseline;
  line-height: 22px;
}
.new-file input[type=checkbox] {
  visibility: hidden;
}
.item_name {
  line-height: 22px;
  height: 24px;
}
.item_icon {
  font-size: 14px;
  color: #5e5e5e;
  margin-right: 7px;
  margin-left: 7px;
  line-height: 22px;
  vertical-align: baseline;
}
.item_buttons {
  line-height: 1em;
  margin-left: -5px;
}
.item_buttons .btn,
.item_buttons .btn-group,
.item_buttons .input-group {
  float: left;
}
.item_buttons > .btn,
.item_buttons > .btn-group,
.item_buttons > .input-group {
  margin-left: 5px;
}
.item_buttons .btn {
  min-width: 13ex;
}
.item_buttons .running-indicator {
  padding-top: 4px;
  color: #5cb85c;
}
.item_buttons .kernel-name {
  padding-top: 4px;
  color: #5bc0de;
  margin-right: 7px;
  float: left;
}
.toolbar_info {
  height: 24px;
  line-height: 24px;
}
.list_item input:not([type=checkbox]) {
  padding-top: 3px;
  padding-bottom: 3px;
  height: 22px;
  line-height: 14px;
  margin: 0px;
}
.highlight_text {
  color: blue;
}
#project_name {
  display: inline-block;
  padding-left: 7px;
  margin-left: -2px;
}
#project_name > .breadcrumb {
  padding: 0px;
  margin-bottom: 0px;
  background-color: transparent;
  font-weight: bold;
}
#tree-selector {
  padding-right: 0px;
}
[dir="rtl"] #tree-selector a {
  float: right;
}
#button-select-all {
  min-width: 50px;
}
#select-all {
  margin-left: 7px;
  margin-right: 2px;
}
.menu_icon {
  margin-right: 2px;
}
.tab-content .row {
  margin-left: 0px;
  margin-right: 0px;
}
.folder_icon:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: "\f114";
}
.folder_icon:before.pull-left {
  margin-right: .3em;
}
.folder_icon:before.pull-right {
  margin-left: .3em;
}
.notebook_icon:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: "\f02d";
  position: relative;
  top: -1px;
}
.notebook_icon:before.pull-left {
  margin-right: .3em;
}
.notebook_icon:before.pull-right {
  margin-left: .3em;
}
.running_notebook_icon:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: "\f02d";
  position: relative;
  top: -1px;
  color: #5cb85c;
}
.running_notebook_icon:before.pull-left {
  margin-right: .3em;
}
.running_notebook_icon:before.pull-right {
  margin-left: .3em;
}
.file_icon:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: "\f016";
  position: relative;
  top: -2px;
}
.file_icon:before.pull-left {
  margin-right: .3em;
}
.file_icon:before.pull-right {
  margin-left: .3em;
}
#notebook_toolbar .pull-right {
  padding-top: 0px;
  margin-right: -1px;
}
ul#new-menu {
  left: auto;
  right: 0;
}
[dir="rtl"] #new-menu {
  text-align: right;
}
.kernel-menu-icon {
  padding-right: 12px;
  width: 24px;
  content: "\f096";
}
.kernel-menu-icon:before {
  content: "\f096";
}
.kernel-menu-icon-current:before {
  content: "\f00c";
}
#tab_content {
  padding-top: 20px;
}
#running .panel-group .panel {
  margin-top: 3px;
  margin-bottom: 1em;
}
#running .panel-group .panel .panel-heading {
  background-color: #EEE;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 7px;
  padding-right: 7px;
  line-height: 22px;
}
#running .panel-group .panel .panel-heading a:focus,
#running .panel-group .panel .panel-heading a:hover {
  text-decoration: none;
}
#running .panel-group .panel .panel-body {
  padding: 0px;
}
#running .panel-group .panel .panel-body .list_container {
  margin-top: 0px;
  margin-bottom: 0px;
  border: 0px;
  border-radius: 0px;
}
#running .panel-group .panel .panel-body .list_container .list_item {
  border-bottom: 1px solid #ddd;
}
#running .panel-group .panel .panel-body .list_container .list_item:last-child {
  border-bottom: 0px;
}
[dir="rtl"] #running .col-sm-8 {
  float: right !important;
}
.delete-button {
  display: none;
}
.duplicate-button {
  display: none;
}
.rename-button {
  display: none;
}
.shutdown-button {
  display: none;
}
.dynamic-instructions {
  display: inline-block;
  padding-top: 4px;
}
/*!
*
* IPython text editor webapp
*
*/
.selected-keymap i.fa {
  padding: 0px 5px;
}
.selected-keymap i.fa:before {
  content: "\f00c";
}
#mode-menu {
  overflow: auto;
  max-height: 20em;
}
.edit_app #header {
  -webkit-box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
  box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
}
.edit_app #menubar .navbar {
  /* Use a negative 1 bottom margin, so the border overlaps the border of the
    header */
  margin-bottom: -1px;
}
.dirty-indicator {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  width: 20px;
}
.dirty-indicator.pull-left {
  margin-right: .3em;
}
.dirty-indicator.pull-right {
  margin-left: .3em;
}
.dirty-indicator-dirty {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  width: 20px;
}
.dirty-indicator-dirty.pull-left {
  margin-right: .3em;
}
.dirty-indicator-dirty.pull-right {
  margin-left: .3em;
}
.dirty-indicator-clean {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  width: 20px;
}
.dirty-indicator-clean.pull-left {
  margin-right: .3em;
}
.dirty-indicator-clean.pull-right {
  margin-left: .3em;
}
.dirty-indicator-clean:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: "\f00c";
}
.dirty-indicator-clean:before.pull-left {
  margin-right: .3em;
}
.dirty-indicator-clean:before.pull-right {
  margin-left: .3em;
}
#filename {
  font-size: 16pt;
  display: table;
  padding: 0px 5px;
}
#current-mode {
  padding-left: 5px;
  padding-right: 5px;
}
#texteditor-backdrop {
  padding-top: 20px;
  padding-bottom: 20px;
}
@media not print {
  #texteditor-backdrop {
    background-color: #EEE;
  }
}
@media print {
  #texteditor-backdrop #texteditor-container .CodeMirror-gutter,
  #texteditor-backdrop #texteditor-container .CodeMirror-gutters {
    background-color: #fff;
  }
}
@media not print {
  #texteditor-backdrop #texteditor-container .CodeMirror-gutter,
  #texteditor-backdrop #texteditor-container .CodeMirror-gutters {
    background-color: #fff;
  }
}
@media not print {
  #texteditor-backdrop #texteditor-container {
    padding: 0px;
    background-color: #fff;
    -webkit-box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
    box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
  }
}
/*!
*
* IPython notebook
*
*/
/* CSS font colors for translated ANSI colors. */
.ansibold {
  font-weight: bold;
}
/* use dark versions for foreground, to improve visibility */
.ansiblack {
  color: black;
}
.ansired {
  color: darkred;
}
.ansigreen {
  color: darkgreen;
}
.ansiyellow {
  color: #c4a000;
}
.ansiblue {
  color: darkblue;
}
.ansipurple {
  color: darkviolet;
}
.ansicyan {
  color: steelblue;
}
.ansigray {
  color: gray;
}
/* and light for background, for the same reason */
.ansibgblack {
  background-color: black;
}
.ansibgred {
  background-color: red;
}
.ansibggreen {
  background-color: green;
}
.ansibgyellow {
  background-color: yellow;
}
.ansibgblue {
  background-color: blue;
}
.ansibgpurple {
  background-color: magenta;
}
.ansibgcyan {
  background-color: cyan;
}
.ansibggray {
  background-color: gray;
}
div.cell {
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: vertical;
  -moz-box-align: stretch;
  display: box;
  box-orient: vertical;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: column;
  align-items: stretch;
  border-radius: 2px;
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
  border-width: 1px;
  border-style: solid;
  border-color: transparent;
  width: 100%;
  padding: 5px;
  /* This acts as a spacer between cells, that is outside the border */
  margin: 0px;
  outline: none;
  border-left-width: 1px;
  padding-left: 5px;
  background: linear-gradient(to right, transparent -40px, transparent 1px, transparent 1px, transparent 100%);
}
div.cell.jupyter-soft-selected {
  border-left-color: #90CAF9;
  border-left-color: #E3F2FD;
  border-left-width: 1px;
  padding-left: 5px;
  border-right-color: #E3F2FD;
  border-right-width: 1px;
  background: #E3F2FD;
}
@media print {
  div.cell.jupyter-soft-selected {
    border-color: transparent;
  }
}
div.cell.selected {
  border-color: #ababab;
  border-left-width: 0px;
  padding-left: 6px;
  background: linear-gradient(to right, #42A5F5 -40px, #42A5F5 5px, transparent 5px, transparent 100%);
}
@media print {
  div.cell.selected {
    border-color: transparent;
  }
}
div.cell.selected.jupyter-soft-selected {
  border-left-width: 0;
  padding-left: 6px;
  background: linear-gradient(to right, #42A5F5 -40px, #42A5F5 7px, #E3F2FD 7px, #E3F2FD 100%);
}
.edit_mode div.cell.selected {
  border-color: #66BB6A;
  border-left-width: 0px;
  padding-left: 6px;
  background: linear-gradient(to right, #66BB6A -40px, #66BB6A 5px, transparent 5px, transparent 100%);
}
@media print {
  .edit_mode div.cell.selected {
    border-color: transparent;
  }
}
.prompt {
  /* This needs to be wide enough for 3 digit prompt numbers: In[100]: */
  min-width: 14ex;
  /* This padding is tuned to match the padding on the CodeMirror editor. */
  padding: 0.4em;
  margin: 0px;
  font-family: monospace;
  text-align: right;
  /* This has to match that of the the CodeMirror class line-height below */
  line-height: 1.21429em;
  /* Don't highlight prompt number selection */
  -webkit-touch-callout: none;
  -webkit-user-select: none;
  -khtml-user-select: none;
  -moz-user-select: none;
  -ms-user-select: none;
  user-select: none;
  /* Use default cursor */
  cursor: default;
}
@media (max-width: 540px) {
  .prompt {
    text-align: left;
  }
}
div.inner_cell {
  min-width: 0;
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: vertical;
  -moz-box-align: stretch;
  display: box;
  box-orient: vertical;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: column;
  align-items: stretch;
  /* Old browsers */
  -webkit-box-flex: 1;
  -moz-box-flex: 1;
  box-flex: 1;
  /* Modern browsers */
  flex: 1;
}
/* input_area and input_prompt must match in top border and margin for alignment */
div.input_area {
  border: 1px solid #cfcfcf;
  border-radius: 2px;
  background: #f7f7f7;
  line-height: 1.21429em;
}
/* This is needed so that empty prompt areas can collapse to zero height when there
   is no content in the output_subarea and the prompt. The main purpose of this is
   to make sure that empty JavaScript output_subareas have no height. */
div.prompt:empty {
  padding-top: 0;
  padding-bottom: 0;
}
div.unrecognized_cell {
  padding: 5px 5px 5px 0px;
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: horizontal;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: horizontal;
  -moz-box-align: stretch;
  display: box;
  box-orient: horizontal;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: row;
  align-items: stretch;
}
div.unrecognized_cell .inner_cell {
  border-radius: 2px;
  padding: 5px;
  font-weight: bold;
  color: red;
  border: 1px solid #cfcfcf;
  background: #eaeaea;
}
div.unrecognized_cell .inner_cell a {
  color: inherit;
  text-decoration: none;
}
div.unrecognized_cell .inner_cell a:hover {
  color: inherit;
  text-decoration: none;
}
@media (max-width: 540px) {
  div.unrecognized_cell > div.prompt {
    display: none;
  }
}
div.code_cell {
  /* avoid page breaking on code cells when printing */
}
@media print {
  div.code_cell {
    page-break-inside: avoid;
  }
}
/* any special styling for code cells that are currently running goes here */
div.input {
  page-break-inside: avoid;
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: horizontal;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: horizontal;
  -moz-box-align: stretch;
  display: box;
  box-orient: horizontal;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: row;
  align-items: stretch;
}
@media (max-width: 540px) {
  div.input {
    /* Old browsers */
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-box-align: stretch;
    display: -moz-box;
    -moz-box-orient: vertical;
    -moz-box-align: stretch;
    display: box;
    box-orient: vertical;
    box-align: stretch;
    /* Modern browsers */
    display: flex;
    flex-direction: column;
    align-items: stretch;
  }
}
/* input_area and input_prompt must match in top border and margin for alignment */
div.input_prompt {
  color: #303F9F;
  border-top: 1px solid transparent;
}
div.input_area > div.highlight {
  margin: 0.4em;
  border: none;
  padding: 0px;
  background-color: transparent;
}
div.input_area > div.highlight > pre {
  margin: 0px;
  border: none;
  padding: 0px;
  background-color: transparent;
}
/* The following gets added to the <head> if it is detected that the user has a
 * monospace font with inconsistent normal/bold/italic height.  See
 * notebookmain.js.  Such fonts will have keywords vertically offset with
 * respect to the rest of the text.  The user should select a better font.
 * See: https://github.com/ipython/ipython/issues/1503
 *
 * .CodeMirror span {
 *      vertical-align: bottom;
 * }
 */
.CodeMirror {
  line-height: 1.21429em;
  /* Changed from 1em to our global default */
  font-size: 14px;
  height: auto;
  /* Changed to auto to autogrow */
  background: none;
  /* Changed from white to allow our bg to show through */
}
.CodeMirror-scroll {
  /*  The CodeMirror docs are a bit fuzzy on if overflow-y should be hidden or visible.*/
  /*  We have found that if it is visible, vertical scrollbars appear with font size changes.*/
  overflow-y: hidden;
  overflow-x: auto;
}
.CodeMirror-lines {
  /* In CM2, this used to be 0.4em, but in CM3 it went to 4px. We need the em value because */
  /* we have set a different line-height and want this to scale with that. */
  padding: 0.4em;
}
.CodeMirror-linenumber {
  padding: 0 8px 0 4px;
}
.CodeMirror-gutters {
  border-bottom-left-radius: 2px;
  border-top-left-radius: 2px;
}
.CodeMirror pre {
  /* In CM3 this went to 4px from 0 in CM2. We need the 0 value because of how we size */
  /* .CodeMirror-lines */
  padding: 0;
  border: 0;
  border-radius: 0;
}
/*

Original style from softwaremaniacs.org (c) Ivan Sagalaev <Maniac@SoftwareManiacs.Org>
Adapted from GitHub theme

*/
.highlight-base {
  color: #000;
}
.highlight-variable {
  color: #000;
}
.highlight-variable-2 {
  color: #1a1a1a;
}
.highlight-variable-3 {
  color: #333333;
}
.highlight-string {
  color: #BA2121;
}
.highlight-comment {
  color: #408080;
  font-style: italic;
}
.highlight-number {
  color: #080;
}
.highlight-atom {
  color: #88F;
}
.highlight-keyword {
  color: #008000;
  font-weight: bold;
}
.highlight-builtin {
  color: #008000;
}
.highlight-error {
  color: #f00;
}
.highlight-operator {
  color: #AA22FF;
  font-weight: bold;
}
.highlight-meta {
  color: #AA22FF;
}
/* previously not defined, copying from default codemirror */
.highlight-def {
  color: #00f;
}
.highlight-string-2 {
  color: #f50;
}
.highlight-qualifier {
  color: #555;
}
.highlight-bracket {
  color: #997;
}
.highlight-tag {
  color: #170;
}
.highlight-attribute {
  color: #00c;
}
.highlight-header {
  color: blue;
}
.highlight-quote {
  color: #090;
}
.highlight-link {
  color: #00c;
}
/* apply the same style to codemirror */
.cm-s-ipython span.cm-keyword {
  color: #008000;
  font-weight: bold;
}
.cm-s-ipython span.cm-atom {
  color: #88F;
}
.cm-s-ipython span.cm-number {
  color: #080;
}
.cm-s-ipython span.cm-def {
  color: #00f;
}
.cm-s-ipython span.cm-variable {
  color: #000;
}
.cm-s-ipython span.cm-operator {
  color: #AA22FF;
  font-weight: bold;
}
.cm-s-ipython span.cm-variable-2 {
  color: #1a1a1a;
}
.cm-s-ipython span.cm-variable-3 {
  color: #333333;
}
.cm-s-ipython span.cm-comment {
  color: #408080;
  font-style: italic;
}
.cm-s-ipython span.cm-string {
  color: #BA2121;
}
.cm-s-ipython span.cm-string-2 {
  color: #f50;
}
.cm-s-ipython span.cm-meta {
  color: #AA22FF;
}
.cm-s-ipython span.cm-qualifier {
  color: #555;
}
.cm-s-ipython span.cm-builtin {
  color: #008000;
}
.cm-s-ipython span.cm-bracket {
  color: #997;
}
.cm-s-ipython span.cm-tag {
  color: #170;
}
.cm-s-ipython span.cm-attribute {
  color: #00c;
}
.cm-s-ipython span.cm-header {
  color: blue;
}
.cm-s-ipython span.cm-quote {
  color: #090;
}
.cm-s-ipython span.cm-link {
  color: #00c;
}
.cm-s-ipython span.cm-error {
  color: #f00;
}
.cm-s-ipython span.cm-tab {
  background: url(data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADAAAAAMCAYAAAAkuj5RAAAAAXNSR0IArs4c6QAAAGFJREFUSMft1LsRQFAQheHPowAKoACx3IgEKtaEHujDjORSgWTH/ZOdnZOcM/sgk/kFFWY0qV8foQwS4MKBCS3qR6ixBJvElOobYAtivseIE120FaowJPN75GMu8j/LfMwNjh4HUpwg4LUAAAAASUVORK5CYII=);
  background-position: right;
  background-repeat: no-repeat;
}
div.output_wrapper {
  /* this position must be relative to enable descendents to be absolute within it */
  position: relative;
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: vertical;
  -moz-box-align: stretch;
  display: box;
  box-orient: vertical;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: column;
  align-items: stretch;
  z-index: 1;
}
/* class for the output area when it should be height-limited */
div.output_scroll {
  /* ideally, this would be max-height, but FF barfs all over that */
  height: 24em;
  /* FF needs this *and the wrapper* to specify full width, or it will shrinkwrap */
  width: 100%;
  overflow: auto;
  border-radius: 2px;
  -webkit-box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.8);
  box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.8);
  display: block;
}
/* output div while it is collapsed */
div.output_collapsed {
  margin: 0px;
  padding: 0px;
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: vertical;
  -moz-box-align: stretch;
  display: box;
  box-orient: vertical;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: column;
  align-items: stretch;
}
div.out_prompt_overlay {
  height: 100%;
  padding: 0px 0.4em;
  position: absolute;
  border-radius: 2px;
}
div.out_prompt_overlay:hover {
  /* use inner shadow to get border that is computed the same on WebKit/FF */
  -webkit-box-shadow: inset 0 0 1px #000;
  box-shadow: inset 0 0 1px #000;
  background: rgba(240, 240, 240, 0.5);
}
div.output_prompt {
  color: #D84315;
}
/* This class is the outer container of all output sections. */
div.output_area {
  padding: 0px;
  page-break-inside: avoid;
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: horizontal;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: horizontal;
  -moz-box-align: stretch;
  display: box;
  box-orient: horizontal;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: row;
  align-items: stretch;
}
div.output_area .MathJax_Display {
  text-align: left !important;
}
div.output_area .rendered_html table {
  margin-left: 0;
  margin-right: 0;
}
div.output_area .rendered_html img {
  margin-left: 0;
  margin-right: 0;
}
div.output_area img,
div.output_area svg {
  max-width: 100%;
  height: auto;
}
div.output_area img.unconfined,
div.output_area svg.unconfined {
  max-width: none;
}
/* This is needed to protect the pre formating from global settings such
   as that of bootstrap */
.output {
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: vertical;
  -moz-box-align: stretch;
  display: box;
  box-orient: vertical;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: column;
  align-items: stretch;
}
@media (max-width: 540px) {
  div.output_area {
    /* Old browsers */
    display: -webkit-box;
    -webkit-box-orient: vertical;
    -webkit-box-align: stretch;
    display: -moz-box;
    -moz-box-orient: vertical;
    -moz-box-align: stretch;
    display: box;
    box-orient: vertical;
    box-align: stretch;
    /* Modern browsers */
    display: flex;
    flex-direction: column;
    align-items: stretch;
  }
}
div.output_area pre {
  margin: 0;
  padding: 0;
  border: 0;
  vertical-align: baseline;
  color: black;
  background-color: transparent;
  border-radius: 0;
}
/* This class is for the output subarea inside the output_area and after
   the prompt div. */
div.output_subarea {
  overflow-x: auto;
  padding: 0.4em;
  /* Old browsers */
  -webkit-box-flex: 1;
  -moz-box-flex: 1;
  box-flex: 1;
  /* Modern browsers */
  flex: 1;
  max-width: calc(100% - 14ex);
}
div.output_scroll div.output_subarea {
  overflow-x: visible;
}
/* The rest of the output_* classes are for special styling of the different
   output types */
/* all text output has this class: */
div.output_text {
  text-align: left;
  color: #000;
  /* This has to match that of the the CodeMirror class line-height below */
  line-height: 1.21429em;
}
/* stdout/stderr are 'text' as well as 'stream', but execute_result/error are *not* streams */
div.output_stderr {
  background: #fdd;
  /* very light red background for stderr */
}
div.output_latex {
  text-align: left;
}
/* Empty output_javascript divs should have no height */
div.output_javascript:empty {
  padding: 0;
}
.js-error {
  color: darkred;
}
/* raw_input styles */
div.raw_input_container {
  line-height: 1.21429em;
  padding-top: 5px;
}
pre.raw_input_prompt {
  /* nothing needed here. */
}
input.raw_input {
  font-family: monospace;
  font-size: inherit;
  color: inherit;
  width: auto;
  /* make sure input baseline aligns with prompt */
  vertical-align: baseline;
  /* padding + margin = 0.5em between prompt and cursor */
  padding: 0em 0.25em;
  margin: 0em 0.25em;
}
input.raw_input:focus {
  box-shadow: none;
}
p.p-space {
  margin-bottom: 10px;
}
div.output_unrecognized {
  padding: 5px;
  font-weight: bold;
  color: red;
}
div.output_unrecognized a {
  color: inherit;
  text-decoration: none;
}
div.output_unrecognized a:hover {
  color: inherit;
  text-decoration: none;
}
.rendered_html {
  color: #000;
  /* any extras will just be numbers: */
}
.rendered_html em {
  font-style: italic;
}
.rendered_html strong {
  font-weight: bold;
}
.rendered_html u {
  text-decoration: underline;
}
.rendered_html :link {
  text-decoration: underline;
}
.rendered_html :visited {
  text-decoration: underline;
}
.rendered_html h1 {
  font-size: 185.7%;
  margin: 1.08em 0 0 0;
  font-weight: bold;
  line-height: 1.0;
}
.rendered_html h2 {
  font-size: 157.1%;
  margin: 1.27em 0 0 0;
  font-weight: bold;
  line-height: 1.0;
}
.rendered_html h3 {
  font-size: 128.6%;
  margin: 1.55em 0 0 0;
  font-weight: bold;
  line-height: 1.0;
}
.rendered_html h4 {
  font-size: 100%;
  margin: 2em 0 0 0;
  font-weight: bold;
  line-height: 1.0;
}
.rendered_html h5 {
  font-size: 100%;
  margin: 2em 0 0 0;
  font-weight: bold;
  line-height: 1.0;
  font-style: italic;
}
.rendered_html h6 {
  font-size: 100%;
  margin: 2em 0 0 0;
  font-weight: bold;
  line-height: 1.0;
  font-style: italic;
}
.rendered_html h1:first-child {
  margin-top: 0.538em;
}
.rendered_html h2:first-child {
  margin-top: 0.636em;
}
.rendered_html h3:first-child {
  margin-top: 0.777em;
}
.rendered_html h4:first-child {
  margin-top: 1em;
}
.rendered_html h5:first-child {
  margin-top: 1em;
}
.rendered_html h6:first-child {
  margin-top: 1em;
}
.rendered_html ul {
  list-style: disc;
  margin: 0em 2em;
  padding-left: 0px;
}
.rendered_html ul ul {
  list-style: square;
  margin: 0em 2em;
}
.rendered_html ul ul ul {
  list-style: circle;
  margin: 0em 2em;
}
.rendered_html ol {
  list-style: decimal;
  margin: 0em 2em;
  padding-left: 0px;
}
.rendered_html ol ol {
  list-style: upper-alpha;
  margin: 0em 2em;
}
.rendered_html ol ol ol {
  list-style: lower-alpha;
  margin: 0em 2em;
}
.rendered_html ol ol ol ol {
  list-style: lower-roman;
  margin: 0em 2em;
}
.rendered_html ol ol ol ol ol {
  list-style: decimal;
  margin: 0em 2em;
}
.rendered_html * + ul {
  margin-top: 1em;
}
.rendered_html * + ol {
  margin-top: 1em;
}
.rendered_html hr {
  color: black;
  background-color: black;
}
.rendered_html pre {
  margin: 1em 2em;
}
.rendered_html pre,
.rendered_html code {
  border: 0;
  background-color: #fff;
  color: #000;
  font-size: 100%;
  padding: 0px;
}
.rendered_html blockquote {
  margin: 1em 2em;
}
.rendered_html table {
  margin-left: auto;
  margin-right: auto;
  border: 1px solid black;
  border-collapse: collapse;
}
.rendered_html tr,
.rendered_html th,
.rendered_html td {
  border: 1px solid black;
  border-collapse: collapse;
  margin: 1em 2em;
}
.rendered_html td,
.rendered_html th {
  text-align: left;
  vertical-align: middle;
  padding: 4px;
}
.rendered_html th {
  font-weight: bold;
}
.rendered_html * + table {
  margin-top: 1em;
}
.rendered_html p {
  text-align: left;
}
.rendered_html * + p {
  margin-top: 1em;
}
.rendered_html img {
  display: block;
  margin-left: auto;
  margin-right: auto;
}
.rendered_html * + img {
  margin-top: 1em;
}
.rendered_html img,
.rendered_html svg {
  max-width: 100%;
  height: auto;
}
.rendered_html img.unconfined,
.rendered_html svg.unconfined {
  max-width: none;
}
div.text_cell {
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: horizontal;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: horizontal;
  -moz-box-align: stretch;
  display: box;
  box-orient: horizontal;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: row;
  align-items: stretch;
}
@media (max-width: 540px) {
  div.text_cell > div.prompt {
    display: none;
  }
}
div.text_cell_render {
  /*font-family: "Helvetica Neue", Arial, Helvetica, Geneva, sans-serif;*/
  outline: none;
  resize: none;
  width: inherit;
  border-style: none;
  padding: 0.5em 0.5em 0.5em 0.4em;
  color: #000;
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
}
a.anchor-link:link {
  text-decoration: none;
  padding: 0px 20px;
  visibility: hidden;
}
h1:hover .anchor-link,
h2:hover .anchor-link,
h3:hover .anchor-link,
h4:hover .anchor-link,
h5:hover .anchor-link,
h6:hover .anchor-link {
  visibility: visible;
}
.text_cell.rendered .input_area {
  display: none;
}
.text_cell.rendered .rendered_html {
  overflow-x: auto;
  overflow-y: hidden;
}
.text_cell.unrendered .text_cell_render {
  display: none;
}
.cm-header-1,
.cm-header-2,
.cm-header-3,
.cm-header-4,
.cm-header-5,
.cm-header-6 {
  font-weight: bold;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
}
.cm-header-1 {
  font-size: 185.7%;
}
.cm-header-2 {
  font-size: 157.1%;
}
.cm-header-3 {
  font-size: 128.6%;
}
.cm-header-4 {
  font-size: 110%;
}
.cm-header-5 {
  font-size: 100%;
  font-style: italic;
}
.cm-header-6 {
  font-size: 100%;
  font-style: italic;
}
/*!
*
* IPython notebook webapp
*
*/
@media (max-width: 767px) {
  .notebook_app {
    padding-left: 0px;
    padding-right: 0px;
  }
}
#ipython-main-app {
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
  height: 100%;
}
div#notebook_panel {
  margin: 0px;
  padding: 0px;
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
  height: 100%;
}
div#notebook {
  font-size: 14px;
  line-height: 20px;
  overflow-y: hidden;
  overflow-x: auto;
  width: 100%;
  /* This spaces the page away from the edge of the notebook area */
  padding-top: 20px;
  margin: 0px;
  outline: none;
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
  min-height: 100%;
}
@media not print {
  #notebook-container {
    padding: 15px;
    background-color: #fff;
    min-height: 0;
    -webkit-box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
    box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
  }
}
@media print {
  #notebook-container {
    width: 100%;
  }
}
div.ui-widget-content {
  border: 1px solid #ababab;
  outline: none;
}
pre.dialog {
  background-color: #f7f7f7;
  border: 1px solid #ddd;
  border-radius: 2px;
  padding: 0.4em;
  padding-left: 2em;
}
p.dialog {
  padding: 0.2em;
}
/* Word-wrap output correctly.  This is the CSS3 spelling, though Firefox seems
   to not honor it correctly.  Webkit browsers (Chrome, rekonq, Safari) do.
 */
pre,
code,
kbd,
samp {
  white-space: pre-wrap;
}
#fonttest {
  font-family: monospace;
}
p {
  margin-bottom: 0;
}
.end_space {
  min-height: 100px;
  transition: height .2s ease;
}
.notebook_app > #header {
  -webkit-box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
  box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
}
@media not print {
  .notebook_app {
    background-color: #EEE;
  }
}
kbd {
  border-style: solid;
  border-width: 1px;
  box-shadow: none;
  margin: 2px;
  padding-left: 2px;
  padding-right: 2px;
  padding-top: 1px;
  padding-bottom: 1px;
}
/* CSS for the cell toolbar */
.celltoolbar {
  border: thin solid #CFCFCF;
  border-bottom: none;
  background: #EEE;
  border-radius: 2px 2px 0px 0px;
  width: 100%;
  height: 29px;
  padding-right: 4px;
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: horizontal;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: horizontal;
  -moz-box-align: stretch;
  display: box;
  box-orient: horizontal;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: row;
  align-items: stretch;
  /* Old browsers */
  -webkit-box-pack: end;
  -moz-box-pack: end;
  box-pack: end;
  /* Modern browsers */
  justify-content: flex-end;
  display: -webkit-flex;
}
@media print {
  .celltoolbar {
    display: none;
  }
}
.ctb_hideshow {
  display: none;
  vertical-align: bottom;
}
/* ctb_show is added to the ctb_hideshow div to show the cell toolbar.
   Cell toolbars are only shown when the ctb_global_show class is also set.
*/
.ctb_global_show .ctb_show.ctb_hideshow {
  display: block;
}
.ctb_global_show .ctb_show + .input_area,
.ctb_global_show .ctb_show + div.text_cell_input,
.ctb_global_show .ctb_show ~ div.text_cell_render {
  border-top-right-radius: 0px;
  border-top-left-radius: 0px;
}
.ctb_global_show .ctb_show ~ div.text_cell_render {
  border: 1px solid #cfcfcf;
}
.celltoolbar {
  font-size: 87%;
  padding-top: 3px;
}
.celltoolbar select {
  display: block;
  width: 100%;
  height: 32px;
  padding: 6px 12px;
  font-size: 13px;
  line-height: 1.42857143;
  color: #555555;
  background-color: #fff;
  background-image: none;
  border: 1px solid #ccc;
  border-radius: 2px;
  -webkit-box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075);
  box-shadow: inset 0 1px 1px rgba(0, 0, 0, 0.075);
  -webkit-transition: border-color ease-in-out .15s, box-shadow ease-in-out .15s;
  -o-transition: border-color ease-in-out .15s, box-shadow ease-in-out .15s;
  transition: border-color ease-in-out .15s, box-shadow ease-in-out .15s;
  height: 30px;
  padding: 5px 10px;
  font-size: 12px;
  line-height: 1.5;
  border-radius: 1px;
  width: inherit;
  font-size: inherit;
  height: 22px;
  padding: 0px;
  display: inline-block;
}
.celltoolbar select:focus {
  border-color: #66afe9;
  outline: 0;
  -webkit-box-shadow: inset 0 1px 1px rgba(0,0,0,.075), 0 0 8px rgba(102, 175, 233, 0.6);
  box-shadow: inset 0 1px 1px rgba(0,0,0,.075), 0 0 8px rgba(102, 175, 233, 0.6);
}
.celltoolbar select::-moz-placeholder {
  color: #999;
  opacity: 1;
}
.celltoolbar select:-ms-input-placeholder {
  color: #999;
}
.celltoolbar select::-webkit-input-placeholder {
  color: #999;
}
.celltoolbar select::-ms-expand {
  border: 0;
  background-color: transparent;
}
.celltoolbar select[disabled],
.celltoolbar select[readonly],
fieldset[disabled] .celltoolbar select {
  background-color: #eeeeee;
  opacity: 1;
}
.celltoolbar select[disabled],
fieldset[disabled] .celltoolbar select {
  cursor: not-allowed;
}
textarea.celltoolbar select {
  height: auto;
}
select.celltoolbar select {
  height: 30px;
  line-height: 30px;
}
textarea.celltoolbar select,
select[multiple].celltoolbar select {
  height: auto;
}
.celltoolbar label {
  margin-left: 5px;
  margin-right: 5px;
}
.completions {
  position: absolute;
  z-index: 110;
  overflow: hidden;
  border: 1px solid #ababab;
  border-radius: 2px;
  -webkit-box-shadow: 0px 6px 10px -1px #adadad;
  box-shadow: 0px 6px 10px -1px #adadad;
  line-height: 1;
}
.completions select {
  background: white;
  outline: none;
  border: none;
  padding: 0px;
  margin: 0px;
  overflow: auto;
  font-family: monospace;
  font-size: 110%;
  color: #000;
  width: auto;
}
.completions select option.context {
  color: #286090;
}
#kernel_logo_widget {
  float: right !important;
  float: right;
}
#kernel_logo_widget .current_kernel_logo {
  display: none;
  margin-top: -1px;
  margin-bottom: -1px;
  width: 32px;
  height: 32px;
}
#menubar {
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
  margin-top: 1px;
}
#menubar .navbar {
  border-top: 1px;
  border-radius: 0px 0px 2px 2px;
  margin-bottom: 0px;
}
#menubar .navbar-toggle {
  float: left;
  padding-top: 7px;
  padding-bottom: 7px;
  border: none;
}
#menubar .navbar-collapse {
  clear: left;
}
.nav-wrapper {
  border-bottom: 1px solid #e7e7e7;
}
i.menu-icon {
  padding-top: 4px;
}
ul#help_menu li a {
  overflow: hidden;
  padding-right: 2.2em;
}
ul#help_menu li a i {
  margin-right: -1.2em;
}
.dropdown-submenu {
  position: relative;
}
.dropdown-submenu > .dropdown-menu {
  top: 0;
  left: 100%;
  margin-top: -6px;
  margin-left: -1px;
}
.dropdown-submenu:hover > .dropdown-menu {
  display: block;
}
.dropdown-submenu > a:after {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  display: block;
  content: "\f0da";
  float: right;
  color: #333333;
  margin-top: 2px;
  margin-right: -10px;
}
.dropdown-submenu > a:after.pull-left {
  margin-right: .3em;
}
.dropdown-submenu > a:after.pull-right {
  margin-left: .3em;
}
.dropdown-submenu:hover > a:after {
  color: #262626;
}
.dropdown-submenu.pull-left {
  float: none;
}
.dropdown-submenu.pull-left > .dropdown-menu {
  left: -100%;
  margin-left: 10px;
}
#notification_area {
  float: right !important;
  float: right;
  z-index: 10;
}
.indicator_area {
  float: right !important;
  float: right;
  color: #777;
  margin-left: 5px;
  margin-right: 5px;
  width: 11px;
  z-index: 10;
  text-align: center;
  width: auto;
}
#kernel_indicator {
  float: right !important;
  float: right;
  color: #777;
  margin-left: 5px;
  margin-right: 5px;
  width: 11px;
  z-index: 10;
  text-align: center;
  width: auto;
  border-left: 1px solid;
}
#kernel_indicator .kernel_indicator_name {
  padding-left: 5px;
  padding-right: 5px;
}
#modal_indicator {
  float: right !important;
  float: right;
  color: #777;
  margin-left: 5px;
  margin-right: 5px;
  width: 11px;
  z-index: 10;
  text-align: center;
  width: auto;
}
#readonly-indicator {
  float: right !important;
  float: right;
  color: #777;
  margin-left: 5px;
  margin-right: 5px;
  width: 11px;
  z-index: 10;
  text-align: center;
  width: auto;
  margin-top: 2px;
  margin-bottom: 0px;
  margin-left: 0px;
  margin-right: 0px;
  display: none;
}
.modal_indicator:before {
  width: 1.28571429em;
  text-align: center;
}
.edit_mode .modal_indicator:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: "\f040";
}
.edit_mode .modal_indicator:before.pull-left {
  margin-right: .3em;
}
.edit_mode .modal_indicator:before.pull-right {
  margin-left: .3em;
}
.command_mode .modal_indicator:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: ' ';
}
.command_mode .modal_indicator:before.pull-left {
  margin-right: .3em;
}
.command_mode .modal_indicator:before.pull-right {
  margin-left: .3em;
}
.kernel_idle_icon:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: "\f10c";
}
.kernel_idle_icon:before.pull-left {
  margin-right: .3em;
}
.kernel_idle_icon:before.pull-right {
  margin-left: .3em;
}
.kernel_busy_icon:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: "\f111";
}
.kernel_busy_icon:before.pull-left {
  margin-right: .3em;
}
.kernel_busy_icon:before.pull-right {
  margin-left: .3em;
}
.kernel_dead_icon:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: "\f1e2";
}
.kernel_dead_icon:before.pull-left {
  margin-right: .3em;
}
.kernel_dead_icon:before.pull-right {
  margin-left: .3em;
}
.kernel_disconnected_icon:before {
  display: inline-block;
  font: normal normal normal 14px/1 FontAwesome;
  font-size: inherit;
  text-rendering: auto;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  content: "\f127";
}
.kernel_disconnected_icon:before.pull-left {
  margin-right: .3em;
}
.kernel_disconnected_icon:before.pull-right {
  margin-left: .3em;
}
.notification_widget {
  color: #777;
  z-index: 10;
  background: rgba(240, 240, 240, 0.5);
  margin-right: 4px;
  color: #333;
  background-color: #fff;
  border-color: #ccc;
}
.notification_widget:focus,
.notification_widget.focus {
  color: #333;
  background-color: #e6e6e6;
  border-color: #8c8c8c;
}
.notification_widget:hover {
  color: #333;
  background-color: #e6e6e6;
  border-color: #adadad;
}
.notification_widget:active,
.notification_widget.active,
.open > .dropdown-toggle.notification_widget {
  color: #333;
  background-color: #e6e6e6;
  border-color: #adadad;
}
.notification_widget:active:hover,
.notification_widget.active:hover,
.open > .dropdown-toggle.notification_widget:hover,
.notification_widget:active:focus,
.notification_widget.active:focus,
.open > .dropdown-toggle.notification_widget:focus,
.notification_widget:active.focus,
.notification_widget.active.focus,
.open > .dropdown-toggle.notification_widget.focus {
  color: #333;
  background-color: #d4d4d4;
  border-color: #8c8c8c;
}
.notification_widget:active,
.notification_widget.active,
.open > .dropdown-toggle.notification_widget {
  background-image: none;
}
.notification_widget.disabled:hover,
.notification_widget[disabled]:hover,
fieldset[disabled] .notification_widget:hover,
.notification_widget.disabled:focus,
.notification_widget[disabled]:focus,
fieldset[disabled] .notification_widget:focus,
.notification_widget.disabled.focus,
.notification_widget[disabled].focus,
fieldset[disabled] .notification_widget.focus {
  background-color: #fff;
  border-color: #ccc;
}
.notification_widget .badge {
  color: #fff;
  background-color: #333;
}
.notification_widget.warning {
  color: #fff;
  background-color: #f0ad4e;
  border-color: #eea236;
}
.notification_widget.warning:focus,
.notification_widget.warning.focus {
  color: #fff;
  background-color: #ec971f;
  border-color: #985f0d;
}
.notification_widget.warning:hover {
  color: #fff;
  background-color: #ec971f;
  border-color: #d58512;
}
.notification_widget.warning:active,
.notification_widget.warning.active,
.open > .dropdown-toggle.notification_widget.warning {
  color: #fff;
  background-color: #ec971f;
  border-color: #d58512;
}
.notification_widget.warning:active:hover,
.notification_widget.warning.active:hover,
.open > .dropdown-toggle.notification_widget.warning:hover,
.notification_widget.warning:active:focus,
.notification_widget.warning.active:focus,
.open > .dropdown-toggle.notification_widget.warning:focus,
.notification_widget.warning:active.focus,
.notification_widget.warning.active.focus,
.open > .dropdown-toggle.notification_widget.warning.focus {
  color: #fff;
  background-color: #d58512;
  border-color: #985f0d;
}
.notification_widget.warning:active,
.notification_widget.warning.active,
.open > .dropdown-toggle.notification_widget.warning {
  background-image: none;
}
.notification_widget.warning.disabled:hover,
.notification_widget.warning[disabled]:hover,
fieldset[disabled] .notification_widget.warning:hover,
.notification_widget.warning.disabled:focus,
.notification_widget.warning[disabled]:focus,
fieldset[disabled] .notification_widget.warning:focus,
.notification_widget.warning.disabled.focus,
.notification_widget.warning[disabled].focus,
fieldset[disabled] .notification_widget.warning.focus {
  background-color: #f0ad4e;
  border-color: #eea236;
}
.notification_widget.warning .badge {
  color: #f0ad4e;
  background-color: #fff;
}
.notification_widget.success {
  color: #fff;
  background-color: #5cb85c;
  border-color: #4cae4c;
}
.notification_widget.success:focus,
.notification_widget.success.focus {
  color: #fff;
  background-color: #449d44;
  border-color: #255625;
}
.notification_widget.success:hover {
  color: #fff;
  background-color: #449d44;
  border-color: #398439;
}
.notification_widget.success:active,
.notification_widget.success.active,
.open > .dropdown-toggle.notification_widget.success {
  color: #fff;
  background-color: #449d44;
  border-color: #398439;
}
.notification_widget.success:active:hover,
.notification_widget.success.active:hover,
.open > .dropdown-toggle.notification_widget.success:hover,
.notification_widget.success:active:focus,
.notification_widget.success.active:focus,
.open > .dropdown-toggle.notification_widget.success:focus,
.notification_widget.success:active.focus,
.notification_widget.success.active.focus,
.open > .dropdown-toggle.notification_widget.success.focus {
  color: #fff;
  background-color: #398439;
  border-color: #255625;
}
.notification_widget.success:active,
.notification_widget.success.active,
.open > .dropdown-toggle.notification_widget.success {
  background-image: none;
}
.notification_widget.success.disabled:hover,
.notification_widget.success[disabled]:hover,
fieldset[disabled] .notification_widget.success:hover,
.notification_widget.success.disabled:focus,
.notification_widget.success[disabled]:focus,
fieldset[disabled] .notification_widget.success:focus,
.notification_widget.success.disabled.focus,
.notification_widget.success[disabled].focus,
fieldset[disabled] .notification_widget.success.focus {
  background-color: #5cb85c;
  border-color: #4cae4c;
}
.notification_widget.success .badge {
  color: #5cb85c;
  background-color: #fff;
}
.notification_widget.info {
  color: #fff;
  background-color: #5bc0de;
  border-color: #46b8da;
}
.notification_widget.info:focus,
.notification_widget.info.focus {
  color: #fff;
  background-color: #31b0d5;
  border-color: #1b6d85;
}
.notification_widget.info:hover {
  color: #fff;
  background-color: #31b0d5;
  border-color: #269abc;
}
.notification_widget.info:active,
.notification_widget.info.active,
.open > .dropdown-toggle.notification_widget.info {
  color: #fff;
  background-color: #31b0d5;
  border-color: #269abc;
}
.notification_widget.info:active:hover,
.notification_widget.info.active:hover,
.open > .dropdown-toggle.notification_widget.info:hover,
.notification_widget.info:active:focus,
.notification_widget.info.active:focus,
.open > .dropdown-toggle.notification_widget.info:focus,
.notification_widget.info:active.focus,
.notification_widget.info.active.focus,
.open > .dropdown-toggle.notification_widget.info.focus {
  color: #fff;
  background-color: #269abc;
  border-color: #1b6d85;
}
.notification_widget.info:active,
.notification_widget.info.active,
.open > .dropdown-toggle.notification_widget.info {
  background-image: none;
}
.notification_widget.info.disabled:hover,
.notification_widget.info[disabled]:hover,
fieldset[disabled] .notification_widget.info:hover,
.notification_widget.info.disabled:focus,
.notification_widget.info[disabled]:focus,
fieldset[disabled] .notification_widget.info:focus,
.notification_widget.info.disabled.focus,
.notification_widget.info[disabled].focus,
fieldset[disabled] .notification_widget.info.focus {
  background-color: #5bc0de;
  border-color: #46b8da;
}
.notification_widget.info .badge {
  color: #5bc0de;
  background-color: #fff;
}
.notification_widget.danger {
  color: #fff;
  background-color: #d9534f;
  border-color: #d43f3a;
}
.notification_widget.danger:focus,
.notification_widget.danger.focus {
  color: #fff;
  background-color: #c9302c;
  border-color: #761c19;
}
.notification_widget.danger:hover {
  color: #fff;
  background-color: #c9302c;
  border-color: #ac2925;
}
.notification_widget.danger:active,
.notification_widget.danger.active,
.open > .dropdown-toggle.notification_widget.danger {
  color: #fff;
  background-color: #c9302c;
  border-color: #ac2925;
}
.notification_widget.danger:active:hover,
.notification_widget.danger.active:hover,
.open > .dropdown-toggle.notification_widget.danger:hover,
.notification_widget.danger:active:focus,
.notification_widget.danger.active:focus,
.open > .dropdown-toggle.notification_widget.danger:focus,
.notification_widget.danger:active.focus,
.notification_widget.danger.active.focus,
.open > .dropdown-toggle.notification_widget.danger.focus {
  color: #fff;
  background-color: #ac2925;
  border-color: #761c19;
}
.notification_widget.danger:active,
.notification_widget.danger.active,
.open > .dropdown-toggle.notification_widget.danger {
  background-image: none;
}
.notification_widget.danger.disabled:hover,
.notification_widget.danger[disabled]:hover,
fieldset[disabled] .notification_widget.danger:hover,
.notification_widget.danger.disabled:focus,
.notification_widget.danger[disabled]:focus,
fieldset[disabled] .notification_widget.danger:focus,
.notification_widget.danger.disabled.focus,
.notification_widget.danger[disabled].focus,
fieldset[disabled] .notification_widget.danger.focus {
  background-color: #d9534f;
  border-color: #d43f3a;
}
.notification_widget.danger .badge {
  color: #d9534f;
  background-color: #fff;
}
div#pager {
  background-color: #fff;
  font-size: 14px;
  line-height: 20px;
  overflow: hidden;
  display: none;
  position: fixed;
  bottom: 0px;
  width: 100%;
  max-height: 50%;
  padding-top: 8px;
  -webkit-box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
  box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
  /* Display over codemirror */
  z-index: 100;
  /* Hack which prevents jquery ui resizable from changing top. */
  top: auto !important;
}
div#pager pre {
  line-height: 1.21429em;
  color: #000;
  background-color: #f7f7f7;
  padding: 0.4em;
}
div#pager #pager-button-area {
  position: absolute;
  top: 8px;
  right: 20px;
}
div#pager #pager-contents {
  position: relative;
  overflow: auto;
  width: 100%;
  height: 100%;
}
div#pager #pager-contents #pager-container {
  position: relative;
  padding: 15px 0px;
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
}
div#pager .ui-resizable-handle {
  top: 0px;
  height: 8px;
  background: #f7f7f7;
  border-top: 1px solid #cfcfcf;
  border-bottom: 1px solid #cfcfcf;
  /* This injects handle bars (a short, wide = symbol) for 
        the resize handle. */
}
div#pager .ui-resizable-handle::after {
  content: '';
  top: 2px;
  left: 50%;
  height: 3px;
  width: 30px;
  margin-left: -15px;
  position: absolute;
  border-top: 1px solid #cfcfcf;
}
.quickhelp {
  /* Old browsers */
  display: -webkit-box;
  -webkit-box-orient: horizontal;
  -webkit-box-align: stretch;
  display: -moz-box;
  -moz-box-orient: horizontal;
  -moz-box-align: stretch;
  display: box;
  box-orient: horizontal;
  box-align: stretch;
  /* Modern browsers */
  display: flex;
  flex-direction: row;
  align-items: stretch;
  line-height: 1.8em;
}
.shortcut_key {
  display: inline-block;
  width: 21ex;
  text-align: right;
  font-family: monospace;
}
.shortcut_descr {
  display: inline-block;
  /* Old browsers */
  -webkit-box-flex: 1;
  -moz-box-flex: 1;
  box-flex: 1;
  /* Modern browsers */
  flex: 1;
}
span.save_widget {
  margin-top: 6px;
}
span.save_widget span.filename {
  height: 1em;
  line-height: 1em;
  padding: 3px;
  margin-left: 16px;
  border: none;
  font-size: 146.5%;
  border-radius: 2px;
}
span.save_widget span.filename:hover {
  background-color: #e6e6e6;
}
span.checkpoint_status,
span.autosave_status {
  font-size: small;
}
@media (max-width: 767px) {
  span.save_widget {
    font-size: small;
  }
  span.checkpoint_status,
  span.autosave_status {
    display: none;
  }
}
@media (min-width: 768px) and (max-width: 991px) {
  span.checkpoint_status {
    display: none;
  }
  span.autosave_status {
    font-size: x-small;
  }
}
.toolbar {
  padding: 0px;
  margin-left: -5px;
  margin-top: 2px;
  margin-bottom: 5px;
  box-sizing: border-box;
  -moz-box-sizing: border-box;
  -webkit-box-sizing: border-box;
}
.toolbar select,
.toolbar label {
  width: auto;
  vertical-align: middle;
  margin-right: 2px;
  margin-bottom: 0px;
  display: inline;
  font-size: 92%;
  margin-left: 0.3em;
  margin-right: 0.3em;
  padding: 0px;
  padding-top: 3px;
}
.toolbar .btn {
  padding: 2px 8px;
}
.toolbar .btn-group {
  margin-top: 0px;
  margin-left: 5px;
}
#maintoolbar {
  margin-bottom: -3px;
  margin-top: -8px;
  border: 0px;
  min-height: 27px;
  margin-left: 0px;
  padding-top: 11px;
  padding-bottom: 3px;
}
#maintoolbar .navbar-text {
  float: none;
  vertical-align: middle;
  text-align: right;
  margin-left: 5px;
  margin-right: 0px;
  margin-top: 0px;
}
.select-xs {
  height: 24px;
}
.pulse,
.dropdown-menu > li > a.pulse,
li.pulse > a.dropdown-toggle,
li.pulse.open > a.dropdown-toggle {
  background-color: #F37626;
  color: white;
}
/**
 * Primary styles
 *
 * Author: Jupyter Development Team
 */
/** WARNING IF YOU ARE EDITTING THIS FILE, if this is a .css file, It has a lot
 * of chance of beeing generated from the ../less/[samename].less file, you can
 * try to get back the less file by reverting somme commit in history
 **/
/*
 * We'll try to get something pretty, so we
 * have some strange css to have the scroll bar on
 * the left with fix button on the top right of the tooltip
 */
@-moz-keyframes fadeOut {
  from {
    opacity: 1;
  }
  to {
    opacity: 0;
  }
}
@-webkit-keyframes fadeOut {
  from {
    opacity: 1;
  }
  to {
    opacity: 0;
  }
}
@-moz-keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
@-webkit-keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
/*properties of tooltip after "expand"*/
.bigtooltip {
  overflow: auto;
  height: 200px;
  -webkit-transition-property: height;
  -webkit-transition-duration: 500ms;
  -moz-transition-property: height;
  -moz-transition-duration: 500ms;
  transition-property: height;
  transition-duration: 500ms;
}
/*properties of tooltip before "expand"*/
.smalltooltip {
  -webkit-transition-property: height;
  -webkit-transition-duration: 500ms;
  -moz-transition-property: height;
  -moz-transition-duration: 500ms;
  transition-property: height;
  transition-duration: 500ms;
  text-overflow: ellipsis;
  overflow: hidden;
  height: 80px;
}
.tooltipbuttons {
  position: absolute;
  padding-right: 15px;
  top: 0px;
  right: 0px;
}
.tooltiptext {
  /*avoid the button to overlap on some docstring*/
  padding-right: 30px;
}
.ipython_tooltip {
  max-width: 700px;
  /*fade-in animation when inserted*/
  -webkit-animation: fadeOut 400ms;
  -moz-animation: fadeOut 400ms;
  animation: fadeOut 400ms;
  -webkit-animation: fadeIn 400ms;
  -moz-animation: fadeIn 400ms;
  animation: fadeIn 400ms;
  vertical-align: middle;
  background-color: #f7f7f7;
  overflow: visible;
  border: #ababab 1px solid;
  outline: none;
  padding: 3px;
  margin: 0px;
  padding-left: 7px;
  font-family: monospace;
  min-height: 50px;
  -moz-box-shadow: 0px 6px 10px -1px #adadad;
  -webkit-box-shadow: 0px 6px 10px -1px #adadad;
  box-shadow: 0px 6px 10px -1px #adadad;
  border-radius: 2px;
  position: absolute;
  z-index: 1000;
}
.ipython_tooltip a {
  float: right;
}
.ipython_tooltip .tooltiptext pre {
  border: 0;
  border-radius: 0;
  font-size: 100%;
  background-color: #f7f7f7;
}
.pretooltiparrow {
  left: 0px;
  margin: 0px;
  top: -16px;
  width: 40px;
  height: 16px;
  overflow: hidden;
  position: absolute;
}
.pretooltiparrow:before {
  background-color: #f7f7f7;
  border: 1px #ababab solid;
  z-index: 11;
  content: "";
  position: absolute;
  left: 15px;
  top: 10px;
  width: 25px;
  height: 25px;
  -webkit-transform: rotate(45deg);
  -moz-transform: rotate(45deg);
  -ms-transform: rotate(45deg);
  -o-transform: rotate(45deg);
}
ul.typeahead-list i {
  margin-left: -10px;
  width: 18px;
}
ul.typeahead-list {
  max-height: 80vh;
  overflow: auto;
}
ul.typeahead-list > li > a {
  /** Firefox bug **/
  /* see https://github.com/jupyter/notebook/issues/559 */
  white-space: normal;
}
.cmd-palette .modal-body {
  padding: 7px;
}
.cmd-palette form {
  background: white;
}
.cmd-palette input {
  outline: none;
}
.no-shortcut {
  display: none;
}
.command-shortcut:before {
  content: "(command)";
  padding-right: 3px;
  color: #777777;
}
.edit-shortcut:before {
  content: "(edit)";
  padding-right: 3px;
  color: #777777;
}
#find-and-replace #replace-preview .match,
#find-and-replace #replace-preview .insert {
  background-color: #BBDEFB;
  border-color: #90CAF9;
  border-style: solid;
  border-width: 1px;
  border-radius: 0px;
}
#find-and-replace #replace-preview .replace .match {
  background-color: #FFCDD2;
  border-color: #EF9A9A;
  border-radius: 0px;
}
#find-and-replace #replace-preview .replace .insert {
  background-color: #C8E6C9;
  border-color: #A5D6A7;
  border-radius: 0px;
}
#find-and-replace #replace-preview {
  max-height: 60vh;
  overflow: auto;
}
#find-and-replace #replace-preview pre {
  padding: 5px 10px;
}
.terminal-app {
  background: #EEE;
}
.terminal-app #header {
  background: #fff;
  -webkit-box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
  box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.2);
}
.terminal-app .terminal {
  width: 100%;
  float: left;
  font-family: monospace;
  color: white;
  background: black;
  padding: 0.4em;
  border-radius: 2px;
  -webkit-box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.4);
  box-shadow: 0px 0px 12px 1px rgba(87, 87, 87, 0.4);
}
.terminal-app .terminal,
.terminal-app .terminal dummy-screen {
  line-height: 1em;
  font-size: 14px;
}
.terminal-app .terminal .xterm-rows {
  padding: 10px;
}
.terminal-app .terminal-cursor {
  color: black;
  background: white;
}
.terminal-app #terminado-container {
  margin-top: 20px;
}
/*# sourceMappingURL=style.min.css.map */
    </style>
<style type="text/css">
    .highlight .hll { background-color: #ffffcc }
.highlight  { background: #f8f8f8; }
.highlight .c { color: #408080; font-style: italic } /* Comment */
.highlight .err { border: 1px solid #FF0000 } /* Error */
.highlight .k { color: #008000; font-weight: bold } /* Keyword */
.highlight .o { color: #666666 } /* Operator */
.highlight .ch { color: #408080; font-style: italic } /* Comment.Hashbang */
.highlight .cm { color: #408080; font-style: italic } /* Comment.Multiline */
.highlight .cp { color: #BC7A00 } /* Comment.Preproc */
.highlight .cpf { color: #408080; font-style: italic } /* Comment.PreprocFile */
.highlight .c1 { color: #408080; font-style: italic } /* Comment.Single */
.highlight .cs { color: #408080; font-style: italic } /* Comment.Special */
.highlight .gd { color: #A00000 } /* Generic.Deleted */
.highlight .ge { font-style: italic } /* Generic.Emph */
.highlight .gr { color: #FF0000 } /* Generic.Error */
.highlight .gh { color: #000080; font-weight: bold } /* Generic.Heading */
.highlight .gi { color: #00A000 } /* Generic.Inserted */
.highlight .go { color: #888888 } /* Generic.Output */
.highlight .gp { color: #000080; font-weight: bold } /* Generic.Prompt */
.highlight .gs { font-weight: bold } /* Generic.Strong */
.highlight .gu { color: #800080; font-weight: bold } /* Generic.Subheading */
.highlight .gt { color: #0044DD } /* Generic.Traceback */
.highlight .kc { color: #008000; font-weight: bold } /* Keyword.Constant */
.highlight .kd { color: #008000; font-weight: bold } /* Keyword.Declaration */
.highlight .kn { color: #008000; font-weight: bold } /* Keyword.Namespace */
.highlight .kp { color: #008000 } /* Keyword.Pseudo */
.highlight .kr { color: #008000; font-weight: bold } /* Keyword.Reserved */
.highlight .kt { color: #B00040 } /* Keyword.Type */
.highlight .m { color: #666666 } /* Literal.Number */
.highlight .s { color: #BA2121 } /* Literal.String */
.highlight .na { color: #7D9029 } /* Name.Attribute */
.highlight .nb { color: #008000 } /* Name.Builtin */
.highlight .nc { color: #0000FF; font-weight: bold } /* Name.Class */
.highlight .no { color: #880000 } /* Name.Constant */
.highlight .nd { color: #AA22FF } /* Name.Decorator */
.highlight .ni { color: #999999; font-weight: bold } /* Name.Entity */
.highlight .ne { color: #D2413A; font-weight: bold } /* Name.Exception */
.highlight .nf { color: #0000FF } /* Name.Function */
.highlight .nl { color: #A0A000 } /* Name.Label */
.highlight .nn { color: #0000FF; font-weight: bold } /* Name.Namespace */
.highlight .nt { color: #008000; font-weight: bold } /* Name.Tag */
.highlight .nv { color: #19177C } /* Name.Variable */
.highlight .ow { color: #AA22FF; font-weight: bold } /* Operator.Word */
.highlight .w { color: #bbbbbb } /* Text.Whitespace */
.highlight .mb { color: #666666 } /* Literal.Number.Bin */
.highlight .mf { color: #666666 } /* Literal.Number.Float */
.highlight .mh { color: #666666 } /* Literal.Number.Hex */
.highlight .mi { color: #666666 } /* Literal.Number.Integer */
.highlight .mo { color: #666666 } /* Literal.Number.Oct */
.highlight .sa { color: #BA2121 } /* Literal.String.Affix */
.highlight .sb { color: #BA2121 } /* Literal.String.Backtick */
.highlight .sc { color: #BA2121 } /* Literal.String.Char */
.highlight .dl { color: #BA2121 } /* Literal.String.Delimiter */
.highlight .sd { color: #BA2121; font-style: italic } /* Literal.String.Doc */
.highlight .s2 { color: #BA2121 } /* Literal.String.Double */
.highlight .se { color: #BB6622; font-weight: bold } /* Literal.String.Escape */
.highlight .sh { color: #BA2121 } /* Literal.String.Heredoc */
.highlight .si { color: #BB6688; font-weight: bold } /* Literal.String.Interpol */
.highlight .sx { color: #008000 } /* Literal.String.Other */
.highlight .sr { color: #BB6688 } /* Literal.String.Regex */
.highlight .s1 { color: #BA2121 } /* Literal.String.Single */
.highlight .ss { color: #19177C } /* Literal.String.Symbol */
.highlight .bp { color: #008000 } /* Name.Builtin.Pseudo */
.highlight .fm { color: #0000FF } /* Name.Function.Magic */
.highlight .vc { color: #19177C } /* Name.Variable.Class */
.highlight .vg { color: #19177C } /* Name.Variable.Global */
.highlight .vi { color: #19177C } /* Name.Variable.Instance */
.highlight .vm { color: #19177C } /* Name.Variable.Magic */
.highlight .il { color: #666666 } /* Literal.Number.Integer.Long */
    </style>
<style type="text/css">
    
/* Temporary definitions which will become obsolete with Notebook release 5.0 */
.ansi-black-fg { color: #3E424D; }
.ansi-black-bg { background-color: #3E424D; }
.ansi-black-intense-fg { color: #282C36; }
.ansi-black-intense-bg { background-color: #282C36; }
.ansi-red-fg { color: #E75C58; }
.ansi-red-bg { background-color: #E75C58; }
.ansi-red-intense-fg { color: #B22B31; }
.ansi-red-intense-bg { background-color: #B22B31; }
.ansi-green-fg { color: #00A250; }
.ansi-green-bg { background-color: #00A250; }
.ansi-green-intense-fg { color: #007427; }
.ansi-green-intense-bg { background-color: #007427; }
.ansi-yellow-fg { color: #DDB62B; }
.ansi-yellow-bg { background-color: #DDB62B; }
.ansi-yellow-intense-fg { color: #B27D12; }
.ansi-yellow-intense-bg { background-color: #B27D12; }
.ansi-blue-fg { color: #208FFB; }
.ansi-blue-bg { background-color: #208FFB; }
.ansi-blue-intense-fg { color: #0065CA; }
.ansi-blue-intense-bg { background-color: #0065CA; }
.ansi-magenta-fg { color: #D160C4; }
.ansi-magenta-bg { background-color: #D160C4; }
.ansi-magenta-intense-fg { color: #A03196; }
.ansi-magenta-intense-bg { background-color: #A03196; }
.ansi-cyan-fg { color: #60C6C8; }
.ansi-cyan-bg { background-color: #60C6C8; }
.ansi-cyan-intense-fg { color: #258F8F; }
.ansi-cyan-intense-bg { background-color: #258F8F; }
.ansi-white-fg { color: #C5C1B4; }
.ansi-white-bg { background-color: #C5C1B4; }
.ansi-white-intense-fg { color: #A1A6B2; }
.ansi-white-intense-bg { background-color: #A1A6B2; }

.ansi-bold { font-weight: bold; }

    </style>


<style type="text/css">
/* Overrides of notebook CSS for static HTML export */
body {
  overflow: visible;
  padding: 8px;
}

div#notebook {
  overflow: visible;
  border-top: none;
}

@media print {
  div.cell {
    display: block;
    page-break-inside: avoid;
  } 
  div.output_wrapper { 
    display: block;
    page-break-inside: avoid; 
  }
  div.output { 
    display: block;
    page-break-inside: avoid; 
  }
}
</style>

<!-- Custom stylesheet, it must be in the same directory as the html file -->
<link rel="stylesheet" href="custom.css">

<!-- Loading mathjax macro -->
<!-- Load mathjax -->
    <script src="https://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS_HTML"></script>
    <!-- MathJax configuration -->
    <script type="text/x-mathjax-config">
    MathJax.Hub.Config({
        tex2jax: {
            inlineMath: [ ['$','$'], ["\\(","\\)"] ],
            displayMath: [ ['$$','$$'], ["\\[","\\]"] ],
            processEscapes: true,
            processEnvironments: true
        },
        // Center justify equations in code and markdown cells. Elsewhere
        // we use CSS to left justify single line equations in code cells.
        displayAlign: 'center',
        "HTML-CSS": {
            styles: {'.MathJax_Display': {"margin": 0}},
            linebreaks: { automatic: true }
        }
    });
    </script>
    <!-- End of mathjax configuration --></head>
<body>
  <div tabindex="-1" id="notebook" class="border-box-sizing">
    <div class="container" id="notebook-container">

<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<h1 id="SAARC-Tweets:-From-'So-What'-To-'Show-Me-That'">SAARC Tweets: From 'So What' To 'Show Me That'<a class="anchor-link" href="#SAARC-Tweets:-From-'So-What'-To-'Show-Me-That'">&#182;</a></h1><h2 id="A-programmatic-look-into-a-corpus-of-tweets-about-a-South-Asian-summit">A programmatic look into a corpus of tweets about a South Asian summit<a class="anchor-link" href="#A-programmatic-look-into-a-corpus-of-tweets-about-a-South-Asian-summit">&#182;</a></h2>
</div>
</div>
</div>
<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<h2 id="BEGINNING-WITH-A-BIT-OF-BACKGROUND">BEGINNING WITH A BIT OF BACKGROUND<a class="anchor-link" href="#BEGINNING-WITH-A-BIT-OF-BACKGROUND">&#182;</a></h2><h4 id="Response-to-a-Challenge">Response to a Challenge<a class="anchor-link" href="#Response-to-a-Challenge">&#182;</a></h4><p>This is a description of a programmatic exploration into a significant number of tweets about a regional summit of the South Asian heads of state and government, who had gathered in Kathmandu, Nepal's capital, at the end of November 2014. The exploration mainly responds to a challenge in designing and documenting a reproducible process of deriving insights from a corpus of unstructured texts. An old-time journalist, in his newfangled digital pursuit, had collected the public tweets in his personal spreadsheet archive, so he naturally chose this as his corpus to look into the manifest features of the social conversation of a particular time and milieu. As the work evolves, the algorithms and analyses, based on Python codes, foreground the top actors (users and mentions), actions (tweets and re-tweets), topics (hash-tags and word-bags), and other manifest text features, be they standing tall on their own or sitting in their relations with one another, dates, locations or languages.</p>
<h4 id="The-Corpus-and-Serendipity">The Corpus and Serendipity<a class="anchor-link" href="#The-Corpus-and-Serendipity">&#182;</a></h4><p>In October 2014, the author, an English newspaper editor, had set up a personal Google spreadsheet, a copy of TAGS v6.0, to automatically pull and archive tweets about the 18th edition of the South Asian Association for Regional Cooperation, popular in short as SAARC, to keep a tab on possible social media leads for the news coverage of the summit. The region's leaders were formally meeting on November 25 and 26. The social media, in general, had been sharing the news and views in anticipation of the event.</p>
<p>On Twitter, users were sending about 300 SAARC-related tweets and re-tweets, as the first day's archive would show later. So what? Would the trickles add up to be a robust slice of South Asian social conversation? This question, albeit nagging, did not deter the machine from making its hourly automated crawls in search of tweets containing 'SAARC' in their text strings and auto-archiving the results within the collection rate and access period limits set by the micro-blogging platform. The first tweet landed in the archive with a timestamp of 'Fri Oct 31 02:38:57 +0000 2014'. Over the days, the search routines began to yield results by the thousands. The corpus swelled. In a month and a half, about a hundred thousand tweets ended up in the collection, with '1536860' tokens in all, waiting for this serendipitous analysis.</p>
<h4 id="Promise-of-Exploration">Promise of Exploration<a class="anchor-link" href="#Promise-of-Exploration">&#182;</a></h4><p>For sure, many people across South Asia and beyond were talking about SAARC. Knowing which handles, platforms and actions dominated the conversation; which hashtags and word tokens were shared the most; and which nouns, adjectives, verbs and even gerunds topped the tally of tweets held the promise to generate insights into the nature of social conversation identifiable in some ways with a fifth of the world's humanity that lived in this region of the global south. An exploration into these concepts in a particular moment in SAARC history would be worthwhile in itself, even if it delivered no great insight.</p>
<h4 id="The-Author-and-Audience">The Author and Audience<a class="anchor-link" href="#The-Author-and-Audience">&#182;</a></h4><p>The author's basic familiarity with text processing routines in Python, a low entry-barrier programming language, and his passion to play with the digital tools in ripping assorted texts apart and joining them back in different ways for fun lured him to respond to mining the collection of SAARC tweets for insights. So, anyone interested in text analysis with simple Python codes or in the social conversation about SAARC per se, for that matter, will find this exploration worth a look. Hopefully, the author assumes, some readers will also say: "Will you show me that, too?"</p>

</div>
</div>
</div>
<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<h2 id="OBJECTIVES">OBJECTIVES<a class="anchor-link" href="#OBJECTIVES">&#182;</a></h2><p>The general objective of the present work is to apply Python routines and sub-routines for an exploration of manifest textual features of about a hundred thousand tweets available in the author's local archive pertaining to the 18th SAARC summit.</p>
<p>Specifically, the programmatic analysis will call up existing algorithms, available in Python 3.6 modules and packages, to solve the following tasks towards the exploration of the SAARC related tweets.</p>
<h4 id="The-Tasks-at-Hand">The Tasks at Hand<a class="anchor-link" href="#The-Tasks-at-Hand">&#182;</a></h4><p>•   Import the corpus of tweets</p>
<p>•   Clean and process the text for creating structures amenable for analysis and visualization</p>
<p>•   Describe and analyze the data</p>
<p>•   Visualize the findings</p>
<p>•   Share the text analytic routines and sub-routines used in the process for every step of the way</p>

</div>
</div>
</div>
<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<h2 id="METHOD:-EXISTING-ALGORITHMS-USED-ONCE-AGAIN">METHOD: EXISTING ALGORITHMS USED ONCE AGAIN<a class="anchor-link" href="#METHOD:-EXISTING-ALGORITHMS-USED-ONCE-AGAIN">&#182;</a></h2><p>The main challenge in meeting the objectives of this study was to come up with a process of exploration that could separate the wheat from the chaff, helping us take stock of the entire body of tweets with clean algorithmic sweeps, eventually visualizing the top actors (users and mentions), top actions (tweets and re-tweets), top topics (hash-tags and word-bags), and other top text features.</p>
<p>Python 3.6, with csv, pandas, numpy and nltk, was used to import, clean, process, analyze and visualize the unstructured texts in a series of following steps.</p>
<h4 id="Step-1.-Importing-and-reading-the-corpus">Step 1. Importing and reading the corpus<a class="anchor-link" href="#Step-1.-Importing-and-reading-the-corpus">&#182;</a></h4>
<pre><code>1.1 Import a local csv file containing the corpus of tweets downloaded from a Google spreadsheet
1.2 Read the rows of the file into a list object

</code></pre>
<h4 id="Step-2.-Clean-up-and-processing-of-the-data">Step 2. Clean-up and processing of the data<a class="anchor-link" href="#Step-2.-Clean-up-and-processing-of-the-data">&#182;</a></h4>
<pre><code>2.1 Get the data from the local file to create and populate new lists of interest

2.2 Create a data frame from the newly populated lists

    2.2.1 Create bags of tokens for non-empty data in each column of the data frame

    2.2.2 From the body of texts per se, create separate lists for user actions (tweets and re-tweets)

    2.2.3 From the body of texts per se, create lists of hashtags and other word tokens

    2.2.4 Put all the word tokens from the entire corpus into a big bag of words

    2.2.5 From the body of texts per se, Create lists of verbs, adjectives and gerunds

    2.2.6 Extract the default dates, locations and languages

2.3 Create bags of tokens for user action, pure-tweets and re-tweets, etc

</code></pre>
<h4 id="Step-3.-Findings-and-analyses-of-the-processed-data">Step 3. Findings and analyses of the processed data<a class="anchor-link" href="#Step-3.-Findings-and-analyses-of-the-processed-data">&#182;</a></h4>
<pre><code>3.1 Describe the size of data in the lists of interest

3.2 Describe the data frame

3.3 Explore the relations of interest (over user actions, dates, places, languages)

</code></pre>
<h4 id="Step-4.-Results-shown-in-graphs-and-charts">Step 4. Results shown in graphs and charts<a class="anchor-link" href="#Step-4.-Results-shown-in-graphs-and-charts">&#182;</a></h4>
<pre><code>4.1 Most frequent users, tweets, days, places,  languages, reply_tos, sources, followers and followees

4.2 Most frequent days and places in the corpus

4.3 Relations of interest (over user actions, dates, places, languages, etc)

</code></pre>
<h4 id="Step-5.-Conclusion">Step 5. Conclusion<a class="anchor-link" href="#Step-5.-Conclusion">&#182;</a></h4><p>This response to a challenge in ananlyzing unstructured texts for dominant concepts and themes brought an old corpus of tweets, stored in a personal spreadsheet, to light by the sheer virtue of serendipity. The archiver, a newspaper journalist and author of this write-up, decided to explore the collection of about a hundred thousand tweets to find which users and tokens topped the total tally, or how were they related within their token groups and with others.</p>
<p>Python routines and sub-routines made it easy to import the corpus of tweets, clean and process it, analyze the concepts and themes, and visualize the findings while sharing the analytic routines and codes every step of the way.</p>
<h3 id="Main-limitations">Main limitations<a class="anchor-link" href="#Main-limitations">&#182;</a></h3><p>Some text cleaning and processing routines were not followed during this analysis because it mainly sought to highlight the core process of analysis of a large volume of unstructured text, not about handling the disparate, locale-based, spelling-error-filled texts that tweets often are. The focus was on importing the csv file, reading it row by row, then ripping the columns apart into lists of variables of interest, one of which would be the body of tweets per se, and sifting the tokens for analysis within their groups and with other groups.</p>
<h6 id="The-following-important-clean-up-and-processing-routines-are-missing-from-this-analysis">The following important clean-up and processing routines are missing from this analysis<a class="anchor-link" href="#The-following-important-clean-up-and-processing-routines-are-missing-from-this-analysis">&#182;</a></h6><p>Tweets in languages other than English have not been taken into account. So the total number of tweets is less than what the analysis shows.</p>
<p>The cleanup process is built around simple routines, without using the powerful regular expressions, lists of stopwords, stemmers, or dictionaries.</p>
<p>Because the letter cases have been left unchanged, many word tokens may have been redundant.</p>

</div>
</div>
</div>
<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<h3 id="PYTHON-CODES-PUT-TO-WORK">PYTHON CODES PUT TO WORK<a class="anchor-link" href="#PYTHON-CODES-PUT-TO-WORK">&#182;</a></h3>
</div>
</div>
</div>
<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<h3 id="The-Process:-Every-Step-of-the-Way">The Process: Every Step of the Way<a class="anchor-link" href="#The-Process:-Every-Step-of-the-Way">&#182;</a></h3><h3 id="1.-Importing-and-reading-the-corpus">1. Importing and reading the corpus<a class="anchor-link" href="#1.-Importing-and-reading-the-corpus">&#182;</a></h3><h5 id="1.1-A-local-csv-file-containing-the-corpus-of-tweets-was-a-available-as-downloaded-from-a-Google-spreadsheet">1.1 A local csv file containing the corpus of tweets was a available as downloaded from a Google spreadsheet<a class="anchor-link" href="#1.1-A-local-csv-file-containing-the-corpus-of-tweets-was-a-available-as-downloaded-from-a-Google-spreadsheet">&#182;</a></h5>
</div>
</div>
</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[1]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="kn">import</span> <span class="nn">csv</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[2]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 1.2 Read the rows of the file into a list object</span>

<span class="n">tweetsarc</span> <span class="o">=</span> <span class="p">[]</span>
<span class="k">with</span> <span class="nb">open</span><span class="p">(</span><span class="s2">&quot;C:</span><span class="se">\\</span><span class="s2">Users</span><span class="se">\\</span><span class="s2">User</span><span class="se">\\</span><span class="s2">Desktop</span><span class="se">\\</span><span class="s2">18thsaarc</span><span class="se">\\</span><span class="s2">tweets18saarc.csv&quot;</span><span class="p">)</span> <span class="k">as</span> <span class="n">f</span><span class="p">:</span>
    <span class="n">reader</span> <span class="o">=</span> <span class="n">csv</span><span class="o">.</span><span class="n">reader</span><span class="p">(</span><span class="n">f</span><span class="p">)</span>
    <span class="k">for</span> <span class="n">row</span> <span class="ow">in</span> <span class="n">reader</span><span class="p">:</span>
        <span class="n">tweetsarc</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">row</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[3]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="nb">len</span><span class="p">(</span><span class="n">tweetsarc</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt output_prompt">Out[3]:</div>



<div class="output_text output_subarea output_execute_result">
<pre>97294</pre>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<h3 id="2.-Cleaning-and-processing-the-data">2. Cleaning and processing the data<a class="anchor-link" href="#2.-Cleaning-and-processing-the-data">&#182;</a></h3>
</div>
</div>
</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[4]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.1 Get the data from the local file to create and populate new lists of interest</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[5]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.1.1 Create lists to collect features of interest from the rows</span>

<span class="n">users</span><span class="p">,</span> <span class="n">tweets</span><span class="p">,</span> <span class="n">days</span><span class="p">,</span> <span class="n">places</span><span class="p">,</span> <span class="n">languages</span><span class="p">,</span> <span class="n">reply_tos</span><span class="p">,</span> <span class="n">sources</span><span class="p">,</span> <span class="n">followers</span><span class="p">,</span> <span class="n">followees</span> <span class="o">=</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[]</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[6]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.1.2 Populate the lists with data from the corpus</span>

<span class="k">for</span> <span class="n">row</span> <span class="ow">in</span> <span class="n">tweetsarc</span><span class="p">[</span><span class="mi">1</span><span class="p">:]:</span>
    <span class="n">users</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">row</span><span class="p">[</span><span class="mi">0</span><span class="p">])</span>
    <span class="n">tweets</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">row</span><span class="p">[</span><span class="mi">1</span><span class="p">])</span>
    <span class="n">days</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">row</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
    <span class="n">places</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">row</span><span class="p">[</span><span class="mi">3</span><span class="p">])</span>
    <span class="n">languages</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">row</span><span class="p">[</span><span class="mi">4</span><span class="p">])</span>
    <span class="n">reply_tos</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">row</span><span class="p">[</span><span class="mi">5</span><span class="p">])</span>
    <span class="n">sources</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">row</span><span class="p">[</span><span class="mi">6</span><span class="p">])</span>
    <span class="n">followers</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">row</span><span class="p">[</span><span class="mi">7</span><span class="p">])</span>
    <span class="n">followees</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">row</span><span class="p">[</span><span class="mi">8</span><span class="p">])</span>
    
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[7]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="nb">print</span><span class="p">(</span><span class="s2">&quot;users = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">users</span><span class="p">),</span> <span class="s2">&quot; tweets = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">tweets</span><span class="p">),</span> <span class="s2">&quot; days = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">days</span><span class="p">),</span> <span class="s2">&quot; places = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">places</span><span class="p">),</span> 
     <span class="s2">&quot; languages = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">languages</span><span class="p">),</span> <span class="s2">&quot; reply_tos = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">reply_tos</span><span class="p">),</span> <span class="s2">&quot; sources = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">sources</span><span class="p">),</span> <span class="s2">&quot; followers = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">followers</span><span class="p">),</span> 
     <span class="s2">&quot; followees = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">followees</span><span class="p">))</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>

<div class="output_subarea output_stream output_stdout output_text">
<pre>users =  97293  tweets =  97293  days =  97293  places =  97293  languages =  97293  reply_tos =  97293  sources =  97293  followers =  97293  followees =  97293
</pre>
</div>
</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[8]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.2 Create a data frame from the newly populated lists</span>

<span class="kn">import</span> <span class="nn">pandas</span> <span class="k">as</span> <span class="nn">pd</span>
<span class="n">saarc18df</span> <span class="o">=</span> <span class="n">pd</span><span class="o">.</span><span class="n">DataFrame</span><span class="p">({</span><span class="s2">&quot;tweeple&quot;</span><span class="p">:</span> <span class="n">users</span><span class="p">,</span> <span class="s2">&quot;text&quot;</span><span class="p">:</span> <span class="n">tweets</span><span class="p">,</span> <span class="s2">&quot;date&quot;</span><span class="p">:</span> <span class="n">days</span><span class="p">,</span> <span class="s2">&quot;location&quot;</span><span class="p">:</span> <span class="n">places</span><span class="p">,</span> <span class="s2">&quot;lang&quot;</span><span class="p">:</span> <span class="n">languages</span><span class="p">,</span> <span class="s2">&quot;reply&quot;</span><span class="p">:</span> <span class="n">reply_tos</span><span class="p">,</span> <span class="s2">&quot;platform&quot;</span><span class="p">:</span> <span class="n">sources</span><span class="p">,</span> <span class="s2">&quot;fan&quot;</span><span class="p">:</span> <span class="n">followers</span><span class="p">,</span> <span class="s2">&quot;friend&quot;</span><span class="p">:</span> <span class="n">followees</span><span class="p">})</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[9]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.2.1 Create bags of tokens for each column of the data frame</span>

<span class="c1"># For a quick look to the column names</span>

<span class="n">saarc18df</span><span class="o">.</span><span class="n">head</span><span class="p">(</span><span class="mi">0</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt output_prompt">Out[9]:</div>


<div class="output_html rendered_html output_subarea output_execute_result">
<div>
<style>
    .dataframe thead tr:only-child th {
        text-align: right;
    }

    .dataframe thead th {
        text-align: left;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>date</th>
      <th>fan</th>
      <th>friend</th>
      <th>lang</th>
      <th>location</th>
      <th>platform</th>
      <th>reply</th>
      <th>text</th>
      <th>tweeple</th>
    </tr>
  </thead>
  <tbody>
  </tbody>
</table>
</div>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[10]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.2.1.1 Naming bags from column names, just for the heck of it</span>
<span class="n">datt</span><span class="p">,</span> <span class="n">fann</span><span class="p">,</span> <span class="n">frenn</span><span class="p">,</span> <span class="n">langg</span><span class="p">,</span> <span class="n">locc</span><span class="p">,</span> <span class="n">platt</span><span class="p">,</span> <span class="n">repp</span><span class="p">,</span> <span class="n">textt</span><span class="p">,</span> <span class="n">tweepple</span> <span class="o">=</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[]</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[11]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.2.1.2 Populating the bags</span>

<span class="k">for</span> <span class="n">dat</span> <span class="ow">in</span> <span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;date&#39;</span><span class="p">][</span><span class="mi">0</span><span class="p">:]:</span>
    <span class="k">if</span> <span class="n">dat</span> <span class="o">!=</span> <span class="s2">&quot;&quot;</span><span class="p">:</span>
        <span class="n">datt</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">dat</span><span class="p">[</span><span class="o">-</span><span class="mi">26</span><span class="p">:</span><span class="o">-</span><span class="mi">20</span><span class="p">])</span>
    
<span class="k">for</span> <span class="n">fa</span> <span class="ow">in</span> <span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;fan&#39;</span><span class="p">]:</span>
    <span class="k">if</span> <span class="n">fa</span> <span class="o">!=</span> <span class="s2">&quot;&quot;</span><span class="p">:</span>
        <span class="n">fann</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">fa</span><span class="p">))</span>

<span class="k">for</span> <span class="n">fr</span> <span class="ow">in</span> <span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;friend&#39;</span><span class="p">]:</span>
        <span class="k">if</span> <span class="n">fr</span> <span class="o">!=</span> <span class="s2">&quot;&quot;</span><span class="p">:</span>
            <span class="n">frenn</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">fr</span><span class="p">))</span>

<span class="k">for</span> <span class="n">langs</span> <span class="ow">in</span> <span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;lang&#39;</span><span class="p">]:</span>
    <span class="k">if</span> <span class="n">langs</span> <span class="o">!=</span> <span class="s2">&quot;&quot;</span><span class="p">:</span>
        <span class="n">langg</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">langs</span><span class="p">)</span>

<span class="k">for</span> <span class="n">loc</span> <span class="ow">in</span> <span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;location&#39;</span><span class="p">]:</span>
    <span class="k">if</span> <span class="n">loc</span> <span class="o">!=</span> <span class="s2">&quot;&quot;</span><span class="p">:</span>
        <span class="n">locc</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">loc</span><span class="p">)</span>

<span class="k">for</span> <span class="n">plat</span> <span class="ow">in</span> <span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;platform&#39;</span><span class="p">]:</span>
    <span class="k">if</span> <span class="n">plat</span> <span class="o">!=</span> <span class="s2">&quot;&quot;</span><span class="p">:</span>
        <span class="n">platt</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">plat</span><span class="p">)</span>

<span class="k">for</span> <span class="n">rep</span> <span class="ow">in</span> <span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;reply&#39;</span><span class="p">]:</span>
    <span class="k">if</span> <span class="n">rep</span> <span class="o">!=</span> <span class="s2">&quot;&quot;</span><span class="p">:</span>
        <span class="n">repp</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">rep</span><span class="p">)</span>        

<span class="k">for</span> <span class="n">tex</span> <span class="ow">in</span> <span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;text&#39;</span><span class="p">]:</span>
    <span class="k">if</span> <span class="n">tex</span> <span class="o">!=</span> <span class="s2">&quot;&quot;</span><span class="p">:</span>
        <span class="n">textt</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">tex</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s2">&quot; &quot;</span><span class="p">))</span>

<span class="k">for</span> <span class="n">tweep</span> <span class="ow">in</span> <span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;tweeple&#39;</span><span class="p">]:</span>
    <span class="k">if</span> <span class="n">tweep</span> <span class="o">!=</span> <span class="s2">&quot;&quot;</span><span class="p">:</span>
        <span class="n">tweepple</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">tweep</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[12]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># For a glimpse of the size of the bags</span>
<span class="nb">print</span> <span class="p">(</span><span class="s2">&quot;Size of bags: datt = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">datt</span><span class="p">),</span> <span class="s2">&quot;, fann = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">fann</span><span class="p">),</span> <span class="s2">&quot;, frenn = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">frenn</span><span class="p">),</span> <span class="s2">&quot;, langg = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">langg</span><span class="p">),</span> 
       <span class="s2">&quot;, locc = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">locc</span><span class="p">),</span> <span class="s2">&quot;, platt = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">platt</span><span class="p">),</span> <span class="s2">&quot;, repp = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">repp</span><span class="p">),</span> <span class="s2">&quot;, textt = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">textt</span><span class="p">),</span> <span class="s2">&quot;, tweepple = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">tweepple</span><span class="p">))</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>

<div class="output_subarea output_stream output_stdout output_text">
<pre>Size of bags: datt =  90914 , fann =  90549 , frenn =  88695 , langg =  90914 , locc =  1491 , platt =  90913 , repp =  3572 , textt =  90914 , tweepple =  90914
</pre>
</div>
</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[13]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.2.2 From the body of texts per se, create separate lists for user actions (pure tweets, or PTs, and re-tweets, RTs)</span>

<span class="n">PTs</span> <span class="o">=</span> <span class="p">[]</span>
<span class="n">RTs</span> <span class="o">=</span> <span class="p">[]</span>

<span class="k">for</span> <span class="n">line</span> <span class="ow">in</span> <span class="n">tweets</span><span class="p">:</span>
    <span class="k">if</span> <span class="n">line</span><span class="o">.</span><span class="n">startswith</span><span class="p">(</span><span class="s2">&quot;RT&quot;</span><span class="p">):</span>
        <span class="n">RTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
    <span class="k">else</span><span class="p">:</span>
        <span class="n">PTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[14]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="nb">print</span> <span class="p">(</span><span class="s2">&quot;Size of pure tweets =&quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">PTs</span><span class="p">),</span> <span class="s2">&quot; Size of re-tweets =&quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">RTs</span><span class="p">))</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>

<div class="output_subarea output_stream output_stdout output_text">
<pre>Size of pure tweets = 52616  Size of re-tweets = 44677
</pre>
</div>
</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[15]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.2.3 From the body of tweets per se, create lists of hashtags and other word tokens</span>
<span class="c1"># Tearing the text apart to see what tokens are in it</span>

<span class="n">hashtags</span><span class="p">,</span> <span class="n">mentions</span><span class="p">,</span> <span class="n">weblinks</span><span class="p">,</span> <span class="n">ingwords</span><span class="p">,</span> <span class="n">descwords</span><span class="p">,</span> <span class="n">otherwords</span> <span class="o">=</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[]</span>

<span class="k">for</span> <span class="n">line</span> <span class="ow">in</span> <span class="n">tweets</span><span class="p">:</span>
    <span class="k">for</span> <span class="n">word</span> <span class="ow">in</span> <span class="n">line</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s2">&quot; &quot;</span><span class="p">):</span>
        <span class="k">if</span> <span class="n">word</span><span class="o">.</span><span class="n">startswith</span><span class="p">(</span><span class="s2">&quot;#&quot;</span><span class="p">):</span>
            <span class="n">hashtags</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">startswith</span><span class="p">(</span><span class="s2">&quot;@&quot;</span><span class="p">):</span>
            <span class="n">mentions</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">startswith</span><span class="p">(</span><span class="s2">&quot;http://&quot;</span><span class="p">):</span>
            <span class="n">weblinks</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">endswith</span><span class="p">(</span><span class="s2">&quot;ing&quot;</span><span class="p">):</span>
            <span class="n">ingwords</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">endswith</span><span class="p">(</span><span class="s2">&quot;est&quot;</span><span class="p">):</span>
            <span class="n">descwords</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">else</span><span class="p">:</span>
            <span class="n">otherwords</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[16]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="nb">print</span><span class="p">(</span><span class="s2">&quot;hashtags = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">hashtags</span><span class="p">),</span> <span class="s2">&quot;mentions = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">mentions</span><span class="p">),</span><span class="s2">&quot;weblinks = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">weblinks</span><span class="p">),</span> <span class="s2">&quot;ingwords = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">ingwords</span><span class="p">),</span> <span class="s2">&quot;descwords = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">descwords</span><span class="p">),</span> <span class="s2">&quot;otherwords = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">otherwords</span><span class="p">))</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>

<div class="output_subarea output_stream output_stdout output_text">
<pre>hashtags =  66668 mentions =  68708 weblinks =  62863 ingwords =  27599 descwords =  2199 otherwords =  1308823
</pre>
</div>
</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[17]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.2.4 Put all the word tokens from the entire corpus into a big bag of words</span>

<span class="n">bagofword</span> <span class="o">=</span> <span class="p">[]</span>

<span class="k">for</span> <span class="n">line</span> <span class="ow">in</span> <span class="n">tweets</span><span class="p">:</span>
    <span class="k">for</span> <span class="n">word</span> <span class="ow">in</span> <span class="n">line</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s2">&quot; &quot;</span><span class="p">):</span>
        <span class="n">bagofword</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[18]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="nb">len</span><span class="p">(</span><span class="n">bagofword</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt output_prompt">Out[18]:</div>



<div class="output_text output_subarea output_execute_result">
<pre>1536860</pre>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[19]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.2.5 From the body of tweets and retweets (user actions), create lists of verbs, adjectives and gerunds</span>

<span class="n">hashtagsPTs</span><span class="p">,</span> <span class="n">mentionsPTs</span><span class="p">,</span> <span class="n">weblinksPTs</span><span class="p">,</span> <span class="n">ingwordsPTs</span><span class="p">,</span> <span class="n">descwordsPTs</span><span class="p">,</span> <span class="n">otherwordsPTs</span> <span class="o">=</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[]</span> 
<span class="n">hashtagsRTs</span><span class="p">,</span> <span class="n">mentionsRTs</span><span class="p">,</span> <span class="n">weblinksRTs</span><span class="p">,</span> <span class="n">ingwordsRTs</span><span class="p">,</span> <span class="n">descwordsRTs</span><span class="p">,</span> <span class="n">otherwordsRTs</span> <span class="o">=</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[]</span>

<span class="k">for</span> <span class="n">line</span> <span class="ow">in</span> <span class="n">PTs</span><span class="p">:</span>
    <span class="k">for</span> <span class="n">word</span> <span class="ow">in</span> <span class="n">line</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s2">&quot; &quot;</span><span class="p">):</span>
        <span class="k">if</span> <span class="n">word</span><span class="o">.</span><span class="n">startswith</span><span class="p">(</span><span class="s2">&quot;#&quot;</span><span class="p">):</span>
            <span class="n">hashtagsPTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">startswith</span><span class="p">(</span><span class="s2">&quot;@&quot;</span><span class="p">):</span>
            <span class="n">mentionsPTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">startswith</span><span class="p">(</span><span class="s2">&quot;http://&quot;</span><span class="p">):</span>
            <span class="n">weblinksPTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">endswith</span><span class="p">(</span><span class="s2">&quot;ing&quot;</span><span class="p">):</span>
            <span class="n">ingwordsPTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">endswith</span><span class="p">(</span><span class="s2">&quot;est&quot;</span><span class="p">):</span>
            <span class="n">descwordsPTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">else</span><span class="p">:</span>
            <span class="n">otherwordsPTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>

<span class="k">for</span> <span class="n">line</span> <span class="ow">in</span> <span class="n">RTs</span><span class="p">:</span>
    <span class="k">for</span> <span class="n">word</span> <span class="ow">in</span> <span class="n">line</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s2">&quot; &quot;</span><span class="p">):</span>
        <span class="k">if</span> <span class="n">word</span><span class="o">.</span><span class="n">startswith</span><span class="p">(</span><span class="s2">&quot;#&quot;</span><span class="p">):</span>
            <span class="n">hashtagsRTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">startswith</span><span class="p">(</span><span class="s2">&quot;@&quot;</span><span class="p">):</span>
            <span class="n">mentionsRTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">startswith</span><span class="p">(</span><span class="s2">&quot;http://&quot;</span><span class="p">):</span>
            <span class="n">weblinksRTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">endswith</span><span class="p">(</span><span class="s2">&quot;ing&quot;</span><span class="p">):</span>
            <span class="n">ingwordsRTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">word</span><span class="o">.</span><span class="n">endswith</span><span class="p">(</span><span class="s2">&quot;est&quot;</span><span class="p">):</span>
            <span class="n">descwordsRTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
        <span class="k">else</span><span class="p">:</span>
            <span class="n">otherwordsRTs</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[20]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="nb">print</span> <span class="p">(</span><span class="s2">&quot;hashtags --&gt; &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">hashtagsPTs</span><span class="p">),</span> <span class="s2">&quot;in pure tweets &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">hashtagsRTs</span><span class="p">),</span> <span class="s2">&quot;in re-tweets;&quot;</span><span class="p">,</span> 
       <span class="s2">&quot;mentions --&gt; &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">mentionsPTs</span><span class="p">),</span> <span class="s2">&quot;in pure tweets &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">mentionsRTs</span><span class="p">),</span><span class="s2">&quot;in re-tweets;&quot;</span><span class="p">,</span>
       <span class="s2">&quot;weblinks --&gt;&quot;</span><span class="p">,</span><span class="nb">len</span><span class="p">(</span><span class="n">weblinksPTs</span><span class="p">),</span> <span class="s2">&quot;in pure tweets &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">weblinksRTs</span><span class="p">),</span><span class="s2">&quot;in re-tweets;&quot;</span><span class="p">,</span>
       <span class="s2">&quot;ingwords --&gt; &quot;</span><span class="p">,</span><span class="nb">len</span><span class="p">(</span><span class="n">ingwordsPTs</span><span class="p">),</span> <span class="s2">&quot;in pure tweets &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">ingwordsRTs</span><span class="p">),</span> <span class="s2">&quot;in re-tweets;&quot;</span><span class="p">,</span>
       <span class="s2">&quot;descwords --&gt;&quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">descwordsPTs</span><span class="p">),</span> <span class="s2">&quot;in pure tweets &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">descwordsRTs</span><span class="p">),</span><span class="s2">&quot;in re-tweets;&quot;</span><span class="p">,</span>
       <span class="s2">&quot;otherwords --&gt; &quot;</span><span class="p">,</span><span class="nb">len</span><span class="p">(</span><span class="n">otherwordsPTs</span><span class="p">),</span> <span class="s2">&quot;in pure tweets &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">otherwordsRTs</span><span class="p">),</span> <span class="s2">&quot;in re-tweets&quot;</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>

<div class="output_subarea output_stream output_stdout output_text">
<pre>hashtags --&gt;  32722 in pure tweets  33946 in re-tweets; mentions --&gt;  11638 in pure tweets  57070 in re-tweets; weblinks --&gt; 36405 in pure tweets  26458 in re-tweets; ingwords --&gt;  11584 in pure tweets  16015 in re-tweets; descwords --&gt; 1419 in pure tweets  780 in re-tweets; otherwords --&gt;  647994 in pure tweets  660829 in re-tweets
</pre>
</div>
</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[21]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># 2.2.6 Extract the default dates, locations and languages</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[22]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># Checking to see what the dates look like by default</span>
<span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;date&#39;</span><span class="p">][</span><span class="mi">0</span><span class="p">:</span><span class="mi">10</span><span class="p">]</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt output_prompt">Out[22]:</div>



<div class="output_text output_subarea output_execute_result">
<pre>0    Tue Dec 16 09:05:17 +0000 2014
1    Tue Dec 16 08:58:20 +0000 2014
2    Tue Dec 16 08:58:03 +0000 2014
3    Tue Dec 16 08:46:50 +0000 2014
4    Tue Dec 16 08:46:50 +0000 2014
5    Tue Dec 16 08:36:29 +0000 2014
6    Tue Dec 16 08:28:07 +0000 2014
7    Tue Dec 16 08:26:18 +0000 2014
8    Tue Dec 16 08:20:52 +0000 2014
9    Tue Dec 16 08:09:29 +0000 2014
Name: date, dtype: object</pre>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[23]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># Collecting the post marks for tweets, sifting for days and months in the date strings</span>
<span class="n">postsdate</span> <span class="o">=</span> <span class="p">[]</span>
<span class="k">for</span> <span class="n">day</span> <span class="ow">in</span> <span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;date&#39;</span><span class="p">][:]:</span>
    <span class="n">postsdate</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">day</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s2">&quot; &quot;</span><span class="p">))</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[24]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># Days parsed, for example</span>
<span class="n">postsdate</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">3</span><span class="p">]</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt output_prompt">Out[24]:</div>



<div class="output_text output_subarea output_execute_result">
<pre>[[&#39;Tue&#39;, &#39;Dec&#39;, &#39;16&#39;, &#39;09:05:17&#39;, &#39;+0000&#39;, &#39;2014&#39;],
 [&#39;Tue&#39;, &#39;Dec&#39;, &#39;16&#39;, &#39;08:58:20&#39;, &#39;+0000&#39;, &#39;2014&#39;],
 [&#39;Tue&#39;, &#39;Dec&#39;, &#39;16&#39;, &#39;08:58:03&#39;, &#39;+0000&#39;, &#39;2014&#39;]]</pre>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[25]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># Populating the days of the week with post marks on the tweets</span>
<span class="n">sundays</span><span class="p">,</span> <span class="n">mondays</span><span class="p">,</span> <span class="n">tuesdays</span><span class="p">,</span> <span class="n">wednesdays</span><span class="p">,</span> <span class="n">thursdays</span><span class="p">,</span> <span class="n">fridays</span><span class="p">,</span> <span class="n">saturdays</span> <span class="o">=</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[]</span>
<span class="k">for</span> <span class="n">num</span> <span class="ow">in</span> <span class="n">postsdate</span><span class="p">[</span><span class="mi">0</span><span class="p">:]:</span>
    <span class="k">if</span> <span class="s2">&quot;Sun&quot;</span> <span class="ow">in</span> <span class="n">num</span><span class="p">:</span>
        <span class="n">sundays</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">num</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
    <span class="k">elif</span> <span class="s2">&quot;Mon&quot;</span> <span class="ow">in</span> <span class="n">num</span><span class="p">:</span>
        <span class="n">mondays</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">num</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
    <span class="k">elif</span> <span class="s2">&quot;Tue&quot;</span> <span class="ow">in</span> <span class="n">num</span><span class="p">:</span>
        <span class="n">tuesdays</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">num</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
    <span class="k">elif</span> <span class="s2">&quot;Wed&quot;</span> <span class="ow">in</span> <span class="n">num</span><span class="p">:</span>
        <span class="n">wednesdays</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">num</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
    <span class="k">elif</span> <span class="s2">&quot;Thu&quot;</span> <span class="ow">in</span> <span class="n">num</span><span class="p">:</span>
        <span class="n">thursdays</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">num</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
    <span class="k">elif</span> <span class="s2">&quot;Fri&quot;</span> <span class="ow">in</span> <span class="n">num</span><span class="p">:</span>
        <span class="n">fridays</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">num</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
        <span class="n">saturdays</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">num</span><span class="p">[</span><span class="mi">2</span><span class="p">])</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[26]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># Tweets by days in the months of October, November and December 2014 as collected in the corpus</span>
<span class="n">novdays</span><span class="p">,</span> <span class="n">decdays</span><span class="p">,</span> <span class="n">octdays</span> <span class="o">=</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[]</span>
<span class="k">for</span> <span class="n">num</span> <span class="ow">in</span> <span class="n">postsdate</span><span class="p">[</span><span class="mi">0</span><span class="p">:]:</span>
    <span class="k">if</span> <span class="s2">&quot;Nov&quot;</span> <span class="ow">in</span> <span class="n">num</span><span class="p">:</span>
        <span class="n">novdays</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">num</span><span class="p">[</span><span class="mi">2</span><span class="p">]))</span>
    <span class="k">elif</span> <span class="s2">&quot;Dec&quot;</span> <span class="ow">in</span> <span class="n">num</span><span class="p">:</span>
        <span class="n">decdays</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">num</span><span class="p">[</span><span class="mi">2</span><span class="p">]))</span>
    <span class="k">elif</span> <span class="s2">&quot;Oct&quot;</span> <span class="ow">in</span> <span class="n">num</span><span class="p">:</span>
        <span class="n">octdays</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">num</span><span class="p">[</span><span class="mi">2</span><span class="p">]))</span>    
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[27]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># Number of posts by months</span>
<span class="nb">print</span><span class="p">(</span><span class="s2">&quot;Tweets for November = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">novdays</span><span class="p">),</span> <span class="s2">&quot;, Tweets for December = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">decdays</span><span class="p">),</span> <span class="s2">&quot;, Tweets for October = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">octdays</span><span class="p">))</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>

<div class="output_subarea output_stream output_stdout output_text">
<pre>Tweets for November =  88138 , Tweets for December =  2488 , Tweets for October =  288
</pre>
</div>
</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[28]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># Putting the tweets in baskets by nation</span>

<span class="n">countries</span> <span class="o">=</span> <span class="p">[</span><span class="s2">&quot;Nepal&quot;</span><span class="p">,</span> <span class="s2">&quot;Bhutan&quot;</span><span class="p">,</span> <span class="s2">&quot;Bangladesh&quot;</span><span class="p">,</span> <span class="s2">&quot;India&quot;</span><span class="p">,</span> <span class="s2">&quot;Pakistan&quot;</span><span class="p">,</span> <span class="s2">&quot;Sri Lanka&quot;</span><span class="p">,</span> <span class="s2">&quot;Maldives&quot;</span><span class="p">,</span> <span class="s2">&quot;Afghanistan&quot;</span><span class="p">,</span> <span class="s2">&quot;China&quot;</span><span class="p">,</span> <span class="s2">&quot;Japan&quot;</span><span class="p">,</span> <span class="s2">&quot;USA&quot;</span><span class="p">]</span>

<span class="n">basketnations</span> <span class="o">=</span> <span class="p">[]</span>

<span class="k">for</span> <span class="n">word</span> <span class="ow">in</span> <span class="n">countries</span><span class="p">:</span>
    <span class="k">for</span> <span class="n">line</span> <span class="ow">in</span> <span class="n">textt</span><span class="p">:</span>
        <span class="k">if</span> <span class="n">word</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">basketnations</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">word</span><span class="p">)</span>            
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[29]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># Putting tweets with names of countries inside the list with the country&#39;s name </span>

<span class="n">nepal</span><span class="p">,</span> <span class="n">bhutan</span><span class="p">,</span> <span class="n">bangladesh</span><span class="p">,</span> <span class="n">india</span><span class="p">,</span> <span class="n">pakistan</span><span class="p">,</span> <span class="n">srilanka</span><span class="p">,</span> <span class="n">maldives</span><span class="p">,</span> <span class="n">afghanistan</span><span class="p">,</span> <span class="n">china</span><span class="p">,</span> <span class="n">japan</span><span class="p">,</span> <span class="n">usa</span> <span class="o">=</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[],</span> <span class="p">[]</span> 

<span class="k">for</span> <span class="n">word</span> <span class="ow">in</span> <span class="n">countries</span><span class="p">:</span>
    <span class="k">for</span> <span class="n">line</span> <span class="ow">in</span> <span class="n">textt</span><span class="p">:</span>
        <span class="k">if</span> <span class="n">countries</span><span class="p">[</span><span class="mi">0</span><span class="p">]</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">nepal</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">countries</span><span class="p">[</span><span class="mi">1</span><span class="p">]</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">bhutan</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">countries</span><span class="p">[</span><span class="mi">2</span><span class="p">]</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">bangladesh</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">countries</span><span class="p">[</span><span class="mi">3</span><span class="p">]</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">india</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">countries</span><span class="p">[</span><span class="mi">4</span><span class="p">]</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">pakistan</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        <span class="k">elif</span> <span class="s2">&quot;Sri&quot;</span> <span class="ow">and</span> <span class="s2">&quot;Lanka&quot;</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">srilanka</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">countries</span><span class="p">[</span><span class="mi">6</span><span class="p">]</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">maldives</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">countries</span><span class="p">[</span><span class="mi">7</span><span class="p">]</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">afghanistan</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">countries</span><span class="p">[</span><span class="mi">8</span><span class="p">]</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">china</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        <span class="k">elif</span> <span class="n">countries</span><span class="p">[</span><span class="mi">9</span><span class="p">]</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">japan</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        <span class="k">elif</span> <span class="s2">&quot;US&quot;</span> <span class="ow">in</span> <span class="n">line</span><span class="p">:</span>
            <span class="n">usa</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">line</span><span class="p">)</span>
        
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[30]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># The sizes of tweets for countries</span>
<span class="nb">print</span> <span class="p">(</span><span class="s2">&quot;nepal = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">nepal</span><span class="p">),</span> <span class="s2">&quot;bhutan = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">bhutan</span><span class="p">),</span> <span class="s2">&quot;bangladesh = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">bangladesh</span><span class="p">),</span> <span class="s2">&quot;india = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">india</span><span class="p">),</span> 
       <span class="s2">&quot;pakistan = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">pakistan</span><span class="p">),</span> <span class="s2">&quot;srilanka = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">srilanka</span><span class="p">),</span> <span class="s2">&quot;maldives = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">maldives</span><span class="p">),</span> 
       <span class="s2">&quot;afghanistan = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">afghanistan</span><span class="p">),</span> <span class="s2">&quot;japan = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">japan</span><span class="p">),</span> <span class="s2">&quot;usa = &quot;</span><span class="p">,</span> <span class="nb">len</span><span class="p">(</span><span class="n">usa</span><span class="p">))</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>

<div class="output_subarea output_stream output_stdout output_text">
<pre>nepal =  98802 bhutan =  3388 bangladesh =  6039 india =  73854 pakistan =  56045 srilanka =  3443 maldives =  1683 afghanistan =  4103 japan =  253 usa =  1386
</pre>
</div>
</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[31]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="c1"># The types of tweets for countries</span>
<span class="nb">print</span><span class="p">(</span><span class="n">nepal</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">],</span> <span class="n">bhutan</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">],</span> <span class="n">bangladesh</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">],</span> <span class="n">india</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">],</span> <span class="n">pakistan</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">],</span> <span class="n">srilanka</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">],</span> <span class="n">maldives</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">],</span> <span class="n">afghanistan</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">],</span> <span class="n">china</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">],</span> <span class="n">japan</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">],</span> <span class="n">usa</span><span class="p">[</span><span class="mi">0</span><span class="p">:</span><span class="mi">2</span><span class="p">])</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>

<div class="output_subarea output_stream output_stdout output_text">
<pre>[[&#39;RT&#39;, &#39;@narendramodi:&#39;, &#39;Leaving&#39;, &#39;for&#39;, &#39;Nepal&#39;, &#39;to&#39;, &#39;attend&#39;, &#39;the&#39;, &#39;SAARC&#39;, &#39;Summit.&#39;], [&#39;RT&#39;, &#39;@narendramodi:&#39;, &#39;I&#39;, &#39;thank&#39;, &#39;the&#39;, &#39;people&#39;, &#39;of&#39;, &#39;Nepal&#39;, &#39;for&#39;, &#39;their&#39;, &#39;warm&#39;, &#39;hospitality.&#39;, &#39;My&#39;, &#39;thanks&#39;, &#39;to&#39;, &#39;PM&#39;, &#39;Koirala&#39;, &#39;for&#39;, &#39;being&#39;, &#39;a&#39;, &#39;wonderful&#39;, &#39;host&#39;, &#39;during&#39;, &#39;the&#39;, &#39;SAA…&#39;]] [[&#39;SAARC&#39;, &#39;fails&#39;, &#39;to&#39;, &#39;confront&#39;, &#39;the&#39;, &#39;Bhutan&#39;, &#39;refugee&#39;, &#39;issue:&#39;, &#39;http://t.co/an2wxH3Djb&#39;], [&#39;RT&#39;, &#39;@timesnow:&#39;, &#39;PM&#39;, &#39;of&#39;, &#39;Bhutan&#39;, &#39;Tshering&#39;, &#39;Tobgay&#39;, &#39;welcomes&#39;, &#39;PM&#39;, &#39;Narendra&#39;, &#34;Modi&#39;s&#34;, &#39;leadership&#39;, &#39;role&#39;, &#39;in&#39;, &#39;SAARC:&#39;, &#39;MEA&#39;, &#39;#PMAtSAARC&#39;, &#39;http://t.co/NbKWC0t3cX&#39;]] [[&#39;#bdnews&#39;, &#39;#bangladesh&#39;, &#39;18th&#39;, &#39;SAARC&#39;, &#39;Summit:&#39;, &#39;A&#39;, &#39;Perspective&#39;, &#39;From&#39;, &#39;Bangladesh&#39;, &#39;–&#39;, &#39;Analysis:&#39;, &#39;After&#39;, &#39;a&#39;, &#39;three-year&#39;, &#39;gap,&#39;, &#39;leade...&#39;, &#39;http://t.co/8kPUSH6sA7&#39;], [&#39;18th&#39;, &#39;SAARC&#39;, &#39;Summit:&#39;, &#39;A&#39;, &#39;Perspective&#39;, &#39;From&#39;, &#39;Bangladesh&#39;, &#39;–&#39;, &#39;Analysis&#39;, &#39;http://t.co/v2nXvaKttk&#39;]] [[&#39;India&#39;, &#39;cannot&#39;, &#39;wait&#39;, &#39;indefinitely&#39;, &#39;for&#39;, &#39;Saarc&#39;, &#39;to&#39;, &#39;become&#39;, &#39;an&#39;, &#39;effective&#39;, &#39;grouping&#39;, &#39;-&#39;, &#39;http://t.co/wb5ILNwCNt&#39;, &#39;#GoogleAlerts&#39;], [&#39;@YusufDFI&#39;, &#39;India&#39;, &#39;is&#39;, &#39;fighting&#39;, &#39;terror&#39;, &#39;&amp;amp;&#39;, &#39;facing&#39;, &#39;prob&#39;, &#39;from&#39;, &#39;Pak&#39;, &#39;in&#39;, &#39;SAARC&#39;, &#39;etc&#39;, &#39;&amp;amp;&#39;, &#39;bollywood&#39;, &#39;is&#39;, &#39;busy&#39;, &#39;in&#39;, &#39;casting&#39;, &#39;new&#39;, &#39;Pak&#39;, &#39;actors&#39;, &#39;https://t.co/NkoXgHmuEG&#39;]] [[&#39;Pakistan&#39;, &#39;bata&#39;, &#39;tapailai&#39;, &#39;miss-call&#39;, &#39;aayo&#39;, &#39;bhane&#39;, &#39;k&#39;, &#39;huncha?&#39;, &#39;Malai&#39;, &#39;ahile&#39;, &#39;testai&#39;, &#39;bhairako&#39;, &#39;cha.&#39;, &#39;#Kuro&#39;, &#39;#MissedCall&#39;, &#39;#SAARC&#39;], [&#39;#PakistanZindabaad&#39;, &#39;#rt&#39;, &#39;Unique&#39;, &#39;encyclopedia&#39;, &#39;site:&#39;, &#39;Eclipsing&#39;, &#39;border&#39;, &#39;are&#39;, &#39;2&#39;, &#39;#democrats&#39;, &#39;united&#39;, &#39;against&#39;, &#39;Pakistan&#39;, &#39;Army&#39;, &#39;http://t.co/v0f2M4JZnr&#39;]] [[&#39;@ShirazHassan&#39;, &#39;#callfor&#39;, &#39;my&#39;, &#39;views&#39;, &#39;on&#39;, &#39;how&#39;, &#39;SAARC&#39;, &#39;member&#39;, &#39;Sri&#39;, &#39;Lanka&#39;, &#39;needs&#39;, &#39;to&#39;, &#39;move&#39;, &#39;on&#39;, &#39;from&#39;, &#39;Mahinda&#39;, &#39;Rajapakse&#39;, &#39;days&#39;, &#39;http://t.co/yWmu6cHSnN&#39;], [&#39;RT&#39;, &#39;@PMOIndia:&#39;, &#39;With&#39;, &#39;Sri&#39;, &#39;Lanka&#39;, &#39;we&#39;, &#39;have&#39;, &#39;transformed&#39;, &#39;trade&#39;, &#39;through&#39;, &#39;a&#39;, &#39;Free&#39;, &#39;Trade&#39;, &#39;Agreement:&#39;, &#39;PM&#39;, &#39;@narendramodi&#39;, &#39;at&#39;, &#39;the&#39;, &#39;SAARC&#39;, &#39;Summit.&#39;, &#39;@PresRajapaksa&#39;]] [[&#39;brahim&#39;, &#39;Zaki,&#39;, &#39;the&#39;, &#39;former&#39;, &#39;SAARC&#39;, &#39;Secretary&#39;, &#39;General&#39;, &#39;from&#39;, &#39;the&#39;, &#39;Maldives&#39;, &#39;will&#39;, &#39;speak&#39;, &#39;on&#39;, &#39;‘Combating&#39;, &#39;Challenges&#39;, &#39;to&#39;, &#39;Democracy&#39;, &#39;:&#39;, &#39;A&#39;, &#39;Maldivian&#39;, &#39;Perception&#39;], [&#39;Which&#39;, &#39;SAARC&#39;, &#39;country&#39;, &#39;has&#39;, &#39;the&#39;, &#39;hightest&#39;, &#39;per\ncapita&#39;, &#39;income&#39;, &#39;?\na.&#39;, &#39;Bangladesh\nb.&#39;, &#39;India\nc.&#39;, &#39;Nepal\nd.&#39;, &#39;Maldives&#39;]] [[&#39;I&#39;, &#39;liked&#39;, &#39;a&#39;, &#39;@YouTube&#39;, &#39;video&#39;, &#39;http://t.co/KnvynCxAoh&#39;, &#39;President&#39;, &#39;Afghanistan&#39;, &#39;Ashraf&#39;, &#39;Ghani&#39;, &#39;Speech&#39;, &#39;at&#39;, &#39;18th&#39;, &#39;SAARC&#39;, &#39;Summit&#39;, &#39;November&#39;, &#39;26,&#39;, &#39;2014&#39;], [&#39;RT&#39;, &#39;@PrakashJavdekar:&#39;, &#39;Hosted&#39;, &#39;dinner&#39;, &#39;for&#39;, &#39;SAARC&#39;, &#39;country&#39;, &#39;ministers-Bhutan,&#39;, &#39;Nepal,&#39;, &#39;Pakistan,&#39;, &#39;Bangladesh,&#39;, &#39;Maldives,&#39;, &#39;Afghanistan&#39;, &#39;&amp;amp;&#39;, &#39;Sri&#39;, &#39;Lanka.&#39;, &#39;Agre…&#39;]] [[&#39;RT&#39;, &#39;@rudrapangeni:&#39;, &#39;RT&#39;, &#39;@SIBMPune:&#39;, &#39;Dr&#39;, &#39;@ramsmahat:Trade&#39;, &#39;costs&#39;, &#39;in&#39;, &#39;SAARC&#39;, &#39;region&#39;, &#39;extremely&#39;, &#39;high;trade&#39;, &#39;between&#39;, &#39;USA&#39;, &#39;&amp;amp;&#39;, &#39;China&#39;, &#39;is&#39;, &#39;cheaper&#39;, &#39;than&#39;, &#39;between&#39;, &#39;…&#39;], [&#39;RT&#39;, &#39;@rudrapangeni:&#39;, &#39;RT&#39;, &#39;@SIBMPune:&#39;, &#39;Dr&#39;, &#39;@ramsmahat:Trade&#39;, &#39;costs&#39;, &#39;in&#39;, &#39;SAARC&#39;, &#39;region&#39;, &#39;extremely&#39;, &#39;high;trade&#39;, &#39;between&#39;, &#39;USA&#39;, &#39;&amp;amp;&#39;, &#39;China&#39;, &#39;is&#39;, &#39;cheaper&#39;, &#39;than&#39;, &#39;between&#39;, &#39;…&#39;]] [[&#39;@aapkipreeti&#39;, &#39;Japan&#39;, &#39;promised&#39;, &#39;$32billion&#39;, &#39;investments,&#39;, &#39;President&#39;, &#39;Obama&#39;, &#39;visiting&#39;, &#39;India,regional&#39;, &#39;power&#39;, &#39;in&#39;, &#39;South&#39;, &#39;Asia&#39;, &#39;with&#39;, &#39;SAARC&#39;, &#39;@asifakhanbjp&#39;], [&#39;Japan&#39;, &#39;to&#39;, &#39;collaborate&#39;, &#39;in&#39;, &#39;DDR,&#39;, &#39;engergy&#39;, &#39;in&#39;, &#39;SAARC:&#39;, &#39;Japanese&#39;, &#39;observer&#39;, &#39;http://t.co/yLAvEYR59O&#39;, &#39;via&#39;, &#39;@setopati&#39;]] [[&#39;Day-10:&#39;, &#39;US&#39;, &#39;CONTACT&#39;, &#39;program&#39;, &#39;of&#39;, &#39;Saarc&#39;, &#39;rising&#39;, &#39;professionals&#39;, &#39;(Dec,&#39;, &#39;13,&#39;, &#39;2014)\n\nClimbing&#39;, &#39;up&#39;, &#39;of&#39;, &#39;the&#39;, &#39;peak....&#39;], [&#39;Russia&#39;, &#39;will&#39;, &#39;invest&#39;, &#39;100&#39;, &#39;Billion&#39;, &#39;dollars&#39;, &#39;in&#39;, &#39;India.&#39;, &#39;Pressure&#39;, &#39;on&#39;, &#39;US&#39;, &#39;as&#39;, &#39;Obama&#39;, &#39;visits&#39;, &#39;Delhi&#39;, &#39;in&#39;, &#39;January.&#39;, &#39;At&#39;, &#39;this&#39;, &#39;rate,&#39;, &#39;SAARC&#39;, &#39;can&#39;, &#39;have&#39;, &#39;its&#39;, &#39;own&#39;, &#39;bank&#39;]]
</pre>
</div>
</div>

</div>
</div>

</div>
<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<h3 id="Findings-In-A-Nutshell">Findings In A Nutshell<a class="anchor-link" href="#Findings-In-A-Nutshell">&#182;</a></h3><h5 id="Size-of-corpus-=-97294-rows-of-text">Size of corpus = 97294 rows of text<a class="anchor-link" href="#Size-of-corpus-=-97294-rows-of-text">&#182;</a></h5><p>(with information about users, tweets, days, places, languages, reply_tos, sources, followers, followees)</p>
<h5 id="Instances-available-for-analysis-(out-of-total-records-for-each-column,-that-is,-97293,-after-removing-the-header-row)">Instances available for analysis (out of total records for each column, that is, 97293, after removing the header row)<a class="anchor-link" href="#Instances-available-for-analysis-(out-of-total-records-for-each-column,-that-is,-97293,-after-removing-the-header-row)">&#182;</a></h5><p>users = 90914 (out of 97293),  tweets = 90914,  days (timestamps) = 90914,  places = 1491,  languages =  90914,  reply_tos = 3572, sources = 90913, 97293,  followers = 90549, followees = 88695</p>
<h5 id="Number-of-tokens-in-tweets-=-1536860">Number of tokens in tweets = 1536860<a class="anchor-link" href="#Number-of-tokens-in-tweets-=-1536860">&#182;</a></h5><h6 id="User-action">User action<a class="anchor-link" href="#User-action">&#182;</a></h6><p>Pure tweets = 52616, Re-tweets = 44677</p>
<p>hashtags --&gt;  32722 in pure tweets  33946 in re-tweets; mentions --&gt;  11638 in pure tweets  57070 in re-tweets; weblinks --&gt; 36405 in pure tweets  26458 in re-tweets; ingwords --&gt;  11584 in pure tweets  16015 in re-tweets; descwords --&gt; 1419 in pure tweets  780 in re-tweets; otherwords --&gt;  647994 in pure tweets  660829 in re-tweets</p>
<h6 id="Other-features-from-the-entire-body-of-tweets">Other features from the entire body of tweets<a class="anchor-link" href="#Other-features-from-the-entire-body-of-tweets">&#182;</a></h6><p>hashtags = 66668, mentions = 68708, weblinks = 62863, ingwords = 27599, descwords = 2199, otherwords = 1308823</p>
<h5 id="Tweets-by-month">Tweets by month<a class="anchor-link" href="#Tweets-by-month">&#182;</a></h5><p>Tweets for November = 88138, Tweets for December = 2488, Tweets for October = 288</p>
<h4 id="Mention-in-tweets-for-countries">Mention in tweets for countries<a class="anchor-link" href="#Mention-in-tweets-for-countries">&#182;</a></h4><p>nepal =  98802 bhutan =  3388 bangladesh =  6039 india =  73854 pakistan =  56045 srilanka =  3443 maldives =  1683 afghanistan =  4103 japan =  253 usa =  1386</p>

</div>
</div>
</div>
<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<h2 id="Analysis-with-Simple-Graphs">Analysis with Simple Graphs<a class="anchor-link" href="#Analysis-with-Simple-Graphs">&#182;</a></h2>
</div>
</div>
</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[32]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="kn">import</span> <span class="nn">nltk</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[33]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistdate</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">datt</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[34]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistdate</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">10</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span> 
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[35]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistlang</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">langg</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[36]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistlang</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">20</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
Wd38fy/y0G4QNRqaAAAAAElFTkSuQmCC
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[37]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistlocation</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">locc</span><span class="p">)</span>
<span class="n">fdistlocation</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">20</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[38]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistplatform</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">platt</span><span class="p">)</span>
<span class="n">fdistplatform</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">20</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[39]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistreply</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">repp</span><span class="p">)</span>
<span class="n">fdistreply</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">20</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[40]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdisttext</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">bagofword</span><span class="p">)</span>
<span class="n">fdisttext</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">10</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
AABJRU5ErkJggg==
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[41]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdisttweeple</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">saarc18df</span><span class="p">[</span><span class="s1">&#39;tweeple&#39;</span><span class="p">])</span>
<span class="n">fdisttweeple</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">20</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[42]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistnovdays</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">novdays</span><span class="p">)</span>
<span class="n">fdistnovdays</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">10</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[43]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistdecdays</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">decdays</span><span class="p">)</span>
<span class="n">fdistdecdays</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">10</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[44]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistoctdays</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">octdays</span><span class="p">)</span>
<span class="n">fdistoctdays</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">10</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[45]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistsundays</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">sundays</span><span class="p">)</span>
<span class="n">fdistsundays</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">5</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
AElFTkSuQmCC
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[46]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistmondays</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">mondays</span><span class="p">)</span>
<span class="n">fdistmondays</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">5</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
iEjc/j+JslJNFXxP+AAAAABJRU5ErkJggg==
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[47]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdisttuesdays</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">tuesdays</span><span class="p">)</span>
<span class="n">fdisttuesdays</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">5</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[48]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistwednesdays</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">wednesdays</span><span class="p">)</span>
<span class="n">fdistwednesdays</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">5</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAZUAAAENCAYAAADHbvgVAAAABHNCSVQICAgIfAhkiAAAAAlwSFlz
AAALEgAACxIB0t1+/AAAIABJREFUeJzt3Xt4XdWd3//3RxfLBt+vyLLBJjYQbMBGsgOTzAUIwc0N
yAA20wbSSeN5Ck1nmj5tk860v+Q3pUP6mwwtaaHjQCaQpjHmNni4BQIEQjL4Imx842JzsyV8xzeQ
LVvS9/fH2cc+liVLRz5H+0j6vJ7nPNpn7b32/u6F0Vd7rb33UkRgZmZWCGVpB2BmZv2Hk4qZmRWM
k4qZmRWMk4qZmRWMk4qZmRWMk4qZmRWMk4qZmRWMk4qZmRWMk4qZmRWMk4qZmRVMRbF2LGkw8BJQ
lRznoYj4fyR9F/gGsDPZ9D9GxJNJne8AXwdagX8dEb9IymuBnwBDgCeBP42IkFQF3A/UAruB+RHx
3sniGjt2bEyZMqVH53Tw4EGGDBnSo7oDkdsrP26v/LnN8nMq7VVfX78rIsZ1tV3RkgrQDFweER9J
qgRelvRUsu6OiPjr3I0lnQ8sAGYAE4FfSjonIlqBu8kkomVkkso84CkyCWhPREyTtAD4PjD/ZEFN
mTKFlStX9uiE6uvrqa2t7VHdgcjtlR+3V/7cZvk5lfaS9H53tita91dkfJR8rUw+J3t75dXA4oho
joh3gU3AXEnVwPCIeCUyb7+8H7gmp859yfJDwBWSVOhzMTOz7inqmIqkckmrgR3AsxGxLFn1TUlr
JP1Y0qikrAbYklO9ISmrSZbblx9XJyJagH3AmKKcjJmZdamY3V8kXVezJI0EHpU0k0xX1l+SuWr5
S+AHwB8XMw5JC4GFANXV1dTX1/doP01NTT2uOxC5vfLj9sqf2yw/vdFeRU0qWRGxV9ILwLzcsRRJ
PwIeT742ApNzqk1KyhqT5fbluXUaJFUAI8gM2Lc//iJgEUBdXV30tE/R/bf5cXvlx+2VP7dZfnqj
vYrW/SVpXHKFgqQhwJXAG8kYSda1wLpkeSmwQFKVpKnAdGB5RGwF9ku6JBkvuQl4LKfOzcnydcDz
4VnHzMxSU8wrlWrgPknlZJLXkoh4XNJPJc0i0/31HvAnABGxXtISYAPQAtyadJ8B3MKxW4qfSj4A
9wI/lbQJ+JDM3WNmZpaSoiWViFgDzO6g/KsnqXMbcFsH5SuBmR2UHwKuP7VIuxYR/HrjLu5Ztpe/
vaCVIYPKi31IM7M+yU/Ud4Mk/ubZt3hp8yGeXLs17XDMzEqWk0o3LZiTuYfggRVbutjSzGzgclLp
pi9eNJHB5WL5ex/y9s6Puq5gZjYAOal009CqCj595mAAlvhqxcysQ04qefjs1MyL2B5+tYHDLW0p
R2NmVnqcVPIwfXQl50wYyq6PDvP8G9vTDsfMrOQ4qeRBEgvmnAnAYneBmZmdwEklT9fOrmFQeRkv
vrWTxr0H0w7HzKykOKnkadTpg7hq5hlEwIMrfbViZpbLSaUHss+sPLiygdY2v2rMzCzLSaUHLj17
DJNHD6Fx70Fe3rQr7XDMzEqGk0oPlJWJ+XXZJ+w3pxyNmVnpcFLpoetqJ1MmeHbDdnZ91Jx2OGZm
JcFJpYfOGDGYy84dz5HW4NFXG7uuYGY2ADipnIL5yYD94hWb8dxgZmZOKqfk8vPGM35YFW/v/Jj6
9/ekHY6ZWeqcVE5BRXkZ19VOAuDny/3MipmZk8opuiG5C+yJtR+w/9CRlKMxM0uXk8opmjL2dC49
ewyHjrSxdPUHaYdjZpYqJ5UCWDDXs0KamUERk4qkwZKWS3pN0npJ30vKR0t6VtLG5OeonDrfkbRJ
0puSrsopr5W0Nll3pyQl5VWSHkjKl0maUqzzOZmrZpzBiCGVrG3cx7rGfWmEYGZWEop5pdIMXB4R
FwGzgHmSLgG+DTwXEdOB55LvSDofWADMAOYBd0kqT/Z1N/ANYHrymZeUfx3YExHTgDuA7xfxfDo1
uLKca2fXALDEL5k0swGsaEklMrKTuVcmnwCuBu5Lyu8DrkmWrwYWR0RzRLwLbALmSqoGhkfEK5F5
GOT+dnWy+3oIuCJ7FdPbss+sPLqqkUNHWtMIwcwsdUUdU5FULmk1sAN4NiKWARMiYmuyyTZgQrJc
A+T+md+QlNUky+3Lj6sTES3APmBMEU6lS5+sHs5Fk0Zw4FALT63b2nUFM7N+qKKYO4+IVmCWpJHA
o5Jmtlsfkor+KLqkhcBCgOrqaurr63u0n6amppPWvXRC8FoD3PP8Bs5s83TDXbWXHc/tlT+3WX56
o72KmlSyImKvpBfIjIVsl1QdEVuTrq0dyWaNwOScapOSssZkuX15bp0GSRXACGB3B8dfBCwCqKur
i9ra2h6dR319PSere+7MFu5f+0vW7zzCqDPP5exxQ3t0nP6iq/ay47m98uc2y09vtFcx7/4al1yh
IGkIcCXwBrAUuDnZ7GbgsWR5KbAguaNrKpkB+eVJV9l+SZck4yU3tauT3dd1wPOR4ku4hlZV8MUL
qwF4wAP2ZjYAFXNMpRp4QdIaYAWZMZXHgduBKyVtBD6bfCci1gNLgA3A08CtSfcZwC3APWQG798G
nkrK7wXGSNoEfIvkTrI0zZ9zJgAP1zdwpLUt5WjMzHpX0bq/ImINMLuD8t3AFZ3UuQ24rYPylcDM
DsoPAdefcrAFdPGZI5k+figbd3zEc6/vYN7MM9IOycys1/iJ+gKTdPT2Ys8KaWYDjZNKEXzl4klU
losX39rJB3sPph2OmVmvcVIpgtGnD+JzM86gLeCh+oauK5iZ9RNOKkWyYM6xl0y2tXlWSDMbGJxU
iuTTnxjLpFFDaNx7kN+8vSvtcMzMeoWTSpGUlYn5ddk57P3MipkNDE4qRXRd3STKBM+s38buj5rT
DsfMrOicVIqoesQQ/uDc8RxpDR5d1dh1BTOzPs5Jpciyz6wsXrGFFN8gY2bWK5xUiuzy88YzdmgV
m3Z8xKub96QdjplZUTmpFFlleRnX1WZesrx4uQfszax/c1LpBdkusMfXbOXAoSMpR2NmVjxOKr1g
6tjT+dTU0Rw80so/vOZZIc2s/3JS6SU3zs28Et8vmTSz/sxJpZfMm3kGwwdX8FrDPjZ8sD/tcMzM
isJJpZcMrizn2tk1gK9WzKz/clLpRdlZIR9d1cihI61dbG1m1vc4qfSi8ycO58JJI9h/qIWn121L
Oxwzs4JzUullx56wdxeYmfU/Tiq97MsXTWRIZTmvvPMh7+76OO1wzMwKqmhJRdJkSS9I2iBpvaQ/
Tcq/K6lR0urk8/mcOt+RtEnSm5KuyimvlbQ2WXenJCXlVZIeSMqXSZpSrPMplGGDK/nChdUALFnp
J+zNrH8p5pVKC/BvI+J84BLgVknnJ+vuiIhZyedJgGTdAmAGMA+4S1J5sv3dwDeA6clnXlL+dWBP
REwD7gC+X8TzKZjsrJAP1TdwpLUt5WjMzAqnaEklIrZGxKvJ8gHgdaDmJFWuBhZHRHNEvAtsAuZK
qgaGR8QrkXnN7/3ANTl17kuWHwKuyF7FlLLas0YxbfxQdh5o5oU3dqQdjplZwfTKmErSLTUbWJYU
fVPSGkk/ljQqKasBcvuDGpKymmS5fflxdSKiBdgHjCnCKRSUpOPmsDcz6y8qin0ASUOBh4E/i4j9
ku4G/hKI5OcPgD8ucgwLgYUA1dXV1NfX92g/TU1NPa7b3tnlbVQIXnhjB8/8ejljTivvulIfU8j2
GgjcXvlzm+WnN9qrqElFUiWZhPKziHgEICK256z/EfB48rURmJxTfVJS1pgsty/PrdMgqQIYAexu
H0dELAIWAdTV1UVtbW2Pzqe+vp6e1u3IVe++yhNrt/Lm4VF883enF2y/paLQ7dXfub3y5zbLT2+0
VzHv/hJwL/B6RPxNTnl1zmbXAuuS5aXAguSOrqlkBuSXR8RWYL+kS5J93gQ8llPn5mT5OuD56EPT
K2afWXlg5Rba2vpM2GZmnSrmlcqnga8CayWtTsr+I3CjpFlkur/eA/4EICLWS1oCbCBz59itEZF9
l8ktwE+AIcBTyQcySeunkjYBH5K5e6zP+My0sdSMHELDnoP89u3dfGb62LRDMjM7JUVLKhHxMtDR
nVhPnqTObcBtHZSvBGZ2UH4IuP4UwkxVWZm4oW4yd/zyLRav2OykYmZ9np+oT9n1dZOQ4Jn12/nw
48Nph2NmdkqcVFI2ceQQfv+ccRxubePRVY1dVzAzK2FOKiVgwZxjs0L2ofsMzMxO4KRSAq745HjG
Dh3EW9s/YtWWvWmHY2bWY04qJaCyvIw/rM08irN4uV+Jb2Z9l5NKiZhfl3lm5R9e28qBQ0dSjsbM
rGecVErE2eOGMnfqaA4eaeXxNVvTDsfMrEecVErIgqOzQvolk2bWNzmplJB/MrOaYYMreG3LXl7f
uj/tcMzM8uakUkKGDCrnmlmZt/r7lfhm1hc5qZSY7EsmH13VyKEjrV1sbWZWWpxUSszMmhHMrBnO
voNH+MX6bWmHY2aWFyeVEnTsCXt3gZlZ3+KkUoK+PGsigyvL+O3bu3l/98dph2Nm1m1OKiVo+OBK
vnDBRMBXK2bWtziplKgFczMD9g/WN9DS2pZyNGZm3eOkUqLqzhrF2eNOZ+eBZl54c2fa4ZiZdYuT
SomSdPQJ+wdW+CWTZtY3OKmUsK9cPImKMvH8GzvYtu9Q2uGYmXXJSaWEjR1axZXnT6At4OFXG9IO
x8ysS04qJW7+0S6wLbS1eVZIMyttRUsqkiZLekHSBknrJf1pUj5a0rOSNiY/R+XU+Y6kTZLelHRV
TnmtpLXJujslKSmvkvRAUr5M0pRinU9afnf6OGpGDmHzh0288s7utMMxMzupYl6ptAD/NiLOBy4B
bpV0PvBt4LmImA48l3wnWbcAmAHMA+6SVJ7s627gG8D05DMvKf86sCcipgF3AN8v4vmkorxMXF+X
zArpZ1bMrMQVLalExNaIeDVZPgC8DtQAVwP3JZvdB1yTLF8NLI6I5oh4F9gEzJVUDQyPiFciIoD7
29XJ7ush4IrsVUx/cn3dZCR4et029nx8OO1wzMw61StjKkm31GxgGTAhIrJTG24DJiTLNUDun+IN
SVlNsty+/Lg6EdEC7APGFPwEUlYzcgi/N30ch1vbeHRVY9rhmJl1qqLYB5A0FHgY+LOI2J97IRER
Ianoo8+SFgILAaqrq6mvr+/Rfpqamnpc91TNGXOEF4GfvPQWFw7eTV+4IEuzvfoit1f+3Gb56Y32
yjupJAPrkyNiTTe2rSSTUH4WEY8kxdslVUfE1qRra0dS3ghMzqk+KSlrTJbbl+fWaZBUAYwAThjN
johFwCKAurq6qK2t7da5tldfX09P656qCy5q4+/WPMfm/YcpH/8JZp85qutKKUuzvfoit1f+3Gb5
6Y326lb3l6RfSRouaTTwKvAjSX/TRR0B9wKvR0TutkuBm5Plm4HHcsoXJHd0TSUzIL886SrbL+mS
ZJ83tauT3dd1wPPJuEu/M6iijD+szeRWv2TSzEpVd8dURkTEfuArwP0R8Sngs13U+TTwVeBySauT
z+eB24ErJW1M9nE7QESsB5YAG4CngVsjIjv14S3APWQG798GnkrK7wXGSNoEfIvkTrL+6oa6zIXc
0tc+4KPmlpSjMTM7UXe7vyqSrqobgD/vToWIeBnorOP/ik7q3Abc1kH5SmBmB+WHgOu7E09/MG38
UOZMGcWK9/bwxJoPmJ9M5mVmViq6e6XyPeAXwKaIWCHpbGBj8cKyzmRnhfQzK2ZWirqbVLZGxIUR
cQtARLwDnHRMxYrj8xdUM6yqglWb9/LmtgNph2NmdpzuJpUfdrPMimzIoHKunp2ZFXKxX4lvZiXm
pGMqki4FfgcYJ+lbOauGA+Ud17JiWzDnTP7PK5t5dFUj/2HeeQyu9H8KMysNXV2pDAKGkkk+w3I+
+8ncwmspmFkzghkTh7O36QjPbNiedjhmZked9EolIl4EXpT0k4h4v5dism5YMGcy/+mx9TywYjNf
vmhi2uGYmQHdH1OpkrRI0jOSns9+ihqZndSXZ9VQVVHGbzbtZvPuprTDMTMDup9UHgRWAX8B/Luc
j6VkxJBKvnBBNQBLVvr2YjMrDd1NKi0RcXdELI+I+uynqJFZl7KzQj5Yv4WW1raUozEz635S+QdJ
t0iqTmZuHJ28B8xSNHfqaM4eezrb9zfz4ls70w7HzKzbSeVmMt1dvwXqk8/KYgVl3SPp6NWKn7A3
s1LQraQSEVM7+Jxd7OCsa1+5eBIVZeL5N3awY/+htMMxswGuWy+UlHRTR+URcX9hw7F8jRtWxWc/
OYGn12/jwfoGbr1sWtohmdkA1t3urzk5n98Fvgt8uUgxWZ7mz810gS1ZuYW2tn45nYyZ9RHdulKJ
iG/mfpc0ElhclIgsb783fRzVIwbz/u4mXnl3N7/zibFph2RmA1R3r1Ta+xiYWshArOfKy8T1yQRe
nhXSzNLU3emE/0HS0uTzBPAm8GhxQ7N8XF87CQmeWreNvU2H0w7HzAao7s78+Nc5yy3A+xHRUIR4
rIcmjz6Nz0wby6837uLvVzXytU/7QtLMel93byl+EXiDzBuKRwH+U7gE3Tj32KyQER6wN7Pe193u
rxuA5WTmg78BWCbJr74vMZ/95ARGnz6IN7YdYE3DvrTDMbMBqLsD9X8OzImImyPiJmAu8J9OVkHS
jyXtkLQup+y7kholrU4+n89Z9x1JmyS9KemqnPJaSWuTdXdKUlJeJemBpHyZpCndP+3+aVBFGX94
cQ3gJ+zNLB3dTSplEbEj5/vubtT9CTCvg/I7ImJW8nkSQNL5wAJgRlLnLknZ6QzvBr4BTE8+2X1+
HdgTEdOAO4Dvd/Nc+rXsa1uWrm7k4+aWlKMxs4Gmu0nlaUm/kPQ1SV8DngCePFmFiHgJ+LCb+78a
WBwRzRHxLrAJmCupGhgeEa9EZpDgfuCanDr3JcsPAVdkr2IGsmnjh1F31ig+PtzKE2u2ph2OmQ0w
J00qkqZJ+nRE/Dvgb4ELk88/Aot6eMxvSlqTdI+NSspqgNz+moakrCZZbl9+XJ2IaAH2AWN6GFO/
cuwlk5tTjsTMBpqubin+78B3ACLiEeARAEkXJOu+lOfx7gb+Eojk5w+AP85zH3mTtBBYCFBdXU19
fc+mgmlqaupx3d40sbWNIRXi1c17efT5VzhzRGUqcfSV9ioVbq/8uc3y0xvt1VVSmRARa9sXRsTa
ngyMR8T27LKkHwGPJ18bgck5m05KyhqT5fbluXUaJFUAI8iM9XR03EUkV1Z1dXVRW1ubb+gA1NfX
09O6ve3aD9byf5dtZl3TcK69/PxUYuhL7VUK3F75c5vlpzfaq6sxlZEnWTck34MlYyRZ1wLZO8OW
AguSO7qmkhmQXx4RW4H9ki5JxktuAh7LqXNzsnwd8Hz44YyjFiRdYI+82kBzS2vK0ZjZQNFVUlkp
6RvtCyX9CzITdXVK0s/JjL2cK6lB0teB/5bcHrwGuAz4NwARsR5YAmwAngZujYjsb8JbgHvIDN6/
DTyVlN8LjJG0CfgW8O2uTnYguaBmBOdXD2dP0xGe3bC96wpmZgXQVffXnwGPSvqnHEsidcAgMlca
nYqIGzsovvck298G3NZB+UpgZgflh8g8jGkdkMSCuZP5z4+t54EVW/jihRPTDsnMBoCTXqlExPaI
+B3ge8B7yed7EXFpRGwrfnh2Kq6+qIaqijJ+vXEXWz5sSjscMxsAuvvurxci4ofJ5/liB2WFMeK0
Sj5/QWYYa8lKP2FvZsXX0/lUrI/IPrPy4MoGWlrbUo7GzPo7J5V+7lNTRzNlzGls23+IlzbuTDsc
M+vnnFT6OUnMn5O8En+5u8DMrLicVAaAP6ytobxMPPfGDnYcOJR2OGbWjzmpDADjhw3mivPG09oW
PFzf2HUFM7MeclIZILKzQj6wYrNnhTSzonFSGSB+75xxnDF8MO/tbmLZu92dkcDMLD9OKgNEeZm4
oS7zbs4HPCukmRWJk8oAcn3dZCR4cu1W9jUdSTscM+uHnFQGkMmjT+Mz08bS3NLG36/2gL2ZFZ6T
ygCTfcL+58s9YG9mheekMsBcef4ERp1WyRvbDrC2cV/a4ZhZP+OkMsBUVZTzlYszA/aLPWBvZgXm
pDIAZWeFXLr6A5oOt6QcjZn1J04qA9D0CcOoPWsUHzW38MSarWmHY2b9iJPKAJUdsPczK2ZWSE4q
A9QXLqhmaFUFK9/fw6YdB9IOx8z6CSeVAer0qgq+dFFm3nq/Et/MCqVoSUXSjyXtkLQup2y0pGcl
bUx+jspZ9x1JmyS9KemqnPJaSWuTdXdKUlJeJemBpHyZpCnFOpf+Kjtg/8iqRppbWlOOxsz6g2Je
qfwEmNeu7NvAcxExHXgu+Y6k84EFwIykzl2SypM6dwPfAKYnn+w+vw7siYhpwB3A94t2Jv3UhZNG
cN4Zw/jw48P8csOOtMMxs36gaEklIl4C2r8O92rgvmT5PuCanPLFEdEcEe8Cm4C5kqqB4RHxSmQe
/76/XZ3svh4CrshexVj3SDp6tbJ4xeaUozGz/qC3x1QmRET2HtZtwIRkuQbI7dhvSMpqkuX25cfV
iYgWYB8wpjhh91/XzK5hUEUZL2/axZYPm9IOx8z6uIq0DhwRIalXXj4laSGwEKC6upr6+voe7aep
qanHdUvZpyYO4tebD3Hn48tZMGNYwfbbX9urWNxe+XOb5ac32qu3k8p2SdURsTXp2sp25DcCk3O2
m5SUNSbL7ctz6zRIqgBGALs7OmhELAIWAdTV1UVtbW2Pgq+vr6endUvZvxy5i1//aBkvN7Zy+z+7
mPKywvQi9tf2Kha3V/7cZvnpjfbq7e6vpcDNyfLNwGM55QuSO7qmkhmQX550le2XdEkyXnJTuzrZ
fV0HPB9+7W6PXHr2GKaMOY2t+w7x0sadaYdjZn1YMW8p/jnwj8C5khokfR24HbhS0kbgs8l3ImI9
sATYADwN3BoR2XtcbwHuITN4/zbwVFJ+LzBG0ibgWyR3kln+JHFD9gl7P7NiZqegaN1fEXFjJ6uu
6GT724DbOihfCczsoPwQcP2pxGjHXHfxJH7wzFv88vXt7DzQzLhhVWmHZGZ9kJ+oNwDGDx/M5eeN
p6UtePjVhq4rmJl1wEnFjlqQ85JJD0+ZWU84qdhRv3/OOCYMr+LdXR+z/N32z62amXXNScWOqigv
4/pavxLfzHrOScWOc0NdJqk8sXYr+w4eSTkaM+trnFTsOGeOOY1PTxtDc0sbS1c3dl3BzCyHk4qd
YMGcMwFY7C4wM8uTk4qd4HMzJjDytErWf7CfdY370g7HzPoQJxU7QVVFOV+ZnXnlml+Jb2b5cFKx
Ds1Pnll5bNUHNB1uSTkaM+srnFSsQ+eeMYzZZ47kQHMLT67dlnY4ZtZHOKlYp449Ye8uMDPrHicV
69QXL5zI6YPKWfHeHjbt+CjtcMysD3BSsU6dXlXBly6aCMCSlb692My65qRiJ5UdsH+4voHDLW0p
R2Nmpc5JxU5q1uSRnHfGMHZ/fJjnXt+edjhmVuKcVOykJB29WvET9mbWFScV69K1s2sYVFHGSxt3
0rj3YNrhmFkJc1KxLo08bRDzZpxBBCzx1YqZnYSTinVL9pmVB1duobXNs0KaWcecVKxbLjl7DGeO
Po0P9h3i1xt3ph2OmZWoVJKKpPckrZW0WtLKpGy0pGclbUx+jsrZ/juSNkl6U9JVOeW1yX42SbpT
ktI4n4GgrOzYgL1nhTSzzqR5pXJZRMyKiLrk+7eB5yJiOvBc8h1J5wMLgBnAPOAuSeVJnbuBbwDT
k8+8Xox/wLmudhJlgmc3bGfXR81ph2NmJaiUur+uBu5Llu8DrskpXxwRzRHxLrAJmCupGhgeEa9E
RAD359SxIpgwfDCXnzeelrbgkVcb0g7HzEpQWkklgF9Kqpe0MCmbEBFbk+VtwIRkuQbI7W9pSMpq
kuX25VZEubNCZnK5mdkxFSkd9zMR0ShpPPCspDdyV0ZESCrYb6wkcS0EqK6upr6+vkf7aWpq6nHd
/mJ4WzBqcBnv7PyYnz3zCp8cO6jTbd1e+XF75c9tlp/eaK9UkkpENCY/d0h6FJgLbJdUHRFbk66t
HcnmjcDknOqTkrLGZLl9eUfHWwQsAqirq4va2toexV1fX09P6/Ynf/ThG/yvF95m1b7T+GdXXdTp
dm6v/Li98uc2y09vtFevd39JOl3SsOwy8DlgHbAUuDnZ7GbgsWR5KbBAUpWkqWQG5JcnXWX7JV2S
3PV1U04dK6Ib6jI5/om1H7Dv4JGUozGzUpLGmMoE4GVJrwHLgSci4mngduBKSRuBzybfiYj1wBJg
A/A0cGtEtCb7ugW4h8zg/dvAU715IgPVWWNO53c+MYZDR9pY+toHaYdjZiWk17u/IuId4IQ+k4jY
DVzRSZ3bgNs6KF8JzCx0jNa1+XMm89u3d/PAis189ZKz0g7HzEpEKd1SbH3IVTPOYMSQStY17mdd
4760wzGzEuGkYj0yuLKca2dn7uD2E/ZmluWkYj22YG5mwP7vVzdy8HBrF1ub2UDgpGI9dt4Zw5k1
eSQHDrXw1LqtXVcws37PScVOyQLPCmlmOZxU7JR88aKJnDaonOXvfsg7Oz9KOxwzS5mTip2SoVUV
fOnCiYAH7M3MScUKYH4yYP/wqw0cbmlLORozS5OTip2y2ZNHcs6Eoez66DDPv7E97XDMLEVOKnbK
JDE/55X4ZjZwOalYQVw7u4ZB5WW8+NZOPth7MO1wzCwlTipWEKNPH8TnZkwgAh5c6VkhzQYqJxUr
mBvnZrrAlqzcQmubZ4U0G4icVKxgLj17DJNHD6Fx70F+s2lX2uGYWQqcVKxgysrE/GQCLz+zYjYw
OalYQV1XO5kywTMbtrGv2c+smA00TipWUGeMGMxl547nSGvw4nu+C8xsoHFSsYKbn7xk8pfvNhHh
AXuzgaTXpxO2/u+y88YzblgVjQeaueSvnmNIZTmDK8upqixncEUZgyvLGVyZ/Kw4tlyVLa8oP36b
pKzquLItveMWAAAJHUlEQVTcfZVTXqa0T9vMcFKxIqgsL+NffGYqf/XUG2zf39xLx1QHief4BFXV
LokNrizrJOF1lvSOlVWWC8mJzKy9Pp9UJM0D/gdQDtwTEbenHJIBf/L7n+C8QR8y/ZMzOXSklUNH
2jjU0sqhI600H2nLlLVkyg8ePrbcfKT1hO0PHd2+8/VHWoMjrS0caG7plfMrEydcMR1/pXV8gqpq
f/XVLoFVVZbz/o5mjryzG8HRhCWRfAcQ2TyW3UZHtzm2jnZlx+rohP0df4zj9wc5dXVs/Qn7P7ar
dsdQzrGSfer44x07ly7OoaPtndRLUp9OKpLKgf8FXAk0ACskLY2IDelGZgBDB5UxceSQoh8nImhu
acskq/aJKElG2eWOt+k84R3KSWLNOWUtbUHT4VaaCj2N8ouvFHZ/A8GDTxyXbOHEBJhZd/xG7RPk
8dse20/ud9TBupPUUW7FDrc9Fltn+6H9tqcQ7ydHtlFbS1H16aQCzAU2RcQ7AJIWA1cDTioDiKSj
f/WPoLJXjtnS2nZcssomm+aWdsmqXYJqbpfkcq/Cdu/Zy+mnDyPI3NwQAUEmaUbO9+zKY2VB9n6I
3DrZ73Bsm9z9cXRd+2PkHP/ofuPosXOPGTnHoINjnFC/fXwd7I+j23UQ83HHOyZyzqXTjeiobGCZ
UDW46Mfo60mlBsh9yq4B+FRKsdgAUlFextDyMoZWFe5/ofr6emqL/WdkPxIR1NfXc/HFmTaLnPL2
CSg3UR6/jxPX5e7n+O/HvnSnTvtjc8K2x9Z3up9Tjbfdtu++9TrF1teTSrdIWggsBKiurqa+vr5H
+2lqaupx3YHI7ZUft1f+Dh48yKpVr6YdRp8xhOai/xvr60mlEZic831SUnaciFgELAKoq6uLnv41
6L8k8+P2yo/bK39us/z0Rnv19YcfVwDTJU2VNAhYACxNOSYzswGrT1+pRESLpH8F/ILMLcU/joj1
KYdlZjZg9emkAhARTwJPph2HmZn1/e4vMzMrIU4qZmZWME4qZmZWMBporyaXtBN4v4fVxwKeJ7f7
3F75cXvlz22Wn1Npr7MiYlxXGw24pHIqJK2MiLq04+gr3F75cXvlz22Wn95oL3d/mZlZwTipmJlZ
wTip5GdR2gH0MW6v/Li98uc2y0/R28tjKmZmVjC+UjEzs4JxUjEzs4JxUjEzs4JxUsmDpDFpx2Bm
VsqcVDoh6XZJY5PlOknvAMskvS/p91MOz8ysU5Lm5SyPkHSvpDWS/q+kCcU8tpNK574QEdnXGfx/
wPyImAZcCfwgvbBKl6Shkv5fSesl7ZO0U9Irkr6WdmylSNJwSX8l6aeS/qjdurvSiqtUJb8cb5f0
hqQPJe2W9HpSNjLt+ErMf81Z/gGwFfgSmYkN/7aYB3ZS6VyFpOx8M0MiYgVARLwFVKUXVkn7GfAO
cBXwPeBO4KvAZZL+68kqDlB/Bwh4GFgg6WFJ2X9bl6QXVslaAuwB/iAiRkfEGOCypGxJqpGVtrqI
+IuIeD8i7gCmFPNgfk6lE5K+SSaz3w78HjAKeAS4HDg7Ir6aYnglSdJrEXFRzvcVETFHUhmwISLO
SzG8kiNpdUTMyvn+58DngS8Dz0bExakFV4IkvRkR5+a7biCS1AD8DZk/Wv4Vmd9ZkaxbExEXFuvY
fX7mx2KJiB9KWgv8S+AcMm01Hfh74L+kGVsJ+1jSZyLiZUlfBj4EiIg2SUo5tlJUJaksItoAIuI2
SY3AS8DQdEMrSe9L+vfAfRGxHSAZH/gasCXNwErQj4BhyfLfkXk78U5JZwCri3lgX6mchKTzgBpg
WUR8lFM+LyKeTi+y0iTpQuAeMsl3PfDHEfGWpHHAjRFxZ6oBlhhJ/w14JiJ+2a58HvDDiJieTmSl
SdIo4NvA1cD4pHg7sBS4PSL2pBVbKUp+f11D5ndYAI3A0oh4vajHdVLpmKR/DdwKvA7MAv40Ih5L
1r3qron8SPrnEfF3acfRV7i98uP2Ol5yRXcjsJhMMgGYBCwAFkfE7UU7tpNKx5Kur0sj4iNJU4CH
gJ9GxP+QtCoiZqcaYB8jaXNEnJl2HH2F2ys/bq/jSXoLmBERR9qVDwLWF/Mq2GMqnSvLdnlFxHuS
/gB4SNJZZAa/rB1JazpbBRT13vi+yO2VH7dXXtqAiZw4y211sq5onFQ6t13SrIhYDZBcsXwR+DFw
QbqhlawJZG4nbt+3LeC3vR9OyXN75cft1X1/BjwnaSPHbmI4E5hG5m6wonFS6dxNQEtuQUS0ADdJ
KurDQ33Y48DQbCLOJelXvR9OyXN75cft1U0R8bSkc4C5ZAbqITO2siIiWot5bI+pmJlZwfiJejMz
KxgnFTMzKxgnFbNTIOnPkxdorpG0WtKninisX0mqK9b+zQrBA/VmPSTpUuCLwMUR0ZxMlTAo5bDM
UuUrFbOeqwZ2RUQzQETsiogPJP1nSSskrZO0KPves+RK4w5JK5NXts+R9IikjZL+S7LNlOTV7j9L
tnlI0mntDyzpc5L+UdKrkh6UNDQpv13ShuTK6a97sS3MACcVs1PxDDBZ0luS7sqZvO1/RsSciJgJ
DCFzNZN1OCLqgP8NPEbmVUAzga/p2Myi5wJ3RcQngf3ALbkHTa6I/gL4bPK6oJXAt5L615J5kvpC
/OJTS4GTilkPJW9cqAUWAjuBB5IJyS6TtCx51c/lwIycakuTn2vJvC5ja3Kl8w4wOVm3JSJ+kyz/
H+Az7Q59CXA+8BtJq4GbgbOAfcAh4F5JXwGaCnayZt3kMRWzU5A8SPYr4FdJEvkT4EIyEyNtkfRd
YHBOlebkZ1vOcvZ79v/H9g+Ptf8uMvOt3Ng+HklzgSuA68g8OX15nqdkdkp8pWLWQ5LOlZT7Yr5Z
wJvJ8q5knOO6Huz6zOQmAIA/Al5ut/4V4NOSpiVxnC7pnOR4IyLiSeDfABdh1st8pWLWc0OBHybz
o7cAm8h0he0F1gHbyMwJnq83gVsl/RjYANyduzIidibdbD/PmX74L4ADwGOSBpO5mvlWD45tdkr8
mhazEpJMs/B4Mshv1ue4+8vMzArGVypmZlYwvlIxM7OCcVIxM7OCcVIxM7OCcVIxM7OCcVIxM7OC
cVIxM7OC+f8BGO8OcGQ75V0AAAAASUVORK5CYII=
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[49]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistthursdays</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">thursdays</span><span class="p">)</span>
<span class="n">fdistthursdays</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">5</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[50]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistfridays</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">fridays</span><span class="p">)</span>
<span class="n">fdistfridays</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">5</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
SUVORK5CYII=
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[51]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistsaturdays</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">saturdays</span><span class="p">)</span>
<span class="n">fdistsaturdays</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">5</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
SUVORK5CYII=
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[52]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistmentions</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">mentions</span><span class="p">)</span>
<span class="n">fdistmentions</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">20</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
RK5CYII=
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[53]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistweblinks</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">weblinks</span><span class="p">)</span>
<span class="n">fdistweblinks</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">20</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
uIrFiQAAAABJRU5ErkJggg==
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[54]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistingwords</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">ingwords</span><span class="p">)</span>
<span class="n">fdistingwords</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">20</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
ej8Aus+nqBIAAAAASUVORK5CYII=
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[55]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdisthashtags</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">hashtags</span><span class="p">)</span>
<span class="n">fdisthashtags</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">25</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing code_cell rendered">
<div class="input">
<div class="prompt input_prompt">In&nbsp;[56]:</div>
<div class="inner_cell">
    <div class="input_area">
<div class=" highlight hl-ipython3"><pre><span></span><span class="n">fdistbasketnations</span> <span class="o">=</span> <span class="n">nltk</span><span class="o">.</span><span class="n">FreqDist</span><span class="p">(</span><span class="n">basketnations</span><span class="p">)</span>
<span class="n">fdistbasketnations</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="mi">25</span><span class="p">,</span> <span class="n">cumulative</span> <span class="o">=</span> <span class="kc">False</span><span class="p">)</span>
</pre></div>

</div>
</div>
</div>

<div class="output_wrapper">
<div class="output">


<div class="output_area">
<div class="prompt"></div>



<div class="output_png output_subarea ">
<img src="data:image/png;base64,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
SUVORK5CYII=
"
>
</div>

</div>

</div>
</div>

</div>
<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<h2 id="Conclusion">Conclusion<a class="anchor-link" href="#Conclusion">&#182;</a></h2>
</div>
</div>
</div>
<div class="cell border-box-sizing text_cell rendered">
<div class="prompt input_prompt">
</div>
<div class="inner_cell">
<div class="text_cell_render border-box-sizing rendered_html">
<p>This response to a challenge in ananlyzing unstructured texts for dominant concepts and themes brought an old corpus of tweets, stored in a personal spreadsheet, to light by the sheer virtue of serendipity. The archiver, a newspaper journalist and author of this write-up, decided to explore the collection of about a hundred thousand tweets to find which users and tokens topped the total tally, or how they were related within their token groups and with others.</p>
<p>Python routines and sub-routines made it easy to import the corpus of tweets, clean and process it, analyze the concepts and themes, and visualize the findings while sharing the analytic routines and codes every step of the way.</p>
<p>Simple examples and visualization, mainly line graphs, have been used to aid in the exploration of concepts and themes within their groups. Importing a corpus of tweets about SAARC, an important regional grouping of South Asian nations, where one fifth of the world's population lives, the programmatic analysis built on the justification that the conversation on the popular social media platform may yield interesting insights. It examined the tweets token by token, creating lists and bags of words, from which top concepts were extracted and converted into numbers, making them amenable for clean visual rendering.</p>
<p>Some of the analysis may have confirmed some of our hunches, such as Nepal, the host country, receiving the most mentions among countries, while others may have thrown surprises, such as user action of sending retweets contained mentions of other users several times more often than their action of sending tweets.</p>
<p>In the least, this work has shown that it is worthwhile and practical to monitor the social media conversation as a surrogate space that engages the population in talks, where users can say everything about everything, so the researcher might find something of wider social interest.</p>
<h4 id="Limitations">Limitations<a class="anchor-link" href="#Limitations">&#182;</a></h4><p>Some text cleaning and processing routines were not followed during this analysis because it mainly sought to highlight the core process of analysis of a large volume of unstructured text, not about handling the disparate, locale-based, spelling-error-filled texts that tweets often are. The focus was on importing the csv file, reading it row by row, then ripping the columns apart into lists of variables of interest, one of which would be the body of tweets per se, and sifting the tokens for analysis within their groups and with other groups.</p>
<h5 id="The-following-important-clean-up-and-processing-routines-are-missing-from-this-analysis">The following important clean-up and processing routines are missing from this analysis<a class="anchor-link" href="#The-following-important-clean-up-and-processing-routines-are-missing-from-this-analysis">&#182;</a></h5><p>Tweets in languages other than English have not been taken into account. So the total number of tweets is less than what the analysis shows.</p>
<p>The cleanup process is built around simple routines, without using the powerful regular expressions, lists of stopwords, stemmers, or dictionaries.</p>
<p>Because the letter cases have been left unchanged, many word tokens may have been redundant.</p>

</div>
</div>
</div>
    </div>
  </div>
</body>

 


</html>
`