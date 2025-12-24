
أضف داخل <head>:
<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#006400">

أضف قبل </body>:
<script>
if ('serviceWorker' in navigator) {
    navigator.serviceWorker.register('/service-worker.js')
    .then(() => console.log('Service Worker Registered'));
}
</script>
