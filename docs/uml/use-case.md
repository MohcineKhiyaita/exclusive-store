```mermaid
flowchart LR
    V([Visiteur])
    C([Client])
    A([Administrateur])
    S([Stripe - système externe])

    subgraph Catalogue
        UC1(Consulter les produits)
        UC2(Rechercher, filtrer, trier)
        UC3(Voir le détail d'un produit)
    end

    subgraph Compte
        UC4(S'inscrire)
        UC5(Se connecter / se déconnecter)
        UC6(Réinitialiser le mot de passe)
        UC7(Gérer profil et adresses)
    end

    subgraph Achat
        UC8(Gérer le panier)
        UC9(Appliquer un coupon)
        UC10(Passer commande)
        UC11(Payer en ligne)
        UC12(Suivre ses commandes)
        UC13(Gérer les favoris)
        UC14(Laisser un avis)
    end

    subgraph Administration
        UC15(Gérer produits et images)
        UC16(Gérer les catégories)
        UC17(Gérer les commandes et livraisons)
        UC18(Gérer les utilisateurs et rôles)
        UC19(Gérer les coupons)
        UC20(Consulter le dashboard)
    end

    V --> UC1 & UC2 & UC3 & UC4 & UC5 & UC6
    C --> UC1 & UC2 & UC3 & UC7 & UC8 & UC9 & UC10 & UC11 & UC12 & UC13 & UC14 & UC5
    A --> UC15 & UC16 & UC17 & UC18 & UC19 & UC20 & UC5
    UC11 --- S
```