<script>
	let currentImageIndex = 0;
	
	const images = [
		{ src: 'https://images.unsplash.com/photo-1519741497674-611481863552?w=800', alt: 'Couple on beach' },
		{ src: 'https://images.unsplash.com/photo-1511285560929-80b456fea0bc?w=800', alt: 'Couple walking' },
		{ src: 'https://images.unsplash.com/photo-1519741497674-611481863552?w=800', alt: 'Couple sunset' },
		{ src: 'https://images.unsplash.com/photo-1511285560929-80b456fea0bc?w=800', alt: 'Couple holding hands' }
	];

	function nextImage() {
		currentImageIndex = (currentImageIndex + 1) % images.length;
	}

	function prevImage() {
		currentImageIndex = (currentImageIndex - 1 + images.length) % images.length;
	}
</script>

<section class="our-moments">
	<div class="container">
		<h2 class="section-title">Our Moments</h2>
		
		<div class="gallery">
			<div class="main-image">
				<button class="nav-btn prev" on:click={prevImage}>‹</button>
				<img src={images[currentImageIndex].src} alt={images[currentImageIndex].alt} />
				<button class="nav-btn next" on:click={nextImage}>›</button>
			</div>
			
			<div class="thumbnail-grid">
				{#each images as image, index}
					<button 
						class="thumbnail {index === currentImageIndex ? 'active' : ''}"
						on:click={() => currentImageIndex = index}
					>
						<img src={image.src} alt={image.alt} />
					</button>
				{/each}
			</div>
		</div>

		<button class="share-btn">Sharing Memories</button>
	</div>
</section>

<style>
	.our-moments {
		padding: 3rem 2rem;
		background: var(--bg-light);
	}

	.container {
		max-width: 800px;
		margin: 0 auto;
	}

	.section-title {
		font-size: 2.5rem;
		font-weight: 600;
		color: var(--secondary-color);
		text-align: center;
		margin-bottom: 2rem;
		font-family: 'Playfair Display', serif;
	}

	.gallery {
		margin-bottom: 2rem;
	}

	.main-image {
		position: relative;
		width: 100%;
		aspect-ratio: 4/3;
		border-radius: 15px;
		overflow: hidden;
		margin-bottom: 1rem;
		box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
	}

	.main-image img {
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	.nav-btn {
		position: absolute;
		top: 50%;
		transform: translateY(-50%);
		background: rgba(255, 255, 255, 0.8);
		border: none;
		width: 50px;
		height: 50px;
		border-radius: 50%;
		font-size: 2rem;
		color: var(--text-dark);
		cursor: pointer;
		display: flex;
		align-items: center;
		justify-content: center;
		transition: all 0.3s ease;
	}

	.nav-btn:hover {
		background: var(--white);
		transform: translateY(-50%) scale(1.1);
	}

	.nav-btn.prev {
		left: 1rem;
	}

	.nav-btn.next {
		right: 1rem;
	}

	.thumbnail-grid {
		display: grid;
		grid-template-columns: repeat(4, 1fr);
		gap: 0.5rem;
	}

	.thumbnail {
		aspect-ratio: 1;
		border-radius: 8px;
		overflow: hidden;
		border: 3px solid transparent;
		cursor: pointer;
		background: none;
		padding: 0;
		transition: all 0.3s ease;
	}

	.thumbnail.active {
		border-color: var(--primary-color);
	}

	.thumbnail:hover {
		transform: scale(1.05);
	}

	.thumbnail img {
		width: 100%;
		height: 100%;
		object-fit: cover;
	}

	.share-btn {
		width: 100%;
		background-color: var(--text-dark);
		color: var(--white);
		border: none;
		padding: 1rem;
		font-size: 1.1rem;
		border-radius: 50px;
		letter-spacing: 0.1em;
		text-transform: uppercase;
	}

	.share-btn:hover {
		background-color: var(--secondary-color);
		transform: translateY(-2px);
		box-shadow: 0 4px 12px rgba(0, 0, 0, 0.2);
	}

	@media (max-width: 768px) {
		.section-title {
			font-size: 2rem;
		}

		.thumbnail-grid {
			grid-template-columns: repeat(2, 1fr);
		}
	}
</style>

