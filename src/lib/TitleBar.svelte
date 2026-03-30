<script lang="ts">
  import { getCurrentWindow } from "@tauri-apps/api/window";

  export let title: string = "Swidomark";

  const appWindow = getCurrentWindow();

  function minimize() {
    appWindow.minimize();
    console.log("Minimize clicked");
  }

  function maximize() {
    appWindow.toggleMaximize();
  }

  function closeWin() {
    appWindow.close();
  }
</script>

<div data-tauri-drag-region class="titlebar">
  <div class="title">{title}</div>
  <div class="buttons">
    <button
      class="titlebar-button"
      id="titlebar-minimize"
      aria-label="Minimize window"
      on:click={minimize}
    >
      <svg width="10" height="10" viewBox="0 0 10 10">
        <rect x="1" y="5" width="8" height="1.2" fill="currentColor" />
      </svg>
    </button>

    <button
      class="titlebar-button"
      id="titlebar-maximize"
      aria-label="Maximize window"
      on:click={maximize}
    >
      <svg width="10" height="10" viewBox="0 0 10 10">
        <rect
          x="1"
          y="1"
          width="8"
          height="8"
          fill="none"
          stroke="currentColor"
          stroke-width="1.2"
        />
      </svg>
    </button>

    <button
      class="titlebar-button"
      id="titlebar-close"
      aria-label="Close window"
      on:click={closeWin}
    >
      <svg width="10" height="10" viewBox="0 0 10 10">
        <line
          x1="1"
          y1="1"
          x2="9"
          y2="9"
          stroke="currentColor"
          stroke-width="1.2"
        />
        <line
          x1="9"
          y1="1"
          x2="1"
          y2="9"
          stroke="currentColor"
          stroke-width="1.2"
        />
      </svg>
    </button>
  </div>
</div>

<style>
  .titlebar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    -webkit-app-region: drag;
    background: #333;
    height: 32px;
    padding: 0 10px;
  }

  .title {
    color: white;
    font-size: 14px;
    font-weight: 500;
    user-select: none;
  }

  .buttons {
    display: flex;
  }

  .titlebar-button {
    -webkit-app-region: no-drag;
    background-color: transparent;
    color: white;
    border: none;
    cursor: pointer;
    padding: 8px;
    border-radius: 4px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .titlebar-button:hover {
    background: rgba(255, 255, 255, 0.1);
  }

  #titlebar-close:hover {
    background: rgba(255, 0, 0, 0.3);
  }
</style>
