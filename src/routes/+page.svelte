<script lang="ts">
	import CompanyLogos from '$lib/components/CompanyLogos.svelte';
	import { onMount } from 'svelte';

	let mobileOpen = false;
	let activeId: 'home' | 'about' | 'pricing' | 'roadmap' | 'contact' = 'home';
	let billing: 'monthly' | 'yearly' = 'monthly';

	function closeMobile() {
		mobileOpen = false;
	}

	onMount(() => {
		const sectionIds = ['home', 'about', 'pricing', 'roadmap', 'contact'] as const;

		const sections = sectionIds
			.map((id) => document.getElementById(id))
			.filter((el): el is HTMLElement => Boolean(el));

		const setFromHash = () => {
			const hash = window.location.hash.replace('#', '');
			if (sectionIds.includes(hash as any)) activeId = hash as any;
		};

		setFromHash();
		window.addEventListener('hashchange', setFromHash);

		const observer = new IntersectionObserver(
			(entries) => {
				const visible = entries
					.filter((e) => e.isIntersecting)
					.sort((a, b) => (b.intersectionRatio ?? 0) - (a.intersectionRatio ?? 0));
				const top = visible[0];
				if (!top) return;
				const id = (top.target as HTMLElement).id as typeof activeId;
				if (id) activeId = id;
			},
			{
				root: null,
				threshold: [0.2, 0.35, 0.5, 0.65],
				rootMargin: '-40% 0px -55% 0px'
			}
		);

		sections.forEach((s) => observer.observe(s));

		return () => {
			window.removeEventListener('hashchange', setFromHash);
			observer.disconnect();
		};
	});
</script>

