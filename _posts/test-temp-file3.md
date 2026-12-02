---
title: "TryHackMe: dogcat — LFI to RCE to Root"
date: 2026-11-29 15:30:00 +0530
categories: [TryHackMe, File Inclusion]
tags: [tryhackme, lfi, rce, log-poisoning, privilege-escalation, docker, burp-suite]
image:
  path: /assets/img/posts/covers/tryhackme-dogcat.svg
  alt: "dogcat — LFI to RCE to Root"
description: "A PHP image gallery includes user-controlled files."
---

**Platform:** TryHackMe  
**Category:** File Inclusion → RCE → Privilege Escalation  
**Difficulty:** Medium  
**Date:** 2026-11-29

## 🎯 Objective

`dogcat` is a PHP app that serves pictures of dogs or cats through a `view`
parameter.
