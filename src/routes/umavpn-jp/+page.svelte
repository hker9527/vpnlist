<svelte:head>
	<title>Umavpn JP setup guide | NasuVPN Checker</title>
</svelte:head>

<article class="setup-guide">
	<header>
		<h1>Umavpn JP setup guide</h1>
		<p>Use sing-box to connect to the Japanese version of Uma Musume.</p>
		<nav aria-label="Jump to setup instructions">
			<a href="#windows">Windows</a>
			<a href="#android">Android</a>
			<a href="#ios">iPhone and iPad</a>
			<a href="#troubleshooting">Troubleshooting</a>
		</nav>
	</header>

	<section aria-labelledby="before-you-start">
		<h2 id="before-you-start">Before you start</h2>
		<ul>
			<li>
				Use the full Umavpn JP subscription URL you were given. It looks like
				<code>https://sub.umavpn.top/player/&lt;your-password&gt;</code>.
				Open it in a browser to see the <strong>Open in sing-box</strong> button, subscription URL, and QR code.
			</li>
			<li>Use a current stable sing-box release, version 1.14.4 or newer.</li>
			<li>Disconnect any other VPN on the device before starting sing-box.</li>
		</ul>
	</section>

	<section aria-labelledby="windows">
		<h2 id="windows">Windows</h2>
		<ol>
			<li>
				Open the latest <a href="https://github.com/SagerNet/sing-box/releases/latest">sing-box release</a>.
				Under <strong>Assets</strong>, download and run <code>SFW-&lt;version&gt;-x64.exe</code>.
				Use <strong>x64 (amd64)</strong> for 64-bit Intel and AMD PCs. Choose the arm64 installer only for an
				ARM-based PC. You can check under <strong>Settings → System → About → System type</strong>.
				The app requires Windows 10 version 2004 or later, or Windows 11.
			</li>
			<li>
				Open your subscription URL in a browser, click <strong>Open in sing-box</strong>, and confirm
				<strong>Import</strong>. If the browser doesn't open the app, click <strong>+</strong> in the app's
				<strong>Profile</strong> card and choose <strong>Create manually</strong>. Name the profile
				<strong>Umavpn JP</strong>, set the type to <strong>Remote</strong>, paste the URL, and click <strong>Create</strong>.
			</li>
			<li>
				Select <strong>Umavpn JP</strong> and click <strong>Start</strong>. If the app asks to install or start
				its Windows service, follow the prompt and approve the Windows permission dialog.
			</li>
			<li>Open the game and confirm you can log in. Click <strong>Stop</strong> in sing-box to disconnect.</li>
		</ol>
		<p><strong>Refresh the profile:</strong> Select <strong>Umavpn JP</strong> and click <strong>Update</strong> (the circular arrow) on the <strong>Profile</strong> card.</p>
	</section>

	<section aria-labelledby="android">
		<h2 id="android">Android</h2>
		<ol>
			<li>
				Install <a href="https://play.google.com/store/apps/details?id=io.nekohasekai.sfa">sing-box from Google Play</a>.
				If Google Play isn't available, get the official Android APK from
				<a href="https://github.com/SagerNet/sing-box/releases/latest">sing-box releases</a>.
				For most recent Android devices, choose <code>SFA-&lt;version&gt;-universal.apk</code> if you're unsure which APK to use.
			</li>
			<li>
				Open your subscription URL on your device, tap <strong>Open in sing-box</strong>, and confirm the import.
				<div class="alternatives">
					<p><strong>Scan:</strong> Open the URL on another screen. In sing-box, choose <strong>Add Profile → Scan QR code</strong>.</p>
					<p><strong>Enter manually:</strong> Choose <strong>Create Manually</strong>. Name the profile <strong>Umavpn JP</strong>, set the type to <strong>Remote</strong>, paste the URL, and tap <strong>Create</strong>.</p>
				</div>
			</li>
			<li>Select <strong>Umavpn JP</strong> on the dashboard and tap start. Tap <strong>OK</strong> if Android asks to allow a VPN connection.</li>
			<li>Open the game and confirm you can log in. Use the stop button in sing-box to disconnect.</li>
		</ol>
		<p><strong>Refresh the profile:</strong> Open the profile details and tap <strong>Update</strong>.</p>
	</section>

	<section aria-labelledby="ios">
		<h2 id="ios">iPhone and iPad</h2>
		<ol>
			<li>
				Install <a href="https://apps.apple.com/app/sing-box-mt/id6785326793">sing-box MT from the App Store</a>.
				It requires iOS or iPadOS 15 or later and is unavailable in the mainland China App Store.
			</li>
			<li>
				Open your subscription URL in Safari, tap <strong>Open in sing-box</strong>, and follow the import prompt.
				<div class="alternatives">
					<p><strong>Scan:</strong> Open the URL on another screen. In sing-box MT, choose <strong>New Profile → Scan QR Code</strong>.</p>
					<p><strong>Enter manually:</strong> In <strong>New Profile</strong>, choose <strong>Create Manually</strong>. Name the profile <strong>Umavpn JP</strong>, set the type to <strong>Remote</strong>, paste the URL, and tap <strong>Create</strong>.</p>
				</div>
			</li>
			<li>
				Select <strong>Umavpn JP</strong> on the dashboard. If you see <strong>Install Network Extension</strong>,
				tap it and choose <strong>Allow</strong> when asked to add a VPN configuration. Then tap <strong>Start</strong>.
			</li>
			<li>Open the game and confirm you can log in. Tap <strong>Stop</strong> in sing-box MT to disconnect.</li>
		</ol>
		<p><strong>Refresh the profile:</strong> Open the profile picker on the dashboard and choose <strong>Update</strong> for <strong>Umavpn JP</strong>.</p>
	</section>

	<section aria-labelledby="troubleshooting">
		<h2 id="troubleshooting">Troubleshooting</h2>
		<dl>
			<dt>The URL opens a blank page or a 404.</dt>
			<dd>Make sure you used the whole URL, including everything after <code>/player/</code>. If it still fails, contact whoever gave you the URL.</dd>
			<dt>Import fails or sing-box reports an unknown field.</dt>
			<dd>Update the app, then refresh the profile. If refreshing fails while connected, stop sing-box, update the profile, and start it again.</dd>
			<dt>sing-box is running, but the game can't connect.</dt>
			<dd>Select <strong>Umavpn JP</strong>, then close and reopen the game. If it still fails, try mobile data or a phone hotspot. Some networks block or throttle the UDP traffic the current profile uses.</dd>
			<dt>My public IP still looks local.</dt>
			<dd>That's expected for regular player profiles. Uma Musume traffic goes through Japan while most other traffic uses your usual connection. Test with the game itself.</dd>
		</dl>
		<p>
			If you need help, share your device and OS version, sing-box version, network type, and the error message.
			Hide the subscription URL and QR code in screenshots or logs; both contain your password.
		</p>
	</section>
