<script>
	let guestName = 'Guest Name';
	let isInvitationOpen = false;

	function openInvitation() {
		isInvitationOpen = true;
		window.scrollTo({ top: 0, behavior: 'smooth' });
	}
</script>

<section class="hero">
	<div class="hero-content">
		<div class="hero-text">
			<h1 class="main-title">The Wedding Of</h1>
			<div class="couple-names">
				<h2 class="name">Irvando</h2>
				<span class="ampersand">&</span>
				<h2 class="name">Nathalia</h2>
			</div>
			<p class="greeting">Dear,</p>
			<p class="guest-name">{guestName}</p>
			{#if !isInvitationOpen}
				<button class="open-btn" on:click={openInvitation}>Open Invitation</button>
			{/if}
		</div>
		<div class="hero-image">
			<div class="invitation-card">
				<div class="card-frame">
					<div class="card-content">
						<h3>The Wedding Of</h3>
						<h4>Irvando</h4>
						<span class="card-ampersand">and</span>
						<h4>Nathalia</h4>
						<p class="card-date">26 . 01 . 25</p>
					</div>
				</div>
			</div>
		</div>
	</div>
</section>

<style>
	.hero {
		min-height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		background: linear-gradient(135deg, #f5e6d3 0%, #e8d5c4 100%);
		padding: 2rem;
		position: relative;
		overflow: hidden;
	}

	.hero::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background-image: 
			radial-gradient(circle at 20% 50%, rgba(212, 175, 140, 0.1) 0%, transparent 50%),
			radial-gradient(circle at 80% 80%, rgba(139, 115, 85, 0.1) 0%, transparent 50%);
		pointer-events: none;
	}

	.hero-content {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 4rem;
		max-width: 1400px;
		width: 100%;
		align-items: center;
		position: relative;
		z-index: 1;
	}

	.hero-text {
		text-align: center;
		color: var(--text-dark);
	}

	.main-title {
		font-size: 2rem;
		font-weight: 400;
		letter-spacing: 0.2em;
		margin-bottom: 2rem;
		color: var(--secondary-color);
	}

	.couple-names {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 1rem;
		margin-bottom: 3rem;
	}

	.name {
		font-size: 4.5rem;
		font-weight: 600;
		font-family: 'Great Vibes', cursive;
		color: var(--secondary-color);
		line-height: 1.2;
	}

	.ampersand {
		font-size: 2rem;
		font-family: 'Great Vibes', cursive;
		color: var(--primary-color);
		margin: -0.5rem 0;
	}

	.greeting {
		font-size: 1.5rem;
		margin-top: 2rem;
		color: var(--text-light);
	}

	.guest-name {
		font-size: 1.8rem;
		font-weight: 500;
		margin-bottom: 2rem;
		color: var(--text-dark);
	}

	.open-btn {
		background-color: var(--text-dark);
		color: var(--white);
		border: none;
		padding: 1rem 3rem;
		font-size: 1.1rem;
		border-radius: 50px;
		letter-spacing: 0.1em;
		text-transform: uppercase;
		margin-top: 2rem;
	}

	.open-btn:hover {
		background-color: var(--secondary-color);
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
	}

	.hero-image {
		display: flex;
		justify-content: center;
		align-items: center;
	}

	.invitation-card {
		position: relative;
		width: 100%;
		max-width: 500px;
		aspect-ratio: 3/4;
	}

	.card-frame {
		width: 100%;
		height: 100%;
		background: linear-gradient(135deg, #f0f0f0 0%, #e8e8e8 100%);
		border-radius: 20px;
		padding: 3rem;
		position: relative;
		box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
		overflow: hidden;
	}

	.card-frame::before {
		content: '';
		position: absolute;
		top: 0;
		left: 0;
		right: 0;
		bottom: 0;
		background-image: 
			url("data:image/svg+xml,%3Csvg width='100' height='100' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0 0h100v100H0z' fill='%23f5f5f5'/%3E%3Cpath d='M20 20 L80 20 L80 80 L20 80 Z' fill='none' stroke='%23ddd' stroke-width='0.5'/%3E%3C/svg%3E");
		opacity: 0.3;
		background-size: 200px 200px;
	}

	.card-content {
		position: relative;
		z-index: 1;
		text-align: center;
		height: 100%;
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		gap: 1rem;
	}

	.card-content h3 {
		font-size: 1.2rem;
		font-weight: 400;
		letter-spacing: 0.2em;
		color: var(--text-light);
		margin-bottom: 1rem;
	}

	.card-content h4 {
		font-size: 3rem;
		font-weight: 600;
		font-family: 'Playfair Display', serif;
		color: var(--secondary-color);
		line-height: 1.2;
	}

	.card-ampersand {
		font-size: 1.5rem;
		font-family: 'Great Vibes', cursive;
		color: var(--primary-color);
		margin: 0.5rem 0;
	}

	.card-date {
		font-size: 1.8rem;
		font-weight: 500;
		color: var(--text-dark);
		letter-spacing: 0.1em;
		margin-top: 1rem;
	}

	@media (max-width: 968px) {
		.hero-content {
			grid-template-columns: 1fr;
			gap: 2rem;
		}

		.name {
			font-size: 3rem;
		}

		.card-content h4 {
			font-size: 2rem;
		}
	}
</style>

