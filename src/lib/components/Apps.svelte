<script lang="ts">
    import { slide } from "svelte/transition";

    let currentIndex: number = $state(1);

    interface Props {
        id: number;
        label: string;
    }

    const tabLinks: Props[] = $derived([
        {
            id: 1,
            label: "Mobile apps",
        },

        {
            id: 2,
            label: "Desktop apps",
        },

        {
            id: 3,
            label: "Web apps",
        },

        {
            id: 4,
            label: "Ai intergrated apps",
        },
    ]);

    const handleCurrentIndex = (index: number) => {
        currentIndex = index;
    };
</script>

<div class="space-y-10">
    <div class="flex items-center justify-center">
        <div class="max-w-2xl mx-auto space-y-10">
            <div class="">
                <h1
                    class="text-5xl font-extrabold first-letter:uppercase text-center"
                >
                    results for every step of the way
                </h1>
            </div>

            <div class="flex items-center justify-center">
                <div
                    class="flex items-center bg-primary-main-gray rounded-full p-1 gap-1 w-fit"
                >
                    {#each tabLinks as link (link.id)}
                        <button
                            aria-label="tab button"
                            title={link.label}
                            onclick={() => handleCurrentIndex(link.id)}
                            class={[
                                "px-3 py-3 rounded-full cursor-pointer transition duration-200 hover:bg-gray-100",
                                currentIndex === link.id ? "bg-white" : "",
                            ]}
                        >
                            <span>{link.label}</span>
                        </button>
                    {/each}
                </div>
            </div>
        </div>
    </div>

    <div class="w-full max-w-7xl mx-auto h-100">
        {#if currentIndex}
            <h1 class="text-2xl font-extrabold">crazy designs here</h1>
        {/if}
    </div>
</div>
