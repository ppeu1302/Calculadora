<template>
    <div
    class="p-4 max-w-sm mx-auto bg-white shadow-md rounded-xl flex flex-col gap-4"
    >
    <h2 class="text-xl font-bold text-center">Calculadora</h2>

    <!-- Número 1 -->
    <input
        type="number"
        v-model.number="num1"
        placeholder="Primeiro número"
        class="border p-2 rounded-lg"
    />

    <!-- Operação -->
    <select v-model="operacao" class="border p-2 rounded-lg">
        <option value="soma">Somar (+)</option>
        <option value="sub">Subtrair (-)</option>
        <option value="mult">Multiplicar (*)</option>
        <option value="div">Dividir (/)</option>
    </select>

    <!-- Número 2 -->
    <input
        type="number"
        v-model.number="num2"
        placeholder="Segundo número"
        class="border p-2 rounded-lg"
    />

    <!-- Resultado -->
    <div class="text-center mt-3">
        <p class="text-lg font-semibold">Resultado:</p>

        <p v-if="erro" class="text-red-500 font-bold">
        {{ erro }}
        </p>

        <p v-else class="text-green-600 font-bold text-2xl">
        {{ resultado }}
        </p>
    </div>
</div>
</template>

<script>
import { ref, computed, watch } from "vue";

export default {
    name: "Calculator",

    props: {
    valorInicial1: { type: Number, default: 0 },
    valorInicial2: { type: Number, default: 0 },
    operacaoInicial: { type: String, default: "soma" },
    },

    emits: ["resultado-atualizado"],

    setup(props, { emit }) {
    const num1 = ref(props.valorInicial1);
    const num2 = ref(props.valorInicial2);
    const operacao = ref(props.operacaoInicial);

    const erro = ref("");

    const resultado = computed(() => {
        erro.value = "";

        if (operacao.value === "div" && num2.value === 0) {
        erro.value = "Não é possível dividir por zero";
        return null;
        }

        switch (operacao.value) {
        case "soma":
            return num1.value + num2.value;
        case "sub":
            return num1.value - num2.value;
        case "mult":
            return num1.value * num2.value;
        case "div":
            return num1.value / num2.value;
        }
    });

    watch(resultado, (novoValor) => {
        if (!erro.value) {
            emit("resultado-atualizado", novoValor);
        }
    });

    return { num1, num2, operacao, resultado, erro };
    },
};
</script>

<style scoped></style>
