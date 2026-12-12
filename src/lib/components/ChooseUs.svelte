<script lang="ts">
    import ShieldLockIcon from "@iconify-svelte/tabler/shield-lock";
    import HeartHandshakeIcon from "@iconify-svelte/tabler/heart-handshake";
    import TrendingUpIcon from "@iconify-svelte/tabler/trending-up";

    interface Props {
        id: number;
        title: string;
        description: string;
        icon: any;
    }

    const aboutUsLinks: Props[] = $state([
        {
            id: 1,
            title: "Solutions built for you",
            description:
                "We take time to understand your needs and build technology solutions that match your goals and solve real problems.",
            icon: ShieldLockIcon,
        },
        {
            id: 2,
            title: "Quality in every detail",
            description:
                "We focus on creating reliable, easy-to-use and well-designed software that gives your users a better experience.",
            icon: HeartHandshakeIcon,
        },
        {
            id: 3,
            title: "Ready for what's next",
            description:
                "We build with the future in mind, creating solutions that can grow and change as your business needs evolve.",
            icon: TrendingUpIcon,
        },
    ]);
</script>

<div class="flex items-center justify-center bg-purple-100 w-full py-18">
    <div class="bg-white rounded-4xl w-full max-w-7xl py-10 px-32 space-y-14">
        <div class="flex items-center justify-center">
            <h1 class="text-5xl font-extrabold first-letter:capitalize">
                why choose us
            </h1>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
            {#each aboutUsLinks as link (link.id)}
                <div
                    class="border border-gray-400 bg-gray-50 py-5 rounded-4xl px-5 space-y-5"
                >
                    <link.icon height="2em" class="shrink-0 mx-auto" />
                    <h1 class="text-xl font-semibold first-letter:uppercase">
                        {link.title}
                    </h1>
                    <p class="">{link.description}</p>
                </div>
            {/each}
        </div>

        <div class="grid grid-cols-2 place-items-end-safe">
            <div class="space-y-2">
                <h2 class="text-xl font-semibold capitalize">
                    have a project in mind?
                </h2>

                <p class="text-gray-600">
                    Let's bring your ideas to life. Get in touch with us to
                    discuss your project, explore possible solutions and take
                    the first step towards building something great.
                </p>
            </div>

            <div class="">
                <button
                    aria-label="contact us button"
                    title="Contact Us"
                    class="flex items-center justify-center rounded-full bg-primary-main px-4 py-2 cursor-pointer hover:drop-shadow-xl transition duration-200 text-primary-light-purple"
                >
                    <span class="first-letter:uppercase">contact us now</span>
                </button>
            </div>
        </div>
    </div>
</div>
