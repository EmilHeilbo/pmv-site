<script>
	import { setContext } from 'svelte';
	import { resolve } from '$app/paths';
	import { page } from '$app/state';
	import { locales } from '#lib/paraglide/runtime.js';
	import { setLocale, getLocale } from '#lib/paraglide/runtime.js';
	import { m } from '#lib/paraglide/messages.js';
	import favicon from '#lib/assets/favicon.svg';

	setContext('paraglide-messages', m);

	/** @type {{children: import('svelte').Snippet}} */
	let { children } = $props();
	const nav = /** @type {const} */ ([
		{ label: m['main_menu.home'](), href: '/' },
		{ label: m['main_menu.about'](), href: '/about' },
		{ label: m['main_menu.prices'](), href: '/prices' }
	]);

	/** @typedef {typeof nav[number]['href']} NavHref */

	/** @param {NavHref} href */
	const isActive = (href) => {
		const current = page.route.id || '/';
		return current === href || (href !== '/' && current.startsWith(`${href}/`));
	};
	/** Capitalizes a string
	 * @param {string} str
	 */
	//const capitalize = (str) => str.charAt(0).toUpperCase() + str.slice(1);
	const thisPage = page.url.pathname.split('/').slice(-1)[0] || 'home';
	const title = [
		'Heilbo Teknik & Print', // @ts-ignore
		m[`main_menu.${thisPage}`]()
	].join(' - ');
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
	<link rel="preload" as="style" href="/style.css" />
	<link rel="stylesheet" href="/style.css" />
	<title>{title}</title>
</svelte:head>

<header>
	<h1>Heilbo Teknik & Print</h1>
	<menu>
		{#each nav as item (item.href)}
			<li class={{ selected: isActive(item.href) }}>
				<a href={resolve(item.href)}>
					{item.label}
				</a>
			</li>
		{/each}
		<li>
			{m['main_menu.lang']()}
			<menu aria-label="language-menu">
				{#each locales as locale (locale)}
					<li class={{ disabled: getLocale() === locale }}>
						<a
							id="set-language-{locale}"
							href="#top"
							onclick={() => setLocale(locale)}
							onkeyup={() => setLocale(locale)}
						>
							{/* @ts-ignore */
							m[`locale.${locale}`]()}
						</a>
					</li>
				{/each}
			</menu>
		</li>
	</menu>
</header>

<main>
	{@render children()}
</main>

<footer>
	<hr />
	<div class="inline">
		<p>
			Tlf: 31 81 14 13
			<br />
			CVR: 00000000
		</p>
		<nav>
			<ol aria-label="language-menu">
				{#each locales as locale (locale)}
					<li class={{ disabled: getLocale() === locale }}>
						<a
							id="set-language-{locale}"
							href="#top"
							onclick={() => setLocale(locale)}
							onkeyup={() => setLocale(locale)}
						>
							{locale}
						</a>
					</li>
				{/each}
			</ol>
		</nav>
	</div>
</footer>
