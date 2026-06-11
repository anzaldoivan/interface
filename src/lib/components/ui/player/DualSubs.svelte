<script lang='ts'>
  import { onDestroy } from 'svelte'

  import type Subtitles from './subtitles'

  export let subtitles: Subtitles
  export let video: Pick<HTMLVideoElement, 'currentTime' | 'requestVideoFrameCallback' | 'cancelVideoFrameCallback'> | undefined
  export let subtitleDelay = 0

  const dual = subtitles.dual
  const current = subtitles.current

  let topLines: string[] = []
  let bottomLines: string[] = []

  function recompute () {
    const time = (video?.currentTime ?? 0) + subtitleDelay
    topLines = $dual !== -1 ? subtitles.dialogueAt($dual, time) : []
    bottomLines = $current !== -1 && String($current) !== String($dual) ? subtitles.dialogueAt($current, time) : []
  }

  let handle = 0
  function frameLoop () {
    recompute()
    handle = video?.requestVideoFrameCallback?.(frameLoop) ?? 0
  }

  let started = false
  $: if (video && !started) {
    started = true
    frameLoop()
  }

  // track switches and delay tweaks should reflect immediately, even while paused
  function recomputeOn (..._deps: unknown[]) {
    recompute()
  }
  $: recomputeOn($dual, $current, subtitleDelay)

  onDestroy(() => {
    if (handle) video?.cancelVideoFrameCallback?.(handle)
  })
</script>

{#if topLines.length || bottomLines.length}
  <div class='absolute inset-0 pointer-events-none' style='container-type: inline-size'>
    <div class='absolute bottom-[5%] inset-x-0 flex flex-col items-center gap-[0.6cqw] px-[6cqw] text-center'>
      {#each topLines as line (line)}
        <span class='dual-line dual-line-jp pointer-events-auto select-text whitespace-pre-line'>{line}</span>
      {/each}
      {#each bottomLines as line (line)}
        <span class='dual-line dual-line-translation pointer-events-auto select-text whitespace-pre-line'>{line}</span>
      {/each}
    </div>
  </div>
{/if}

<style>
  @font-face {
    font-family: 'Noto Sans JP Bold';
    src: url('/NotoSansJP.woff2') format('woff2');
    font-weight: 700;
    font-display: swap;
  }

  .dual-line {
    color: #fff;
    background: rgba(0, 0, 0, 0.45);
    border-radius: 0.4cqw;
    padding: 0.1cqw 0.8cqw;
    line-height: 1.4;
    width: fit-content;
    text-shadow: 0 0 0.3cqw rgba(0, 0, 0, 0.9);
  }

  .dual-line-jp {
    font-family: 'Noto Sans JP Bold', 'Roboto Medium', sans-serif;
    font-weight: 700;
    font-size: 3.2cqw;
  }

  .dual-line-translation {
    font-family: 'Roboto Medium', 'Noto Sans', sans-serif;
    font-weight: 500;
    font-size: 2.4cqw;
    opacity: 0.95;
  }
</style>
