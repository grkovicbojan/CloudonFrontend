<script lang="ts">
	type Company = {
		key: 'cloudflare' | 'backblaze' | 'quic' | 'turso' | 'rust';
		label: string;
	};

	const companies: Company[] = [
		{ key: 'cloudflare', label: 'Cloudflare' },
		{ key: 'backblaze', label: 'Backblaze' },
		{ key: 'quic', label: 'QUIC' },
		{ key: 'turso', label: 'Turso' },
		{ key: 'rust', label: 'Rust' }
	];
</script>

<div class="logos" aria-label="Collaborating companies">
	<div class="logos__inner container--wide">
		{#each companies as c}
			<div class="logo" aria-label={c.label} title={c.label}>
				{#if c.key === 'cloudflare'}
					<svg viewBox="0 0 64 24" aria-hidden="true">
						<path d="M20 18H9.5a6.5 6.5 0 0 1 0-13c.9 0 1.8.2 2.6.5A8.5 8.5 0 0 1 28.6 8H30a6 6 0 1 1 0 12H20z" />
						<path d="M44.5 18H26a6 6 0 1 1 0-12h2.2A8 8 0 0 1 43 9h1.5a4.5 4.5 0 1 1 0 9z" opacity=".55" />
					</svg>
				{:else if c.key === 'backblaze'}
					<svg viewBox="0 0 64 24" aria-hidden="true">
						<path
							d="M29 19c-5.2-1.1-9-4.4-9-8.6C20 6.2 23.6 3 28 3c2.7 0 5.2 1.1 6.8 2.9C36 4.6 38 4 40.2 4c4.8 0 8.8 3.2 8.8 7.2 0 4.3-4.6 7.7-10.8 7.7H29z"
						/>
						<path d="M29 19c-3.4-2.3-5.1-5.1-5.1-8.2 0-2.1.8-4 2.1-5.5" opacity=".55" />
					</svg>
				{:else if c.key === 'quic'}
					<svg viewBox="0 0 64 24" aria-hidden="true">
						<path d="M12 6h24l-6 6 6 6H12l6-6-6-6z" />
						<path d="M42 6h10v12H42z" opacity=".55" />
					</svg>
				{:else if c.key === 'turso'}
					<svg viewBox="0 0 64 24" aria-hidden="true">
						<path d="M32 4c8.3 0 15 3.1 15 7s-6.7 7-15 7S17 14.9 17 11s6.7-7 15-7z" />
						<path d="M23 12h18" opacity=".55" />
						<path d="M26 15c2.2 1.1 4 1.6 6 1.6s3.8-.5 6-1.6" opacity=".55" />
					</svg>
				{:else}
					<svg viewBox="0 0 64 24" aria-hidden="true">
						<path d="M20 17V7h4l8 10V7h4v10h-4L24 7v10h-4z" />
						<path d="M44 7h4v10h-4z" opacity=".55" />
					</svg>
				{/if}
				<span class="logo__text">{c.label}</span>
			</div>
		{/each}
	</div>
</div>

<style>
	.logos {
		background: rgba(255, 255, 255, 0.95);
		border-bottom: 1px solid rgba(17, 24, 39, 0.1);
		padding: 18px 0;
	}

	.logos__inner {
		display: flex;
		justify-content: space-between;
		gap: 18px;
		flex-wrap: wrap;
		align-items: center;
	}

	.logo {
		display: inline-flex;
		align-items: center;
		gap: 10px;
		color: rgba(17, 24, 39, 0.5);
	}

	.logo svg {
		width: 42px;
		height: 18px;
		fill: currentColor;
	}

	.logo__text {
		font-weight: 800;
		letter-spacing: 0.04em;
		text-transform: uppercase;
		font-size: 14px;
	}

	@media (max-width: 540px) {
		.logo__text {
			font-size: 12px;
		}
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
</style>

