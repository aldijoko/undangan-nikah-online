<script>
	import Hero from '../lib/components/Hero.svelte';
	import SaveTheDate from '../lib/components/SaveTheDate.svelte';
	import WeddingEvent from '../lib/components/WeddingEvent.svelte';
	import RSVP from '../lib/components/RSVP.svelte';
	import WeddingGift from '../lib/components/WeddingGift.svelte';
	import LiveStreaming from '../lib/components/LiveStreaming.svelte';
	import OurMoments from '../lib/components/OurMoments.svelte';
	import LoveStory from '../lib/components/LoveStory.svelte';
	import BestWishes from '../lib/components/BestWishes.svelte';
	import QRCheckIn from '../lib/components/QRCheckIn.svelte';
	import Footer from '../lib/components/Footer.svelte';
</script>

<div class="wedding-invitation">
	<Hero />
	<SaveTheDate />
	<WeddingEvent />
	<div class="two-column-section">
		<div class="column">
			<RSVP />
			<WeddingGift />
			<LiveStreaming />
		</div>
		<div class="column">
			<OurMoments />
			<LoveStory />
			<QRCheckIn />
		</div>
	</div>
	<BestWishes />
	<Footer />
</div>

<style>
	.wedding-invitation {
		width: 100%;
		min-height: 100vh;
	}

	.two-column-section {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 2rem;
		padding: 4rem 2rem;
		max-width: 1400px;
		margin: 0 auto;
	}

	.column {
		display: flex;
		flex-direction: column;
		gap: 3rem;
	}

	@media (max-width: 968px) {
		.two-column-section {
			grid-template-columns: 1fr;
			padding: 2rem 1rem;
		}
	}
</style>

