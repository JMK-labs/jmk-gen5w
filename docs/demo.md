# 시연

JMK 런처 메뉴 3.9.3 화면을 눌러 볼 수 있는 시연입니다. 실제 차와 다를 수 있습니다.

[전체 화면](demo/map30.html){ .md-button .map30-full target="_blank" rel="noopener" }

<div class="map30-box"><iframe id="map30" title="JMK 런처 메뉴 3.9.3 시연" allow="autoplay"></iframe></div>

<script>
(function () {
  var a = document.querySelector("a.map30-full"), f = document.getElementById("map30");
  if (!a || !f) return;
  f.src = a.getAttribute("href") + "?embed=1";
  var last = null;
  function size() {
    if (!last) { f.style.height = ""; return; }
    f.style.height = Math.ceil(last.top + last.ratio * last.w + last.pad) + "px";
  }
  window.addEventListener("message", function (e) {
    var d = e.data;
    if (e.source !== f.contentWindow || !d) return;
    if (d.type === "map30-size") { last = d; size(); }
    else if (d.type === "map30-close" && fsEl()) leaveFs();
  });
  // 전체 화면: the browser's own fullscreen (like F11) on the frame, landscape where the phone allows it; a new tab where there is no fullscreen (iPhone)
  var box = f.parentNode, reqFs = box.requestFullscreen || box.webkitRequestFullscreen;
  function fsEl() { return document.fullscreenElement || document.webkitFullscreenElement; }
  function leaveFs() { var x = document.exitFullscreen || document.webkitExitFullscreen; if (x) x.call(document); }
  function onFs() {
    if (!fsEl()) { try { screen.orientation.unlock(); } catch (x) {} }
  }
  document.addEventListener("fullscreenchange", onFs);
  document.addEventListener("webkitfullscreenchange", onFs);
  a.addEventListener("click", function (e) {
    if (!reqFs) return;
    e.preventDefault();
    var lock = function () { try { var o = screen.orientation; if (o && o.lock) o.lock("landscape").catch(function () {}); } catch (x) {} };
    var p;
    try { p = reqFs.call(box); } catch (x) { window.open(a.href, "_blank", "noopener"); return; }
    if (p && p.then) p.then(lock, function () { window.open(a.href, "_blank", "noopener"); }); else lock();
  });
})();
</script>
