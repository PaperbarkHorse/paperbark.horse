<script lang="ts">
    import { onMount, type ComponentProps } from "svelte";
    import { fade, fly } from "svelte/transition";
    import ActivityPony from "./ActivityPony.svelte";

    let activities: any = $state(null);
    let updateTime: number = $state(0);

    let activity = $derived.by(() => {
        if (activities === null || activities === undefined) return null;
        return activities[0] ?? null;
    });

    let awaitingFirstActivity = $state(true);

    let musicProgress = $derived.by(() => {
        if (!activity) return null;
        if (activity.type !== "music") return null;
        if (!activity.player?.playback) return null;
        if (updateTime <= 0) return null; // Trigger Svelte to re-run every update

        let duration: number = activity.player.playback.end - activity.player.playback.start;
        let current: number = Math.min(Math.max(Date.now() - activity.player.playback.start, 0), duration);

        return {
            current,
            duration,
            progress: current / duration,
        };
    });

    const idleLines = {
        awake: [
            "Chilling",
            "Being a goober",
            "Enjoying life",
            "Living their best life",
            "Away from keyboard",
            "Doing something fun",
            "Enjoying peace and quiet",
        ],
        asleep: [
            "Sleeping peacefully",
            "Having a snooze",
            "Getting some rest",
            "Snuggled in bed",
            "Having nice dreams",
            "Catching Zzz's",
        ],
        morning: ["Waking up", "Crawling out of bed", "Fighting bed gravity"],
        evening: ["Feeling a little sleepy", "All tuckered out", "Ready for bed", "Feeling pretty tired"],
    };

    let wakeSate: "awake" | "asleep" | "morning" | "evening" = $derived.by(() => {
        let hour = new Date().getUTCHours();

        if (hour >= 0 && hour < 2) {
            return "evening";
        }
        if (hour >= 2 && hour < 11) {
            return "asleep";
        }
        if (hour >= 11 && hour < 13) {
            return "morning";
        }

        return "awake";
    });

    let activityName = $derived.by(() => {
        if (!activity) {
            return fallbackName;
        }

        if (activity.metadata?.["site.activity.title"]) {
            return activity.metadata?.["site.activity.title"];
        }

        if (activity.type === "music") {
            return "Listening to music";
        }
        if (activity.type === "radio") {
            return "Listening to the radio";
        }
        if (activity.type === "finding-music") {
            return "Choosing a song";
        }
        if (activity.type === "finding-music") {
            return "Choosing a song";
        }
        if (activity.type === "game") {
            if (activity.game?.name) {
                return `Playing ${activity.game?.name}`;
            }
            return "Playing a game";
        }
        if (activity.type === "software") {
            if (activity.software?.name) {
                return `Using ${activity.software?.name}`;
            }
            return "At their computer";
        }
        if (activity.type === "programming") {
            return "Programming";
        }
        if (activity.type === "art") {
            return "Making art";
        }
        if (activity.type === "music-production") {
            return "Making music";
        }
        if (activity.type === "event") {
            return "At an event";
        }

        console.warn(`Unknown activity type ${activity.type}`);
        return "Up to mischief";
    });

    let fallbackName = $derived.by(() => {
        let lines = idleLines[wakeSate] ?? ["Away from keyboard"];
        return lines[Math.floor(Math.random() * lines.length)];
    });

    let animation: ComponentProps<typeof ActivityPony>["animation"] = $derived.by(() => {
        if (!activity) {
            if (wakeSate === "asleep") {
                return "sleep";
            }
            if (wakeSate === "morning") {
                return "groggy";
            }
            if (wakeSate === "evening") {
                return "eepy";
            }
            return "sit";
        }

        if (hasTimedActions && hypeMode) {
            for (let action of activeTimedActions) {
                if (action.type === "animation") return action.animation;
                if (action.type === "shout") {
                    if (action.animation === null) {
                        continue;
                    }
                    if (action.animation) {
                        return action.animation;
                    }
                    return "dance-5-shout";
                }
            }
        }

        if (activity.metadata?.["site.activity.pony-animation"]) {
            return activity.metadata["site.activity.pony-animation"];
        }

        if (activity.type === "music" || activity.type === "radio") {
            if (hypeMode) {
                if (activity.metadata?.["site.activity.pony-animation.hype"])
                    return activity.metadata?.["site.activity.pony-animation.hype"];

                let move = Math.floor(updateTime / 10000) % 2;

                switch (move) {
                    case 0:
                        return "dance-5-hype";
                    case 1:
                        return "dance-3";
                }
            }

            if (wakeSate === "asleep" && !hypeMode) {
                return "dance-sleep";
            }

            return "dance-sit";
        }

        if (activity.type === "finding-music") {
            if (wakeSate === "asleep") {
                return "finding-music-sleepy";
            }

            return "finding-music";
        }

        if (activity.type === "game") {
            return "sit";
        }

        if (activity.type === "software" || activity.type === "programming" || activity.type === "art") {
            let move = Math.floor(updateTime / 10000) % 2;

            switch (move) {
                case 0:
                    return "sit-ponder";
                case 1:
                    return "sit-think";
            }
        }

        if (activity.type === "music-production") {
            return "making-music";
        }

        return "sit";
    });

    let activeSince = $derived.by(() => {
        if (!activity || !activity.activeSince) return null;
        if (updateTime <= 0) return null; // Trigger Svelte to re-run every update

        let ms = Math.max(0, updateTime - activity.activeSince);

        let secs = Math.floor(ms / 1000);
        let mins = Math.floor(secs / 60);
        let hours = Math.floor(mins / 60);
        let days = Math.floor(hours / 24);

        if (mins < 1) {
            return `${secs}s`;
        }
        if (hours < 1) {
            return `${mins % 60}m ${(secs % 60).toString().padStart(2, "0")}s`;
        }
        if (days < 1) {
            return `${hours}hr ${(mins % 60).toString().padStart(2, "0")}m`;
        }
        if (days < 7) {
            return `${days}d ${(hours % 24).toString().padStart(2, "0")}hr`;
        }
        return "For an eternity";
    });

    let favouriteHeartPulseRate = $derived.by(() => {
        if (!activity?.metadata?.["site.activity.heart-bpm"]) return 0.6;
        return 1 / (activity.metadata["site.activity.heart-bpm"] / 60);
    });

    let hasTimedActions = $derived.by(() => {
        return activity?.metadata?.["site.activity.timed-actions"] && musicProgress;
    });

    let hypeMode = $derived.by(() => {
        return (
            activity?.metadata?.["site.activity.hype"] === true &&
            activity?.metadata?.["site.activity.ignore-hype"] !== true
        );
    });

    let partyMode = $derived.by(() => {
        return (
            (activity?.metadata?.["site.activity.party"] === true || (hasTimedActions && hypeMode)) &&
            activity?.metadata?.["site.activity.ignore-party"] !== true
        );
    });

    let activeTimedActions = $derived.by(() => {
        if (!musicProgress) return [];
        if (!activity?.metadata?.["site.activity.timed-actions"]) return [];

        let allActions: any[] = activity.metadata["site.activity.timed-actions"];

        return allActions.filter(
            (action) => musicProgress.current >= action.start && musicProgress.current < action.end,
        );
    });

    let enhancedIconActive = $derived.by(() => {
        if (!musicProgress) return false;
        if (!activity?.metadata?.["site.activity.timed-actions"]) return false;

        let allActions: any[] = activity.metadata["site.activity.timed-actions"];

        return allActions.find(
            (action) =>
                musicProgress.current >= action.start - 3000 && musicProgress.current < action.end + 1000,
        )
            ? true
            : false;
    });

    let shoutText = $derived.by(() => {
        if (!hypeMode) return null;

        return (
            activeTimedActions.filter((action) => action.type === "shout").map((action) => action.text)[0] ??
            null
        );
    });

    onMount(() => {
        let eventSource = new EventSource("https://api.paperbark.horse/activity/current/live");

        eventSource.addEventListener("message", (event) => {
            let data = JSON.parse(event.data);

            if (data.event === "activity-update") {
                awaitingFirstActivity = false;
                activities = data.activities;
            }
        });

        eventSource.addEventListener("error", (event) => {
            console.error(`Live activity error`);
        });

        let updateInterval = setInterval(() => {
            updateTime = Date.now();
        }, 100);

        return () => {
            clearInterval(updateInterval);
            eventSource.close();
        };
    });
