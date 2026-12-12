<script lang="ts">
    const services = [
        {
            title: "Software Development",
            description:
                "We build modern websites, mobile applications and desktop software designed to solve problems and help businesses grow.",
        },
        {
            title: "UI/UX Design",
            description:
                "We design beautiful, simple and easy-to-use digital experiences that make it easier for people to interact with your products.",
        },
        {
            title: "AI Solutions",
            description:
                "We integrate AI into applications and business systems to simplify tasks, improve productivity and create smarter solutions.",
        },
    ];
</script>

<div class="flex items-center justify-center">
    <div class="w-full max-w-5xl space-y-10">
        <div>
            <h1
                class="text-center text-5xl font-extrabold first-letter:capitalize w-2xl mx-auto"
            >
                technologies built around your business
            </h1>
        </div>

        <div class="grid grid-cols-3 gap-5">
            {#each services as service (service.title)}
                <div
                    class="bg-primary-main-gray rounded-4xl px-8 py-4 space-y-5"
                >
                    <h1 class="first-letter:capitalize text-2xl font-semibold">
                        {service.title}
                    </h1>

                    <p>
                        {service.description}
                    </p>
                </div>
            {/each}
        </div>
    </div>
</div>
