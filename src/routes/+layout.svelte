<script lang="ts">
	import "./layout.css";
	import favicon from "#lib/assets/favicon.svg";
	import type { LayoutProps } from "./$types";
	import IconPhone from "@iconify-svelte/tabler/phone";
	import { page } from "$app/state";

	let { children }: LayoutProps = $props();

	// all the navigation links
	interface Props {
		label: string;
		to: string;
	}

	let mainLinks: Props[] = $derived([
		{
			label: "Home",
			to: "/",
		},

		{
			label: "About us",
			to: "/about-us",
		},

		{
			label: "Services",
			to: "/services",
		},

		{
			label: "Projects",
			to: "/projects",
		},

		{
			label: "AI",
			to: "/ai",
		},

		{
			label: "Blogs",
			to: "/blogs",
		},
	]);
</script>

<svelte:head>
	<title>Home</title>
</svelte:head>

<nav
	class="main__navigation fixed top-0 bg-white flex items-center justify-between border-b py-3 px-22 border-gray-300 w-full"
>
	<div class="site__logo">
		<h1>stride tech</h1>
	</div>

	<div class="site__links">
		<ul class="flex items-center gap-2">
			{#each mainLinks as link (link.label)}
				<li>
					<a
						href={link.to}
						class={[
							"flex items-center justify-center hover:bg-primary-main-gray rounded-xl p-2",
							page.url.pathname.startsWith(link.to)
								? "bg-primary-main-gray"
								: "",
						]}
					>
						{link.label}
					</a>
				</li>
			{/each}
		</ul>
	</div>
	<div class="site__buttons">
		<button
			aria-label="contact us button"
			class="flex items-center justify-center cursor-pointer rounded-full px-4 py-2 gap-2 bg-primary-main hover:bg-primary-main-hover transition duration-200 text-primary-light-purple"
		>
			<IconPhone height="1.3em" />
			<span class="first-letter:capitalize">contact us</span>
		</button>
	</div>
</nav>

<main class="pt-44">
	<section>
		{@render children()}
	</section>
</main>
