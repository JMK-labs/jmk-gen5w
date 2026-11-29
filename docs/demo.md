# 시연

JMK 런처 메뉴 3.0 화면을 눌러 볼 수 있는 시연입니다. 실제 차와 다를 수 있습니다.

[전체 화면](demo/map30.html){ .md-button .map30-full target="_blank" rel="noopener" }

<div class="map30-box"><iframe id="map30" title="JMK 런처 메뉴 3.0 시연" allow="autoplay"></iframe></div>

<script>
(function () {
  var a = document.querySelector("a.map30-full"), f = document.getElementById("map30");
  if (!a || !f) return;
  f.src = a.getAttribute("href") + "?embed=1";
  var mq = window.matchMedia("(orientation: portrait) and (max-width: 699px)"), last = null;
  function size() {
    if (mq.matches || !last) { f.style.height = ""; return; }
    f.style.height = Math.ceil(last.top + last.ratio * last.w + last.pad) + "px";
  }
  window.addEventListener("message", function (e) {
    var d = e.data;
    if (e.source !== f.contentWindow || !d || d.type !== "map30-size") return;
    last = d; size();
  });
  if (mq.addEventListener) mq.addEventListener("change", size); else if (mq.addListener) mq.addListener(size);
})();
</script>
