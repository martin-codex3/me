<script lang="ts">
    import Apps from "#lib/components/Apps.svelte";
    import ChooseUs from "#lib/components/ChooseUs.svelte";
    import Results from "#lib/components/Results.svelte";
    import Technologies from "#lib/components/Technologies.svelte";
</script>

<div class="main__wrapper space-y-34">
    <div class="flex items-center justify-center">
        <div class="w-full max-w-7xl">
            <div class="grid grid-cols-2 gap-10 items-start place-items-start">
                <div class="space-y-5 w-full">
                    <div class="space-y-3">
                        <h1
                            class="text-7xl first-letter:capitalize font-extrabold"
                        >
                            building technology that move's your business
                            forward.
                        </h1>

                        <p class="text-lg">
                            From mobile apps and websites to desktop software
                            and AI-powered applications, we build modern digital
                            solutions that simplify complex work, solve real
                            problems, and help businesses grow.
                        </p>
                    </div>

                    <div>
                        <button
                            aria-label="explore button"
                            title="Explore Projects"
                            class="flex items-center justify-center rounded-full bg-primary-main text-primary-light-purple px-5 py-3 hover:drop-shadow-xl transiion duration-300 cursor-pointer"
                        >
                            <span>Explore projects</span>
                        </button>
                    </div>
                </div>

                <div class="w-full bg-primary-main h-full rounded-4xl">
                    <h1>hey</h1>
                </div>
            </div>
        </div>
    </div>

    <Technologies />
    <ChooseUs />
    <Apps />
    <Results />
</div>
