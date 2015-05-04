## Overview
Here you can find all needed informations to properly set-up rawdata-dbpusher script.

## Config file location
The file are located in

    /(MOUNT POINT)/system/etc/credentials

You have 1 configuration file in the specified folder

* dav-db.conf

## Config file template

    # Remote/local host
    host=localhost

    # Database username
    username=foxel

    # Database password
    password=mypassword

    # Database name
    database=Rawdata

## SQL database creation
You can create all the needed tables with the following SQL script

```sql
SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";

--
-- Base de données :  `DAV`
--

-- --------------------------------------------------------

--
-- Structure de la table `camera`
--

CREATE TABLE IF NOT EXISTS `camera` (
  `id` smallint(5) unsigned NOT NULL,
  `model_id` smallint(5) unsigned NOT NULL,
  `mac` char(17) CHARACTER SET ascii NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Structure de la table `camera_model`
--

CREATE TABLE IF NOT EXISTS `camera_model` (
  `id` smallint(5) unsigned NOT NULL,
  `type_id` smallint(5) unsigned NOT NULL,
  `model` varchar(64) CHARACTER SET ascii NOT NULL,
  `name` varchar(128) NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Structure de la table `camera_type`
--

CREATE TABLE IF NOT EXISTS `camera_type` (
  `id` smallint(5) unsigned NOT NULL,
  `type` varchar(64) CHARACTER SET ascii NOT NULL,
  `name` varchar(128) NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Structure de la table `pose`
--

CREATE TABLE IF NOT EXISTS `pose` (
  `id` bigint(20) unsigned NOT NULL,
  `segment_id` int(10) unsigned NOT NULL,
  `segment_index` mediumint(8) unsigned NOT NULL,
  `timestamp_sec` int(10) unsigned NOT NULL,
  `timestamp_usec` mediumint(6) unsigned NOT NULL,
  `flag_still` tinyint(1) unsigned NOT NULL,
  `flag_errcode` tinyint(1) unsigned NOT NULL,
  `flag_valid` tinyint(1) unsigned DEFAULT '0',
  `position_robustness` float unsigned DEFAULT NULL,
  `position_geo` geometry NOT NULL,
  `position_altitude` double NOT NULL,
  `orientation_robustness` float unsigned DEFAULT NULL,
  `orientation_rotation_00` double NOT NULL,
  `orientation_rotation_01` double NOT NULL,
  `orientation_rotation_02` double NOT NULL,
  `orientation_rotation_10` double NOT NULL,
  `orientation_rotation_11` double NOT NULL,
  `orientation_rotation_12` double NOT NULL,
  `orientation_rotation_20` double NOT NULL,
  `orientation_rotation_21` double NOT NULL,
  `orientation_rotation_22` double NOT NULL
) ENGINE=MyISAM AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

-- --------------------------------------------------------

--
-- Structure de la table `segment`
--

CREATE TABLE IF NOT EXISTS `segment` (
  `id` int(10) unsigned NOT NULL,
  `camera_id` smallint(5) unsigned NOT NULL,
  `timestamp_master` int(10) unsigned NOT NULL,
  `timestamp_segment` int(10) unsigned NOT NULL,
  `flag_split` tinyint(1) unsigned NOT NULL,
  `flag_preview` tinyint(1) unsigned NOT NULL
) ENGINE=InnoDB AUTO_INCREMENT=1 DEFAULT CHARSET=utf8;

--
-- Index pour les tables exportées
--

--
-- Index pour la table `camera`
--
ALTER TABLE `camera`
  ADD PRIMARY KEY (`id`), ADD UNIQUE KEY `mac` (`mac`), ADD KEY `model_id` (`model_id`);

--
-- Index pour la table `camera_model`
--
ALTER TABLE `camera_model`
  ADD PRIMARY KEY (`id`), ADD UNIQUE KEY `model` (`model`), ADD KEY `type_id` (`type_id`);

--
-- Index pour la table `camera_type`
--
ALTER TABLE `camera_type`
  ADD PRIMARY KEY (`id`), ADD UNIQUE KEY `type` (`type`);

--
-- Index pour la table `pose`
--
ALTER TABLE `pose`
  ADD PRIMARY KEY (`id`), ADD KEY `segment_id` (`segment_id`), ADD KEY `timestamp_sec` (`timestamp_sec`), ADD KEY `flag_still` (`flag_still`), ADD KEY `flag_errcode` (`flag_errcode`), ADD SPATIAL KEY `position_geo` (`position_geo`), ADD KEY `segment_index` (`segment_index`), ADD KEY `flag_valid` (`flag_valid`);

--
-- Index pour la table `segment`
--
ALTER TABLE `segment`
  ADD PRIMARY KEY (`id`), ADD UNIQUE KEY `camera_id_master_segment` (`camera_id`,`timestamp_master`,`timestamp_segment`), ADD KEY `camera_id` (`camera_id`), ADD KEY `timestamp_master` (`timestamp_master`), ADD KEY `timestamp_segment` (`timestamp_segment`), ADD KEY `flag_split` (`flag_split`);

--
-- AUTO_INCREMENT pour les tables exportées
--

--
-- AUTO_INCREMENT pour la table `camera`
--
ALTER TABLE `camera`
  MODIFY `id` smallint(5) unsigned NOT NULL AUTO_INCREMENT,AUTO_INCREMENT=1;
--
-- AUTO_INCREMENT pour la table `camera_model`
--
ALTER TABLE `camera_model`
  MODIFY `id` smallint(5) unsigned NOT NULL AUTO_INCREMENT,AUTO_INCREMENT=1;
--
-- AUTO_INCREMENT pour la table `camera_type`
--
ALTER TABLE `camera_type`
  MODIFY `id` smallint(5) unsigned NOT NULL AUTO_INCREMENT,AUTO_INCREMENT=1;
--
-- AUTO_INCREMENT pour la table `pose`
--
ALTER TABLE `pose`
  MODIFY `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,AUTO_INCREMENT=1;
--
-- AUTO_INCREMENT pour la table `segment`
--
ALTER TABLE `segment`
  MODIFY `id` int(10) unsigned NOT NULL AUTO_INCREMENT,AUTO_INCREMENT=1;
--
-- Contraintes pour les tables exportées
--

--
-- Contraintes pour la table `camera`
--
ALTER TABLE `camera`
ADD CONSTRAINT `camera_model_id_fk` FOREIGN KEY (`model_id`) REFERENCES `camera_model` (`id`);

--
-- Contraintes pour la table `camera_model`
--
ALTER TABLE `camera_model`
ADD CONSTRAINT `model_type_id_fk` FOREIGN KEY (`type_id`) REFERENCES `camera_type` (`id`);

--
-- Contraintes pour la table `segment`
--
ALTER TABLE `segment`
ADD CONSTRAINT `segment_camera_id_fk` FOREIGN KEY (`camera_id`) REFERENCES `camera` (`id`);
```