</article>

<style>
	.setup-guide {
		max-width: 70ch;
		margin-inline: auto;
		padding-block-end: 1rem;
		line-height: 1.65;
	}

	header p {
		margin-block-end: 0.5rem;
	}

	nav {
		display: flex;
		flex-wrap: wrap;
		column-gap: 1.25rem;
	}

	nav a {
		display: inline-flex;
		align-items: center;
		min-height: 2.75rem;
		font-weight: 600;
	}

	a,
	code {
		color: inherit;
	}

	a {
		text-underline-offset: 0.15em;
	}

	a:hover {
		text-decoration-thickness: 0.13em;
	}

	a:focus-visible {
		outline: 2px solid currentColor;
		outline-offset: 3px;
	}

	code {
		overflow-wrap: anywhere;
	}

	section {
		margin-block-start: 1.75rem;
		padding-block-start: 1.5rem;
		border-block-start: 1px solid color-mix(in srgb, currentColor 25%, transparent);
	}

	h2 {
		font-size: 1.5rem;
		scroll-margin-block-start: 5rem;
	}

	ol,
	ul {
		padding-inline-start: 1.5rem;
	}

	li + li,
	dt:not(:first-child) {
		margin-block-start: 0.65rem;
	}

	.alternatives p {
		margin-block: 0.4rem 0;
	}

	dl dd {
		margin-block-end: 0;
	}
</style>