</script>

<div class="activity">
    {#if partyMode}
        <div class="party-effects" transition:fade={{ duration: 1000 }}>
            <div
                class="party-light"
                style:--light-offset="-0s"
                style:--light-fade-offset="-0s"
                style:--light-color="hsl(5deg, 100%, 50%)"
            >
                <div class="party-light-beam"></div>
            </div>
            <div
                class="party-light"
                style:--light-offset="-1s"
                style:--light-fade-offset="-1s"
                style:--light-color="hsl(130deg, 100%, 50%)"
            >
                <div class="party-light-beam"></div>
            </div>
            <div
                class="party-light"
                style:--light-offset="-2s"
                style:--light-fade-offset="-2s"
                style:--light-color="hsl(220deg, 100%, 50%)"
            >
                <div class="party-light-beam"></div>
            </div>
        </div>
    {/if}
    <div class="details-container">
        {#if !awaitingFirstActivity}
            {#key `${activity?.key}${activity?.type}${activityName}`}
                <div
                    class="details"
                    in:fly={{ duration: 800, x: -10, delay: 200 }}
                    out:fly={{ duration: 800, x: 10 }}
                >
                    <div class="detail-header">
                        <h2 class="title">Paperbark is currently...</h2>
                        <span class="activity-name">
                            {activityName}
                            {#if hasTimedActions && hypeMode}
                                <img
                                    class={["enhanced-icon", { active: enhancedIconActive }]}
                                    src="/assets/icons/enhanced.svg"
                                    alt=""
                                    title="Paperbark will react to this song! They'll sync up to exactly what I'm listening to and they might dance or shout out lyrics as I'm hearing them."
                                />
                            {/if}
                        </span>
                    </div>
                    {#if activity}
                        {#if activity.type === "music" && activity.track}
                            <div class="music-container">
                                {#key `${activity.track?.title}${activity.track?.artist}`}
                                    <div
                                        class="music-playback"
                                        in:fly={{ duration: 500, y: 10, delay: 125 }}
                                        out:fly={{ duration: 500, y: -10 }}
                                    >
                                        <div class="cover-image">
                                            <img
                                                src={activity.track?.cover ?? "/images/default-cover-art.png"}
                                                alt=""
                                                class="cover-image"
                                            />
                                            {#if activity.track?.favourite === true}
                                                <div
                                                    class="favourite-heart"
                                                    style:--heart-pulse-rate={`${favouriteHeartPulseRate}s`}
                                                >
                                                    <div class="shadow">
                                                        <img
                                                            src="/assets/icons/favourite-heart-shadow.svg"
                                                            alt=""
                                                        />
                                                    </div>
                                                    <div class="foreground">
                                                        <img src="/assets/icons/favourite-heart.svg" alt="" />
                                                    </div>
                                                </div>
                                            {/if}
                                            {#if activity.playlist && activity.playlist.cover}
                                                <a
                                                    class="playlist-icon"
                                                    href={activity.playlist.url}
                                                    title={activity.playlist.name}
                                                    target="_blank"
                                                    rel="noopener noreferrer"
                                                >
                                                    <img
                                                        src={activity.playlist.cover ??
                                                            "/images/default-cover-art.png"}
                                                        alt=""
                                                    />
                                                </a>
                                            {/if}
                                        </div>
                                        <div class="music-info">
                                            <div class="music-details">
                                                {#if activity.track?.title}
                                                    <span class="music-title" title={activity.track.title}>
                                                        {activity.track.title}
                                                    </span>
                                                {/if}
                                                {#if activity.track?.artist}
                                                    <span class="music-artist" title={activity.track.artist}>
                                                        {activity.track.artist}
                                                    </span>
                                                {/if}
                                                {#if activity.track?.album && activity.track?.album !== activity.track?.title && activity.track?.album !== activity.track?.artist}
                                                    {#if activity.track.albumArtist && activity.track.albumArtist !== activity.track.artist && activity.track.albumArtist !== activity.track.album}
                                                        <span
                                                            class="music-album"
                                                            title={`${activity.track.albumArtist} - ${activity.track.album}`}
                                                        >
                                                            {activity.track.albumArtist} - {activity.track
                                                                .album}
                                                        </span>
                                                    {:else}
                                                        <span
                                                            class="music-album"
                                                            title={activity.track.album}
                                                        >
                                                            {activity.track.album}
                                                        </span>
                                                    {/if}
                                                {/if}
                                            </div>
                                            {#if musicProgress}
                                                <div
                                                    class="music-progress"
                                                    style:--progress={musicProgress.progress}
                                                >
                                                    <div class="music-progress-bar"></div>
                                                </div>
                                            {/if}
                                        </div>
                                    </div>
                                {/key}
                            </div>
                        {/if}
                        {#if activity.type === "radio" && activity.radio}
                            <div class="music-container">
                                {#key `${activity.radio?.name}`}
                                    <div
                                        class="music-playback"
                                        in:fly={{ duration: 500, y: 10, delay: 125 }}
                                        out:fly={{ duration: 500, y: -10 }}
                                    >
                                        <div class="cover-image">
                                            <img
                                                src={activity.track?.cover ??
                                                    activity.radio?.cover ??
                                                    "/images/default-cover-art.png"}
                                                alt=""
                                                class="cover-image"
                                            />
                                        </div>
                                        <div class="music-info">
                                            <div class="music-details">
                                                {#if activity.track?.title}
                                                    <span class="music-title" title={activity.track.title}>
                                                        {activity.track.title}
                                                    </span>
                                                {/if}
                                                {#if activity.track?.artist}
                                                    <span class="music-artist" title={activity.track.artist}>
                                                        {activity.track.artist}
                                                    </span>
                                                {/if}
                                                {#if activity.radio?.name}
                                                    <span class="music-album" title={activity.radio?.name}>
                                                        {#if activity.radio?.url}
                                                            <a
                                                                href={activity.radio.url}
                                                                target="_blank"
                                                                rel="noopener noreferrer"
                                                            >
                                                                {activity.radio?.name}
                                                            </a>
                                                        {:else}
                                                            {activity.radio?.name}
                                                        {/if}
                                                    </span>
                                                {/if}
                                            </div>
                                        </div>
                                    </div>
                                {/key}
                            </div>
                        {/if}
                        {#if (activity.type === "software" || activity.type === "programming" || activity.type === "art" || activity.type === "music-production") && activity.software}
                            <div class="software-info">
                                {#if activity.software.cover}
                                    <img src={activity.software.cover} alt="" class="software-cover" />
                                {:else}
                                    <img
                                        src="/images/default-software-cover.png"
                                        alt=""
                                        class="software-cover"
                                    />
                                {/if}
                                <div class="software-details">
                                    <span class="software-name">
                                        {#if activity.software?.url}
                                            <a
                                                href={activity.software.url}
                                                target="_blank"
                                                rel="noopener noreferrer"
                                            >
                                                {activity.software.name}
                                            </a>
                                        {:else}
                                            {activity.software.name}
                                        {/if}
                                    </span>
                                    {#if activeSince}
                                        <span class="active-since">{activeSince}</span>
                                    {/if}
                                </div>
                            </div>
                        {/if}
                        {#if activity.type === "game" && activity.game}
                            <div class="game-info">
                                {#if activity.game.cover}
                                    <img src={activity.game.cover} alt="" class="game-cover" />
                                {:else}
                                    <img src="/images/default-game-cover.png" alt="" class="game-cover" />
                                {/if}
                                <div class="game-details">
                                    <span class="game-name">
                                        {#if activity.game?.url}
                                            <a
                                                href={activity.game.url}
                                                target="_blank"
                                                rel="noopener noreferrer"
                                            >
                                                {activity.game.name}
                                            </a>
                                        {:else}
                                            {activity.game.name}
                                        {/if}
                                    </span>
                                    {#if activeSince}
                                        <span class="active-since">{activeSince}</span>
                                    {/if}
                                </div>
                            </div>
                        {/if}
                        {#if activity?.metadata?.["site.activity.info"]}
                            <div class="info">{activity.metadata["site.activity.info"]}</div>
                        {/if}
                    {:else}
                        <div class="info">
                            I'm offline right now. Check back later when I'm doing something more interesting!
                        </div>
                    {/if}
                </div>
            {/key}
        {:else}
            <div class="loading-container">
                <div class="loading-spinner"></div>
                <div>Loading...</div>
            </div>
        {/if}
    </div>
    <div class="activity-pony">
        {#if shoutText}
            {#key shoutText}
                <div class="shout-container" transition:fly|global={{ duration: 500, y: 10, opacity: 0 }}>
                    {shoutText}
                </div>
            {/key}
        {/if}
        <ActivityPony {animation} />
    </div>
</div>

<style lang="scss">
    .activity {
        display: grid;
        grid-template-columns: 1fr 10rem;
        grid-template-areas: "details pony";
        align-items: center;

        gap: 0 1rem;
    }

    a[href] {
        &:focus-visible,
        &:hover {
            text-decoration: underline;
        }
    }

    .details-container {
        position: relative;
        height: 10rem;

        grid-area: details;
        min-width: 0;
    }

    .details {
        position: absolute;
        inset: 0;

        display: flex;
        flex-direction: column;
        justify-content: center;

        gap: 1rem;

        line-height: 1.15;

        .detail-header {
            display: flex;
            flex-direction: column;

            gap: 0.2rem;
        }

        .title {
            font-weight: var(--font-medium);
        }

        .activity-name {
            font-size: 1.75rem;
            font-weight: var(--font-semibold);
        }
    }

    .activity-pony {
        width: 100%;
    }

    .info {
        line-height: 1.25;
    }

    .music-container {
        position: relative;
        height: 5rem;
    }

    .music-playback {
        position: absolute;
        inset: 0;

        display: flex;
        flex-direction: row;
        align-items: center;

        gap: 0.75rem;

        .music-info {
            display: flex;
            flex-direction: column;
            justify-content: center;
            flex-grow: 1;

            gap: 0.5rem;

            line-height: 1.075;

            overflow: hidden;

            .music-details {
                display: flex;
                flex-direction: column;
                flex-grow: 1;
            }

            .music-title {
                font-weight: var(--font-bold);
            }

            .music-title,
            .music-artist,
            .music-album {
                text-overflow: ellipsis;
                white-space: nowrap;
                line-height: 1.25;
                overflow: hidden;
            }
        }

        .cover-image {
            position: relative;

            > img {
                width: 5rem;
                aspect-ratio: 1 / 1;

                border-radius: 0.25rem;

                object-fit: cover;
            }
        }

        .music-progress {
            height: 0.4rem;

            border-radius: 100rem;

            background-color: hsl(213, 50%, 90%);

            overflow: hidden;

            .music-progress-bar {
                width: calc(var(--progress, 0) * 100%);
                height: 100%;

                background-color: hsl(213, 83%, 57%);
            }
        }
    }

    .software-info {
        display: flex;
        flex-direction: row;
        align-items: center;

        gap: 0.75rem;

        .software-cover {
            width: 3.5rem;
        }

        .software-details {
            display: flex;
            flex-direction: column;
        }

        .software-name {
            font-weight: var(--font-bold);
        }
    }

    .game-info {
        display: flex;
        flex-direction: row;
        align-items: center;

        gap: 0.75rem;

        .game-cover {
            width: 3.5rem;
            border-radius: 0.25rem;
        }

        .game-details {
            display: flex;
            flex-direction: column;
        }

        .game-name {
            font-weight: var(--font-bold);
        }
    }

    .activity-pony {
        position: relative;
        grid-area: pony;
    }

    .enhanced-icon {
        display: inline;
        height: 0.7em;

        filter: grayscale(0%);
        opacity: 1;
        transition: 0.2s;

        &:not(.active) {
            filter: grayscale(100%);
            opacity: 0.5;
        }
    }

    .favourite-heart {
        position: absolute;
        bottom: 0.4rem;
        right: 0.35rem;

        transform: rotate(5deg);

        .foreground,
        .shadow {
            position: absolute;
            bottom: 0;
            right: 0;
            width: 1.7rem;
            aspect-ratio: 1 / 1;

            font-size: 2.5rem;
            line-height: 0.7;

            user-select: none;
            pointer-events: none;

            animation-duration: var(--heart-pulse-rate, 0.6s);
            animation-iteration-count: infinite;
        }

        .shadow {
            animation-name: favourite-heart-shadow;
        }

        .foreground {
            filter: drop-shadow(0.12rem 0.12rem 0.2rem rgb(0, 0, 0, 20%));
            animation-name: favourite-heart-pulse;
        }

        img {
            width: 100%;
            height: 100%;
        }
    }

    .playlist-icon {
        position: absolute;
        bottom: -0.45rem;
        left: -0.45rem;
        width: 2.2rem;
        height: 2.2rem;

        transform: rotate(-5deg);

        transition: 0.2s;

        > img {
            width: 100%;
            height: 100%;

            border: 0.15rem solid white;
            border-radius: 0.2rem;

            filter: drop-shadow(0.12rem 0.12rem 0.2rem rgb(0, 0, 0, 20%));

            transition: 0.2s;
        }

        &:hover {
            bottom: -6%;
            left: -6%;
            width: 112%;
            height: 112%;
            transform: rotate(3deg);

            > img {
                border: 0.2rem solid white;
                border-radius: 0.3rem;
            }
        }
    }

    @container (width < 550px) {
        .activity {
            grid-template-columns: 1fr;
            grid-template-areas:
                "details"
                "pony";

            padding-top: 1rem;
        }

        .details {
            gap: 1rem;
        }

        .activity-pony {
            max-width: min(10rem, 60cqw);
            justify-self: center;
            z-index: 1;
        }
    }

    @keyframes favourite-heart-pulse {
        0% {
            transform: translate(50%, 50%) scale(1);
        }
        10% {
            transform: translate(50%, 50%) scale(1.1);
        }
        100% {
            transform: translate(50%, 50%) scale(1);
        }
    }

    @keyframes favourite-heart-shadow {
        0% {
            opacity: 1;
            transform: translate(50%, 50%) scale(1.1);
        }
        100% {
            opacity: 0;
            transform: translate(50%, 50%) scale(2.2);
        }
    }

    .party-effects {
        position: absolute;
        inset: 0;

        border-radius: 0.25rem;

        overflow: hidden;
        pointer-events: none;

        @container (width < 550px) {
            --light-angle-min: 15deg;
            --light-angle-max: 43deg;
            --light-beam-size: 25rem;
        }
    }

    .party-light {
        mix-blend-mode: hard-light;

        animation-name: party-light;
        animation-duration: 3.5s;
        animation-delay: var(--light-fade-offset);
        animation-iteration-count: infinite;
        animation-direction: alternate;
        animation-timing-function: ease-in-out;
        animation-fill-mode: both;
    }

    .party-light-beam {
        position: absolute;
        top: -3rem;
        right: -1rem;
        height: var(--light-beam-size, 22rem);
        aspect-ratio: 1 / 4;

        background: linear-gradient(180deg, var(--light-color), transparent);
        opacity: 0.6;

        transform: translate(50%, -50%) rotate(45deg) translate(0, 50%);
        clip-path: polygon(40% 0, 60% 0, 100% 100%, 0 100%);
        pointer-events: none;

        animation-name: party-light-beam;
        animation-duration: 1.65s;
        animation-delay: var(--light-offset);
        animation-iteration-count: infinite;
        animation-direction: alternate;
        animation-timing-function: ease-in-out;
        animation-fill-mode: both;
    }

    @keyframes party-light {
        45% {
            opacity: 0;
        }
        55% {
            opacity: 1;
        }
    }

    @keyframes party-light-beam {
        0% {
            transform: translate(50%, -50%) rotate(var(--light-angle-min, 15deg)) translate(0, 50%);
        }
        100% {
            transform: translate(50%, -50%) rotate(var(--light-angle-max, 60deg)) translate(0, 50%);
        }
    }

    .shout-container {
        position: absolute;
        bottom: 65%;
        left: -110%;
        width: 12.5rem;
        min-height: 2.5rem;

        display: flex;
        flex-direction: column;
        justify-content: center;

        padding: 0.2rem 0.5rem;
        border-radius: 0.5rem;

        font-weight: var(--font-semibold);
        font-size: 0.9rem;
        text-align: center;

        background-color: white;
        filter: var(--filter-shadow-medium);
        z-index: 50;
        transform: rotate(3deg);

        &::after {
            content: "";
            position: absolute;
            bottom: 0;
            right: 0;
            width: 1rem;
            height: 1rem;
            background-color: white;

            clip-path: polygon(0 0, 100% 0, 50% 100%);
            transform: translate(50%, 50%) rotate(-45deg);
        }

        @container (width < 550px) {
            left: 50%;
            bottom: 100%;
            transform: translate(-50%, 0);

            &::after {
                right: 50%;
                width: 2rem;
                transform: translate(50%, 80%);
            }
        }
    }

    .loading-container {
        position: absolute;
        top: 50%;
        left: 50%;

        display: flex;
        flex-direction: column;
        align-items: center;

        gap: 1rem;

        color: color-mix(in oklch, var(--text-black) 33%, var(--paper-white));
        font-weight: var(--font-medium);
        text-align: center;

        translate: -50% -50%;
    }

    .loading-spinner {
        width: 3rem;
        aspect-ratio: 1;

        border: 0.3rem solid color-mix(in oklch, var(--text-black) 5%, var(--paper-white));
        border-top: 0.3rem solid color-mix(in oklch, var(--text-black) 33%, var(--paper-white));
        border-radius: 50%;

        animation-name: loading-spinner;
        animation-duration: 0.8s;
        animation-iteration-count: infinite;
        animation-timing-function: linear;
    }

    @keyframes loading-spinner {
        0% {
            transform: rotate(0turn);
        }
        100% {
            transform: rotate(1turn);
        }
    }
</style>
