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