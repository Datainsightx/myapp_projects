#!/usr/bin/env python3
"""A small retrieval-augmented question-answering CLI."""

from __future__ import annotations

import argparse
import sys
from dataclasses import dataclass
from pathlib import Path


SUPPORTED_EXTENSIONS = {".md", ".txt"}


@dataclass(frozen=True)
class Chunk:
    source: str
    text: str


def split_text(text: str, chunk_size: int = 700, overlap: int = 120) -> list[str]:
    """Split text into overlapping character chunks, preferring word boundaries."""
    if chunk_size <= 0 or overlap < 0 or overlap >= chunk_size:
        raise ValueError("chunk_size must be positive and overlap must be smaller than it")

    text = " ".join(text.split())
    chunks = []
    start = 0
    while start < len(text):
        end = min(start + chunk_size, len(text))
        if end < len(text):
            boundary = text.rfind(" ", start, end)
            if boundary > start:
                end = boundary
        chunks.append(text[start:end].strip())
        if end == len(text):
            break
        start = max(end - overlap, start + 1)
    return [chunk for chunk in chunks if chunk]


def load_documents(directory: Path, chunk_size: int, overlap: int) -> list[Chunk]:
    if not directory.is_dir():
        raise ValueError(f"Document directory does not exist: {directory}")

    chunks = []
    for path in sorted(directory.rglob("*")):
        if path.is_file() and path.suffix.lower() in SUPPORTED_EXTENSIONS:
            text = path.read_text(encoding="utf-8")
            chunks.extend(
                Chunk(str(path.relative_to(directory)), chunk)
                for chunk in split_text(text, chunk_size, overlap)
            )
    if not chunks:
        raise ValueError(f"No non-empty .txt or .md documents found in {directory}")
    return chunks


class RagAssistant:
    def __init__(
        self,
        chunks: list[Chunk],
        embedding_model: str,
        generation_model: str,
        top_k: int,
    ) -> None:
        try:
            import torch
            from sentence_transformers import SentenceTransformer
            from transformers import pipeline
        except ImportError as exc:
            raise RuntimeError(
                "Missing dependencies. Install them with: pip install -r requirements.txt"
            ) from exc

        self.chunks = chunks
        self.top_k = top_k
        self.embedder = SentenceTransformer(embedding_model)
        self.embeddings = self.embedder.encode(
            [chunk.text for chunk in chunks],
            convert_to_numpy=True,
            normalize_embeddings=True,
            show_progress_bar=len(chunks) > 20,
        )
        device = 0 if torch.cuda.is_available() else -1
        self.generator = pipeline(
            "text2text-generation",
            model=generation_model,
            device=device,
        )

    def answer(self, question: str) -> tuple[str, list[Chunk]]:
        import numpy as np

        query_embedding = self.embedder.encode(
            [question], convert_to_numpy=True, normalize_embeddings=True
        )[0]
        scores = self.embeddings @ query_embedding
        best_indices = np.argsort(scores)[-self.top_k :][::-1]
        sources = [self.chunks[int(index)] for index in best_indices]
        context = "\n\n".join(
            f"[{chunk.source}]\n{chunk.text}" for chunk in sources
        )
        prompt = (
            "Answer the question using only the supplied context. "
            "If the context does not contain the answer, say you do not know.\n\n"
            f"Context:\n{context}\n\nQuestion: {question}\nAnswer:"
        )
        result = self.generator(
            prompt,
            max_new_tokens=192,
            do_sample=False,
            truncation=True,
        )
        return result[0]["generated_text"].strip(), sources


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Ask questions about a folder of .txt and .md documents."
    )
    parser.add_argument("--docs", type=Path, default=Path("documents"))
    parser.add_argument("--question", help="Ask one question (omit for interactive mode).")
    parser.add_argument(
        "--embedding-model",
        default="sentence-transformers/all-MiniLM-L6-v2",
        help="Hugging Face sentence-transformers model used for retrieval.",
    )
    parser.add_argument(
        "--generation-model",
        default="google/flan-t5-base",
        help="Hugging Face text-to-text model used to generate answers.",
    )
    parser.add_argument("--top-k", type=int, default=3)
    parser.add_argument("--chunk-size", type=int, default=700)
    parser.add_argument("--overlap", type=int, default=120)
    args = parser.parse_args()

    if args.top_k < 1:
        parser.error("--top-k must be at least 1")
    try:
        chunks = load_documents(args.docs, args.chunk_size, args.overlap)
        assistant = RagAssistant(
            chunks, args.embedding_model, args.generation_model, args.top_k
        )
        if args.question:
            questions = [args.question]
        else:
            print("RAG assistant ready. Enter a question, or Ctrl-D to exit.")
            questions = iter(sys.stdin.readline, "")

        for question in questions:
            question = question.strip()
            if not question:
                continue
            answer, sources = assistant.answer(question)
            print(f"\n{answer}\n\nSources:")
            for source in sources:
                print(f"- {source.source}")
            print()
    except (OSError, ValueError, RuntimeError) as exc:
        print(f"Error: {exc}", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