<nav class="nav" aria-label="Primary">
	<div class="container nav__inner">
		<a class="brand" href="#home" aria-label="Cloudon home">
			<span class="brand__text">cloudon</span>
		</a>

		<ul class="nav__links">
			<li><a class:is-active={activeId === 'home'} href="#home">Home</a></li>
			<li><a class:is-active={activeId === 'about'} href="#about">About</a></li>
			<li><a class:is-active={activeId === 'pricing'} href="#pricing">Pricing</a></li>
			<li><a class:is-active={activeId === 'roadmap'} href="#roadmap">Newsroom</a></li>
			<li><a class:is-active={activeId === 'contact'} href="#contact">Contact</a></li>
		</ul>

		<div class="nav__right">
			<a class="nav__cta" href="#pricing">Sign In</a>
			<button
				class="nav__burger"
				type="button"
				aria-label="Open menu"
				aria-expanded={mobileOpen}
				on:click={() => (mobileOpen = !mobileOpen)}
			>
				<span aria-hidden="true"></span>
				<span aria-hidden="true"></span>
				<span aria-hidden="true"></span>
			</button>
		</div>
	</div>

	{#if mobileOpen}
		<div class="nav__mobile" role="dialog" aria-label="Mobile menu">
			<div class="nav__mobileInner">
				<a class:is-active={activeId === 'home'} href="#home" on:click={closeMobile}>Home</a>
				<a class:is-active={activeId === 'about'} href="#about" on:click={closeMobile}>About</a>
				<a class:is-active={activeId === 'pricing'} href="#pricing" on:click={closeMobile}>Pricing</a>
				<a class:is-active={activeId === 'roadmap'} href="#roadmap" on:click={closeMobile}>Newsroom</a>
				<a class:is-active={activeId === 'contact'} href="#contact" on:click={closeMobile}>Contact</a>
			</div>
		</div>
	{/if}
</nav>

<main>
	<section id="home" class="section section--hero">
		<div class="container hero">
			<div class="hero__copy">
				<p class="eyebrow">Cloud storage</p>
				<h1>Cloud storage that works like a local SSD.</h1>
				<p class="lead">
					Cloudon transforms cloud storage into a virtual SSD drive on your device — giving you instant access,
					cross‑platform sync, and secure encrypted storage.
				</p>
				<div class="hero__actions">
					<a class="btn btn--primary" href="#pricing">Get started</a>
					<a class="btn btn--ghost" href="#about">Learn more</a>
				</div>

				<div class="hero__meta" aria-label="Key highlights">
					<div class="pill">Instant mount</div>
					<div class="pill">End‑to‑end encryption</div>
					<div class="pill">Works offline</div>
				</div>
			</div>

			<div class="hero__visual" aria-hidden="true">
				<div class="glass">
					<div class="glass__title">Your drive, everywhere</div>
					<div class="glass__row">
						<div class="bar bar--a"></div>
						<div class="bar bar--b"></div>
						<div class="bar bar--c"></div>
					</div>
					<div class="glass__grid">
						<div class="tile"></div>
						<div class="tile"></div>
						<div class="tile"></div>
						<div class="tile"></div>
						<div class="tile"></div>
						<div class="tile"></div>
					</div>
				</div>
			</div>
		</div>
	</section>

	<section id="about" class="section section--about">
		<CompanyLogos />

		<div class="container container--wide about">
			<div class="about__header">
				<h2>Built for speed, reliability, and developer‑friendly workflows.</h2>
				<p class="muted">
					Stream files on demand, keep your local disk light, and still get the snappy experience of working with
					a local drive.
				</p>
			</div>

			<div class="cards">
				<article class="card">
					<div class="card__num" aria-hidden="true">01</div>
					<h3>On‑demand files</h3>
					<p>Open large folders instantly. Download only what you touch and keep the rest in the cloud.</p>
				</article>
				<article class="card">
					<div class="card__num" aria-hidden="true">02</div>
					<h3>Fast transport</h3>
					<p>Modern protocols and smart caching keep latency low and throughput high.</p>
				</article>
				<article class="card">
					<div class="card__num" aria-hidden="true">03</div>
					<h3>Secure by default</h3>
					<p>Encryption, access controls, and auditable events designed for teams.</p>
				</article>
			</div>
		</div>
	</section>

	<section id="pricing" class="section section--pricing">
		<div class="container pricing">
			<div class="pricing__head">
				<div>
					<h2>Never run out of space again</h2>
					<p class="muted">Simple plans that scale from personal projects to production teams.</p>
				</div>
				<div class="toggle" role="group" aria-label="Billing period">
					<button
						class="toggle__btn"
						class:toggle__btn--active={billing === 'monthly'}
						type="button"
						aria-pressed={billing === 'monthly'}
						on:click={() => (billing = 'monthly')}
					>
						Monthly
					</button>
					<button
						class="toggle__btn"
						class:toggle__btn--active={billing === 'yearly'}
						type="button"
						aria-pressed={billing === 'yearly'}
						on:click={() => (billing = 'yearly')}
					>
						Yearly
					</button>
				</div>
			</div>

			<div class="plans">
				<article class="plan">
					<h3>Free</h3>
					<p class="plan__price"><span class="plan__amt">$0</span><span class="plan__per">/month</span></p>
					<p class="plan__tier">Lite</p>
					<ul class="list">
						<li>5 GB storage</li>
						<li>Single device</li>
						<li>Community support</li>
					</ul>
					<a class="btn btn--soft" href="#contact">Choose plan</a>
				</article>

				<article class="plan">
					<h3>Standard</h3>
					<p class="plan__price"><span class="plan__amt">$1.39</span><span class="plan__per">/month</span></p>
					<p class="plan__tier">For everyday</p>
					<ul class="list">
						<li>200 GB storage</li>
						<li>3 devices</li>
						<li>Email support</li>
					</ul>
					<a class="btn btn--soft" href="#contact">Choose plan</a>
				</article>

				<article class="plan">
					<h3>1 TB Pro</h3>
					<p class="plan__price"><span class="plan__amt">$9.90</span><span class="plan__per">/month</span></p>
					<p class="plan__tier">For creators</p>
					<ul class="list">
						<li>1 TB storage</li>
						<li>Unlimited devices</li>
						<li>Priority support</li>
					</ul>
					<a class="btn btn--soft" href="#contact">Choose plan</a>
				</article>

				<article class="plan plan--featured" aria-label="Most popular plan">
					<div class="badge">Most popular</div>
					<h3>2 TB Elite</h3>
					<p class="plan__price"><span class="plan__amt">$19.80</span><span class="plan__per">/month</span></p>
					<p class="plan__tier">For teams</p>
					<ul class="list">
						<li>2 TB storage</li>
						<li>Team sharing</li>
						<li>SLA + audit logs</li>
					</ul>
					<a class="btn btn--primary btn--wide" href="#contact">Choose plan</a>
				</article>
			</div>
		</div>
	</section>

	<section id="roadmap" class="section section--roadmap">
		<div class="container roadmap">
			<div class="roadmap__head">
				<div>
					<h2>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do</h2>
				</div>
				<div class="roadmap__side">
					<p class="muted">Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do</p>
					<a class="btn btn--primary" href="#contact">Explain your Project</a>
				</div>
			</div>

			<div class="nowsoon">
				<div class="ns ns--now">
					<div class="ns__title">→ NOW</div>
					<ul class="ns__list">
						<li><span class="ns__icon" aria-hidden="true"></span> Lorem ipsum dolor sit amet</li>
						<li><span class="ns__icon" aria-hidden="true"></span> Lorem ipsum dolor sit amet</li>
						<li><span class="ns__icon" aria-hidden="true"></span> Lorem ipsum dolor sit amet</li>
					</ul>
					<div class="ns__foot">Lorem ipsum</div>
				</div>
				<div class="ns ns--soon">
					<div class="ns__title">→ SOON</div>
					<ul class="ns__list">
						<li><span class="ns__icon" aria-hidden="true"></span> Lorem ipsum dolor sit amet</li>
						<li><span class="ns__icon" aria-hidden="true"></span> Lorem ipsum dolor sit amet</li>
						<li><span class="ns__icon" aria-hidden="true"></span> Lorem ipsum dolor sit amet</li>
					</ul>
					<div class="ns__foot">Lorem ipsum  Lorem ipsum</div>
				</div>
			</div>
		</div>
	</section>

	<section id="contact" class="section section--contact">
		<div class="container contact">
			<div class="contact__copy">
				<h2>Get in <span class="accent">touch</span></h2>
				<p class="muted">
					Tell us what you’re building. We’ll help you choose the right plan and setup for your workflow.
				</p>

				<ul class="contact__info">
					<li><span class="icon" aria-hidden="true">☎</span> +1 234 054 546</li>
					<li><span class="icon" aria-hidden="true">✉</span> contact@cloudon.com</li>
				</ul>
			</div>

			<form class="form" on:submit|preventDefault aria-label="Contact form">
				<div class="grid">
					<label>
						<span class="sr-only">First name</span>
						<input placeholder="First Name" autocomplete="given-name" />
					</label>
					<label>
						<span class="sr-only">Last name</span>
						<input placeholder="Last Name" autocomplete="family-name" />
					</label>
					<label class="span-2">
						<span class="sr-only">Email address</span>
						<input placeholder="Email Address" type="email" autocomplete="email" />
					</label>
					<label>
						<span class="sr-only">Contact number</span>
						<input placeholder="Contact No" inputmode="tel" autocomplete="tel" />
					</label>
					<label>
						<span class="sr-only">Zip / postal</span>
						<input placeholder="Zip/Postal" autocomplete="postal-code" />
					</label>
					<label class="span-2">
						<span class="sr-only">Message</span>
						<textarea placeholder="Message" rows="5"></textarea>
					</label>
				</div>

				<button class="btn btn--primary" type="submit">Submit</button>
			</form>
		</div>

		<footer class="footer">
			<div class="container footer__inner">
				<div class="footer__brand">
					<div class="footer__logo">Cloudon</div>
					<p class="footer__muted">Lorem ipsum dolor sit amet consectetur adipisicing elit aliquam</p>
					<div class="social" aria-label="Social links">
						<a href="#contact" aria-label="X">X</a>
						<a href="#contact" aria-label="Instagram">IG</a>
						<a href="#contact" aria-label="LinkedIn">in</a>
					</div>
				</div>

				<div class="footer__cols" aria-label="Footer links">
					<div class="col">
						<div class="col__title">Quick Links</div>
						<a href="#home">Home</a>
						<a href="#about">About Us</a>
						<a href="#roadmap">Newsroom</a>
						<a href="#contact">FAQ’s</a>
					</div>
					<div class="col">
						<div class="col__title">Resources</div>
						<a href="#contact">Terms &amp; Conditions</a>
						<a href="#contact">Privacy Policy</a>
						<a href="#contact">Cookies</a>
						<a href="#contact">Data centre</a>
					</div>
				</div>
			</div>

			<div class="container footer__bottom">
				<span>Copyright @ cloudon.com 2026</span>
				<span class="footer__muted">All Rights Reserved</span>
			</div>
		</footer>
	</section>
</main>

<style>
	.section {
		padding: clamp(56px, 9vw, 110px) 0;
		scroll-margin-top: calc(var(--nav-h) + 16px);
	}

	.nav {
		position: sticky;
		top: 0;
		z-index: 10;
		height: var(--nav-h);
		background: #3c4041;
		border-bottom: 1px solid rgba(255, 255, 255, 0.06);
	}

	.nav__inner {
		height: 100%;
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 16px;
	}

	.brand {
		display: inline-flex;
		align-items: center;
		font-weight: 700;
		letter-spacing: 0.3px;
		color: rgba(255, 255, 255, 0.92);
	}

	.brand__text {
		text-transform: lowercase;
	}

	.nav__links {
		list-style: none;
		display: flex;
		gap: 22px;
		margin: 0;
		padding: 0;
		align-items: center;
		color: rgba(255, 255, 255, 0.8);
		font-weight: 550;
	}

	.nav__links a {
		opacity: 0.92;
	}

	.nav__links a.is-active {
		position: relative;
		color: rgba(255, 255, 255, 0.92);
	}

	.nav__links a.is-active::after {
		content: '';
		position: absolute;
		left: 0;
		right: 0;
		bottom: -10px;
		height: 2px;
		background: var(--accent);
		border-radius: 999px;
	}

	.container--wide {
		width: min(1320px, calc(100% - 32px));
		margin: 0 auto;
	}

	@media (min-width: 900px) {
		.container--wide {
			width: min(1320px, calc(100% - 48px));
		}
	}

	.nav__cta {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		height: 38px;
		padding: 0 14px;
		border-radius: 3px;
		background: rgba(255, 255, 255, 0.95);
		color: #111827;
		font-weight: 650;
		border: 1px solid rgba(0, 0, 0, 0.12);
	}

	.nav__cta:hover {
		text-decoration: none;
		background: #ffffff;
	}

	.nav__right {
		display: inline-flex;
		align-items: center;
		gap: 10px;
	}

	.nav__burger {
		display: none;
		width: 40px;
		height: 40px;
		border-radius: 12px;
		border: 1px solid rgba(255, 255, 255, 0.16);
		background: rgba(255, 255, 255, 0.08);
		cursor: pointer;
		padding: 10px;
	}

	.nav__burger span {
		display: block;
		height: 2px;
		border-radius: 999px;
		background: rgba(255, 255, 255, 0.92);
	}

	.nav__burger span + span {
		margin-top: 6px;
	}

	.nav__mobile {
		position: absolute;
		left: 0;
		right: 0;
		top: var(--nav-h);
		background: rgba(15, 17, 21, 0.92);
		border-bottom: 1px solid rgba(255, 255, 255, 0.12);
		backdrop-filter: saturate(180%) blur(12px);
	}

	.nav__mobileInner {
		padding: 14px 24px 18px;
		display: grid;
		gap: 10px;
	}

	.nav__mobileInner a {
		color: rgba(255, 255, 255, 0.9);
		font-weight: 650;
		padding: 10px 10px;
		border-radius: 12px;
		background: rgba(255, 255, 255, 0.06);
		border: 1px solid rgba(255, 255, 255, 0.1);
	}

	.nav__mobileInner a.is-active {
		background: rgba(246, 197, 111, 0.18);
		border-color: rgba(246, 197, 111, 0.35);
	}

	.nav__mobileInner a:hover {
		text-decoration: none;
		background: rgba(255, 255, 255, 0.1);
	}

	.section--hero {
		background: #3c4041;
		color: rgba(255, 255, 255, 0.92);
		padding: clamp(72px, 10vw, 128px) 0;
	}

	.hero {
		display: grid;
		grid-template-columns: 1.1fr 0.9fr;
		gap: clamp(26px, 4vw, 56px);
		align-items: center;
	}

	.eyebrow {
		display: inline-block;
		margin: 0 0 14px 0;
		padding: 7px 10px;
		border-radius: 999px;
		background: rgba(255, 255, 255, 0.08);
		border: 1px solid rgba(255, 255, 255, 0.12);
		color: rgba(255, 255, 255, 0.8);
		font-weight: 600;
	}

	h1 {
		margin: 0 0 14px 0;
		font-size: clamp(38px, 5vw, 60px);
		line-height: 1.06;
		letter-spacing: -0.02em;
	}

	h2 {
		margin: 0;
		font-size: clamp(28px, 3.2vw, 40px);
		letter-spacing: -0.02em;
	}

	h3 {
		margin: 0;
		font-size: 18px;
	}

	.lead {
		margin: 0 0 22px 0;
		max-width: 62ch;
		color: rgba(255, 255, 255, 0.78);
		font-size: 16.5px;
		line-height: 1.6;
	}

	.muted {
		margin: 10px 0 0 0;
		color: var(--muted);
		line-height: 1.6;
	}

	.hero__actions {
		display: flex;
		gap: 12px;
		flex-wrap: wrap;
		margin-top: 16px;
	}

	.btn {
		display: inline-flex;
		align-items: center;
		justify-content: center;
		gap: 10px;
		height: 44px;
		padding: 0 16px;
		border-radius: 12px;
		border: 1px solid transparent;
		font-weight: 650;
		cursor: pointer;
	}

	.btn:hover {
		text-decoration: none;
		transform: translateY(-1px);
	}

	.btn--primary {
		background: var(--accent);
		color: #171717;
		border-color: rgba(0, 0, 0, 0.08);
		box-shadow: 0 10px 30px rgba(246, 197, 111, 0.25);
	}

	.btn--primary:hover {
		background: var(--accent-strong);
	}

	.btn--ghost {
		background: rgba(255, 255, 255, 0.08);
		border-color: rgba(255, 255, 255, 0.16);
		color: rgba(255, 255, 255, 0.92);
	}

	.btn--ghost:hover {
		background: rgba(255, 255, 255, 0.12);
	}

	.btn--soft {
		background: rgba(17, 24, 39, 0.06);
		border-color: rgba(17, 24, 39, 0.12);
		color: #111827;
	}

	.btn--soft:hover {
		background: rgba(17, 24, 39, 0.08);
	}

	.btn--wide {
		width: 100%;
	}

	.hero__meta {
		display: flex;
		gap: 10px;
		flex-wrap: wrap;
		margin-top: 22px;
	}

	.pill {
		font-size: 13px;
		padding: 7px 10px;
		border-radius: 999px;
		background: rgba(255, 255, 255, 0.08);
		border: 1px solid rgba(255, 255, 255, 0.12);
		color: rgba(255, 255, 255, 0.78);
	}

	.hero__visual {
		display: flex;
		justify-content: flex-end;
	}

	.glass {
		width: min(420px, 100%);
		border-radius: 22px;
		background: linear-gradient(180deg, rgba(255, 255, 255, 0.12), rgba(255, 255, 255, 0.05));
		border: 1px solid rgba(255, 255, 255, 0.14);
		box-shadow: 0 30px 90px rgba(0, 0, 0, 0.5);
		padding: 18px;
	}

	.glass__title {
		color: rgba(255, 255, 255, 0.82);
		font-weight: 650;
		margin-bottom: 12px;
	}

	.glass__row {
		display: grid;
		grid-template-columns: 1.2fr 0.9fr 1.1fr;
		gap: 10px;
		margin-bottom: 14px;
	}

	.bar {
		height: 10px;
		border-radius: 999px;
		background: rgba(255, 255, 255, 0.12);
		overflow: hidden;
		position: relative;
	}

	.bar::after {
		content: '';
		position: absolute;
		left: 0;
		top: 0;
		bottom: 0;
		width: 55%;
		background: rgba(246, 197, 111, 0.7);
		border-radius: inherit;
	}

	.bar--b::after {
		width: 75%;
		background: rgba(255, 255, 255, 0.45);
	}

	.bar--c::after {
		width: 40%;
		background: rgba(246, 197, 111, 0.45);
	}

	.glass__grid {
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 10px;
	}

	.tile {
		aspect-ratio: 1 / 1;
		border-radius: 16px;
		background: rgba(255, 255, 255, 0.08);
		border: 1px solid rgba(255, 255, 255, 0.12);
	}

	.section--about {
		background: #f6c56f;
		padding-top: 0;
	}

	.about__header {
		padding-top: 10ch;
		max-width: 72ch;
	}

	.cards {
		margin-top: 28px;
		display: grid;
		grid-template-columns: repeat(3, 1fr);
		gap: 16px;
	}

	.card {
		background: rgba(246, 197, 111, 0);
		border: 1px solid rgba(17, 24, 39, 0.12);
		border-radius: var(--radius);
		padding: 18px 18px 16px;
		box-shadow: none;
	}

	.card__num {
		font-weight: 750;
		color: rgba(17, 24, 39, 0.6);
		margin-bottom: 12px;
	}

	.card p {
		margin: 10px 0 0 0;
		color: rgba(17, 24, 39, 0.78);
		line-height: 1.6;
	}

	.section--pricing {
		background: #ffffff;
	}

	.pricing__head {
		display: grid;
		grid-template-columns: 1fr auto;
		align-items: end;
		gap: 16px;
	}

	.toggle {
		display: inline-flex;
		border-radius: 999px;
		padding: 4px;
		background: rgba(17, 24, 39, 0.06);
		border: 1px solid rgba(17, 24, 39, 0.12);
	}

	.toggle__btn {
		border: 0;
		background: transparent;
		padding: 8px 12px;
		border-radius: 999px;
		font-weight: 650;
		cursor: pointer;
		color: rgba(17, 24, 39, 0.7);
	}

	.toggle__btn--active {
		background: var(--accent);
		color: #171717;
	}

	.plans {
		margin-top: 26px;
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 16px;
		align-items: stretch;
	}

	.plan {
		position: relative;
		border: 1px solid rgba(17, 24, 39, 0.12);
		border-radius: var(--radius);
		padding: 18px;
		background: #ffffff;
		box-shadow: 0 12px 50px rgba(0, 0, 0, 0.06);
		display: flex;
		flex-direction: column;
		gap: 10px;
	}

	.plan--featured {
		background: linear-gradient(180deg, rgba(246, 197, 111, 0.75), rgba(246, 197, 111, 0.25));
		border-color: rgba(17, 24, 39, 0.12);
		box-shadow: 0 22px 80px rgba(246, 197, 111, 0.25);
	}

	.badge {
		position: absolute;
		top: 14px;
		right: 14px;
		font-size: 11px;
		font-weight: 750;
		letter-spacing: 0.04em;
		text-transform: uppercase;
		background: rgba(17, 24, 39, 0.84);
		color: rgba(255, 255, 255, 0.92);
		padding: 6px 10px;
		border-radius: 999px;
	}

	.plan__price {
		margin: 2px 0 0 0;
		display: flex;
		align-items: baseline;
		gap: 6px;
	}

	.plan__amt {
		font-size: 30px;
		font-weight: 850;
		letter-spacing: -0.02em;
	}

	.plan__per {
		color: rgba(17, 24, 39, 0.65);
		font-weight: 650;
	}

	.plan__tier {
		margin: 0;
		color: rgba(17, 24, 39, 0.7);
		font-weight: 650;
	}

	.list {
		margin: 10px 0 0 0;
		padding-left: 18px;
		display: grid;
		gap: 8px;
		color: rgba(17, 24, 39, 0.78);
	}

	.section--roadmap {
		background: #ffffff;
	}

	.roadmap__head {
		display: flex;
		justify-content: space-between;
		gap: 18px;
		align-items: flex-start;
		flex-wrap: wrap;
	}

	.roadmap__side {
		display: flex;
		justify-content: space-between;
		width: 100%;
	}

	.roadmap__side .muted {
		margin: 10px;
	}

	.roadmap__side .btn {
		height: 40px;
		padding: 0 14px;
		border-radius: 10px;
	}

	.nowsoon {
		margin-top: 26px;
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 0;
		border-radius: var(--radius);
		overflow: hidden;
		box-shadow: 0 12px 50px rgba(0, 0, 0, 0.06);
	}

	.ns {
		padding: 28px;
		min-height: 320px;
		display: flex;
		flex-direction: column;
		justify-content: space-between;
		border: 1px solid rgba(17, 24, 39, 0.12);
	}

	.ns--now {
		background: rgba(243, 227, 207, 0.75);
	}

	.ns--soon {
		background: #3c4041;
		color: rgba(255, 255, 255, 0.92);
	}

	.ns__title {
		font-weight: 900;
		letter-spacing: -0.02em;
		font-size: 28px;
	}

	.ns__list {
		list-style: none;
		padding: 0;
		margin: 18px 0;
		display: grid;
		gap: 12px;
		color: rgba(17, 24, 39, 0.72);
	}

	.ns--soon .ns__list {
		color: rgba(255, 255, 255, 0.78);
	}

	.ns__icon {
		display: inline-block;
		width: 16px;
		height: 16px;
		border-radius: 999px;
		border: 2px solid rgba(17, 24, 39, 0.35);
		margin-right: 10px;
		vertical-align: -3px;
	}

	.ns--soon .ns__icon {
		border-color: rgba(255, 255, 255, 0.45);
	}

	.ns__foot {
		font-weight: 700;
		opacity: 0.7;
	}

	.section--contact {
		background: #f3e3cf;
		padding-bottom: 0;
	}

	.contact {
		display: grid;
		grid-template-columns: 0.9fr 1.1fr;
		gap: 26px;
		align-items: start;
	}

	.accent {
		color: rgba(224, 169, 73, 1);
	}

	.contact__info {
		margin: 18px 0 0 0;
		padding: 0;
		list-style: none;
		display: grid;
		gap: 10px;
		color: rgba(17, 24, 39, 0.8);
		font-weight: 650;
	}

	.icon {
		display: inline-flex;
		width: 22px;
		justify-content: center;
		opacity: 0.7;
		margin-right: 8px;
	}

	.form {
		background: rgba(255, 255, 255, 0.6);
		border: 1px solid rgba(17, 24, 39, 0.12);
		border-radius: var(--radius);
		padding: 18px;
		box-shadow: 0 14px 60px rgba(0, 0, 0, 0.09);
	}

	.grid {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 12px;
	}

	.span-2 {
		grid-column: span 2;
	}

	input,
	textarea {
		width: 100%;
		border-radius: 12px;
		border: 1px solid rgba(17, 24, 39, 0.18);
		background: rgba(255, 255, 255, 0.85);
		padding: 12px 12px;
		font: inherit;
		outline: none;
	}

	input:focus,
	textarea:focus {
		border-color: rgba(224, 169, 73, 0.6);
		box-shadow: 0 0 0 4px rgba(246, 197, 111, 0.25);
	}

	textarea {
		resize: vertical;
		min-height: 120px;
	}

	.form button {
		margin-top: 12px;
		width: 140px;
	}

	.footer {
		margin-top: clamp(48px, 7vw, 80px);
		background: #3c4041;
		color: rgba(255, 255, 255, 0.9);
		padding: 54px 0 24px;
	}

	.footer__inner {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 28px;
		align-items: start;
	}

	.footer__logo {
		font-weight: 850;
		font-size: 30px;
		letter-spacing: -0.02em;
	}

	.footer__muted {
		color: rgba(255, 255, 255, 0.66);
		margin: 12px 0 0 0;
		line-height: 1.6;
	}

	.social {
		display: flex;
		gap: 10px;
		margin-top: 14px;
	}

	.social a {
		width: 34px;
		height: 34px;
		border-radius: 10px;
		display: inline-flex;
		align-items: center;
		justify-content: center;
		background: rgba(246, 197, 111, 0.18);
		border: 1px solid rgba(246, 197, 111, 0.25);
	}

	.footer__cols {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 22px;
	}

	.col {
		display: grid;
		gap: 10px;
	}

	.col__title {
		color: rgba(246, 197, 111, 0.92);
		font-weight: 750;
		margin-bottom: 6px;
	}

	.col a {
		color: rgba(255, 255, 255, 0.75);
	}

	.footer__bottom {
		margin-top: 30px;
		padding-top: 18px;
		border-top: 1px solid rgba(255, 255, 255, 0.12);
		display: flex;
		gap: 12px;
		justify-content: space-between;
		flex-wrap: wrap;
		color: rgba(255, 255, 255, 0.7);
	}

	@media (max-width: 900px) {
		.nav__links {
			display: none;
		}

		.nav__burger {
			display: inline-flex;
			flex-direction: column;
			justify-content: center;
		}

		.hero {
			grid-template-columns: 1fr;
		}

		.hero__visual {
			justify-content: flex-start;
		}

		.cards {
			grid-template-columns: 1fr;
		}

		.pricing__head {
			grid-template-columns: 1fr;
			align-items: start;
		}

		.plans {
			grid-template-columns: 1fr;
		}

		.roadmap__side {
			flex-direction: column;
			align-items: flex-start;
			gap: 10px;
		}

		.nowsoon {
			grid-template-columns: 1fr;
		}

		.ns--now {
			border-right: 1px solid rgba(17, 24, 39, 0.12);
		}

		.ns--soon {
			border-left: 1px solid rgba(17, 24, 39, 0.12);
		}

		.contact {
			grid-template-columns: 1fr;
		}

		.footer__inner {
			grid-template-columns: 1fr;
		}

		.footer__cols {
			grid-template-columns: 1fr;
		}
	}
</style>
