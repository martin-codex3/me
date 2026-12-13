<script lang="ts">
    import sampleImage from "/src/lib/assets/images/business.jpg";
    import IconChevronLeft from "@iconify-svelte/tabler/chevron-left";
    import IconChevronRight from "@iconify-svelte/tabler/chevron-right";
</script>

<div class="w-full max-w-7xl mx-auto space-y-10">
    <div class="flex items-center justify-center">
        <div class="max-w-2xl">
            <h1
                class="text-5xl font-extrabold first-letter:uppercase text-center"
            >
                real results from real businesses
            </h1>
        </div>
    </div>

    <div class="w-full overflow-hidden max-w-7xl mx-auto space-y-5">
        <div class="flex flex-col lg:flex-row items-stretch gap-6">
            <div class="flex-2 min-w-0 h-64 lg:h-130">
                <img
                    src={sampleImage}
                    alt=""
                    class="w-full h-130 object-cover bg-center rounded-[48px]"
                />
            </div>

            <div class="flex-1 min-w-0 h-64 lg:h-130rounded-[48px]">
                <img
                    src={sampleImage}
                    alt=""
                    class="w-full h-130 object-cover bg-center rounded-[48px]"
                />
            </div>

            <div class="flex-[0.8] min-w-0 h-64 lg:h-130 rounded-[48px]">
                <img
                    src={sampleImage}
                    alt=""
                    class="w-full h-130 object-cover bg-center rounded-[48px]"
                />
            </div>
        </div>
        <div class="flex items-center justify-end">
            <div>
                <button
                    aria-label="slider buttons"
                    title=""
                    class="bg-gray-200 hover:bg-gray-300 rounded-full px-3 py-5 cursor-pointer hover:drop-shadow-2xl transition duration-200"
                >
                    <IconChevronLeft height="2em" class="shrink-0" />
                </button>

                <button
                    aria-label="slider buttons"
                    title=""
                    class="bg-gray-200 hover:bg-gray-300 rounded-full px-3 py-5 cursor-pointer hover:drop-shadow-2xl transition duration-200"
                >
                    <IconChevronRight height="2em" class="shrink-0" />
                </button>
            </div>
        </div>
    </div>
</div>
