-- ============================================
-- LAB 5 : Gestion d'une bibliothèque
-- Base de données : bibliotheque
-- SGBD : MySQL 8.0
-- ============================================

USE bibliotheque;

-- ============================================
-- 1. AGREGATIONS ET GROUP BY
-- ============================================

-- Nombre total d'emprunts
SELECT COUNT(*) AS total_emprunts
FROM emprunt;

-- Nombre d'emprunts retournes
SELECT COUNT(date_retour_effective) AS emprunts_retournes
FROM emprunt;

-- Nombre d'ouvrages par auteur
SELECT
    a.id,
    a.nom,
    COUNT(o.id) AS total_ouvrages
FROM auteur a
JOIN ouvrage o ON a.id = o.auteur_id
GROUP BY a.id, a.nom;

-- Auteurs ayant plus de 2 ouvrages
SELECT
    a.id,
    a.nom,
    COUNT(o.id) AS total_ouvrages
FROM auteur a
JOIN ouvrage o ON a.id = o.auteur_id
GROUP BY a.id, a.nom
HAVING COUNT(o.id) > 2;

-- ============================================
-- 2. ANALYSE DE L'ACTIVITE MENSUELLE
-- ============================================

-- Nombre d'emprunts par annee et par mois
SELECT
    EXTRACT(YEAR FROM e.date_debut) AS annee,
    EXTRACT(MONTH FROM e.date_debut) AS mois,
    COUNT(*) AS nb_emprunts,
    COUNT(e.date_retour_effective) AS nb_retours
FROM emprunt e
GROUP BY
    EXTRACT(YEAR FROM e.date_debut),
    EXTRACT(MONTH FROM e.date_debut)
ORDER BY annee, mois;

-- Nombre d'abonnes distincts ayant emprunte
SELECT
    COUNT(DISTINCT abonne_id) AS nb_abonnes
FROM emprunt;

-- ============================================
-- 3. SOUS-REQUETES
-- ============================================

-- Ouvrages empruntes plus souvent que la moyenne
SELECT
    o.id,
    o.titre,
    COUNT(e.ouvrage_id) AS nb_emprunts
FROM ouvrage o
JOIN emprunt e ON o.id = e.ouvrage_id
GROUP BY o.id, o.titre
HAVING COUNT(e.ouvrage_id) > (
    SELECT AVG(nb)
    FROM (
        SELECT COUNT(*) AS nb
        FROM emprunt
        GROUP BY ouvrage_id
    ) AS moyenne_emprunts
);

-- ============================================
-- 4. RAPPORT MENSUEL D'ACTIVITE (2023)
-- ============================================

-- Etape 2 : Statistiques mensuelles
SELECT
    EXTRACT(MONTH FROM date_debut) AS mois,
    COUNT(*) AS nb_emprunts,
    COUNT(date_retour_effective) AS nb_retours
FROM emprunt
WHERE date_debut >= '2023-01-01'
  AND date_debut < '2024-01-01'
GROUP BY EXTRACT(MONTH FROM date_debut)
ORDER BY mois;

-- Etape 3 : Disponibilite des ouvrages
WITH disponibilite AS (
    SELECT
        COUNT(*) AS total_ouvrages,
        SUM(CASE WHEN disponible = TRUE THEN 1 ELSE 0 END)
            AS ouvrages_disponibles
    FROM ouvrage
)
SELECT
    d.total_ouvrages,
    d.ouvrages_disponibles,
    COUNT(e.ouvrage_id) AS nb_emprunts
FROM disponibilite d
CROSS JOIN emprunt e
WHERE e.date_debut >= '2023-01-01'
  AND e.date_debut < '2024-01-01'
GROUP BY d.total_ouvrages, d.ouvrages_disponibles;

-- ============================================
-- 5. ANALYSE DES MEMBRES LES PLUS ACTIFS
-- ============================================

-- Etape 1 : Nombre d'emprunts par abonne
SELECT
    a.id,
    a.nom,
    COUNT(*) AS nb_emprunts,
    COUNT(e.date_retour_effective) AS nb_retours
FROM abonne a
JOIN emprunt e ON a.id = e.abonne_id
WHERE e.date_debut >= DATE_SUB(CURDATE(), INTERVAL 12 MONTH)
GROUP BY a.id, a.nom;

