<script>
	function downloadQR() {
		// Generate or download QR code
		// This would typically generate a QR code with guest information
		alert('QR Code download functionality would be implemented here');
	}
</script>

<section class="qr-checkin">
	<div class="container">
		<h2 class="section-title">QR CHECK-IN</h2>
		<p class="section-subtitle">
			Show the QR code for checking in to the location for the officer to scan it because 
			the data is integrated with the digital guestbook system.
		</p>
		
		<div class="qr-container">
			<div class="qr-code">
				<!-- QR Code placeholder - in production, this would be generated dynamically -->
				<div class="qr-placeholder">
					<div class="qr-grid">
						{#each Array(25) as _, i}
							<div class="qr-square"></div>
						{/each}
					</div>
				</div>
			</div>
			<p class="qr-text">Scan this QR code at the event location</p>
		</div>

		<button class="download-btn" on:click={downloadQR}>Download QR</button>
	</div>
</section>

<style>
	.qr-checkin {
		padding: 3rem 2rem;
		background: var(--bg-light);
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

	.qr-container {
		background: var(--white);
		padding: 2rem;
		border-radius: 15px;
		margin-bottom: 2rem;
		box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
	}

	.qr-code {
		display: flex;
		justify-content: center;
		margin-bottom: 1rem;
	}

	.qr-placeholder {
		width: 250px;
		height: 250px;
		background: var(--white);
		border: 2px solid var(--text-dark);
		padding: 1rem;
	}

	.qr-grid {
		display: grid;
		grid-template-columns: repeat(5, 1fr);
		gap: 2px;
		width: 100%;
		height: 100%;
	}

	.qr-square {
		background: var(--text-dark);
	}

	.qr-square:nth-child(odd) {
		background: var(--white);
	}

	.qr-text {
		color: var(--text-light);
		font-size: 0.9rem;
		margin-top: 1rem;
	}

	.download-btn {
		background-color: var(--text-dark);
		color: var(--white);
		border: none;
		padding: 1rem 3rem;
		font-size: 1.1rem;
		border-radius: 50px;
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}

	.download-btn:hover {
		background-color: var(--secondary-color);
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
	}

	@media (max-width: 768px) {
		.section-title {
			font-size: 2rem;
		}

		.qr-placeholder {
			width: 200px;
			height: 200px;
		}
	}
</style>

