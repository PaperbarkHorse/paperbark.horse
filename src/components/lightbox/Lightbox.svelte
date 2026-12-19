<script lang="ts" module>
    export type LightboxItemBase = {
        id: Symbol;
        element: HTMLElement;
        group: string | Symbol;
        order: number;
        thumbnail: string;
        clickHandler?: (this: HTMLElement, ev: PointerEvent) => any;
    };

    export type LightboxItemImage = LightboxItemBase & {
        type: "image";
        src: string;
    };

    export type LightboxItem = LightboxItemImage;
</script>

<script lang="ts">
    import { onDestroy, onMount, tick, type Snippet } from "svelte";

    let { closeIcon, prevIcon, nextIcon }: any = $props();

    let items: LightboxItem[] = $state([]);

    let showing: boolean = $state(false);
    let showingItems: LightboxItem[] = $state([]);
    let showingIndex: number = $state(0);

    let thumbnailsDiv: HTMLDivElement | undefined = $state();

    function updateItems(): void {
        let elements = document.querySelectorAll("[data-lightbox]");

        clearItems();

        let nextOrder = 0;
        for (let element of elements) {
            if (!(element instanceof HTMLElement)) continue;

            let group: string | Symbol = element.getAttribute("data-lightbox")!;
            let order = element.hasAttribute("data-lightbox-order")
                ? parseInt(element.getAttribute("data-lightbox-order")!)
                : nextOrder++;

            if (group === "") group = Symbol();

            let img = element instanceof HTMLImageElement ? element : element.querySelector("img");

            if (img) {
                items.push({
                    id: Symbol(),
                    type: "image",
                    element,
                    order,
                    group,
                    src: element.getAttribute("data-lightbox-src") ?? img.src,
                    thumbnail: element.getAttribute("data-lightbox-thumbnail") ?? img.src,
                });
            }
        }

        items.sort((a, b) => a.order - b.order);

        for (let item of items) {
            let clickHandler: (this: HTMLElement, ev: PointerEvent) => any = () => {
                showItem(item.id);
            };
            item.element.setAttribute("data-lightbox-interactive", "true");
            item.element.addEventListener("click", clickHandler);
            item.clickHandler = clickHandler;
        }
    }

    function clearItems(): void {
        for (let item of items) {
            if (item.element && item.clickHandler) {
                item.element.removeAttribute("data-lightbox-interactive");
                item.element.removeEventListener("click", item.clickHandler);
            }
        }

        items = [];
    }

    function showItem(id: Symbol): void {
        let item = items.find((item) => item.id === id);

        if (!item) {
            console.error(`Attempt to open lightbox item which has not been detected`);
            return;
        }

        showing = true;
        showingItems = items.filter((i) => i.group === item.group);
        showingIndex = showingItems.findIndex((i) => i.id === item.id);
    }

    function seekTo(index: number): void {
        if (!showing) return;

        showingIndex = index;

        tick().then(() => {
            let selectedThumbnail = thumbnailsDiv?.querySelector(".selected");

            if (selectedThumbnail) {
                selectedThumbnail.scrollIntoView({ inline: "center" });
            }
        });
    }

    function seekPrevious(): void {
        if (!showing) return;

        showingIndex--;

        if (showingIndex < 0) {
            showingIndex = showingItems.length - 1;
        }

        seekTo(showingIndex);
    }

    function seekNext(): void {
        if (!showing) return;

        showingIndex++;

        if (showingIndex >= showingItems.length) {
            showingIndex = 0;
        }

        seekTo(showingIndex);
    }

    function close() {
        showing = false;
        showingItems = [];
        showingIndex = 0;
    }

    function onViewportClick(this: any, event: MouseEvent) {
        if (event.target === this) {
            close();
        }
    }

    function onKeyDown(event: KeyboardEvent) {
        console.log(event.key);

        if (showing) {
            if (event.key === "Escape") {
                close();
            }
            if (event.key === "ArrowLeft") {
                seekPrevious();
            }
            if (event.key === "ArrowRight") {
                seekNext();
            }
        }
    }

    onMount(() => {
        updateItems();
    });

    onDestroy(() => {
        clearItems();
    });
</script>

<svelte:window onkeydown={onKeyDown} />

{#if showing}
    {@const showingItem = showingItems[showingIndex]}
    <div class="lightbox disable-page-scrolling">
        <!-- svelte-ignore a11y_no_static_element_interactions -->
        <!-- svelte-ignore a11y_click_events_have_key_events -->
        <div class="viewport" onclick={onViewportClick}>
            <img src={showingItem.src} alt="" draggable="false" class="viewport-object" />
        </div>
        <div class="buttons">
            <button class="button" onclick={() => close()}>
                {@render closeIcon()}
            </button>
        </div>
        {#if showingItems.length > 1}
            <div class="toolbar">
                <button class="button" onclick={() => seekPrevious()}>
                    {@render prevIcon()}
                </button>
                <div class="thumbnails" bind:this={thumbnailsDiv}>
                    {#each showingItems as item, index}
                        <button
                            class={["thumbnail", { selected: showingIndex === index }]}
                            onclick={() => seekTo(index)}
                        >
                            <img src={item.thumbnail} alt="" draggable="false" />
                        </button>
                    {/each}
                </div>
                <button class="button" onclick={() => seekNext()}>
                    {@render nextIcon()}
                </button>
            </div>
        {/if}
    </div>
{/if}

<style lang="scss">
    :global([data-lightbox-interactive]) {
        cursor: pointer;
    }

    :global(.lightbox svg) {
        width: 2rem;
        height: 2rem;
    }

    .lightbox {
        position: fixed;
        inset: 0;

        display: flex;
        flex-direction: column;

        background-color: rgba(0, 0, 0, 0.8);
        backdrop-filter: blur(5px);

        color: var(--text-white);

        z-index: 1000;
        overflow: hidden;

        img {
            user-select: none;
        }

        .button {
            display: flex;
            flex-direction: row;
            align-items: center;

            padding: 0.5rem;

            border-radius: 0.2rem;

            &:hover,
            &:focus-visible {
                background-color: rgba(255, 255, 255, 0.15);
            }

            &:active {
                background-color: rgba(255, 255, 255, 0.3);
            }
        }
    }

    .viewport {
        display: flex;
        justify-content: center;
        align-items: center;
        flex-grow: 1;

        padding: 1rem;

        overflow: hidden;

        .viewport-object {
            width: 100%;
            height: 100%;
            object-fit: contain;
        }
    }

    .buttons {
        position: absolute;
        top: 0;
        right: 0;

        padding: 0.5rem;
    }

    .toolbar {
        bottom: 0;
        left: 0;
        right: 0;

        display: flex;
        flex-direction: row;
        justify-content: center;

        padding: 0.5rem;
    }

    .thumbnails {
        display: flex;
        flex-direction: row;

        overflow-x: auto;
        scrollbar-width: thin;

        .thumbnail {
            min-width: 4rem;
            width: 4rem;
            aspect-ratio: 1;

            padding: 0.2rem;

            border-radius: 0.2rem;

            img {
                width: 100%;
                height: 100%;
                object-fit: contain;
            }

            &:hover:not(.selected),
            &:focus-visible:not(.selected) {
                background-color: rgba(255, 255, 255, 0.15);
            }

            &.selected,
            &:active:not(.selected) {
                background-color: rgba(255, 255, 255, 0.3);
            }
        }
    }
</style>