-- Etape 2 : Calcul du taux de retour
SELECT
    a.id,
    a.nom,
    COUNT(*) AS nb_emprunts,
    COUNT(e.date_retour_effective) AS nb_retours,
    ROUND(
        COUNT(e.date_retour_effective) * 100.0 / COUNT(*),
        2
    ) AS taux_retour
FROM abonne a
JOIN emprunt e ON a.id = e.abonne_id
WHERE e.date_debut >= DATE_SUB(CURDATE(), INTERVAL 12 MONTH)
GROUP BY a.id, a.nom;

-- Etape 3 : Classement des membres actifs
SELECT
    a.id,
    a.nom,
    COUNT(*) AS nb_emprunts,
    COUNT(e.date_retour_effective) AS nb_retours,
    ROUND(
        COUNT(e.date_retour_effective) * 100.0 / COUNT(*),
        2
    ) AS taux_retour
FROM abonne a
JOIN emprunt e ON a.id = e.abonne_id
WHERE e.date_debut >= DATE_SUB(CURDATE(), INTERVAL 12 MONTH)
GROUP BY a.id, a.nom
ORDER BY nb_emprunts DESC
LIMIT 10;

-- Variante : Membres avec un taux de retour >= 50%
SELECT
    a.id,
    a.nom,
    COUNT(*) AS nb_emprunts,
    COUNT(e.date_retour_effective) AS nb_retours,
    ROUND(
        COUNT(e.date_retour_effective) * 100.0 / COUNT(*),
        2
    ) AS taux_retour
FROM abonne a
JOIN emprunt e ON a.id = e.abonne_id
WHERE e.date_debut >= DATE_SUB(CURDATE(), INTERVAL 12 MONTH)
GROUP BY a.id, a.nom
HAVING taux_retour >= 50
ORDER BY taux_retour DESC;

-- ============================================
-- 6. OPTIMISATION DES AGREGATIONS
-- ============================================

-- Verification des index existants
SHOW INDEX FROM emprunt;

-- Index sur la date de debut
CREATE INDEX idx_emprunt_date
ON emprunt(date_debut);

-- Index sur abonne_id et date_debut
CREATE INDEX idx_emprunt_membre_date
ON emprunt(abonne_id, date_debut);

-- ============================================
-- 7. EVITER LES FONCTIONS SUR LES COLONNES INDEXEES
-- ============================================

-- Mauvaise pratique : utiliser EXTRACT sur la colonne
-- SELECT *
-- FROM emprunt
-- WHERE EXTRACT(YEAR FROM date_debut) = 2023;

-- Bonne pratique : utiliser un intervalle de dates
SELECT *
FROM emprunt
WHERE date_debut >= '2023-01-01'
  AND date_debut < '2024-01-01';

-- ============================================
-- 8. EXPLAIN ANALYZE
-- ============================================

EXPLAIN ANALYZE
SELECT
    a.nom,
    COUNT(*)
FROM abonne a
JOIN emprunt e ON a.id = e.abonne_id
GROUP BY a.nom;

-- ============================================
-- 9. AGREGATIONS PARTIELLES
-- ============================================

WITH agr_jour AS (
    SELECT
        DATE(date_debut) AS jour,
        COUNT(*) AS nb
    FROM emprunt
    GROUP BY DATE(date_debut)
)
SELECT
    EXTRACT(MONTH FROM jour) AS mois,
    SUM(nb) AS total
FROM agr_jour
GROUP BY EXTRACT(MONTH FROM jour);

-- ============================================
-- 10. GESTION DES VALEURS NULL
-- ============================================

-- Creation d'une table de test
CREATE TABLE test_null (
    valeur INT
);

INSERT INTO test_null (valeur)
VALUES (10), (20), (NULL), (30);

-- Comparaison des fonctions d'agregation
SELECT
    COUNT(*) AS total_lignes,
    COUNT(valeur) AS non_null,
    AVG(valeur) AS moyenne,
    SUM(valeur) AS somme
FROM test_null;

-- Utilisation de COALESCE
SELECT
    SUM(COALESCE(valeur, 0)) AS somme_sure
FROM test_null;

-- Duree moyenne des emprunts retournes
SELECT
    AVG(
        CASE
            WHEN date_retour_effective IS NOT NULL
            THEN DATEDIFF(date_retour_effective, date_debut)
            ELSE NULL
        END
    ) AS duree_moyenne
FROM emprunt;

