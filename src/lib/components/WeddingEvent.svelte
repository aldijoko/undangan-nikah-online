<script>
	function viewLocation(type) {
		let url = '';
		if (type === 'ceremony') {
			url = 'https://www.google.com/maps/search/?api=1&query=Gereja+St.+Petrus+Purwosari+Surakarta';
		} else {
			url = 'https://www.google.com/maps/search/?api=1&query=Hotel+Dana+Solo+Surakarta';
		}
		window.open(url, '_blank');
	}
</script>

<section class="wedding-event">
	<div class="container">
		<h2 class="section-title">Wedding Event</h2>
		<p class="section-subtitle">
			By the grace of God, we are pleased to announce our wedding to you, our family, and our friends. 
			We request the honor of your presence on our special day.
		</p>

		<div class="events-grid">
			<div class="event-card">
				<div class="event-icon">💒</div>
				<h3 class="event-title">Holy Matrimony</h3>
				<p class="event-day">Sunday</p>
				<p class="event-date">JANUARY, 26th 2025</p>
				<p class="event-time">15.00 – 17.00 WIB</p>
				<div class="event-location">
					<p><strong>Gereja St. Petrus Purwosari</strong></p>
					<p>Slamet Riyadi St No.370, Penumping, Laweyan, Surakarta City, Central Java 57141</p>
				</div>
				<button class="location-btn" on:click={() => viewLocation('ceremony')}>View Location</button>
			</div>

			<div class="event-card">
				<div class="event-icon">🎉</div>
				<h3 class="event-title">Reception</h3>
				<p class="event-day">Sunday</p>
				<p class="event-date">JANUARY, 26th 2025</p>
				<p class="event-time">18.00 – 20.00 WIB</p>
				<div class="event-location">
					<p><strong>Hotel Dana Solo</strong></p>
					<p>Slamet Riyadi St No.286, Sriwedari, Laweyan, Surakarta City, Central Java 57141</p>
				</div>
				<button class="location-btn" on:click={() => viewLocation('reception')}>View Location</button>
			</div>
		</div>
	</div>
</section>

<style>
	.wedding-event {
		padding: 5rem 2rem;
		background: var(--bg-light);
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
		font-size: 1.2rem;
		color: var(--text-light);
		max-width: 800px;
		margin: 0 auto 3rem;
		line-height: 1.8;
	}

	.events-grid {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
		gap: 3rem;
	}

	.event-card {
		background: var(--white);
		padding: 3rem;
		border-radius: 15px;
		text-align: center;
		box-shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
		transition: transform 0.3s ease, box-shadow 0.3s ease;
	}

	.event-card:hover {
		transform: translateY(-5px);
		box-shadow: 0 15px 40px rgba(0, 0, 0, 0.12);
	}

	.event-icon {
		font-size: 3rem;
		margin-bottom: 1rem;
	}

	.event-title {
		font-size: 2rem;
		font-weight: 600;
		color: var(--secondary-color);
		margin-bottom: 1rem;
		font-family: 'Playfair Display', serif;
	}

	.event-day {
		font-size: 1.2rem;
		color: var(--text-light);
		margin-bottom: 0.5rem;
	}

	.event-date {
		font-size: 1.5rem;
		font-weight: 600;
		color: var(--text-dark);
		margin-bottom: 0.5rem;
		letter-spacing: 0.1em;
	}

	.event-time {
		font-size: 1.3rem;
		color: var(--primary-color);
		margin-bottom: 2rem;
		font-weight: 500;
	}

	.event-location {
		margin-bottom: 2rem;
		line-height: 1.8;
	}

	.event-location p {
		margin-bottom: 0.5rem;
		color: var(--text-light);
	}

	.event-location strong {
		color: var(--text-dark);
		font-size: 1.1rem;
	}

	.location-btn {
		background-color: var(--text-dark);
		color: var(--white);
		border: none;
		padding: 0.8rem 2rem;
		font-size: 1rem;
		border-radius: 50px;
		letter-spacing: 0.1em;
		text-transform: uppercase;
		width: 100%;
	}

	.location-btn:hover {
		background-color: var(--secondary-color);
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
	}

	@media (max-width: 768px) {
		.events-grid {
			grid-template-columns: 1fr;
		}

		.event-card {
			padding: 2rem;
		}

		.section-title {
			font-size: 2rem;
		}
	}
</style>

