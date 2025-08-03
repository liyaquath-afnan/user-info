<script setup lang="ts">
const userAgent = navigator.userAgent || navigator.vendor;

function detectDevice() {
  if (/windows phone/i.test(userAgent)) return "Windows Phone";
  if (/android/i.test(userAgent)) {
    const match = userAgent.match(/Android.*;\s([^)]+)/);
    return match ? `Android - ${match[1]}` : "Android Device";
  }
  if (/iPad|iPhone|iPod/.test(userAgent)) return "iOS Device";
  if (/Macintosh/.test(userAgent)) return "Mac OS";
  if (/Windows NT/.test(userAgent)) return "Windows PC";
  return "Unknown Device";
}

const deviceName = detectDevice();
let ip = '';
let name = prompt("enter your name ");
let userInfo;
// Get IP address from ipify, then log everything
fetch("https://api64.ipify.org?format=json")
    .then(res => res.json())
    .then(data => {
      ip = data.ip;
      document.cookie = "userInfo=" + ip +"_"+deviceName+"_"+name+";path=/";
      userInfo = {
        name: name,
        deviceName: deviceName,
        ip:ip,
        timeStamp: Date.now()
      }
      sessionStorage.setItem("info", JSON.stringify(userInfo));
    })
    .catch(err => console.error("IP fetch failed:", err));


</script>

<template>

</template>

<style scoped>

</style>