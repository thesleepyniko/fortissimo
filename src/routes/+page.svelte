<script lang="ts">
  import { downloadDir, join } from '@tauri-apps/api/path';
  import { convertFileSrc } from '@tauri-apps/api/core';
  import { platform } from '@tauri-apps/plugin-os';
  import { getCurrentWindow } from '@tauri-apps/api/window'

  let liquidGlass = $state(false);
  let tracking = $state(false);

  let filePath = $state('');

  $effect(() => {
    async function loadPath() {
      const dir = await downloadDir();
      filePath = await join(dir, 'Pasted 2026-12-14 at 15.14.03.png');
    }
    loadPath();
  });

  // Reactively converts the path once filePath is populated
  const assetUrl = $derived(filePath ? convertFileSrc(filePath) : '');
  const image = document.getElementById('media-art') as HTMLImageElement;

  const currentPlatform = platform();

  if (currentPlatform == "macos" || currentPlatform == "ios") {
    liquidGlass = true;
  } 


 
  // tracking = true;
</script>
<!-- TODO: look into apple HIG and like redesign some stuff -->

<div class="main">
  <div class="misc">
    <h1>Fortissimo is 
      {#if tracking}
        <span class="tracking">tracking</span>
      {:else}
        <span class="not-tracking">not tracking</span>
      {/if}
    </h1>
    {#if liquidGlass}
      <div class="card misc liquid-glass">
        <h3>Currently tracking:</h3>

      </div>
    {:else}
      <div class="card misc liquid-glass">
        <p>Currently tracking:</p>
        <!-- please forgive me for the following div hell: -->
        <div>
          <img id="media-art" src={assetUrl}>
          <div>
            <h4>Overture in Five Flat</h4>
            <p>Creator: University of North Texas Symphonic Band & Lowell Graham</p>
            <p>Album: A Few Notes Between Friends: The Music of Julie Giroux</p>
            <!-- album is optional, just creator is required -->
          </div>
        </div>
      </div>
    {/if}
    <!-- <div class="card misc">
      <p>Currently tracking:</p>


    </div> -->
  </div>
  <div class="history">
    <h1>awruf wruf! wraf!</h1>
  </div>
</div>


<style>

.main {
  display: flex;
  flex-direction: row;
}

.misc {
  width: 50vw;
}

.history {
  width: 50vw;
} 

.tracking {
  background: linear-gradient(to right, rgb(0, 146, 0) 10%, rgb(0, 186, 0) 100%);
  background-clip: text;
  color: transparent;
}

.not-tracking {
  background: linear-gradient(to right, darkred 10%, red 100%);
  background-clip: text;
  color: transparent;
} 

.liquid-glass {
  background-color: rgb(223, 223, 223);
  width: 80%;
  border-radius: 10pt;
  padding: 1pt 12pt 1pt 12pt;

  border: rgb(217, 217, 217) 1px solid;
  background-image: radial-gradient(
    red, transparent
  );
} 

:root {
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif
}
</style>
