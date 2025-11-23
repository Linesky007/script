#!/bin/bash

while true; do
    clear
    echo "====================================="
    echo "         🚀 Mini Application 🚀       "
    echo "====================================="
    echo "1) 🕒 Afficher l'heure"
    echo "2) 📂 Lister les fichiers"
    echo "3) ➕ Créer un fichier"
    echo "4) 📄 Ouvrir un fichier"
    echo "5) ✏️  Éditer un fichier"
    echo "6) 🌐 Voir mon adresse IP"
    echo "7) 💬 Envoyer un message local"
    echo "8) 📧 Envoyer un email"
    echo "9) ❌ Quitter"
    echo "-------------------------------------"

    read -p "👉 Choisis une option : " choix

    case $choix in

        1)
            echo "⏰ Heure actuelle :"
            date
            read -p "Appuie sur ENTER..."
            ;;

        2)
            echo "📂 Liste des fichiers :"
            ls -l
            read -p "Appuie sur ENTER..."
            ;;

        3)
            read -p "📄 Nom du fichier à créer : " nom
            touch "$nom"
            echo "✅ Fichier '$nom' créé."
            read -p "Appuie sur ENTER..."
            ;;

        4)
            read -p "📄 Nom du fichier à ouvrir : " fichier
            if [ -f "$fichier" ]; then
                cat "$fichier"
            else
                echo "⚠️ Le fichier n'existe pas."
            fi
            read -p "Appuie sur ENTER..."
            ;;

        5)
            read -p "✏️ Nom du fichier à éditer : " fichier
            nano "$fichier"
            ;;

        6)
            echo "🌐 Ton adresse IP :"
            ip addr show | grep "inet "
            read -p "Appuie sur ENTER..."
            ;;

        7)
            read -p "💬 Message à afficher : " msg
            echo "👉 Message : $msg"
            read -p "Appuie sur ENTER..."
            ;;

        8)
            read -p "📧 Email du destinataire : " dest
            read -p "📌 Sujet : " sujet
            read -p "📝 Message : " contenu
            echo "$contenu" | mail -s "$sujet" "$dest"
            echo "✅ Email envoyé (si mailutils est configuré)."
            read -p "Appuie sur ENTER..."
            ;;

        9)
            echo "👋 Au revoir!"
            exit
            ;;

        *)
            echo "⚠️ Option inconnue."
            read -p "Appuie sur ENTER..."
            ;;
    esac
done
