
#funções média e variância 
#include <stdio.h> 
#include <stdlib.h> 
#include <math.h>  
// media(float* vetor, int tam)
// variancia(float* vetor, int tam, float m)  


 float media(float* vetor, int tam) {

    float soma = 0.0;
    for (int i = 0; i < tam; i++) {
        soma += vetor[i];
    }
    return soma / tam;
}

float variancia(float* vetor, int tam, float m) {
    float soma = 0.0;
    for (int i = 0; i < tam; i++) {
        soma += (vetor[i] - m) * (vetor[i] - m);
    }
    return soma / tam;
}

int main() {
    int n;
    printf("Digite o tamanho do vetor: ");
    scanf("%d", &n);

    float* vetor = (float*)malloc(n * sizeof(float));
    if (vetor == NULL) {
        fprintf(stderr, "Erro ao alocar memória.\n");
        return 1;
    }
 float* vetor = (float*)malloc(n * sizeof(float));
    for (int i = 0; i < n; i++) {
        printf("Digite o elemento %d: ", i);
        scanf("%f", &vetor[i]);
    }

    float m = media(vetor, n);
    float v = variancia(vetor, n, m);

    printf("Media: %.2f\n", m);
    printf("Variancia: %.2f\n", v);

    free(vetor);
    return 0;
}
