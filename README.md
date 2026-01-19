<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jaguar Velocity Visions</title>
    <link rel="stylesheet" href="style.css">
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/feather-icons/dist/feather.min.js"></script>
    <script src="https://unpkg.com/feather-icons"></script>
    <script src="components/navbar.js"></script>
    <script src="components/footer.js"></script>
</head>
<body class="bg-gray-100">
    <custom-navbar></custom-navbar>
    
    <main class="container mx-auto px-4 py-8">
        <!-- Hero Section -->
        <section class="hero bg-gradient-to-r from-gray-900 to-gray-800 rounded-3xl p-12 mb-16 text-white">
            <div class="max-w-2xl">
                <h1 class="text-5xl font-bold mb-6">Experience Jaguar's <span class="text-yellow-400">Unrivaled Performance</span></h1>
                <p class="text-xl mb-8">Discover the perfect blend of British luxury and thrilling performance in our latest models.</p>
                <div class="flex gap-4">
                    <a href="#models" class="bg-yellow-500 hover:bg-yellow-600 text-gray-900 font-bold py-3 px-6 rounded-full transition duration-300">Explore Models</a>
                    <a href="#test-drive" class="border-2 border-white hover:bg-white hover:text-gray-900 font-bold py-3 px-6 rounded-full transition duration-300">Book Test Drive</a>
                </div>
            </div>
        </section>

        <!-- Featured Models -->
        <section id="models" class="mb-16">
            <h2 class="text-3xl font-bold mb-8 text-center">Our Legendary Lineup</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- Model 1 -->
                <div class="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition duration-300">
                    <img src="http://static.photos/automotive/1200x630/1" alt="Jaguar F-Type" class="w-full h-64 object-cover">
                    <div class="p-6">
                        <h3 class="text-2xl font-bold mb-2">F-Type</h3>
                        <p class="text-gray-600 mb-4">The ultimate sports car with breathtaking design and exhilarating performance.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-xl font-bold">From $61,600</span>
                            <a href="#" class="text-yellow-600 hover:text-yellow-700 font-semibold flex items-center">
                                Details <i data-feather="arrow-right" class="ml-2 w-4 h-4"></i>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Model 2 -->
                <div class="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition duration-300">
                    <img src="http://static.photos/automotive/1200x630/2" alt="Jaguar XF" class="w-full h-64 object-cover">
                    <div class="p-6">
                        <h3 class="text-2xl font-bold mb-2">XF</h3>
                        <p class="text-gray-600 mb-4">Executive luxury with dynamic handling and cutting-edge technology.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-xl font-bold">From $43,995</span>
                            <a href="#" class="text-yellow-600 hover:text-yellow-700 font-semibold flex items-center">
                                Details <i data-feather="arrow-right" class="ml-2 w-4 h-4"></i>
                            </a>
                        </div>
                    </div>
                </div>

                <!-- Model 3 -->
                <div class="bg-white rounded-xl shadow-lg overflow-hidden hover:shadow-xl transition duration-300">
                    <img src="http://static.photos/automotive/1200x630/3" alt="Jaguar F-PACE" class="w-full h-64 object-cover">
                    <div class="p-6">
                        <h3 class="text-2xl font-bold mb-2">F-PACE</h3>
                        <p class="text-gray-600 mb-4">Performance SUV with sports car DNA and practical versatility.</p>
                        <div class="flex justify-between items-center">
                            <span class="text-xl font-bold">From $49,995</span>
                            <a href="#" class="text-yellow-600 hover:text-yellow-700 font-semibold flex items-center">
                                Details <i data-feather="arrow-right" class="ml-2 w-4 h-4"></i>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Test Drive Section -->
        <section id="test-drive" class="bg-gray-900 text-white rounded-3xl p-12 mb-16">
            <div class="max-w-4xl mx-auto text-center">
                <h2 class="text-4xl font-bold mb-6">Feel the Jaguar Difference</h2>
                <p class="text-xl mb-8">Experience the thrill of driving a Jaguar firsthand. Book your test drive today.</p>
                <form class="max-w-md mx-auto">
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                        <input type="text" placeholder="First Name" class="bg-gray-800 text-white px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500">
                        <input type="text" placeholder="Last Name" class="bg-gray-800 text-white px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500">
                        <input type="email" placeholder="Email" class="bg-gray-800 text-white px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500">
                        <input type="tel" placeholder="Phone" class="bg-gray-800 text-white px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-yellow-500">
                    </div>
                    <select class="w-full bg-gray-800 text-white px-4 py-3 rounded-lg mb-4 focus:outline-none focus:ring-2 focus:ring-yellow-500">
                        <option>Select Preferred Model</option>
                        <option>F-Type</option>
                        <option>XF</option>
                        <option>F-PACE</option>
                        <option>I-PACE</option>
                        <option>XE</option>
                    </select>
                    <button type="submit" class="w-full bg-yellow-500 hover:bg-yellow-600 text-gray-900 font-bold py-3 px-6 rounded-lg transition duration-300">Schedule Test Drive</button>
                </form>
            </div>
        </section>

        <!-- Heritage Section -->
        <section class="mb-16">
            <div class="flex flex-col md:flex-row items-center gap-8">
                <div class="md:w-1/2">
                    <h2 class="text-3xl font-bold mb-6">A Legacy of <span class="text-yellow-500">Performance</span></h2>
                    <p class="text-lg mb-4">Since 1922, Jaguar has been synonymous with beautiful fast cars. Our heritage is built on racing success and innovative engineering that continues to push boundaries today.</p>
                    <p class="text-lg mb-6">Each Jaguar vehicle carries forward this legacy with contemporary design and state-of-the-art technology while staying true to our core values of performance, luxury, and craftsmanship.</p>
                    <a href="#" class="inline-flex items-center text-yellow-600 hover:text-yellow-700 font-semibold">
                        Explore Our History <i data-feather="arrow-right" class="ml-2 w-4 h-4"></i>
                    </a>
                </div>
                <div class="md:w-1/2">
                    <img src="http://static.photos/vintage/1200x630/5" alt="Vintage Jaguar" class="rounded-xl shadow-lg w-full">
                </div>
            </div>
        </section>
    </main>

    <custom-footer></custom-footer>
    
    <script src="script.js"></script>
    <script>feather.replace();</script>
</body>
</html>
