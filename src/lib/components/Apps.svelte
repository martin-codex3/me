<script lang="ts">
    interface Props {
        label: string;
    }
    let appLinks: Props[] = $derived([
        {
            label: "Mobile apps",
        },

        {
            label: "Desktop apps",
        },

        {
            label: "Web apps",
        },

        {
            label: "UX/UI designs",
        },

        {
            label: "More",
        },
    ]);
</script>

<div class="flex items-center justify-center">
    <div class="max-w-xl">
        <div class="">
            <h1
                class="text-5xl font-extrabold first-letter:uppercase text-center"
            >
                results for every step of the way
            </h1>
        </div>

        <div
            class="bg-primary-main-gray rounded-full flex-items-center justify-center"
        >
            <button></button>
        </div>
    </div>
</div>
