<script lang="ts">
	import "./layout.css";
	import favicon from "#lib/assets/favicon.svg";
	import type { LayoutProps } from "./$types";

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
	class="main__navigation flex items-center justify-between border-b border-gray-300 w-full"
>
	<div class="site__logo">
		<h1>stride tech</h1>
	</div>

	<div class="site__links">
		<ul class="flex items-center gap-2">
			{#each mainLinks as link (link.label)}
				<li>
					<a href={link.to} class="flex items-center justify-center">
						{link.label}
					</a>
				</li>
			{/each}
		</ul>
	</div>
	<div class="site__buttons"></div>
</nav>

<main>
	{@render children()}
</main>
