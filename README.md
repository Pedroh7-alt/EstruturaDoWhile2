# EstruturaDoWhile2
 
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    int numeroSecreto, palpite;

    
    srand(time(NULL));

    numeroSecreto = 1 + rand() % 100;
    printf(" Jogo da Adivinhacao \n");
    printf("Tente adivinhar o numero entre 1 e 100!\n");


    do {
        printf("Digite seu palpite: ");
        scanf("%d", &palpite);

        if ( palpite == numeroSecreto ) {
            printf("Parabens! Voce acertou o numero %d!\n", numeroSecreto);
        } else {
            printf("Você errou, tente novamente");
        }

    } while (palpite != numeroSecreto); 
    return 0;
}
