# SPYSCRAP

Welcome to the SpyScrap wiki!

![Logo](https://github.com/RuthGnz/SpyScrap/blob/master/SpyScrap.png)

## Introduction
SpyScrap is an OSINT tool. The main purpose is to collect information from different sources like Google, Tinder, Twitter and others. It combines facial recognition methods to filter the results and uses natural language processing for obtaining important entities from the website the user appears. The main strength is the use of machine learning algorithms for facial identification combined with scraping techniques across the Internet which helps to provide more accurate results.
As a exceptional feature, the tool is able to calculate a final score which indicates the amount of public exposition an user has on the Internet. It has two different modules that can work independently: CLI and Web Interface. Both modules are built using docker and are easy to deploy.

## How it works
It uses Selenium for scraping in different sites such as Google Yandex. It takes advantage of different APIs that are open to collect information. It downloads images and data and uses machine learning to identify the target person and filter the content using facial recognition. It uses Spacy for Natural Language processing.

* Python API https://selenium-python.readthedocs.io/
* https://spacy.io/

![how it works](https://github.com/RuthGnz/SpyScrap/blob/master/wiki/01-wiki.png)