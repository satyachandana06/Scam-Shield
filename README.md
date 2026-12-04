# Scam-Shield 
Status: In progress (planning stage)

Scam checker and evidence organizer that helps people spot scams and build a police-ready complaint.

A tool that warns people before a scam and helps victims after it.

## Problem
People lose money to fake links, QR codes, messages and UPI requests. After a scam, their proof is scattered and police get weak complaints.

## Planned Features
**Scam Checker (before a scam):** check links, QR codes, UPI IDs, SMS and phone numbers. It shows a risk level and explains how the money would be stolen.

**Evidence Organizer (after a scam):** complaint form, screenshot upload, SHA-256 hash to prove files were not edited, matching complaints that share the same number or UPI ID, and one police-ready PDF.

## What It Will Not Do
It will not reveal who owns a number, show KYC, or call anyone a scammer. It says "High risk" or "Looks normal".

## Planned Tech
Python, Streamlit, SQLite, scikit-learn, hashlib, OpenCV, FPDF/ReportLab, VirusTotal API
