<script lang="ts">
	import { onMount } from 'svelte';
	import { ADD_ALTSTORE_SOURCE } from '#lib/altStore.js';
	import Button from '#lib/components/Button.svelte';
	import { installState, promptInstall } from '#lib/install.svelte.js';

	// the install state only exists in the browser: render it after hydration
	let ready = $state(false);
	onMount(() => (ready = true));

	// the mobile workflows attach both files to every mobile-v* release (README "mobile app builds"),
	// and GitHub redirects /releases/latest/download/<file> to the newest one
	const repo = 'https://github.com/afteralllabs/social.giorgiovola.casa';
	const latest = (file: string) => `${repo}/releases/latest/download/${file}`;
	const testFlight = 'https://testflight.apple.com/join/QMVc5HRz';

	const guides = [
		{
			name: 'iPhone and iPad (Safari)',
			steps: ['Tap the share button', 'Choose "Add to Home Screen"', 'Tap "Add"']
		},
		{
			name: 'Android (Chrome, Edge, Firefox)',
			steps: [
				'Open the browser menu (⋮)',
				'Choose "Install app" or "Add to Home screen"',
				'Confirm'
			]
		},
		{
			name: 'Desktop (Chrome, Edge, Brave)',
			steps: [
				'Click the install icon at the right end of the address bar, or open the browser menu',
				'Choose "Install Social Giorgiovola Casa"',
				'Confirm'
			]
		}
	];
</script>

<h1>Install app</h1>
<p class="mt-2.5 text-muted">
	On a phone, the native app is the best way to use Social Giorgiovola Casa.
</p>

<div class="mt-5 flex flex-col gap-2.5">
	<section class="flex flex-col gap-2.5 rounded-[10px] bg-black/70 p-2.5">
		<h2 class="font-bold">iPhone and iPad</h2>
		<p>
			Install Apple's <a href="https://apps.apple.com/app/testflight/id899247664" rel="external"
				>TestFlight app</a
			>, then join the beta. Updates come through TestFlight.
		</p>
		<Button variant="primary" class="self-start" href={testFlight} rel="external">
			Get it on TestFlight
		</Button>
		<p class="text-[0.85em] text-muted">
			Without TestFlight: install <a href="https://altstore.io" rel="external">AltStore</a> and
			<a href={ADD_ALTSTORE_SOURCE} rel="external">add our source</a> to get the app and its updates
			there, or open the
			<a href={latest('SocialGiorgiovolaCasa.ipa')} rel="external">.ipa file</a> with it. AltStore signs
			the app with your Apple ID.
		</p>
	</section>
	<section class="flex flex-col gap-2.5 rounded-[10px] bg-black/70 p-2.5">
		<h2 class="font-bold">Android</h2>
		<p>
			Open the downloaded file and allow installs from your browser when asked. The app then updates
			itself.
		</p>
		<Button
			variant="primary"
			class="self-start"
			href={latest('SocialGiorgiovolaCasa.apk')}
			rel="external"
		>
			Download for Android (.apk)
		</Button>
	</section>
</div>
<p class="mt-2.5 text-[0.85em] text-muted">
	<a href={`${repo}/releases`} rel="external">All releases</a>
</p>

<section class="mt-10 flex flex-col gap-2.5">
	<h2 class="font-bold">Web app</h2>
	<p class="text-muted">
		On a computer, or on a phone without the native app, install the website from your browser for
		its own window or home screen icon, an unread badge and push notifications.
	</p>

	{#if ready}
		<div class="flex items-center justify-between gap-2.5 rounded-[10px] bg-black/70 p-2.5">
			{#if installState.standalone}
				<p>The web app is already installed on this device.</p>
			{:else if installState.event}
				<p>Ready to install.</p>
				<Button onclick={promptInstall}>Install</Button>
			{:else}
				<p>
					{installState.ios
						? 'Safari has no install button: follow the steps for iPhone and iPad below.'
						: "This browser didn't offer a one click install, follow the steps below."}
				</p>
			{/if}
		</div>
	{/if}

	<div class="flex flex-col gap-2.5">
		{#each guides as guide (guide.name)}
			<section class="rounded-[10px] bg-black/70 p-2.5">
				<h3 class="mb-[5px] font-bold">{guide.name}</h3>
				<ol class="flex list-decimal flex-col gap-[5px] pl-5">
					{#each guide.steps as step (step)}
						<li>{step}</li>
					{/each}
				</ol>
			</section>
		{/each}
	</div>
	<p class="text-[0.85em] text-muted">
		Desktop Firefox can't install web apps. Once installed, turn on push notifications in
		<a href="/settings/notifications">Settings → Notifications</a>.
	</p>
</section>
