npx create-next-app@latest my-ai-platform
cd my-ai-platform
npm install openai
OPENAI_API_KEY=your_api_key_here

import OpenAI from "openai";
import { NextResponse } from "next/server";

const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

export async function POST(request: Request) {
  try {
    const { message } = await request.json();

    if (
      typeof message !== "string" ||
      message.trim().length === 0 ||
      message.length > 10000
    ) {
      return NextResponse.json(
        { error: "Please enter a valid message." },
        { status: 400 }
      );
    }

    const response = await openai.responses.create({
      model: "gpt-6.3-astra",
      instructions: "You are a helpful AI assistant. Answer clearly.",
      input: message.trim(),
    });

    return NextResponse.json({
      reply: response.output_text,
    });
  } catch (error) {
    console.error("AI error:", error);
    return NextResponse.json(
      { error: "Something went wrong. Please try again." },
      { status: 500 }
    );
  }
}

"use client";

import { useState } from "react";

export default function Home() {
  const [message, setMessage] = useState("");
  const [reply, setReply] = useState("");
  const [loading, setLoading] = useState(false);

  async function askAI() {
    if (!message.trim() || loading) return;

    setLoading(true);
    setReply("");

    try {
      const res = await fetch("/api/chat", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ message }),
      });

      const data = await res.json();

      if (!res.ok) throw new Error(data.error);

      setReply(data.reply);
    } catch (error) {
      setReply(
        error instanceof Error
          ? error.message
          : "Something went wrong."
      );
    } finally {
      setLoading(false);
    }
  }

  return (
    <main style={{
      maxWidth: 750,
      margin: "60px auto",
      padding: 20,
      fontFamily: "Arial",
      color: "#222"
    }}>
      <h1>My AI Platform 🤖</h1>
      <p>Your personal AI assistant.</p>

      <textarea
        value={message}
        onChange={(e) => setMessage(e.target.value)}
        placeholder="Ask me anything..."
        style={{
          width: "100%",
          height: 150,
          padding: 15,
          fontSize: 17,
          borderRadius: 12,
          border: "1px solid #ccc"
        }}
      />

      <button
        onClick={askAI}
        disabled={loading || !message.trim()}
        style={{
          padding: "14px 25px",
          marginTop: 15,
          background: "#111",
          color: "white",
          border: 0,
          borderRadius: 10,
          cursor: "pointer"
        }}
      >
        {loading ? "Thinking..." : "Ask AI"}
      </button>

      {reply && (
        <div style={{
          marginTop: 25,
          padding: 20,
          background: "#f1f1f1",
          borderRadius: 12,
          whiteSpace: "pre-wrap"
        }}>
          <h3>AI Response</h3>
          {reply}
        </div>
      )}
    </main>
  );
}
npm run dev
