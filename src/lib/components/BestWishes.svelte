<script>
	let name = '';
	let message = '';
	let confirmation = '';
	let wishes = [
		{ name: 'John Doe', message: 'Congratulations! Wishing you both a lifetime of happiness!', date: '2024-01-15' },
		{ name: 'Jane Smith', message: 'May your love grow stronger with each passing day.', date: '2024-01-16' }
	];

	function submitWish() {
		if (!name || !message || !confirmation) {
			alert('Please fill in all required fields');
			return;
		}
		
		const newWish = {
			name,
			message,
			date: new Date().toISOString().split('T')[0]
		};
		
		wishes = [newWish, ...wishes];
		name = '';
		message = '';
		confirmation = '';
	}
</script>

<section class="best-wishes">
	<div class="container">
		<h2 class="section-title">Best Wishes</h2>
		<p class="section-subtitle">
			Leave us your beautiful wishes and most sincere prayers here as we are so excited 
			to embark on this new journey together:
		</p>

		<div class="wishes-content">
			<div class="wishes-form-container">
				<form class="wishes-form" on:submit|preventDefault={submitWish}>
					<div class="form-group">
						<label for="wish-name">Name: *</label>
						<input type="text" id="wish-name" bind:value={name} required minlength="2" />
					</div>

					<div class="form-group">
						<label for="wish-message">Message: *</label>
						<textarea id="wish-message" bind:value={message} required rows="4"></textarea>
					</div>

					<div class="form-group">
						<label for="confirmation">Konfirmasi Kehadiran: *</label>
						<select id="confirmation" bind:value={confirmation} required>
							<option value="">Silahkan pilih konfirmasi kehadiran</option>
							<option value="Hadir">Hadir</option>
							<option value="Tidak hadir">Tidak hadir</option>
						</select>
					</div>

					<p class="form-note">*Mohon maaf! Khusus untuk tamu undangan</p>
					<p class="form-note">*2 characters minimum.</p>

					<button type="submit" class="submit-btn">Submit</button>
				</form>
			</div>

			<div class="wishes-list">
				<h3 class="wishes-count">{wishes.length} Ucapan</h3>
				<div class="wishes-items">
					{#each wishes as wish}
						<div class="wish-item">
							<div class="wish-header">
								<h4>{wish.name}</h4>
								<span class="wish-date">{wish.date}</span>
							</div>
							<p class="wish-message">{wish.message}</p>
						</div>
					{/each}
				</div>
			</div>
		</div>
	</div>
</section>

<style>
	.best-wishes {
		padding: 5rem 2rem;
		background: var(--white);
	}

	.container {
		max-width: 1200px;
		margin: 0 auto;
	}

	.section-title {
		font-size: 3rem;
		font-weight: 600;
		color: var(--secondary-color);
		text-align: center;
		margin-bottom: 1rem;
		font-family: 'Playfair Display', serif;
	}

	.section-subtitle {
		text-align: center;
		font-size: 1.1rem;
		color: var(--text-light);
		margin-bottom: 3rem;
		line-height: 1.8;
	}

	.wishes-content {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 3rem;
	}

	.wishes-form-container {
		background: var(--bg-light);
		padding: 2.5rem;
		border-radius: 15px;
		box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
	}

	.wishes-form {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.form-group {
		display: flex;
		flex-direction: column;
	}

	.form-group label {
		margin-bottom: 0.5rem;
		font-size: 1rem;
		color: var(--text-dark);
		font-weight: 500;
	}

	.form-group input,
	.form-group textarea,
	.form-group select {
		padding: 0.8rem;
		font-size: 1rem;
		border: 1px solid var(--border-color);
		border-radius: 8px;
		background: var(--white);
		color: var(--text-dark);
		font-family: 'Cormorant Garamond', serif;
	}

	.form-group input:focus,
	.form-group textarea:focus,
	.form-group select:focus {
		outline: none;
		border-color: var(--primary-color);
	}

	.form-note {
		font-size: 0.85rem;
		color: var(--text-light);
		margin: -0.5rem 0;
	}

	.submit-btn {
		background-color: var(--text-dark);
		color: var(--white);
		border: none;
		padding: 1rem;
		font-size: 1.1rem;
		border-radius: 50px;
		letter-spacing: 0.1em;
		text-transform: uppercase;
		margin-top: 0.5rem;
	}

	.submit-btn:hover {
		background-color: var(--secondary-color);
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
	}

	.wishes-list {
		background: var(--bg-light);
		padding: 2.5rem;
		border-radius: 15px;
		box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
		max-height: 600px;
		overflow-y: auto;
	}

	.wishes-count {
		font-size: 1.5rem;
		color: var(--secondary-color);
		margin-bottom: 2rem;
		font-family: 'Playfair Display', serif;
	}

	.wishes-items {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.wish-item {
		background: var(--white);
		padding: 1.5rem;
		border-radius: 10px;
	}

	.wish-header {
		display: flex;
		justify-content: space-between;
		align-items: center;
		margin-bottom: 0.5rem;
	}

	.wish-header h4 {
		font-size: 1.2rem;
		color: var(--secondary-color);
		font-family: 'Playfair Display', serif;
	}

	.wish-date {
		font-size: 0.9rem;
		color: var(--text-light);
	}

	.wish-message {
		color: var(--text-light);
		line-height: 1.6;
	}

	@media (max-width: 968px) {
		.wishes-content {
			grid-template-columns: 1fr;
		}

		.section-title {
			font-size: 2rem;
		}
	}
</style>

