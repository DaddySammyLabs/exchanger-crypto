<script>
export default {
  props: {
    setCrypto: {
      type: Function,
      required: true,
    },
  },
  data() {
    return {
      current: "",
    };
  },
  methods: {
    selectItem(val) {
      this.setCrypto(val);
      this.current = val;
    },
  },
};
</script>

<template>
  <ul>
    <li
      @click="selectItem('BTC')"
      :className="current == 'BTC' ? 'active' : ''"
    >
      BTC
    </li>
    <li
      @click="selectItem('ETH')"
      :className="current == 'ETH' ? 'active' : ''"
    >
      ETH
    </li>
    <li
      @click="selectItem('USDT')"
      :className="current == 'USDT' ? 'active' : ''"
    >
      USDT
    </li>
  </ul>
</template>

<style scoped>
ul {
  width: 200px;
  border-radius: 3px;
  border: 3px solid #000;
}

li {
  display: block;
  background-color: #1a032d;
  cursor: pointer;
  padding: 20px 0;
}

li:hover,
li.active {
  background-color: #24043e;
}

li.active {
  border: solid 1px #efb670;
}
</style>
