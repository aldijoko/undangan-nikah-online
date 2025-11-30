<script>
	const loveStory = [
		{
			title: 'First Meeting',
			description: 'At the beginning of our acquaintance, we were in the same class when we were in college. He sent a private chat because he knew that we were from the same city. From there we got to know each other.'
		},
		{
			title: 'Two Become One',
			description: 'After getting closer when we met at the Chancellor\'s Cup, we started communicating and meeting up frequently. Then he expressed his feelings and said he wanted to commit'
		},
		{
			title: 'New Journey',
			description: 'Year after year passed and brought us closer, we became convinced that we were meant to be together. It wasn\'t easy for us to get to this point, but it was all worth it.'
		}
	];
</script>

<section class="love-story">
	<div class="container">
		<h2 class="section-title">Our Love Story</h2>
		<p class="verse">
			Above all, clothe yourselves with love, which binds everything together in perfect harmony. 
			And let the peace of Christ rule in your hearts, to which indeed you were called in the one body. 
			And be thankful.
		</p>
		<p class="verse-citation">Colossians 3:14-15</p>

		<div class="story-timeline">
			{#each loveStory as story, index}
				<div class="story-item">
					<div class="story-number">{index + 1}</div>
					<div class="story-content">
						<h3>{story.title}</h3>
						<p>{story.description}</p>
					</div>
				</div>
			{/each}
		</div>
	</div>
</section>

<style>
	.love-story {
		padding: 3rem 2rem;
		background: var(--white);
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

	.verse {
		text-align: center;
		font-size: 1.1rem;
		color: var(--text-light);
		line-height: 1.8;
		margin-bottom: 1rem;
		font-style: italic;
	}

	.verse-citation {
		text-align: center;
		font-size: 1rem;
		color: var(--primary-color);
		margin-bottom: 3rem;
		font-weight: 500;
	}

	.story-timeline {
		display: flex;
		flex-direction: column;
		gap: 2rem;
	}

	.story-item {
		display: flex;
		gap: 2rem;
		align-items: flex-start;
	}

	.story-number {
		width: 60px;
		height: 60px;
		border-radius: 50%;
		background: var(--primary-color);
		color: var(--white);
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 1.5rem;
		font-weight: 600;
		flex-shrink: 0;
		font-family: 'Playfair Display', serif;
	}

	.story-content {
		flex: 1;
		background: var(--bg-light);
		padding: 2rem;
		border-radius: 15px;
	}

	.story-content h3 {
		font-size: 1.5rem;
		color: var(--secondary-color);
		margin-bottom: 1rem;
		font-family: 'Playfair Display', serif;
	}

	.story-content p {
		color: var(--text-light);
		line-height: 1.8;
	}

	@media (max-width: 768px) {
		.section-title {
			font-size: 2rem;
		}

		.story-item {
			flex-direction: column;
			align-items: center;
			text-align: center;
		}

		.story-content {
			text-align: left;
		}
	}
</style>

