<template>
  <div class="container">
    <h1>Calculadora Aritmética</h1>

    <input
      type="number"
      v-model.number="numero1"
      placeholder="Digite o primeiro número"
    />

    <input
      type="number"
      v-model.number="numero2"
      placeholder="Digite o segundo número"
    />

    <select v-model="operacao">
      <option value="+">Adição (+)</option>
      <option value="-">Subtração (-)</option>
      <option value="*">Multiplicação (*)</option>
      <option value="/">Divisão (/)</option>
    </select>

    <div class="resultado">
      Resultado: {{ resultado }}
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

const numero1 = ref(0)
const numero2 = ref(0)
const operacao = ref('+')

const resultado = computed(() => {
  switch (operacao.value) {
    case '+':
      return numero1.value + numero2.value
    case '-':
      return numero1.value - numero2.value
    case '*':
      return numero1.value * numero2.value
    case '/':
      return numero2.value !== 0
        ? (numero1.value / numero2.value).toFixed(2)
        : 'Erro: divisão por zero'
    default:
      return 'Operação inválida'
  }
})
</script>

<style scoped>
.container {
  max-width: 400px;
  margin: 40px auto;
  font-family: Arial, sans-serif;
  padding: 20px;
}
input, select {
  width: 100%;
  padding: 10px;
  margin-bottom: 15px;
  font-size: 16px;
}
.resultado {
  font-weight: bold;
  font-size: 20px;
  margin-top: 20px;
}
</style>