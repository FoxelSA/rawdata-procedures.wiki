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
-- phpMyAdmin SQL Dump
-- version 4.0.10deb1
-- http://www.phpmyadmin.net
--
-- Host: localhost
-- Generation Time: Feb 11, 2015 at 04:30 PM
-- Server version: 10.0.16-MariaDB-1~trusty-log
-- PHP Version: 5.5.9-1ubuntu4.5

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET time_zone = "+00:00";

--
-- Database: `dav`
--

-- --------------------------------------------------------

--
-- Table structure for table `camera`
--

CREATE TABLE IF NOT EXISTS `camera` (
  `id` smallint(5) unsigned NOT NULL AUTO_INCREMENT,
  `model_id` smallint(5) unsigned NOT NULL,
  `mac` char(17) CHARACTER SET ascii NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `mac` (`mac`),
  KEY `model_id` (`model_id`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;

-- --------------------------------------------------------

--
-- Table structure for table `camera_model`
--

CREATE TABLE IF NOT EXISTS `camera_model` (
  `id` smallint(5) unsigned NOT NULL AUTO_INCREMENT,
  `type_id` smallint(5) unsigned NOT NULL,
  `model` varchar(64) CHARACTER SET ascii NOT NULL,
  `name` varchar(128) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `model` (`model`),
  KEY `type_id` (`type_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;

-- --------------------------------------------------------

--
-- Table structure for table `camera_type`
--

CREATE TABLE IF NOT EXISTS `camera_type` (
  `id` smallint(5) unsigned NOT NULL AUTO_INCREMENT,
  `type` varchar(64) CHARACTER SET ascii NOT NULL,
  `name` varchar(128) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `type` (`type`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;

-- --------------------------------------------------------

--
-- Table structure for table `pose`
--

CREATE TABLE IF NOT EXISTS `pose` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `segment_id` int(10) unsigned NOT NULL,
  `timestamp_sec` int(10) unsigned NOT NULL,
  `timestamp_usec` mediumint(6) unsigned NOT NULL,
  `flag_still` tinyint(1) unsigned NOT NULL,
  `flag_errcode` tinyint(1) unsigned NOT NULL,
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
  `orientation_rotation_22` double NOT NULL,
  PRIMARY KEY (`id`),
  KEY `segment_id` (`segment_id`),
  KEY `timestamp_sec` (`timestamp_sec`),
  KEY `flag_still` (`flag_still`),
  KEY `flag_errcode` (`flag_errcode`),
  SPATIAL KEY `position_geo` (`position_geo`)
) ENGINE=MyISAM  DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;

-- --------------------------------------------------------

--
-- Table structure for table `segment`
--

CREATE TABLE IF NOT EXISTS `segment` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `camera_id` smallint(5) unsigned NOT NULL,
  `timestamp_master` int(10) unsigned NOT NULL,
  `timestamp_segment` int(10) unsigned NOT NULL,
  `flag_split` tinyint(1) unsigned NOT NULL,
  `flag_preview` tinyint(1) unsigned NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY `camera_id_master_segment` (`camera_id`,`timestamp_master`,`timestamp_segment`),
  KEY `camera_id` (`camera_id`),
  KEY `timestamp_master` (`timestamp_master`),
  KEY `timestamp_segment` (`timestamp_segment`),
  KEY `flag_split` (`flag_split`)
) ENGINE=InnoDB  DEFAULT CHARSET=utf8 AUTO_INCREMENT=1 ;

--
-- Constraints for dumped tables
--

--
-- Constraints for table `camera`
--
ALTER TABLE `camera`
  ADD CONSTRAINT `camera_model_id_fk` FOREIGN KEY (`model_id`) REFERENCES `camera_model` (`id`);

--
-- Constraints for table `camera_model`
--
ALTER TABLE `camera_model`
  ADD CONSTRAINT `model_type_id_fk` FOREIGN KEY (`type_id`) REFERENCES `camera_type` (`id`);

--
-- Constraints for table `segment`
--
ALTER TABLE `segment`
  ADD CONSTRAINT `segment_camera_id_fk` FOREIGN KEY (`camera_id`) REFERENCES `camera` (`id`);
```