<script>
	import logo from '$lib/assets/logo.svg';
</script>

<nav class="flex bg-gray-800 px-4 py-2 text-white">
	<!-- Logo -->
	<div class="mr-16 flex items-center">
		<img class="w-24" src={logo} alt="FF" width="96" height="52" />
	</div>

	<!-- Navigation links -->
	<ul class="flex items-center space-x-4">
		<li><a href="/">Home</a></li>
		<li><a href="/movies">Movies</a></li>
		<li><a href="/shows">Shows</a></li>
	</ul>
</nav>
