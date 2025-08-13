import streamlit as st
import pandas as pd
import random

# Sample dataset (embedded instead of CSV for simplicity)
@st.cache_data
def load_data():
    data = {
        "product_name": ["FitFuel", "EcoCharge", "SmartDesk", "VisionNote"],
        "product_description": [
            "A plant-based protein shake designed for muscle recovery and energy boost.",
            "A compact solar-powered charger for phones and tablets, perfect for travelers.",
            "An adjustable-height smart desk that tracks posture and encourages movement.",
            "An AI-powered notebook app that organizes your ideas and suggests improvements."
        ],
        "target_audience": [
            "Health-conscious gym-goers",
            "Eco-friendly digital nomads",
            "Remote workers and creatives",
            "Students, writers, and entrepreneurs"
        ],
        "tone": ["Excited", "Sincere", "Professional", "Reassuring"]
    }
    return pd.DataFrame(data)

data = load_data()

# Streamlit App
st.title("🤖 AI Sales Pitch Generator")
st.markdown("Generate a personalized sales pitch for your product using AI!")

# User inputs
product_name = st.text_input("Product Name", "FitFuel")
product_description = st.text_area(
    "Product Description",
    "A plant-based protein shake designed for muscle recovery and energy boost. It contains 20g of protein per serving and is free from artificial additives."
)
target_audience = st.text_input("Target Audience", "Health-conscious gym-goers")
tone = st.selectbox("Choose a Tone", ["Professional", "Casual", "Excited", "Sincere", "Reassuring", "Bold"], index=2)

# Pitch templates by tone
def generate_pitch(name, desc, audience, tone):
    desc = desc.strip()
    if tone == "Excited":
        return (
            f"🎉 Introducing **{name}** – {desc}!\n\n"
            f"Perfect for **{audience}**, {name} brings energy, impact, and innovation to the table.\n"
            f"Don't miss out – experience the excitement today!"
        )
    elif tone == "Sincere":
        return (
            f"At **{name}**, we believe in making a real difference. {desc}.\n\n"
            f"Created with care for **{audience}**, it's a thoughtful solution for everyday needs."
        )
    elif tone == "Professional":
        return (
            f"Presenting **{name}**: {desc}.\n\n"
            f"A reliable choice for **{audience}**, built with precision, performance, and professionalism in mind."
        )
    elif tone == "Casual":
        return (
            f"Hey! Meet **{name}** – {desc}.\n\n"
            f"If you're one of those **{audience}** always on the lookout for cool, useful stuff, this is totally for you."
        )
    elif tone == "Reassuring":
        return (
            f"Feel confident with **{name}**. {desc}.\n\n"
            f"Tailored for **{audience}**, it's built to support you every step of the way."
        )
    elif tone == "Bold":
        return (
            f"🚀 **{name}** isn’t just a product – it's a game-changer. {desc}.\n\n"
            f"If you're a bold **{audience}**, this is exactly what you've been waiting for."
        )
    else:
        return f"{name}: {desc} – for {audience}"

# Generate pitch
if st.button("Generate Pitch"):
    if not product_name or not product_description or not target_audience:
        st.warning("Please fill out all fields.")
    else:
        pitch = generate_pitch(product_name, product_description, target_audience, tone)
        st.markdown("### 🗣️ Generated Sales Pitch:")
        st.success(pitch)

# Optional: Show some example products
if st.checkbox("Show sample products"):
    st.dataframe(data)
