
<script setup>
const startGame = () => {
    console.log('Start Mastermind');
};

const openShop = () => {
    console.log('Open shop');
};

const openStats = () => {
    console.log('Open statistics');
};

const openSettings = () => {
    console.log('Open settings');
};
</script>

<template>
    <main class="relative flex min-h-screen flex-col items-center justify-between overflow-hidden bg-gradient-to-br from-cyan-400 via-teal-500 to-blue-950 px-6 py-10 text-white">

        <!-- Background decorations -->
        <div class="absolute -left-32 top-20 h-80 w-80 rounded-full bg-cyan-200/20 blur-3xl"></div>
        <div class="absolute -right-32 bottom-20 h-96 w-96 rounded-full bg-blue-400/30 blur-3xl"></div>

        <div class="absolute left-8 top-1/4 text-5xl opacity-20">●</div>
        <div class="absolute right-10 top-1/3 text-3xl opacity-30">✦</div>
        <div class="absolute bottom-1/4 left-12 text-4xl opacity-20">✧</div>

        <!-- Game title -->
        <section class="relative z-10 mt-10 text-center">

            <div class="relative">
                <h1 class="rotate-[-5deg] text-7xl font-black tracking-tighter text-red-400 drop-shadow-[0_8px_0_#8f2525] sm:text-8xl"
                    style="-webkit-text-stroke: 3px #702020;">
                    MASTER
                </h1>

                <h1 class="-mt-2 rotate-[3deg] text-8xl font-black tracking-tighter text-white drop-shadow-[0_8px_0_#64748b] sm:text-9xl"
                    style="-webkit-text-stroke: 3px #334155;">
                    MIND!
                </h1>
            </div>

            <p class="mt-5 rotate-[-2deg] text-xl font-black uppercase tracking-widest text-yellow-300 drop-shadow-lg">
                Crack the secret code!
            </p>

        </section>

        <!-- Mascot / game illustration -->
        <section class="relative z-10 flex flex-col items-center">

            <div class="relative flex h-44 w-44 items-center justify-center rounded-full border-8 border-white/30 bg-gradient-to-br from-pink-300 to-red-500 shadow-[0_12px_0_rgba(100,30,50,0.5)]">

                <div class="absolute -top-5 left-5 h-12 w-12 rounded-full bg-yellow-300 shadow-lg"></div>

                <div class="flex gap-5">
                    <div class="h-7 w-6 rounded-full bg-white shadow-inner">
                        <div class="ml-2 mt-2 h-3 w-3 rounded-full bg-slate-900"></div>
                    </div>
                    <div class="h-7 w-6 rounded-full bg-white shadow-inner">
                        <div class="ml-2 mt-2 h-3 w-3 rounded-full bg-slate-900"></div>
                    </div>
                </div>

                <div class="absolute bottom-8 text-3xl">⌣</div>

                <div class="absolute -right-5 top-8 rotate-12 text-5xl">🔴</div>
                <div class="absolute -left-6 bottom-4 -rotate-12 text-4xl">🔵</div>
            </div>

            <div class="mt-6 flex gap-3">
                <span class="h-5 w-5 rounded-full bg-red-500 shadow-lg"></span>
                <span class="h-5 w-5 rounded-full bg-yellow-400 shadow-lg"></span>
                <span class="h-5 w-5 rounded-full bg-green-500 shadow-lg"></span>
                <span class="h-5 w-5 rounded-full bg-blue-500 shadow-lg"></span>
            </div>

        </section>

        <!-- Game menu -->
        <section class="relative z-10 flex w-full max-w-sm flex-col gap-4">

            <button
                @click="startGame"
                class="rounded-full border-4 border-red-300 bg-gradient-to-b from-red-400 to-red-700 px-8 py-4 text-3xl font-black uppercase tracking-wide text-white shadow-[0_8px_0_#781d24,0_12px_20px_rgba(0,0,0,0.3)] transition hover:-translate-y-1 hover:brightness-110 active:translate-y-2 active:shadow-none"
                style="-webkit-text-stroke: 1px #8f2525;"
            >
                ▶ Play!
            </button>

            <button
                @click="openShop"
                class="rounded-full border-4 border-red-300 bg-gradient-to-b from-red-400 to-red-700 px-8 py-3 text-2xl font-black uppercase text-white shadow-[0_7px_0_#781d24] transition hover:-translate-y-1 hover:brightness-110 active:translate-y-2 active:shadow-none"
            >
                🛒 Shop
            </button>

            <button
                @click="openStats"
                class="rounded-full border-4 border-red-300 bg-gradient-to-b from-red-400 to-red-700 px-8 py-3 text-2xl font-black uppercase text-white shadow-[0_7px_0_#781d24] transition hover:-translate-y-1 hover:brightness-110 active:translate-y-2 active:shadow-none"
            >
                🏆 Stats
            </button>

        </section>

        <!-- Side icons -->
        <div class="absolute bottom-10 left-5 z-20 flex flex-col gap-4">
            <button @click="openSettings" class="flex h-12 w-12 items-center justify-center rounded-xl border-2 border-white/30 bg-slate-900/50 text-2xl shadow-lg transition hover:scale-110">
                ⚙️
            </button>
        </div>

        <div class="absolute bottom-10 right-5 z-20 flex flex-col gap-4">
            <div class="flex h-12 w-12 items-center justify-center rounded-xl border-2 border-white/30 bg-green-500 text-2xl shadow-lg">
                🎁
            </div>
            <div class="flex h-12 w-12 items-center justify-center rounded-xl border-2 border-white/30 bg-blue-600 text-2xl shadow-lg">
                ⭐
            </div>
        </div>

        <!-- Footer -->
        <p class="relative z-10 mt-8 text-xs font-bold uppercase tracking-[0.3em] text-white/60">
            Master your mind!
        </p>

    </main>
</template>
