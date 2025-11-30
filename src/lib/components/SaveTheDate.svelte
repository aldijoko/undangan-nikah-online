<script>
	import { onMount } from 'svelte';

	let days = 0;
	let hours = 0;
	let minutes = 0;
	let seconds = 0;

	const weddingDate = new Date('2025-01-26T15:00:00').getTime();

	function updateCountdown() {
		const now = new Date().getTime();
		const distance = weddingDate - now;

		if (distance > 0) {
			days = Math.floor(distance / (1000 * 60 * 60 * 24));
			hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
			minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));
			seconds = Math.floor((distance % (1000 * 60)) / 1000);
		} else {
			days = 0;
			hours = 0;
			minutes = 0;
			seconds = 0;
		}
	}

	onMount(() => {
		updateCountdown();
		const interval = setInterval(updateCountdown, 1000);
		return () => clearInterval(interval);
	});

	function addToCalendar() {
		const startDate = '20250126T150000';
		const endDate = '20250126T170000';
		const title = encodeURIComponent('Irvando & Nathalia Wedding');
		const details = encodeURIComponent('Wedding Ceremony');
		const location = encodeURIComponent('Gereja St. Petrus Purwosari, Surakarta');
		const calendarUrl = `https://calendar.google.com/calendar/render?action=TEMPLATE&text=${title}&dates=${startDate}/${endDate}&details=${details}&location=${location}`;
		window.open(calendarUrl, '_blank');
	}
</script>

<section class="save-the-date">
	<div class="container">
		<h2 class="section-title">Save The Date</h2>
		<p class="date-text">Sunday, January 26th 2025</p>
		
		<div class="countdown">
			<div class="countdown-item">
				<div class="countdown-value">{days.toString().padStart(2, '0')}</div>
				<div class="countdown-label">Days</div>
			</div>
			<div class="countdown-item">
				<div class="countdown-value">{hours.toString().padStart(2, '0')}</div>
				<div class="countdown-label">Hours</div>
			</div>
			<div class="countdown-item">
				<div class="countdown-value">{minutes.toString().padStart(2, '0')}</div>
				<div class="countdown-label">Minutes</div>
			</div>
			<div class="countdown-item">
				<div class="countdown-value">{seconds.toString().padStart(2, '0')}</div>
				<div class="countdown-label">Seconds</div>
			</div>
		</div>

		<button class="calendar-btn" on:click={addToCalendar}>Add to calendar</button>
	</div>
</section>

<style>
	.save-the-date {
		padding: 5rem 2rem;
		background: var(--white);
		text-align: center;
	}

	.container {
		max-width: 1000px;
		margin: 0 auto;
	}

	.section-title {
		font-size: 3rem;
		font-weight: 600;
		color: var(--secondary-color);
		margin-bottom: 1rem;
		font-family: 'Playfair Display', serif;
	}

	.date-text {
		font-size: 1.5rem;
		color: var(--text-light);
		margin-bottom: 3rem;
	}

	.countdown {
		display: flex;
		justify-content: center;
		gap: 2rem;
		margin-bottom: 3rem;
		flex-wrap: wrap;
	}

	.countdown-item {
		text-align: center;
		min-width: 120px;
	}

	.countdown-value {
		font-size: 3.5rem;
		font-weight: 600;
		color: var(--primary-color);
		font-family: 'Playfair Display', serif;
		line-height: 1;
		margin-bottom: 0.5rem;
	}

	.countdown-label {
		font-size: 1rem;
		color: var(--text-light);
		text-transform: uppercase;
		letter-spacing: 0.1em;
	}

	.calendar-btn {
		background-color: var(--text-dark);
		color: var(--white);
		border: none;
		padding: 0.8rem 2rem;
		font-size: 1rem;
		border-radius: 50px;
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}

	.calendar-btn:hover {
		background-color: var(--secondary-color);
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
	}

	@media (max-width: 768px) {
		.countdown {
			gap: 1rem;
		}

		.countdown-item {
			min-width: 80px;
		}

		.countdown-value {
			font-size: 2.5rem;
		}

		.section-title {
			font-size: 2rem;
		}
	}
</style>

