<script>
	let showGiftModal = false;

	function copyToClipboard(text) {
		navigator.clipboard.writeText(text);
		alert('Copied to clipboard!');
	}

	function toggleGiftModal() {
		showGiftModal = !showGiftModal;
	}
</script>

<section class="wedding-gift">
	<div class="container">
		<h2 class="section-title">WEDDING GIFT</h2>
		<p class="section-subtitle">
			Your presence is a present in itself. But if you do wish to give us something else, 
			please tap the button down below for further information:
		</p>
		<button class="gift-btn" on:click={toggleGiftModal}>Wedding Gift</button>
	</div>
</section>

{#if showGiftModal}
	<div class="modal-overlay" on:click={toggleGiftModal}>
		<div class="modal-content" on:click|stopPropagation>
			<button class="close-btn" on:click={toggleGiftModal}>×</button>
			<h3>Wedding Gift</h3>
			<p class="modal-subtitle">Please send a gift via the following account number, digital wallet or shipping address:</p>
			
			<div class="gift-options">
				<div class="gift-option">
					<h4>Bank Transfer</h4>
					<div class="account-info">
						<p class="account-number">1234-5678-90</p>
						<p class="account-name">Nama pemilik rekening</p>
						<button class="copy-btn" on:click={() => copyToClipboard('1234-5678-90')}>Copy</button>
					</div>
					<div class="account-info">
						<p class="account-number">1234-5678-90</p>
						<p class="account-name">Nama pemilik rekening</p>
						<button class="copy-btn" on:click={() => copyToClipboard('1234-5678-90')}>Copy</button>
					</div>
				</div>

				<div class="gift-option">
					<h4>Digital Wallet</h4>
					<div class="account-info">
						<p class="account-number">08123456789</p>
						<p class="account-name">Nama pemilik akun</p>
						<button class="copy-btn" on:click={() => copyToClipboard('08123456789')}>Copy</button>
					</div>
				</div>

				<div class="gift-option">
					<h4>Shipping Address</h4>
					<div class="account-info">
						<p class="account-name"><strong>Nama penerima</strong></p>
						<p class="address">Address : Blossom Residence No 20 Jl. Angsana, Pademangan Timur, Kec. Pademangan, Kota Jkt Utara, DKI Jakarta 14410</p>
						<button class="copy-btn" on:click={() => copyToClipboard('Blossom Residence No 20 Jl. Angsana, Pademangan Timur, Kec. Pademangan, Kota Jkt Utara, DKI Jakarta 14410')}>Copy</button>
					</div>
				</div>
			</div>
		</div>
	</div>
{/if}

<style>
	.wedding-gift {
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

	.gift-btn {
		background-color: var(--text-dark);
		color: var(--white);
		border: none;
		padding: 1rem 3rem;
		font-size: 1.1rem;
		border-radius: 50px;
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}

	.gift-btn:hover {
		background-color: var(--secondary-color);
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
	}

	.modal-overlay {
		position: fixed;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background: rgba(0, 0, 0, 0.7);
		display: flex;
		align-items: center;
		justify-content: center;
		z-index: 1000;
		padding: 2rem;
	}

	.modal-content {
		background: var(--white);
		border-radius: 15px;
		padding: 3rem;
		max-width: 600px;
		width: 100%;
		max-height: 90vh;
		overflow-y: auto;
		position: relative;
	}

	.close-btn {
		position: absolute;
		top: 1rem;
		right: 1rem;
		background: none;
		border: none;
		font-size: 2rem;
		color: var(--text-light);
		cursor: pointer;
		width: 40px;
		height: 40px;
		display: flex;
		align-items: center;
		justify-content: center;
		border-radius: 50%;
	}

	.close-btn:hover {
		background: var(--bg-light);
		color: var(--text-dark);
	}

	.modal-content h3 {
		font-size: 2rem;
		color: var(--secondary-color);
		margin-bottom: 1rem;
		text-align: center;
		font-family: 'Playfair Display', serif;
	}

	.modal-subtitle {
		text-align: center;
		color: var(--text-light);
		margin-bottom: 2rem;
	}

	.gift-options {
		display: flex;
		flex-direction: column;
		gap: 2rem;
	}

	.gift-option h4 {
		font-size: 1.3rem;
		color: var(--secondary-color);
		margin-bottom: 1rem;
		font-family: 'Playfair Display', serif;
	}

	.account-info {
		background: var(--bg-light);
		padding: 1.5rem;
		border-radius: 10px;
		margin-bottom: 1rem;
	}

	.account-number {
		font-size: 1.3rem;
		font-weight: 600;
		color: var(--text-dark);
		margin-bottom: 0.5rem;
	}

	.account-name {
		color: var(--text-light);
		margin-bottom: 1rem;
	}

	.address {
		color: var(--text-light);
		margin-bottom: 1rem;
		line-height: 1.6;
	}

	.copy-btn {
		background-color: var(--primary-color);
		color: var(--white);
		border: none;
		padding: 0.5rem 1.5rem;
		border-radius: 25px;
		font-size: 0.9rem;
		text-transform: uppercase;
		letter-spacing: 0.1em;
	}

	.copy-btn:hover {
		background-color: var(--secondary-color);
	}

	@media (max-width: 768px) {
		.modal-content {
			padding: 2rem;
		}

		.section-title {
			font-size: 2rem;
		}
	}
</style>

