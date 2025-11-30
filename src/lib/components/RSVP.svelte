<script>
	let name = '';
	let address = '';
	let willAttend = '';
	let guestAmount = '1';
	let submitted = false;

	function handleSubmit() {
		if (!name || !willAttend) {
			alert('Please fill in all required fields');
			return;
		}
		// Here you would typically send the data to a server
		console.log({ name, address, willAttend, guestAmount });
		submitted = true;
		setTimeout(() => {
			submitted = false;
			name = '';
			address = '';
			willAttend = '';
			guestAmount = '1';
		}, 3000);
	}
</script>

<section class="rsvp">
	<div class="container">
		<h2 class="section-title">RSVP FORM</h2>
		<p class="section-subtitle">
			Please help us prepare everything better by confirming your attendance at our wedding event with the following RSVP form:
		</p>

		{#if submitted}
			<div class="success-message">
				<p>Thank you for your RSVP! We look forward to seeing you.</p>
			</div>
		{:else}
			<form class="rsvp-form" on:submit|preventDefault={handleSubmit}>
				<div class="form-group">
					<label for="name">Name: *</label>
					<input type="text" id="name" bind:value={name} required />
				</div>

				<div class="form-group">
					<label for="address">Address:</label>
					<input type="text" id="address" bind:value={address} />
				</div>

				<div class="form-group">
					<label>Will you attend? *</label>
					<div class="radio-group">
						<label class="radio-label">
							<input type="radio" name="willAttend" value="Yes" bind:group={willAttend} required />
							<span>Yes</span>
						</label>
						<label class="radio-label">
							<input type="radio" name="willAttend" value="No" bind:group={willAttend} required />
							<span>No</span>
						</label>
					</div>
				</div>

				<div class="form-group">
					<label for="guestAmount">Amount of Guest:</label>
					<select id="guestAmount" bind:value={guestAmount}>
						<option value="1">1</option>
						<option value="2">2</option>
						<option value="3">3</option>
						<option value="4">4</option>
						<option value="5">5</option>
					</select>
				</div>

				<button type="submit" class="submit-btn">Submit</button>
			</form>
		{/if}
	</div>
</section>

<style>
	.rsvp {
		padding: 3rem 2rem;
		background: var(--white);
	}

	.container {
		max-width: 600px;
		margin: 0 auto;
	}

	.section-title {
		font-size: 2.5rem;
		font-weight: 600;
		color: var(--secondary-color);
		text-align: center;
		margin-bottom: 1rem;
		font-family: 'Playfair Display', serif;
	}

	.section-subtitle {
		text-align: center;
		font-size: 1rem;
		color: var(--text-light);
		margin-bottom: 2rem;
		line-height: 1.6;
	}

	.rsvp-form {
		background: var(--bg-light);
		padding: 2.5rem;
		border-radius: 15px;
		box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
	}

	.form-group {
		margin-bottom: 1.5rem;
	}

	.form-group label {
		display: block;
		margin-bottom: 0.5rem;
		font-size: 1.1rem;
		color: var(--text-dark);
		font-weight: 500;
	}

	.form-group input[type="text"],
	.form-group select {
		width: 100%;
		padding: 0.8rem;
		font-size: 1rem;
		border: 1px solid var(--border-color);
		border-radius: 8px;
		background: var(--white);
		color: var(--text-dark);
	}

	.form-group input[type="text"]:focus,
	.form-group select:focus {
		outline: none;
		border-color: var(--primary-color);
	}

	.radio-group {
		display: flex;
		gap: 2rem;
		margin-top: 0.5rem;
	}

	.radio-label {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		cursor: pointer;
	}

	.radio-label input[type="radio"] {
		width: auto;
		cursor: pointer;
	}

	.radio-label span {
		font-weight: normal;
	}

	.submit-btn {
		width: 100%;
		background-color: var(--text-dark);
		color: var(--white);
		border: none;
		padding: 1rem;
		font-size: 1.1rem;
		border-radius: 50px;
		letter-spacing: 0.1em;
		text-transform: uppercase;
		margin-top: 1rem;
	}

	.submit-btn:hover {
		background-color: var(--secondary-color);
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
	}

	.success-message {
		background: var(--accent-color);
		padding: 2rem;
		border-radius: 15px;
		text-align: center;
		color: var(--secondary-color);
		font-size: 1.2rem;
	}

	@media (max-width: 768px) {
		.rsvp-form {
			padding: 1.5rem;
		}

		.section-title {
			font-size: 2rem;
		}
	}
</style>

