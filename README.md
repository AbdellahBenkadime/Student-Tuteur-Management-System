# 🎓 Student & Tuteur Management System
> *Système de Gestion Étudiants et Tuteurs*

![Language](https://img.shields.io/badge/Language-C-blue.svg)
![Standard](https://img.shields.io/badge/Std-C99-green.svg)
![Status](https://img.shields.io/badge/Status-Active-success.svg)

## 📖 Overview
This project is a robust **Console-based Application** written in C designed to manage the relationship between students and their tuteurs. It features dynamic memory allocation, file persistence, and automatic ID generation.

The system allows administrative users to link multiple students to a single tuteur, ensuring data integrity through nested structures and providing detailed reports via text file outputs.

---

## 🚀 Key Features

### 🛠 Core Functionality
* **Dynamic Data Entry:** Uses `malloc` to handle a user-defined number of students dynamically.
* **Nested Data Structures:** Implements a `Tuteur` struct nested within the `Etudiant` struct to maintain relational data.
* **Smart ID Generation:** Automatically generates a unique `CodeEtu` (Matricule) based on:
    * First 2 letters of the Name.
    * Last 2 letters of the Post-name.
    * Student Age.
* **Input Validation:** Robust loops ensure data integrity (e.g., Age ranges 1-100, non-empty names).

### 💾 File Persistence
The application automatically saves session data into local storage:
* `etudiant_data.txt`: Detailed log of all students.
* `parent_data.txt`: Unique list of tuteurs.

  

---

## 💻 Code

The project relies on two primary data structures. Here is how they are defined in the code:

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct { 		 // definition de la structure des tuteurs
    int NumTuteur;
    char NomTuteur[50];
    char profession[50];
    char TeleTuteur[50];
} Tuteur;

typedef struct {		// definition de la structure des etudiants
    char NomEtu[50];
    char PostnomEtu[50];
    int AgeEtu;
    char CodeEtu[10];
    char AdresseEtu[50];
    char teleEtu[20];
    Tuteur tuteur; 		// structure imbriquee
} Etudiant;

// Nouvelle fonction de nettoyage de chaine : plus rapide et propre
void supprimerNouvelleLigne(char *chaine) {
    if (chaine == NULL) return;
    chaine[strcspn(chaine, "\n")] = '\0';
}

void MatriculEtu(Etudiant* etu) { 	// generer un code specifique automatiquement pour chaque etudiant
    char AgeStr[3]; 	// chaine recoit l'age
    snprintf(AgeStr, sizeof(AgeStr), "%02d", etu->AgeEtu);	 // transforme int en chaine

    etu->CodeEtu[0] = '\0'; 	// initialiser le code etudiant
    strncat(etu->CodeEtu, etu->NomEtu, 2); 	// ajoute 2 caracteres du nom

    int len = strlen(etu->PostnomEtu);
    if (len >= 2) {
        strncat(etu->CodeEtu, etu->PostnomEtu + len - 2, 2); // ajoute 2 caracteres du postnom
    }

    strcat(etu->CodeEtu, AgeStr); // ajout de l'age
}

void saisir(Etudiant *etu, int n) { // fonction pour saisir les informations
    int i;
    for (i = 0; i < n; i++) {
        printf("\n--- Etudiant [%d] ---\n", i + 1);

        do {
            printf("Donnez le nom d'Etudiant [%d]:\n", i + 1);
            fgets((etu + i)->NomEtu, sizeof((etu + i)->NomEtu), stdin);
            supprimerNouvelleLigne((etu + i)->NomEtu);
        } while (strlen((etu + i)->NomEtu) < 1);

        do {
            printf("Donnez le Postnom d'Etudiant [%d]:\n", i + 1);
            fgets((etu + i)->PostnomEtu, sizeof((etu + i)->PostnomEtu), stdin);
            supprimerNouvelleLigne((etu + i)->PostnomEtu);
        } while (strlen((etu + i)->PostnomEtu) < 1);

        do {
            printf("Donnez l'age d'Etudiant [%d]:\n", i + 1);
            scanf("%d", &(etu + i)->AgeEtu);
            getchar();
        } while ((etu + i)->AgeEtu < 1 || (etu + i)->AgeEtu > 100);

        do {
            printf("Donnez l'adresse d'Etudiant [%d]:\n", i + 1);
            fgets((etu + i)->AdresseEtu, sizeof((etu + i)->AdresseEtu), stdin);
            supprimerNouvelleLigne((etu + i)->AdresseEtu);
        } while (strlen((etu + i)->AdresseEtu) <= 3);

        printf("Donnez le telephone d'Etudiant [%d]:\n", i + 1);
        scanf("%s", (etu + i)->teleEtu);
        getchar();

        printf("--- Tuteur de l'etudiant [%d] ---\n", i + 1);
        do {
            printf("Donnez le numero du Tuteur:\n");
            scanf("%d", &(etu + i)->tuteur.NumTuteur);
            getchar();
        } while ((etu + i)->tuteur.NumTuteur <= 0);

        do {
            printf("Donnez le nom du Tuteur:\n");
            fgets((etu + i)->tuteur.NomTuteur, sizeof((etu + i)->tuteur.NomTuteur), stdin);
            supprimerNouvelleLigne((etu + i)->tuteur.NomTuteur);
        } while (strlen((etu + i)->tuteur.NomTuteur) < 1);

        do {
            printf("Donnez la profession du Tuteur:\n");
            fgets((etu + i)->tuteur.profession, sizeof((etu + i)->tuteur.profession), stdin);
            supprimerNouvelleLigne((etu + i)->tuteur.profession);
        } while (strlen((etu + i)->tuteur.profession) < 2);

        printf("Donnez le telephone du Tuteur:\n");
        scanf("%s", (etu + i)->tuteur.TeleTuteur);
        getchar();

        MatriculEtu(etu + i);
    }
}

void initialiserFichier(const char* nomFichier) {
    FILE *fichier = fopen(nomFichier, "w");
    if (fichier != NULL) {
        fclose(fichier);
    } else {
        printf("Erreur lors de l'initialisation du fichier %s.\n", nomFichier);
    }
}

void enregistrerFichierEtu(Etudiant* etu, int n, const char* nomFichier) {
    FILE *fichier = fopen(nomFichier, "a");
    int i;
    if (fichier != NULL) {
        for (i = 0; i < n; i++) {
            fprintf(fichier, "--- Etudiant [%d] --- \n", i + 1);
            fprintf(fichier, "Nom : %s\n", (etu + i)->NomEtu);
            fprintf(fichier, "Postnom : %s\n", (etu + i)->PostnomEtu);
            fprintf(fichier, "Age : %d\n", (etu + i)->AgeEtu);
            fprintf(fichier, "Adresse : %s\n", (etu + i)->AdresseEtu);
            fprintf(fichier, "Telephone : %s\n", (etu + i)->teleEtu);
            fprintf(fichier, "Code etudiant : %s\n", (etu + i)->CodeEtu);
            fprintf(fichier, "Numero du Tuteur : %d\n", (etu + i)->tuteur.NumTuteur);
            fprintf(fichier, "---------------------------------------------\n");
        }
        fclose(fichier);
    }
}

void enregistrerFichierTuteurs(Etudiant* etu, int n, const char* nomFichier) {
    FILE *fichier = fopen(nomFichier, "a");
    if (fichier != NULL) {
        int *existe = (int*)malloc(n * sizeof(int));
        int i, j, m = 0;
        for (i = 0; i < n ; i++) existe[i] = 0;

        for (i = 0; i < n; i++) {
            int notification = 0;
            int numtuteur = (etu + i)->tuteur.NumTuteur;
            for (j = 0; j < m; j++) {
                if (existe[j] == numtuteur) {
                    notification = 1;
                    break;
                }
            }
            if (notification != 1) {
                fprintf(fichier, "=== Tuteur [%d] ===\n", m + 1);
                fprintf(fichier, "Numero : %d\n", (etu + i)->tuteur.NumTuteur);
                fprintf(fichier, "Nom : %s\n", (etu + i)->tuteur.NomTuteur);
                fprintf(fichier, "Profession : %s\n", (etu + i)->tuteur.profession);
                fprintf(fichier, "Telephone : %s\n", (etu + i)->tuteur.TeleTuteur);
                fprintf(fichier, "---------------------------------------------\n");
                existe[m] = numtuteur;
                m++;
            }
        }
        free(existe);
        fclose(fichier);
    }
}

void afficherFichier(const char* nomFichier) {
    FILE *fichier = fopen(nomFichier, "r");
    if (fichier != NULL) {
        char ligne[256];
        while (fgets(ligne, sizeof(ligne), fichier)) printf("%s", ligne);
        fclose(fichier);
    }
}

void afficherTuteursEtudiants(Etudiant* etu, int n) {
    int *existe = (int*)malloc(n * sizeof(int));
    int i, j, m = 0;
    for (i = 0; i < n; i++) existe[i] = 0;

    for (i = 0; i < n; i++) {
        int numTuteur = (etu + i)->tuteur.NumTuteur;
        int notification = 0;
        for (j = 0; j < m; j++) {
            if (existe[j] == numTuteur) {
                notification = 1;
                break;
            }
        }
        if (notification != 1) {
            printf("\n=== Tuteur [%d] ===\n", m + 1);
            printf("Numero : %d | Nom : %s\nEtudiants :\n", (etu + i)->tuteur.NumTuteur, (etu+i)->tuteur.NomTuteur);
            for (j = 0; j < n; j++) {
                if ((etu + j)->tuteur.NumTuteur == numTuteur) {
                    printf("- %s %s\n", (etu+j)->NomEtu, (etu+j)->PostnomEtu);
                }
            }
            existe[m] = numTuteur;
            m++;
        }
    }
    free(existe);
}

int main() {
    int choix, n = 0;
    Etudiant* etudiants = NULL;
    const char* fichierEtudiants = "etudiant_data.txt";
    const char* fichierTuteurs = "parent_data.txt";

    initialiserFichier(fichierEtudiants);
    initialiserFichier(fichierTuteurs);

    do {
        printf("\n=========== MENU ===========\n");
        printf("1. Saisir les etudiants et leurs tuteurs\n");
        printf("2. Afficher les tuteurs et leurs etudiants\n");
        printf("3. Afficher le contenu du fichier des etudiants\n");
        printf("4. Afficher le contenu du fichier des tuteurs\n");
        printf("5. Quitter l'application\n");
        printf("============================\nChoix : ");
        scanf("%d", &choix);
        getchar();

        switch (choix) {
            case 1:
                do {
                    printf("Donnez le nombre d'etudiants (1-99) : ");
                    scanf("%d", &n);
                    while(getchar() != '\n');
                } while (n <= 0 || n >= 100);

                if (etudiants != NULL) free(etudiants);
                etudiants = (Etudiant*)malloc(n * sizeof(Etudiant));
                if (etudiants == NULL) return 1;

                saisir(etudiants, n);
                enregistrerFichierEtu(etudiants, n, fichierEtudiants);
                enregistrerFichierTuteurs(etudiants, n, fichierTuteurs);
                break;
            case 2:
                if (etudiants != NULL && n > 0) afficherTuteursEtudiants(etudiants, n);
                else printf("Aucune donnee disponible.\n");
                break;
            case 3: afficherFichier(fichierEtudiants); break;
            case 4: afficherFichier(fichierTuteurs); break;
            case 5: if (etudiants != NULL) free(etudiants); break;
        }
    } while (choix != 5);
    return 0;
}
```
---
## Menu
```
=========== MENU ===========
1. Saisir les etudiants et leurs tuteurs
2. Afficher les tuteurs et leurs etudiants
3. Afficher le contenu du fichier des etudiants
4. Afficher le contenu du fichier des tuteurs
5. Quitter l'application
============================
```
---
## File Output Examples
### etudiant_data.txt 
```
--- Etudiant [1] --- 
Nom : Abdellah
Postnom : Benkadime
Age : 20
Adresse : maroc
Telephone : 0612345678
Code etudiant : Abme20
Numero du Tuteur : 101
---------------------------------------------
```
### parent_data.txt
```
=== Tuteur [1] ===
Numero : 101
Nom : Mr. Ahmed
Profession : Engineer
Telephone : 0687654321
---------------------------------------------
```
---
