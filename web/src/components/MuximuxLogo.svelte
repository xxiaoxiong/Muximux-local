<script lang="ts">
  let { height, width, class: className = '' }: { height?: string; width?: string; class?: string } = $props();

  const aspectRatio = 260 / 120;
  const resolvedWidth = $derived(width || (height ? String(Math.round(Number(height) * aspectRatio)) : undefined));
  const resolvedHeight = $derived(height || (width ? String(Math.round(Number(width) / aspectRatio)) : '28'));
</script>

<svg
  class={className}
  width={resolvedWidth}
  height={resolvedHeight}
  viewBox="0 0 260 120"
  version="1.1"
  xmlns="http://www.w3.org/2000/svg"
  role="img"
  aria-label="商网应用门户网站"
>
  <text
    x="130"
    y="49"
    fill="currentColor"
    text-anchor="middle"
    font-family="Inter, 'Microsoft YaHei', 'PingFang SC', 'Noto Sans CJK SC', sans-serif"
    font-size="33"
    font-weight="800"
  >商网应用</text>
  <text
    x="130"
    y="91"
    fill="currentColor"
    text-anchor="middle"
    font-family="Inter, 'Microsoft YaHei', 'PingFang SC', 'Noto Sans CJK SC', sans-serif"
    font-size="33"
    font-weight="800"
  >门户网站</text>
</svg>
