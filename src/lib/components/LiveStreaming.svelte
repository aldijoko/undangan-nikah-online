<script>
	function openLiveStream() {
		// Replace with actual live streaming URL
		const streamUrl = 'https://youtube.com/live/your-stream-id';
		window.open(streamUrl, '_blank');
	}
</script>

<section class="live-streaming">
	<div class="container">
		<h2 class="section-title">LIVE STREAMING</h2>
		<p class="section-subtitle">
			We invite those of you who cannot attend in person to join our special moment 
			through a virtual live streaming by clicking the following:
		</p>
		<button class="stream-btn" on:click={openLiveStream}>Live Streaming</button>
	</div>
</section>

<style>
	.live-streaming {
		padding: 3rem 2rem;
		background: var(--white);
		text-align: center;
	}

	.container {
		max-width: 600px;
		margin: 0 auto;
	}

	.section-title {
		font-size: 2.5rem;
		font-weight: 600;
		color: var(--secondary-color);
		margin-bottom: 1rem;
		font-family: 'Playfair Display', serif;
	}

	.section-subtitle {
		font-size: 1rem;
		color: var(--text-light);
		margin-bottom: 2rem;
		line-height: 1.6;
	}

	.stream-btn {
		background-color: var(--text-dark);
		color: var(--white);
		border: none;
		padding: 1rem 3rem;
		font-size: 1.1rem;
		border-radius: 50px;
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}

	.stream-btn:hover {
		background-color: var(--secondary-color);
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
	}

	@media (max-width: 768px) {
		.section-title {
			font-size: 2rem;
		}
	}
</style>

