<template>
  <div class="p-8">
    <Calculator 
      :valorInicial1="10"
      :valorInicial2="2"
      operacaoInicial="mult"
      @resultado-atualizado="pegarResultado"
    />
  </div>
</template>

<script>
import Calculator from "./components/Calculator.vue";

export default {
  components: { Calculator },

  data() {
    return {
      resultadoFinal: null
    };
  },

  methods: {
    pegarResultado(valor) {
      this.resultadoFinal = valor;
    }
  }
};
</script>
