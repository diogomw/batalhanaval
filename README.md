/******************************************************************************

                            Online C Compiler.
                Code, Compile, Run and Debug C program online.
Write your code in this editor and press "Run" button to compile and execute it.

*******************************************************************************/

#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define TAM 5
#define NAVIOS 3

void inicializarTabuleiro(char tab[TAM][TAM]) {
    for (int i = 0; i < TAM; i++)
        for (int j = 0; j < TAM; j++)
            tab[i][j] = '~'; // água
}

void imprimirTabuleiro(char tab[TAM][TAM], int revelar) {
    printf("  ");
    for (int i = 0; i < TAM; i++)
        printf("%d ", i);
    printf("\n");

    for (int i = 0; i < TAM; i++) {
        printf("%d ", i);
        for (int j = 0; j < TAM; j++) {
            if (revelar) 
                printf("%c ", tab[i][j]);
            else {
                if (tab[i][j] == 'N')
                    printf("~ ");
                else
                    printf("%c ", tab[i][j]);
            }
        }
        printf("\n");
    }
}

void posicionarNavios(char tab[TAM][TAM]) {
    int naviosPosicionados = 0;
    while (naviosPosicionados < NAVIOS) {
        int linha = rand() % TAM;
        int coluna = rand() % TAM;
        if (tab[linha][coluna] != 'N') {
            tab[linha][coluna] = 'N';
            naviosPosicionados++;
        }
    }
}

int main() {
    char tabuleiro[TAM][TAM];
    int acertos = 0;
    int tentativas = 0;
    int linha, coluna;

    srand(time(NULL));
    inicializarTabuleiro(tabuleiro);
    posicionarNavios(tabuleiro);

    printf("=== Batalha Naval ===\n");
    printf("Tabuleiro de %dx%d com %d navios.\n", TAM, TAM, NAVIOS);

    while (acertos < NAVIOS) {
        imprimirTabuleiro(tabuleiro, 0);
        printf("Digite linha e coluna para atacar (0-%d): ", TAM-1);
        scanf("%d %d", &linha, &coluna);

        if (linha < 0 || linha >= TAM || coluna < 0 || coluna >= TAM) {
            printf("Coordenadas inválidas! Tente novamente.\n");
            continue;
        }

        if (tabuleiro[linha][coluna] == 'X' || tabuleiro[linha][coluna] == 'O') {
            printf("Você já atacou essa posição! Tente outra.\n");
            continue;
        }

        tentativas++;

        if (tabuleiro[linha][coluna] == 'N') {
            printf("Acertou um navio!\n");
            tabuleiro[linha][coluna] = 'X'; // Acerto
            acertos++;
        } else {
            printf("Água...\n");
            tabuleiro[linha][coluna] = 'O'; // Erro
        }
    }

    printf("Parabéns! Você afundou todos os navios em %d tentativas.\n", tentativas);
    imprimirTabuleiro(tabuleiro, 1);

    return 0;
}
