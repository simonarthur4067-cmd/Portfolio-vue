<template>
  <hader />
  <acceuil />
  <separator />
  <softskill />
  <separator2 />
  <foooter />
</template>

<script>
import acceuil from "./acceuil.vue";
import foooter from "./foooter.vue";
import hader from "./hader.vue";
import separator from "./separator.vue";
import separator2 from "./separator2.vue";
import softskill from "./softskill.vue";


export default {
  name: "App",
  components: {
    acceuil,
    foooter,
    hader,
    separator,
    separator2,
    softskill,
  },
};
</script>