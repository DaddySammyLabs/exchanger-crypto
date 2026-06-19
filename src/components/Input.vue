<script>
export default {
  props: {
    changeAmount: {
      type: Function,
      required: true,
    },
    convert: {
      type: Function,
      required: true,
    },
    favourite: {
      type: Function,
      required: true,
    },
  },
};
</script>

<template>
  <div>
    <input
      @input="changeAmount($event.target.value)"
      min="0"
      type="number"
      placeholder="Enter a number"
    />
  </div>
  <button @click="convert()">convert</button>
  <button @click="favourite()">to favorites</button>
</template>

<style scoped>
input {
  width: 550px;
  outline: none;
  border: none;
  border-bottom: 2px solid #9a849f;
}

input,
button {
  font-family: "Montserrat", sans-serif;
  border-radius: 3px;
  height: 50px;
  padding: 10px 30px;
  margin-top: 50px;
  font-size: 18px;
}

input:focus {
  border-bottom: 2px solid #ffc107;
}

button {
  color: #fff;
  width: 200px;
  background-color: #6a1570;
  border: 2px solid #efb670;
  transition: all 500ms ease;
  cursor: pointer;
  margin-right: 20px;
}

button:hover {
  transform: scale(1.1);
}

button:active {
  transform: scale(1.05) translateY(3px);
}
</style>
