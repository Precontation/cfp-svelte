<script lang="ts">
	import notClicked from '$lib/assets/buttons/not_clicked.png';
    import clicked from '$lib/assets/buttons/clicked.png';

    let points = $state(0);
    let isMouseDown = $state(false);


    function randomBGColor() {
        const rand = "#" + Math.floor(Math.random() * 16777215).toString(16);
        document.body.style.background = rand;
    }

    function handleClick() {
        if (!isMouseDown) return;

        points++;
        isMouseDown = false;
        randomBGColor()
    }
</script>

<svelte:document onmouseup={handleClick} />

<div class="w-dvw h-dvh flex place-items-center place-content-center select-none">
    <button class="w-75 h-75 relative" onmousedown={() => isMouseDown = true}>
        <img src={isMouseDown ? clicked : notClicked} alt="Button" class="w-full h-full button pointer-events-none select-none">
        <div class="absolute right-0 left-0 top-0 bottom-0 place-items-center place-content-center pointer-events-none select-none">
            <p class="text-white font-bold text-7xl pointer-events-none select-none">{points}</p>
        </div>
    </button>
</div>

<style>
    /*
    Source - https://stackoverflow.com/a/14068216
    Posted by Vargr, modified by community. See post 'Timeline' for change history
    Retrieved 2026-03-05, License - CC BY-SA 4.0
    */

    .button { 
        image-rendering: optimizeSpeed;             /* STOP SMOOTHING, GIVE ME SPEED  */
        image-rendering: -moz-crisp-edges;          /* Firefox                        */
        image-rendering: -o-crisp-edges;            /* Opera                          */
        image-rendering: -webkit-optimize-contrast; /* Chrome (and eventually Safari) */
        image-rendering: pixelated;                 /* Universal support since 2021   */
        image-rendering: optimize-contrast;         /* CSS3 Proposed                  */
        -ms-interpolation-mode: nearest-neighbor;   /* IE8+                           */
    }

</style>