[IA2.0.py](https://github.com/user-attachments/files/36115727/IA2.0.py)
# all-ia-
regroupé toute les ia possible même sans abonnement (work in progresse) et j'ai encore des bug de connexion pour les ia et j'aurais besoins d'aide svp
import tkinter as tk
from tkinter import ttk, messagebox, filedialog
import re
import time
import threading
import random
import json
import os
import hashlib
import smtplib
import socket
import traceback
from concurrent.futures import ThreadPoolExecutor, as_completed
from email.message import EmailMessage
import urllib.request
import urllib.parse
import urllib.error

try:
    from tkinterdnd2 import DND_FILES, TkinterDnD
    HAS_DND = True
except ImportError:
    DND_FILES = None
    TkinterDnD = None
    HAS_DND = False

SAVE_FILE = "ai_hub_data_v3.json"

# Styles inspires d'applications et sites modernes (Linear, Raycast, Claude/ChatGPT, Notion, Arc)
THEMES = {
    "linear_dark": {
        "name": "Linear & Raycast (Sombre Pro)",
        "bg": "#090a0f",
        "sidebar": "#0e1018",
        "surface": "#121520",
        "card": "#171b29",
        "elevated": "#1f2538",
        "border": "#262e45",
        "text": "#f3f5f8",
        "muted": "#8e96a8",
        "accent": "#5e6ad2",
        "accent_hover": "#6e7be6",
        "accent_fg": "#ffffff",
        "success": "#26b5ce",
        "warning": "#f5a623",
        "danger": "#eb5757",
        "chief": "#ff7a90",
        "subchief": "#ffd166",
        "user_bubble": "#182038",
        "code_bg": "#0b0d14",
        "code_fg": "#a5b4fc",
    },
    "claude_warm": {
        "name": "Claude & Notion Warm (Chaleureux)",
        "bg": "#181715",
        "sidebar": "#1f1d1a",
        "surface": "#24221f",
        "card": "#2c2925",
        "elevated": "#36322d",
        "border": "#423d37",
        "text": "#f5f2eb",
        "muted": "#aba498",
        "accent": "#d97757",
        "accent_hover": "#e48667",
        "accent_fg": "#18120e",
        "success": "#6ec3a6",
        "warning": "#eab308",
        "danger": "#f87171",
        "chief": "#fca5a5",
        "subchief": "#fde047",
        "user_bubble": "#2e241e",
        "code_bg": "#131210",
        "code_fg": "#f3b89c",
    },
    "vercel_minimal": {
        "name": "Vercel & GitHub Minimal (Contrasté)",
        "bg": "#050505",
        "sidebar": "#0a0a0c",
        "surface": "#0f1014",
        "card": "#16181f",
        "elevated": "#1e212b",
        "border": "#2a2e3b",
        "text": "#fafafa",
        "muted": "#9ca3af",
        "accent": "#0070f3",
        "accent_hover": "#1a82ff",
        "accent_fg": "#ffffff",
        "success": "#10b981",
        "warning": "#f59e0b",
        "danger": "#ef4444",
        "chief": "#fb7185",
        "subchief": "#facc15",
        "user_bubble": "#0e1d36",
        "code_bg": "#08090c",
        "code_fg": "#60a5fa",
    },
}

TEAM_MODES = {
    "hierarchy_4step": {
        "label": "👑 Hiérarchie 4 Étapes (Chef → Agents → 2 Sous-Chefs → Chef)",
        "desc": "Le Chef décompose la mission, les Agents travaillent en parallèle, les 2 Sous-Chefs auditent et consolident, puis le Chef livre la réponse finale."
    },
    "parallel_council": {
        "label": "⚡ Conseil Parallèle + Synthèse du Chef",
        "desc": "Tous les Agents et Sous-Chefs répondent directement en parallèle sur la demande, puis le Chef fusionne les meilleures idées."
    },
    "relay_chain": {
        "label": "🔗 Chaîne Relais (Chef → Sous-Chef 1 → Agents → Sous-Chef 2 → Chef)",
        "desc": "Chaque étape enrichit le travail de la précédente dans un ordre strict, idéal pour raffiner du code ou une analyse."
    },
    "debate_audit": {
        "label": "⚔️ Débat & Audit Critique (Agents vs Sous-Chefs → Chef)",
        "desc": "Les Agents proposent des solutions, les Sous-Chefs chassent les failles et contre-argumentent, et le Chef tranche."
    },
}

AI_CATEGORIES = [
    "Toutes les gammes",
    "Gemini",
    "Claude",
    "GPT",
    "DeepSeek",
    "Mistral",
    "Qwen",
    "Llama",
    "Grok",
    "Autres",
]

AI_COMPANIES = [
    "Google",
    "Anthropic",
    "OpenAI",
    "DeepSeek",
    "Mistral",
    "Alibaba",
    "Meta",
    "xAI",
    "Autres",
]

AI_MODELS = [
    {"name": "Google - Gemini 4 Carbon", "company": "Google", "category": "Gemini", "pricing": "paid", "role": "Analyse profonde"},
    {"name": "Google - Gemini 4 Ultra", "company": "Google", "category": "Gemini", "pricing": "paid", "role": "Puissance maximale"},
    {"name": "Google - Gemini 4 Neon", "company": "Google", "category": "Gemini", "pricing": "free", "role": "Code & Synthèse"},
    {"name": "Google - Gemini 4 Hydrogen", "company": "Google", "category": "Gemini", "pricing": "free", "role": "Rapide & Précis"},
    {"name": "Google - Gemini 4 Argon", "company": "Google", "category": "Gemini", "pricing": "free", "role": "Équilibré"},
    {"name": "Google - Gemini 3.8 Flash", "company": "Google", "category": "Gemini", "pricing": "free", "role": "Vitesse maximale"},
    {"name": "Google - Gemini 3.6 Flash", "company": "Google", "category": "Gemini", "pricing": "free", "role": "Réactivité"},
    {"name": "Google - Gemini 3.1 Pro", "company": "Google", "category": "Gemini", "pricing": "free", "role": "Contexte long"},
    {"name": "Google - Gemini 2.5 Pro", "company": "Google", "category": "Gemini", "pricing": "free", "role": "Architecture & Logique"},
    {"name": "Google - Gemini 2.5 Flash", "company": "Google", "category": "Gemini", "pricing": "free", "role": "Rapide"},
    {"name": "Google - Gemma 4 27B", "company": "Google", "category": "Gemini", "pricing": "free", "role": "Open-weights"},
    {"name": "Anthropic - Claude Fable 5.2", "company": "Anthropic", "category": "Claude", "pricing": "paid", "role": "Création & Stratégie"},
    {"name": "Anthropic - Claude Opus 5.5", "company": "Anthropic", "category": "Claude", "pricing": "paid", "role": "Architecte Senior"},
    {"name": "Anthropic - Claude Sonnet 5.5", "company": "Anthropic", "category": "Claude", "pricing": "free", "role": "Développement & Rédaction"},
    {"name": "Anthropic - Claude Haiku 5.5", "company": "Anthropic", "category": "Claude", "pricing": "free", "role": "Exécution rapide"},
    {"name": "Anthropic - Claude Opus 4.6", "company": "Anthropic", "category": "Claude", "pricing": "paid", "role": "Raisonnement & Code"},
    {"name": "Anthropic - Claude Sonnet 4.6", "company": "Anthropic", "category": "Claude", "pricing": "free", "role": "Code propre"},
    {"name": "Anthropic - Claude 3.5 Sonnet", "company": "Anthropic", "category": "Claude", "pricing": "free", "role": "Polyvalent"},
    {"name": "Anthropic - Claude 3.5 Haiku", "company": "Anthropic", "category": "Claude", "pricing": "free", "role": "Ultra-rapide"},
    {"name": "OpenAI - GPT-6 Astra", "company": "OpenAI", "category": "GPT", "pricing": "paid", "role": "Raisonnement avancé"},
    {"name": "OpenAI - GPT-6 Pro", "company": "OpenAI", "category": "GPT", "pricing": "paid", "role": "Analyse complexe"},
    {"name": "OpenAI - GPT-6 Sol", "company": "OpenAI", "category": "GPT", "pricing": "free", "role": "Polyvalent & Créatif"},
    {"name": "OpenAI - GPT-5.6 Sol", "company": "OpenAI", "category": "GPT", "pricing": "free", "role": "Polyvalent"},
    {"name": "OpenAI - GPT-5.6 Luna", "company": "OpenAI", "category": "GPT", "pricing": "free", "role": "Réponse ultra-rapide"},
    {"name": "OpenAI - GPT-5.4", "company": "OpenAI", "category": "GPT", "pricing": "free", "role": "Généraliste avancé"},
    {"name": "OpenAI - GPT-5.4 mini", "company": "OpenAI", "category": "GPT", "pricing": "free", "role": "Léger & Rapide"},
    {"name": "OpenAI - GPT-5.3 Codex", "company": "OpenAI", "category": "GPT", "pricing": "paid", "role": "Expert Code"},
    {"name": "OpenAI - GPT-4o", "company": "OpenAI", "category": "GPT", "pricing": "free", "role": "Multimodal"},
    {"name": "OpenAI - GPT-4o mini", "company": "OpenAI", "category": "GPT", "pricing": "free", "role": "Rapide & Économique"},
    {"name": "OpenAI - o3", "company": "OpenAI", "category": "GPT", "pricing": "paid", "role": "Raisonnement profond"},
    {"name": "OpenAI - o4-mini", "company": "OpenAI", "category": "GPT", "pricing": "free", "role": "Logique & Maths"},
    {"name": "DeepSeek - DeepSeek V4.1 Flash", "company": "DeepSeek", "category": "DeepSeek", "pricing": "free", "role": "Algorithmes & Vitesse"},
    {"name": "DeepSeek - DeepSeek V4 Pro Max", "company": "DeepSeek", "category": "DeepSeek", "pricing": "free", "role": "Optimisation complexe"},
    {"name": "DeepSeek - DeepSeek V4 Vision", "company": "DeepSeek", "category": "DeepSeek", "pricing": "free", "role": "Analyse visuelle & Code"},
    {"name": "DeepSeek - DeepSeek R1", "company": "DeepSeek", "category": "DeepSeek", "pricing": "free", "role": "Raisonnement étape par étape"},
    {"name": "DeepSeek - DeepSeek V3", "company": "DeepSeek", "category": "DeepSeek", "pricing": "free", "role": "Généraliste"},
    {"name": "DeepSeek - DeepSeek Coder V2.5", "company": "DeepSeek", "category": "DeepSeek", "pricing": "free", "role": "Débogage & Scripts"},
    {"name": "Mistral - Mistral Large 4", "company": "Mistral", "category": "Mistral", "pricing": "paid", "role": "Haute performance EU"},
    {"name": "Mistral - Mistral Large 3", "company": "Mistral", "category": "Mistral", "pricing": "free", "role": "Polyvalent Européen"},
    {"name": "Mistral - Mistral Medium 3", "company": "Mistral", "category": "Mistral", "pricing": "free", "role": "Équilibré"},
    {"name": "Mistral - Mistral Small 4", "company": "Mistral", "category": "Mistral", "pricing": "free", "role": "Rapide & Léger"},
    {"name": "Mistral - Codestral", "company": "Mistral", "category": "Mistral", "pricing": "free", "role": "Génération de code"},
    {"name": "Alibaba - Qwen 4 Max", "company": "Alibaba", "category": "Qwen", "pricing": "paid", "role": "Modèle phare Qwen"},
    {"name": "Alibaba - Qwen 3.8 Max", "company": "Alibaba", "category": "Qwen", "pricing": "free", "role": "Analyse & Code"},
    {"name": "Alibaba - Qwen 3.8 Flash", "company": "Alibaba", "category": "Qwen", "pricing": "free", "role": "Vitesse & Code"},
    {"name": "Alibaba - Qwen 3 Max Thinking", "company": "Alibaba", "category": "Qwen", "pricing": "free", "role": "Réflexion avancée"},
    {"name": "Alibaba - Qwen 2.5 Coder 32B", "company": "Alibaba", "category": "Qwen", "pricing": "free", "role": "Développement full-stack"},
    {"name": "Meta - Llama 4 Behemoth", "company": "Meta", "category": "Llama", "pricing": "paid", "role": "Très grand modèle"},
    {"name": "Meta - Llama 4 Maverick", "company": "Meta", "category": "Llama", "pricing": "free", "role": "Open-Source puissant"},
    {"name": "Meta - Llama 4 Scout", "company": "Meta", "category": "Llama", "pricing": "free", "role": "Fenêtre contextuelle géante"},
    {"name": "Meta - Llama 3.3 70B", "company": "Meta", "category": "Llama", "pricing": "free", "role": "Polyvalent open-source"},
    {"name": "Meta - Llama 3.1 405B", "company": "Meta", "category": "Llama", "pricing": "free", "role": "Haute capacité"},
    {"name": "xAI - Grok 4.5 Heavy", "company": "xAI", "category": "Grok", "pricing": "paid", "role": "Analyse intensive"},
    {"name": "xAI - Grok 4.5", "company": "xAI", "category": "Grok", "pricing": "free", "role": "Analyse directe"},
    {"name": "xAI - Grok 3", "company": "xAI", "category": "Grok", "pricing": "free", "role": "Raisonnement & Recherche"},
    {"name": "xAI - Grok 2", "company": "xAI", "category": "Grok", "pricing": "free", "role": "Rapide"},
    {"name": "Moonshot - Kimi K3", "company": "Autres", "category": "Autres", "pricing": "free", "role": "Design UI & Front-end"},
    {"name": "Z.ai - GLM 5.4", "company": "Autres", "category": "Autres", "pricing": "free", "role": "Ingénierie & Texte"},
    {"name": "Perplexity - Sonar Huge Online", "company": "Autres", "category": "Autres", "pricing": "free", "role": "Recherche Web en direct"},
    {"name": "Perplexity - Sonar Reasoning Pro", "company": "Autres", "category": "Autres", "pricing": "paid", "role": "Recherche raisonnée"},
    {"name": "Cohere - Command R+", "company": "Autres", "category": "Autres", "pricing": "free", "role": "RAG & Entreprise"},
    {"name": "Microsoft - Phi-4 Reasoning", "company": "Autres", "category": "Autres", "pricing": "free", "role": "Compact & Logique"},
    {"name": "Cognition - SWE-2 Flash", "company": "Autres", "category": "Autres", "pricing": "free", "role": "Ingénierie logicielle"},
]

PROVIDERS = {
    "openai": {"type": "openai", "url": "https://api.openai.com/v1/chat/completions", "help": "https://platform.openai.com/api-keys"},
    "anthropic": {"type": "anthropic", "url": "https://api.anthropic.com/v1/messages", "help": "https://console.anthropic.com/settings/keys"},
    "gemini": {"type": "gemini", "url": "https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent", "help": "https://aistudio.google.com/apikey"},
    "deepseek": {"type": "openai", "url": "https://api.deepseek.com/chat/completions", "help": "https://platform.deepseek.com/api_keys"},
    "mistral": {"type": "openai", "url": "https://api.mistral.ai/v1/chat/completions", "help": "https://console.mistral.ai/api-keys"},
    "xai": {"type": "openai", "url": "https://api.x.ai/v1/chat/completions", "help": "https://console.x.ai"},
    "dashscope": {"type": "openai", "url": "https://dashscope.aliyuncs.com/compatible-mode/v1/chat/completions", "help": "https://bailian.console.aliyun.com"},
    "groq": {"type": "openai", "url": "https://api.groq.com/openai/v1/chat/completions", "help": "https://console.groq.com/keys"},
}

MODEL_ROUTES = {
    "Google - Gemini 4 Carbon": ("gemini", "gemini-2.5-pro"),
    "Google - Gemini 4 Ultra": ("gemini", "gemini-2.5-pro"),
    "Google - Gemini 4 Neon": ("gemini", "gemini-2.5-flash"),
    "Google - Gemini 4 Hydrogen": ("gemini", "gemini-2.5-flash"),
    "Google - Gemini 4 Argon": ("gemini", "gemini-2.5-flash"),
    "Google - Gemini 3.8 Flash": ("gemini", "gemini-2.5-flash"),
    "Google - Gemini 3.6 Flash": ("gemini", "gemini-2.5-flash"),
    "Google - Gemini 3.1 Pro": ("gemini", "gemini-2.5-pro"),
    "Google - Gemini 2.5 Pro": ("gemini", "gemini-2.5-pro"),
    "Google - Gemini 2.5 Flash": ("gemini", "gemini-2.5-flash"),
    "Google - Gemma 4 27B": ("gemini", "gemma-3-27b-it"),
    "Anthropic - Claude Fable 5.2": ("anthropic", "claude-opus-4-1"),
    "Anthropic - Claude Opus 5.5": ("anthropic", "claude-opus-4-1"),
    "Anthropic - Claude Sonnet 5.5": ("anthropic", "claude-sonnet-4-5"),
    "Anthropic - Claude Haiku 5.5": ("anthropic", "claude-haiku-4-5"),
    "Anthropic - Claude Opus 4.6": ("anthropic", "claude-opus-4-1"),
    "Anthropic - Claude Sonnet 4.6": ("anthropic", "claude-sonnet-4-5"),
    "Anthropic - Claude 3.5 Sonnet": ("anthropic", "claude-3-5-sonnet-20241022"),
    "Anthropic - Claude 3.5 Haiku": ("anthropic", "claude-3-5-haiku-20241022"),
    "OpenAI - GPT-6 Astra": ("openai", "gpt-5"),
    "OpenAI - GPT-6 Pro": ("openai", "gpt-5"),
    "OpenAI - GPT-6 Sol": ("openai", "gpt-5-mini"),
    "OpenAI - GPT-5.6 Sol": ("openai", "gpt-5"),
    "OpenAI - GPT-5.6 Luna": ("openai", "gpt-5-mini"),
    "OpenAI - GPT-5.4": ("openai", "gpt-5"),
    "OpenAI - GPT-5.4 mini": ("openai", "gpt-5-mini"),
    "OpenAI - GPT-5.3 Codex": ("openai", "gpt-5"),
    "OpenAI - GPT-4o": ("openai", "gpt-4o"),
    "OpenAI - GPT-4o mini": ("openai", "gpt-4o-mini"),
    "OpenAI - o3": ("openai", "o3"),
    "OpenAI - o4-mini": ("openai", "o4-mini"),
    "DeepSeek - DeepSeek V4.1 Flash": ("deepseek", "deepseek-chat"),
    "DeepSeek - DeepSeek V4 Pro Max": ("deepseek", "deepseek-chat"),
    "DeepSeek - DeepSeek V4 Vision": ("deepseek", "deepseek-chat"),
    "DeepSeek - DeepSeek R1": ("deepseek", "deepseek-reasoner"),
    "DeepSeek - DeepSeek V3": ("deepseek", "deepseek-chat"),
    "DeepSeek - DeepSeek Coder V2.5": ("deepseek", "deepseek-chat"),
    "Mistral - Mistral Large 4": ("mistral", "mistral-large-latest"),
    "Mistral - Mistral Large 3": ("mistral", "mistral-large-latest"),
    "Mistral - Mistral Medium 3": ("mistral", "mistral-medium-latest"),
    "Mistral - Mistral Small 4": ("mistral", "mistral-small-latest"),
    "Mistral - Codestral": ("mistral", "codestral-latest"),
    "Alibaba - Qwen 4 Max": ("dashscope", "qwen-max"),
    "Alibaba - Qwen 3.8 Max": ("dashscope", "qwen-plus"),
    "Alibaba - Qwen 3.8 Flash": ("dashscope", "qwen-turbo"),
    "Alibaba - Qwen 3 Max Thinking": ("dashscope", "qwen-max"),
    "Alibaba - Qwen 2.5 Coder 32B": ("dashscope", "qwen2.5-coder-32b-instruct"),
    "Meta - Llama 4 Behemoth": ("groq", "llama-3.3-70b-versatile"),
    "Meta - Llama 4 Maverick": ("groq", "meta-llama/llama-4-maverick-17b-128e-instruct"),
    "Meta - Llama 4 Scout": ("groq", "meta-llama/llama-4-scout-17b-16e-instruct"),
    "Meta - Llama 3.3 70B": ("groq", "llama-3.3-70b-versatile"),
    "Meta - Llama 3.1 405B": ("groq", "llama-3.3-70b-versatile"),
    "xAI - Grok 4.5 Heavy": ("xai", "grok-4"),
    "xAI - Grok 4.5": ("xai", "grok-4"),
    "xAI - Grok 3": ("xai", "grok-3"),
    "xAI - Grok 2": ("xai", "grok-2-1212"),
}

CATEGORY_DEFAULT_ROUTE = {
    "Gemini": ("gemini", "gemini-2.5-flash"),
    "Claude": ("anthropic", "claude-sonnet-4-5"),
    "GPT": ("openai", "gpt-4o-mini"),
    "DeepSeek": ("deepseek", "deepseek-chat"),
    "Mistral": ("mistral", "mistral-small-latest"),
    "Qwen": ("dashscope", "qwen-plus"),
    "Llama": ("groq", "llama-3.3-70b-versatile"),
    "Grok": ("xai", "grok-3"),
    "Autres": (None, None),
}

POLLINATIONS_URL = "https://text.pollinations.ai/"
PLACEHOLDER_TEXT = "Écrivez votre message, glissez un fichier ou demandez du code ici..."


def _post_json(url, payload, headers, timeout=35):
    data = json.dumps(payload).encode("utf-8")
    req = urllib.request.Request(
        url,
        data=data,
        headers={"Content-Type": "application/json", **headers},
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=timeout) as resp:
        return json.loads(resp.read().decode("utf-8"))


def clean_url(raw_url: str) -> str:
    u = str(raw_url).strip().strip('[]<>"\'')
    if not u.startswith(("http://", "https://")):
        u = "https://" + u.lstrip(":/")
    return u


def hash_password(password: str) -> str:
    return hashlib.sha256(password.encode("utf-8")).hexdigest()


def check_internet_connection(timeout: float = 2.0) -> bool:
    for host, port in (("1.1.1.1", 443), ("8.8.8.8", 443), ("text.pollinations.ai", 443)):
        try:
            with socket.create_connection((host, port), timeout=timeout):
                return True
        except Exception:
            continue
    return False


def try_send_email_code(to_email: str, code: str, smtp_sender: str = "", smtp_app_pass: str = "") -> tuple[bool, str]:
    if smtp_sender and smtp_app_pass:
        try:
            msg = EmailMessage()
            msg["Subject"] = "Code de validation — Connexion Google AI Hub"
            msg["From"] = smtp_sender
            msg["To"] = to_email
            msg.set_content(f"Bonjour,\n\nVoici votre code de validation Google : {code}\n\nCe code est valable pour votre session.")
            with smtplib.SMTP_SSL("smtp.gmail.com", 465, timeout=10) as smtp:
                smtp.login(smtp_sender, smtp_app_pass)
                smtp.send_message(msg)
            return True, f"Email envoyé à {to_email}"
        except Exception as exc:
            return False, f"Envoi SMTP impossible ({exc}). Code local généré : {code}"
    return False, f"Code de validation envoyé vers {to_email} : {code}"


class AIStudioApp:
    def __init__(self, root):
        self.root = root
        self.root.title("AI Workspace Studio Pro v4 — Style Linear / Claude / Vercel")
        self.root.geometry("1420x860")
        self.root.minsize(1100, 680)

        self.settings = {
            "theme": "linear_dark",
            "team_mode": "hierarchy_4step",
            "token_saver": False,
            "max_tokens": 1800,
            "history_turns": 6,
            "max_workers": 4,
            "auto_failover_account": True,
            "show_intermediate_steps": True,
            "font_size": 11,
            "sidebar_visible": True,
        }

        self.users_db = {}
        self.current_user = None
        self.connected_ais = {}
        self.active_instance_id = ""
        self.tabs_data = []
        self.current_tab_id = None
        self.tab_counter = 1
        self._busy_requests = 0
        self.attached_files = []
        self.error_logs = []
        self.last_error_report = ""

        self.load_state()
        self.theme = THEMES.get(self.settings.get("theme", "linear_dark"), THEMES["linear_dark"])
        self.root.configure(bg=self.theme["bg"])

        self.setup_styles()
        self.build_ui()
        self.refresh_all_views()

        if not self.current_user:
            self.root.after(200, self.open_google_3step_modal)

    def setup_styles(self):
        t = self.theme
        style = ttk.Style()
        style.theme_use("clam")
        style.configure("TProgressbar", thickness=6, troughcolor=t["elevated"], background=t["success"], bordercolor=t["elevated"])
        style.configure(
            "TCombobox",
            fieldbackground=t["elevated"],
            background=t["elevated"],
            foreground=t["text"],
            arrowcolor=t["accent"],
            bordercolor=t["border"],
            padding=4,
        )
        style.map(
            "TCombobox",
            fieldbackground=[("readonly", t["elevated"])],
            foreground=[("readonly", t["text"])],
            selectbackground=[("readonly", t["elevated"])],
            selectforeground=[("readonly", t["accent"])],
        )
        style.configure("Vertical.TScrollbar", background=t["elevated"], troughcolor=t["surface"], bordercolor=t["surface"], arrowcolor=t["muted"])

    def _make_btn(self, parent, text, command, bg=None, fg=None, font_size=9, bold=True, padx=10, pady=5, side="left", padx_outer=(0, 6), fill=None):
        t = self.theme
        bg_c = bg or t["elevated"]
        fg_c = fg or t["text"]
        weight = "bold" if bold else "normal"
        btn = tk.Button(
            parent,
            text=text,
            font=("Segoe UI", font_size, weight),
            bg=bg_c,
            fg=fg_c,
            activebackground=t["accent_hover"] if bg_c == t["accent"] else t["border"],
            activeforeground=fg_c if bg_c == t["accent"] else t["text"],
            relief="flat",
            borderwidth=0,
            padx=padx,
            pady=pady,
            cursor="hand2",
            command=command,
        )
        pack_kwargs = {"side": side, "padx": padx_outer}
        if fill:
            pack_kwargs["fill"] = fill
        btn.pack(**pack_kwargs)
        return btn

    def get_model_meta(self, model_name):
        for m in AI_MODELS:
            if m["name"] == model_name:
                return m
        return {"name": model_name, "company": "Autres", "category": "Autres", "pricing": "free", "role": "Assistant IA"}

    def format_instance_display(self, inst_id: str) -> str:
        info = self.connected_ais.get(inst_id)
        if not info:
            return inst_id
        role_map = {
            "chief": "👑 CHEF",
            "subchief_1": "🥈 SOUS-CHEF 1",
            "subchief_2": "🥈 SOUS-CHEF 2",
            "agent": "🤖 AGENT",
            "excluded": "⏸ HORS ÉQUIPE",
        }
        badge = role_map.get(info.get("role_in_team", "agent"), "🤖 AGENT")
        acc = info.get("account_label", "Compte 1")
        return f"{badge} | [{info['category']}] {info['model_name']} ({acc})"

    def _make_instance_id(self, model_name: str, account_label: str) -> str:
        clean_acc = re.sub(r"[^a-zA-Z0-9_-]", "_", account_label.strip() or "Compte1")
        base = f"{model_name}__{clean_acc}"
        if base not in self.connected_ais:
            return base
        idx = 2
        while f"{base}_{idx}" in self.connected_ais:
            idx += 1
        return f"{base}_{idx}"

    def _assign_default_team_role(self) -> str:
        roles = [v.get("role_in_team") for v in self.connected_ais.values()]
        if "chief" not in roles:
            return "chief"
        if "subchief_1" not in roles:
            return "subchief_1"
        if "subchief_2" not in roles:
            return "subchief_2"
        return "agent"

    def save_state(self):
        data = {
            "users_db": self.users_db,
            "current_user": self.current_user,
            "settings": self.settings,
            "connected_ais": self.connected_ais,
            "active_instance_id": self.active_instance_id,
            "tabs_data": self.tabs_data,
            "current_tab_id": self.current_tab_id,
            "tab_counter": self.tab_counter,
        }
        try:
            with open(SAVE_FILE, "w", encoding="utf-8") as f:
                json.dump(data, f, ensure_ascii=False, indent=2)
        except Exception as e:
            print("Erreur de sauvegarde :", e)

    def load_state(self):
        if os.path.exists(SAVE_FILE):
            try:
                with open(SAVE_FILE, "r", encoding="utf-8") as f:
                    data = json.load(f)
                self.users_db = data.get("users_db", {})
                saved_user = data.get("current_user")
                self.current_user = saved_user if saved_user in self.users_db else None
                loaded_settings = data.get("settings", {})
                if isinstance(loaded_settings, dict):
                    self.settings.update(loaded_settings)

                raw_conn = data.get("connected_ais", {})
                if self.current_user:
                    migrated = {}
                    for k, v in raw_conn.items():
                        if v.get("owner") != self.current_user:
                            continue
                        if "model_name" not in v:
                            v["model_name"] = k
                        if "instance_id" not in v:
                            v["instance_id"] = k
                        if "account_label" not in v:
                            v["account_label"] = self.current_user
                        if "role_in_team" not in v:
                            v["role_in_team"] = "agent"
                        if "agent_specialty" not in v:
                            v["agent_specialty"] = self.get_model_meta(v["model_name"])["role"]
                        migrated[k] = v
                    self.connected_ais = migrated
                else:
                    self.connected_ais = {}

                self.active_instance_id = data.get("active_instance_id", "")
                self.tabs_data = data.get("tabs_data", [])
                self.current_tab_id = data.get("current_tab_id", None)
                self.tab_counter = data.get("tab_counter", 1)
            except Exception:
                pass

        if not self.tabs_data:
            self.create_new_tab_data("Discussion 1")

    def create_new_tab_data(self, title=None):
        if not title:
            self.tab_counter += 1
            title = f"Discussion {self.tab_counter}"
        new_id = int(time.time() * 1000) + random.randint(1, 999)
        dnd_hint = "Glisse-dépose des fichiers ou clique sur 📎." if HAS_DND else "Clique sur 📎 pour joindre des fichiers."
        tab = {
            "id": new_id,
            "title": title,
            "messages": [
                {
                    "sender": "Système",
                    "text": (
                        f"Nouvel onglet prêt. Utilise la barre latérale ou '👑 Équipe' pour organiser Chef, Sous-Chefs et Agents, "
                        f"et '⚙ Paramètres' pour le thème, le mode d'équipe ou l'économie de tokens. {dnd_hint}"
                    ),
                    "tag": "system_msg"
                }
            ]
        }
        self.tabs_data.append(tab)
        self.current_tab_id = new_id
        self.save_state()
        return tab

    def get_current_tab(self):
        for t in self.tabs_data:
            if t["id"] == self.current_tab_id:
                return t
        if self.tabs_data:
            self.current_tab_id = self.tabs_data[0]["id"]
            return self.tabs_data[0]
        return self.create_new_tab_data("Discussion 1")

    def estimate_tokens(self, text: str) -> int:
        if not text:
            return 0
        return max(1, int(len(text) / 3.8))

    def _compress_for_token_saver(self, text: str, max_chars: int = 900) -> str:
        if not text:
            return ""
        compact = re.sub(r"[ \t]+", " ", text)
        compact = re.sub(r"\n{2,}", "\n", compact).strip()
        if len(compact) > max_chars:
            compact = compact[:max_chars].rstrip() + "… [tronqué: mode économie de tokens]"
        return compact

    def copy_text_to_clipboard(self, text: str, notify: bool = True):
        try:
            self.root.clipboard_clear()
            self.root.clipboard_append(text)
            self.root.update()
            if notify:
                self.status_indicator.config(text="📋 Copié !", fg=self.theme["accent"])
                self.root.after(2500, lambda: self.set_busy(0))
        except Exception as e:
            messagebox.showerror("Erreur presse-papiers", f"Impossible de copier : {e}")

    def record_and_show_error(self, source_label: str, friendly_msg: str, raw_details: str = "", show_popup: bool = False):
        timestamp = time.strftime("%Y-%m-%d %H:%M:%S")
        report = (
            f"=== RAPPORT D'ERREUR AI HUB ({timestamp}) ===\n"
            f"Source : {source_label}\n"
            f"Diagnostic : {friendly_msg}\n"
            f"Détails techniques :\n{raw_details or friendly_msg}\n"
            f"==========================================="
        )
        self.last_error_report = report
        self.error_logs.append(report)
        self.copy_err_header_btn.config(state="normal", bg=self.theme["elevated"], fg=self.theme["danger"])

        display_block = (
            f"❌ {friendly_msg}\n"
            f"--- Détails copiables ---\n"
            f"{raw_details or friendly_msg}\n"
            f"💡 Clique sur '📋 Erreur' en haut ou le bouton ci-dessous pour copier le rapport."
        )
        self.add_message_to_tab(source_label, display_block, "error_msg", error_payload=report)

        if show_popup:
            self.open_copyable_error_modal(source_label, report)

    def open_copyable_error_modal(self, title_source: str, report_text: str):
        t = self.theme
        win = tk.Toplevel(self.root)
        win.title(f"Détails de l'erreur — {title_source}")
        win.geometry("640x400")
        win.configure(bg=t["surface"])
        win.transient(self.root)

        tk.Label(
            win, text=f"⚠ Erreur détectée ({title_source})",
            font=("Segoe UI", 12, "bold"), bg=t["surface"], fg=t["danger"]
        ).pack(pady=(12, 4), padx=16, anchor="w")

        tk.Label(
            win, text="Copie ce rapport d'un clic et colle-le directement ici :",
            font=("Segoe UI", 9), bg=t["surface"], fg=t["muted"]
        ).pack(pady=(0, 8), padx=16, anchor="w")

        txt = tk.Text(
            win, bg=t["bg"], fg=t["danger"], font=("Consolas", 9),
            wrap="word", relief="flat", padx=10, pady=10
        )
        txt.pack(fill="both", expand=True, padx=16, pady=(0, 10))
        txt.insert("1.0", report_text)
        txt.configure(state="disabled")

        bar = tk.Frame(win, bg=t["surface"])
        bar.pack(pady=(0, 12))

        def do_copy():
            self.copy_text_to_clipboard(report_text, notify=True)
            copy_b.config(text="✓ Copié !", bg=t["success"], fg=t["accent_fg"])

        copy_b = tk.Button(
            bar, text="📋 Copier tout le message d'erreur", font=("Segoe UI", 10, "bold"),
            bg=t["accent"], fg=t["accent_fg"], relief="flat", padx=16, pady=7, cursor="hand2",
            command=do_copy
        )
        copy_b.pack(side="left", padx=6)

        tk.Button(
            bar, text="Fermer", font=("Segoe UI", 9, "bold"),
            bg=t["elevated"], fg=t["text"], relief="flat", padx=14, pady=7, cursor="hand2",
            command=win.destroy
        ).pack(side="left", padx=6)

    def copy_last_error(self):
        if not self.last_error_report:
            messagebox.showinfo("Aucune erreur", "Aucune erreur enregistrée pour le moment.")
            return
        self.copy_text_to_clipboard(self.last_error_report, notify=True)
        self.open_copyable_error_modal("Dernière erreur enregistrée", self.last_error_report)

    def toggle_sidebar(self):
        self.settings["sidebar_visible"] = not bool(self.settings.get("sidebar_visible", True))
        self.save_state()
        self.rebuild_ui_with_theme()

    # --- INTERFACE GRAPHIQUE STYLE LINEAR / CLAUDE / VERCEL ---
    def build_ui(self):
        t = self.theme
        fsize = int(self.settings.get("font_size", 11))

        # Barre supérieure minimaliste
        topbar = tk.Frame(self.root, bg=t["sidebar"], height=50, highlightbackground=t["border"], highlightthickness=1)
        topbar.pack(side="top", fill="x")
        topbar.pack_propagate(False)

        left_tb = tk.Frame(topbar, bg=t["sidebar"])
        left_tb.pack(side="left", padx=12)

        self._make_btn(left_tb, "☰", self.toggle_sidebar, bg=t["elevated"], fg=t["text"], font_size=10, padx=8, pady=3, padx_outer=(0, 8))

        tk.Label(
            left_tb, text="✦ AI WORKSPACE", font=("Segoe UI", 11, "bold"),
            bg=t["sidebar"], fg=t["text"]
        ).pack(side="left", padx=(0, 12))

        self.account_btn = tk.Button(
            left_tb, text="🔵 Connexion", font=("Segoe UI", 8, "bold"),
            bg=t["elevated"], fg=t["accent"], activebackground=t["border"], activeforeground=t["text"],
            relief="flat", padx=10, pady=4, cursor="hand2", command=self.open_google_3step_modal
        )
        self.account_btn.pack(side="left", padx=(0, 10))

        self.status_indicator = tk.Label(
            left_tb, text="● Prêt", font=("Segoe UI", 8, "bold"),
            bg=t["sidebar"], fg=t["success"]
        )
        self.status_indicator.pack(side="left", padx=(0, 8))

        self.token_badge = tk.Label(
            left_tb, text="", font=("Segoe UI", 8, "bold"),
            bg=t["elevated"], fg=t["warning"], padx=7, pady=2
        )
        self.token_badge.pack(side="left")

        right_tb = tk.Frame(topbar, bg=t["sidebar"])
        right_tb.pack(side="right", padx=12)

        self._make_btn(right_tb, "💾 Exporter", self.export_current_chat, bg=t["elevated"], fg=t["text"], font_size=8, padx=9, pady=4, padx_outer=(4, 0))
        self.copy_err_header_btn = self._make_btn(
            right_tb, "📋 Erreur", self.copy_last_error,
            bg=t["elevated"], fg=t["danger"], font_size=8, padx=9, pady=4, padx_outer=(4, 0)
        )
        self._make_btn(right_tb, "⚙ Paramètres", self.open_settings_modal, bg=t["elevated"], fg=t["accent"], font_size=8, padx=10, pady=4, padx_outer=(4, 0))

        # Corps principal : Sidebar gauche + Workspace central
        main_body = tk.Frame(self.root, bg=t["bg"])
        main_body.pack(side="top", fill="both", expand=True)

        if self.settings.get("sidebar_visible", True):
            sidebar = tk.Frame(main_body, bg=t["sidebar"], width=285, highlightbackground=t["border"], highlightthickness=1)
            sidebar.pack(side="left", fill="y", padx=(10, 0), pady=10)
            sidebar.pack_propagate(False)

            sb_head = tk.Frame(sidebar, bg=t["sidebar"], padx=12, pady=10)
            sb_head.pack(fill="x")
            tk.Label(sb_head, text="ESPACE DE TRAVAIL", bg=t["sidebar"], fg=t["muted"], font=("Segoe UI", 8, "bold")).pack(anchor="w")

            sb_actions = tk.Frame(sidebar, bg=t["sidebar"], padx=10)
            sb_actions.pack(fill="x", pady=(0, 8))

            self._make_btn(
                sb_actions, "🔌 + IA", self.open_single_connection_modal,
                bg=t["accent"], fg=t["accent_fg"], font_size=8, padx=8, pady=5, padx_outer=(0, 4)
            )
            self._make_btn(
                sb_actions, "🌐 Catalogue", self.open_bulk_catalog_modal,
                bg=t["elevated"], fg=t["accent"], font_size=8, padx=8, pady=5, padx_outer=(0, 4)
            )
            self._make_btn(
                sb_actions, "👑 Équipe", self.open_team_hierarchy_modal,
                bg=t["elevated"], fg=t["subchief"], font_size=8, padx=8, pady=5, padx_outer=(0, 0)
            )

            tk.Frame(sidebar, bg=t["border"], height=1).pack(fill="x", padx=10, pady=4)

            tk.Label(sidebar, text="INSTANCES CONNECTÉES", bg=t["sidebar"], fg=t["muted"], font=("Segoe UI", 8, "bold"), padx=12).pack(anchor="w", pady=(6, 4))

            sb_list_wrap = tk.Frame(sidebar, bg=t["sidebar"])
            sb_list_wrap.pack(fill="both", expand=True, padx=10, pady=(0, 8))

            self.sidebar_canvas = tk.Canvas(sb_list_wrap, bg=t["sidebar"], highlightthickness=0)
            sb_scroll = ttk.Scrollbar(sb_list_wrap, orient="vertical", command=self.sidebar_canvas.yview)
            self.sidebar_list_frame = tk.Frame(self.sidebar_canvas, bg=t["sidebar"])

            self.sidebar_list_frame.bind("<Configure>", lambda e: self.sidebar_canvas.configure(scrollregion=self.sidebar_canvas.bbox("all")))
            self.sidebar_canvas.create_window((0, 0), window=self.sidebar_list_frame, anchor="nw", width=245)
            self.sidebar_canvas.configure(yscrollcommand=sb_scroll.set)

            self.sidebar_canvas.pack(side="left", fill="both", expand=True)
            sb_scroll.pack(side="right", fill="y")

            sb_foot = tk.Frame(sidebar, bg=t["sidebar"], padx=10, pady=8)
            sb_foot.pack(fill="x")
            self._make_btn(
                sb_foot, "⛔ Tout déconnecter", self.disconnect_all_ais,
                bg=t["card"], fg=t["danger"], font_size=8, padx=8, pady=5, padx_outer=(0, 0), fill="x"
            )

        # Workspace central
        workspace = tk.Frame(main_body, bg=t["bg"])
        workspace.pack(side="left", fill="both", expand=True, padx=10, pady=10)

        # Barre d'onglets
        tabs_bar = tk.Frame(workspace, bg=t["surface"], height=36, highlightbackground=t["border"], highlightthickness=1)
        tabs_bar.pack(side="top", fill="x", pady=(0, 8))
        tabs_bar.pack_propagate(False)

        self.tabs_container = tk.Frame(tabs_bar, bg=t["surface"])
        self.tabs_container.pack(side="left", fill="y", padx=6)

        self._make_btn(tabs_bar, "+ Onglet", self.on_add_tab, bg=t["elevated"], fg=t["success"], font_size=8, padx=9, pady=3, padx_outer=(6, 0))

        # Barre compacte de sélection IA / Mode équipe / Éco-tokens
        mode_strip = tk.Frame(workspace, bg=t["surface"], padx=10, pady=6, highlightbackground=t["border"], highlightthickness=1)
        mode_strip.pack(side="top", fill="x", pady=(0, 8))

        r_top = tk.Frame(mode_strip, bg=t["surface"])
        r_top.pack(fill="x")

        tk.Label(r_top, text="IA solo :", bg=t["surface"], fg=t["muted"], font=("Segoe UI", 8, "bold")).pack(side="left", padx=(0, 4))
        self.active_ai_var = tk.StringVar()
        self.ai_selector_combo = ttk.Combobox(r_top, textvariable=self.active_ai_var, state="readonly", width=34, font=("Segoe UI", 9))
        self.ai_selector_combo.pack(side="left", padx=(0, 10))
        self.ai_selector_combo.bind("<<ComboboxSelected>>", self.on_switch_active_ai)

        self.team_mode_var = tk.BooleanVar(value=False)
        self.team_check = tk.Checkbutton(
            r_top, text="Mode Équipe", variable=self.team_mode_var,
            bg=t["surface"], fg=t["subchief"], selectcolor=t["elevated"],
            activebackground=t["surface"], activeforeground=t["subchief"],
            font=("Segoe UI", 8, "bold"), cursor="hand2", command=self.on_toggle_team_mode
        )
        self.team_check.pack(side="left", padx=(0, 6))

        mode_names = [v["label"] for v in TEAM_MODES.values()]
        self._mode_label_to_key = {v["label"]: k for k, v in TEAM_MODES.items()}
        self.team_mode_combo_var = tk.StringVar(value=TEAM_MODES[self.settings.get("team_mode", "hierarchy_4step")]["label"])
        self.team_mode_combo = ttk.Combobox(
            r_top, textvariable=self.team_mode_combo_var, values=mode_names,
            state="readonly", width=34, font=("Segoe UI", 8)
        )
        self.team_mode_combo.pack(side="left")
        self.team_mode_combo.bind("<<ComboboxSelected>>", self.on_team_mode_combo_change)

        r_bot = tk.Frame(mode_strip, bg=t["surface"])
        r_bot.pack(fill="x", pady=(4, 0))

        self.token_saver_var = tk.BooleanVar(value=bool(self.settings.get("token_saver", False)))
        self.token_saver_check = tk.Checkbutton(
            r_bot, text="🔻 Éco-tokens", variable=self.token_saver_var,
            bg=t["surface"], fg=t["warning"], selectcolor=t["elevated"],
            activebackground=t["surface"], activeforeground=t["warning"],
            font=("Segoe UI", 8, "bold"), cursor="hand2", command=self.on_toggle_token_saver
        )
        self.token_saver_check.pack(side="left")

        tk.Label(
            r_bot,
            text="Réduit le contexte et la longueur des réponses (peut diminuer la précision ou les détails).",
            bg=t["surface"], fg=t["muted"], font=("Segoe UI", 8)
        ).pack(side="left", padx=(8, 0))

        # Zone de saisie en bas (style composer moderne)
        bottom_box = tk.Frame(workspace, bg=t["bg"])
        bottom_box.pack(side="bottom", fill="x", pady=(8, 0))

        self.attachments_bar = tk.Frame(bottom_box, bg=t["bg"])
        self.attachments_bar.pack(fill="x", pady=(0, 4))

        input_wrapper = tk.Frame(
            bottom_box, bg=t["card"], height=54,
            highlightbackground=t["border"], highlightthickness=1
        )
        input_wrapper.pack(fill="x")
        input_wrapper.pack_propagate(False)
        self.input_wrapper = input_wrapper

        attach_btn = tk.Button(
            input_wrapper, text="📎", font=("Segoe UI", 12, "bold"),
            bg=t["card"], fg=t["accent"], activebackground=t["elevated"], activeforeground=t["text"],
            relief="flat", padx=8, cursor="hand2", command=self.attach_files_dialog
        )
        attach_btn.pack(side="left", padx=(8, 2))

        self.prompt_entry = tk.Entry(
            input_wrapper, bg=t["card"], fg=t["text"], font=("Segoe UI", fsize),
            relief="flat", insertbackground=t["text"]
        )
        self.prompt_entry.pack(side="left", fill="both", expand=True, padx=(6, 10))
        self.prompt_entry.insert(0, PLACEHOLDER_TEXT)
        self.prompt_entry.bind("<FocusIn>", self.on_input_focus_in)
        self.prompt_entry.bind("<FocusOut>", self.on_input_focus_out)
        self.prompt_entry.bind("<Return>", self.send_message)

        self.send_btn = tk.Button(
            input_wrapper, text="➤ Envoyer", font=("Segoe UI", 9, "bold"),
            bg=t["accent"], fg=t["accent_fg"], activebackground=t["accent_hover"], activeforeground=t["accent_fg"],
            relief="flat", padx=14, pady=6, cursor="hand2", command=self.send_message
        )
        self.send_btn.pack(side="right", padx=8, pady=8)

        # Zone centrale de messages
        chat_container = tk.Frame(
            workspace, bg=t["surface"],
            highlightbackground=t["border"], highlightthickness=1
        )
        chat_container.pack(side="top", fill="both", expand=True)

        self.chat_display = tk.Text(
            chat_container, bg=t["surface"], fg=t["text"], font=("Segoe UI", fsize),
            wrap="word", relief="flat", padx=26, pady=16, state="disabled",
            insertbackground=t["text"], spacing1=3, spacing3=6
        )
        scrollbar = ttk.Scrollbar(chat_container, command=self.chat_display.yview)
        self.chat_display.configure(yscrollcommand=scrollbar.set)

        scrollbar.pack(side="right", fill="y")
        self.chat_display.pack(side="left", fill="both", expand=True)

        self.configure_chat_tags()

    def on_input_focus_in(self, event):
        self.input_wrapper.config(highlightbackground=self.theme["accent"])
        self.clear_placeholder(event)

    def on_input_focus_out(self, event):
        self.input_wrapper.config(highlightbackground=self.theme["border"])
        self.restore_placeholder(event)

    def render_sidebar_instances(self):
        if not hasattr(self, "sidebar_list_frame") or not self.sidebar_list_frame.winfo_exists():
            return
        t = self.theme
        for w in self.sidebar_list_frame.winfo_children():
            w.destroy()

        if not self.connected_ais:
            tk.Label(
                self.sidebar_list_frame,
                text="Aucune IA connectée.\nClique sur '+ IA' ou 'Catalogue'.",
                bg=t["sidebar"], fg=t["muted"], font=("Segoe UI", 8), justify="left"
            ).pack(anchor="w", pady=6, padx=4)
            return

        role_badge = {
            "chief": ("👑 CHEF", t["chief"]),
            "subchief_1": ("🥈 SOUS-CHEF 1", t["subchief"]),
            "subchief_2": ("🥈 SOUS-CHEF 2", t["subchief"]),
            "agent": ("🤖 AGENT", t["success"]),
            "excluded": ("⏸ PAUSE", t["muted"]),
        }

        for iid, info in self.connected_ais.items():
            is_sel = (iid == self.active_instance_id)
            card_bg = t["elevated"] if is_sel else t["card"]
            border_c = t["accent"] if is_sel else t["border"]

            item_box = tk.Frame(
                self.sidebar_list_frame, bg=card_bg, padx=8, pady=6,
                highlightbackground=border_c, highlightthickness=1
            )
            item_box.pack(fill="x", pady=3)

            r_key = info.get("role_in_team", "agent")
            b_txt, b_col = role_badge.get(r_key, ("🤖 AGENT", t["success"]))

            top_l = tk.Frame(item_box, bg=card_bg)
            top_l.pack(fill="x")
            tk.Label(top_l, text=b_txt, bg=card_bg, fg=b_col, font=("Segoe UI", 7, "bold")).pack(side="left")
            tk.Label(top_l, text=info.get("category", ""), bg=card_bg, fg=t["muted"], font=("Segoe UI", 7, "bold")).pack(side="right")

            m_lbl = tk.Label(
                item_box, text=info.get("model_name", iid),
                bg=card_bg, fg=t["text"], font=("Segoe UI", 8, "bold"), anchor="w", justify="left", wraplength=215
            )
            m_lbl.pack(fill="x", anchor="w", pady=(2, 0))

            acc_lbl = tk.Label(
                item_box, text=f"Compte : {info.get('account_label', 'Compte 1')}",
                bg=card_bg, fg=t["muted"], font=("Segoe UI", 7), anchor="w"
            )
            acc_lbl.pack(fill="x", anchor="w")

            def select_inst(event=None, target=iid):
                self.active_instance_id = target
                self.team_mode_var.set(False)
                self.save_state()
                self.refresh_all_views()

            for w in (item_box, top_l, m_lbl, acc_lbl):
                w.bind("<Button-1>", select_inst)
                w.configure(cursor="hand2")

    def configure_chat_tags(self):
        t = self.theme
        fsize = int(self.settings.get("font_size", 11))
        self.chat_display.configure(bg=t["surface"], fg=t["text"], font=("Segoe UI", fsize), insertbackground=t["text"])
        self.chat_display.tag_configure("user_name", foreground=t["accent"], font=("Segoe UI", fsize, "bold"), lmargin1=6, spacing1=6)
        self.chat_display.tag_configure("ai_name", foreground=t["success"], font=("Segoe UI", fsize, "bold"), lmargin1=6, spacing1=6)
        self.chat_display.tag_configure("team_name", foreground=t["subchief"], font=("Segoe UI", fsize, "bold"), lmargin1=6, spacing1=6)
        self.chat_display.tag_configure("chief_name", foreground=t["chief"], font=("Segoe UI", fsize + 1, "bold"), lmargin1=6, spacing1=8)
        self.chat_display.tag_configure("error_msg", foreground=t["danger"], font=("Segoe UI", fsize - 1, "bold"), lmargin1=6)
        self.chat_display.tag_configure("system_msg", foreground=t["muted"], font=("Segoe UI", fsize - 1, "italic"), lmargin1=6)
        self.chat_display.tag_configure(
            "code_block",
            background=t["code_bg"],
            foreground=t["code_fg"],
            font=("Consolas", max(9, fsize - 1)),
            lmargin1=20,
            lmargin2=20,
            rmargin=20,
            spacing1=5,
            spacing3=5,
        )

    def rebuild_ui_with_theme(self):
        self.theme = THEMES.get(self.settings.get("theme", "linear_dark"), THEMES["linear_dark"])
        self.root.configure(bg=self.theme["bg"])
        self.setup_styles()
        for w in self.root.winfo_children():
            w.destroy()
        self.build_ui()
        self.enable_drag_and_drop()
        self.refresh_all_views()

    def on_team_mode_combo_change(self, event=None):
        chosen = self.team_mode_combo_var.get()
        key = self._mode_label_to_key.get(chosen, "hierarchy_4step")
        self.settings["team_mode"] = key
        self.save_state()
        desc = TEAM_MODES[key]["desc"]
        self.add_message_to_tab("Mode d'équipe changé", f"{chosen}\n{desc}", "system_msg")

    def on_toggle_token_saver(self):
        active = bool(self.token_saver_var.get())
        self.settings["token_saver"] = active
        self.save_state()
        self.update_token_badge()
        if active:
            self.add_message_to_tab(
                "Réduction de tokens ACTIVÉE",
                "🔻 Mode réduction de tokens activé : l'historique, les prompts et les réponses sont raccourcis pour économiser des tokens. Cela peut affecter le niveau de détail ou la précision du résultat.",
                "system_msg"
            )
        else:
            self.add_message_to_tab(
                "Réduction de tokens DÉSACTIVÉE",
                "✓ Mode standard rétabli : contexte complet et réponses détaillées.",
                "system_msg"
            )

    def update_token_badge(self):
        if self.settings.get("token_saver"):
            self.token_badge.config(text="🔻 ÉCO TOKENS", fg=self.theme["warning"])
        else:
            self.token_badge.config(text="✦ STANDARD", fg=self.theme["muted"])

    # --- PARAMÈTRES COMPLETS ---
    def open_settings_modal(self):
        t = self.theme
        win = tk.Toplevel(self.root)
        win.title("Paramètres — Style graphique, Modes d'équipe, Tokens & Multi-Comptes")
        win.geometry("680x620")
        win.configure(bg=t["surface"])
        win.transient(self.root)
        win.grab_set()

        tk.Label(
            win, text="⚙ Paramètres de l'Application & de l'Équipe IA",
            font=("Segoe UI", 14, "bold"), bg=t["surface"], fg=t["text"]
        ).pack(pady=(14, 4), padx=20, anchor="w")

        tk.Label(
            win, text="Personnalise l'apparence, le comportement collectif des IA, les limites de tokens et la bascule multi-comptes.",
            font=("Segoe UI", 9), bg=t["surface"], fg=t["muted"]
        ).pack(pady=(0, 10), padx=20, anchor="w")

        box = tk.Frame(win, bg=t["card"], padx=18, pady=14, highlightbackground=t["border"], highlightthickness=1)
        box.pack(fill="both", expand=True, padx=20, pady=(0, 12))

        tk.Label(box, text="1. Style graphique & Typographie", bg=t["card"], fg=t["accent"], font=("Segoe UI", 10, "bold")).pack(anchor="w")

        row_theme = tk.Frame(box, bg=t["card"])
        row_theme.pack(fill="x", pady=(6, 10))
        tk.Label(row_theme, text="Thème visuel :", bg=t["card"], fg=t["text"], font=("Segoe UI", 9), width=22, anchor="w").pack(side="left")

        theme_keys = list(THEMES.keys())
        theme_names = [THEMES[k]["name"] for k in theme_keys]
        name_to_tkey = {THEMES[k]["name"]: k for k in theme_keys}
        cur_tkey = self.settings.get("theme", "linear_dark")
        theme_var = tk.StringVar(value=THEMES.get(cur_tkey, THEMES["linear_dark"])["name"])
        ttk.Combobox(row_theme, textvariable=theme_var, values=theme_names, state="readonly", width=28, font=("Segoe UI", 9)).pack(side="left")

        tk.Label(row_theme, text="Taille texte :", bg=t["card"], fg=t["text"], font=("Segoe UI", 9)).pack(side="left", padx=(16, 6))
        font_var = tk.IntVar(value=int(self.settings.get("font_size", 11)))
        tk.Spinbox(row_theme, from_=9, to=16, textvariable=font_var, width=5, bg=t["elevated"], fg=t["text"], relief="flat", font=("Segoe UI", 9)).pack(side="left")

        tk.Label(box, text="2. Mode de collaboration quand les IA travaillent ensemble", bg=t["card"], fg=t["subchief"], font=("Segoe UI", 10, "bold")).pack(anchor="w", pady=(4, 0))
        mode_keys = list(TEAM_MODES.keys())
        mode_labels = [TEAM_MODES[k]["label"] for k in mode_keys]
        label_to_mkey = {TEAM_MODES[k]["label"]: k for k in mode_keys}
        cur_mkey = self.settings.get("team_mode", "hierarchy_4step")
        mode_var = tk.StringVar(value=TEAM_MODES.get(cur_mkey, TEAM_MODES["hierarchy_4step"])["label"])
        mode_cb = ttk.Combobox(box, textvariable=mode_var, values=mode_labels, state="readonly", width=56, font=("Segoe UI", 9))
        mode_cb.pack(anchor="w", pady=(6, 4))

        mode_desc_lbl = tk.Label(box, text=TEAM_MODES[cur_mkey]["desc"], bg=t["card"], fg=t["muted"], font=("Segoe UI", 8), wraplength=600, justify="left")
        mode_desc_lbl.pack(anchor="w", pady=(0, 10))

        def on_mode_pick(ev=None):
            mk = label_to_mkey.get(mode_var.get(), "hierarchy_4step")
            mode_desc_lbl.config(text=TEAM_MODES[mk]["desc"])

        mode_cb.bind("<<ComboboxSelected>>", on_mode_pick)

        tk.Label(box, text="3. Tokens, Contexte & Réduction de consommation", bg=t["card"], fg=t["warning"], font=("Segoe UI", 10, "bold")).pack(anchor="w", pady=(4, 0))

        saver_modal_var = tk.BooleanVar(value=bool(self.settings.get("token_saver", False)))
        tk.Checkbutton(
            box,
            text="Activer la réduction de tokens (réduit la longueur des messages, de l'historique et des réponses)",
            variable=saver_modal_var,
            bg=t["card"], fg=t["warning"], selectcolor=t["elevated"],
            activebackground=t["card"], activeforeground=t["warning"],
            font=("Segoe UI", 9, "bold"), cursor="hand2"
        ).pack(anchor="w", pady=(6, 2))

        tk.Label(
            box,
            text="⚠ Précision importante : quand la réduction de tokens est active, l'IA reçoit moins de contexte et donne des réponses plus courtes, ce qui risque d'affecter la précision, la complétude ou la finesse du résultat.",
            bg=t["card"], fg=t["danger"], font=("Segoe UI", 8), wraplength=600, justify="left"
        ).pack(anchor="w", pady=(0, 8))

        row_tok = tk.Frame(box, bg=t["card"])
        row_tok.pack(fill="x", pady=(0, 10))

        tk.Label(row_tok, text="Max tokens / réponse :", bg=t["card"], fg=t["text"], font=("Segoe UI", 9), width=22, anchor="w").pack(side="left")
        max_tok_var = tk.IntVar(value=int(self.settings.get("max_tokens", 1800)))
        tk.Spinbox(row_tok, from_=256, to=4096, increment=128, textvariable=max_tok_var, width=8, bg=t["elevated"], fg=t["text"], relief="flat", font=("Segoe UI", 9)).pack(side="left")

        tk.Label(row_tok, text="Tours d'historique :", bg=t["card"], fg=t["text"], font=("Segoe UI", 9)).pack(side="left", padx=(16, 6))
        hist_var = tk.IntVar(value=int(self.settings.get("history_turns", 6)))
        tk.Spinbox(row_tok, from_=1, to=20, textvariable=hist_var, width=5, bg=t["elevated"], fg=t["text"], relief="flat", font=("Segoe UI", 9)).pack(side="left")

        tk.Label(box, text="4. Multi-Comptes & Affichage", bg=t["card"], fg=t["success"], font=("Segoe UI", 10, "bold")).pack(anchor="w", pady=(4, 0))

        failover_var = tk.BooleanVar(value=bool(self.settings.get("auto_failover_account", True)))
        tk.Checkbutton(
            box,
            text="Bascule automatique vers un autre compte de la même IA en cas d'erreur / quota (402 / 429)",
            variable=failover_var,
            bg=t["card"], fg=t["text"], selectcolor=t["elevated"],
            activebackground=t["card"], activeforeground=t["text"], font=("Segoe UI", 9), cursor="hand2"
        ).pack(anchor="w", pady=(4, 2))

        steps_var = tk.BooleanVar(value=bool(self.settings.get("show_intermediate_steps", True)))
        tk.Checkbutton(
            box,
            text="Afficher les étapes intermédiaires (Plan du Chef, Agents, Sous-Chefs) avant la synthèse finale",
            variable=steps_var,
            bg=t["card"], fg=t["text"], selectcolor=t["elevated"],
            activebackground=t["card"], activeforeground=t["text"], font=("Segoe UI", 9), cursor="hand2"
        ).pack(anchor="w", pady=(2, 4))

        btn_bar = tk.Frame(win, bg=t["surface"])
        btn_bar.pack(pady=(0, 14))

        def apply_settings():
            old_theme = self.settings.get("theme", "linear_dark")
            old_font = int(self.settings.get("font_size", 11))

            new_theme = name_to_tkey.get(theme_var.get(), "linear_dark")
            new_font = max(9, min(16, int(font_var.get())))
            new_mode = label_to_mkey.get(mode_var.get(), "hierarchy_4step")
            new_saver = bool(saver_modal_var.get())

            self.settings["theme"] = new_theme
            self.settings["font_size"] = new_font
            self.settings["team_mode"] = new_mode
            self.settings["token_saver"] = new_saver
            self.settings["max_tokens"] = max(256, min(4096, int(max_tok_var.get())))
            self.settings["history_turns"] = max(1, min(20, int(hist_var.get())))
            self.settings["auto_failover_account"] = bool(failover_var.get())
            self.settings["show_intermediate_steps"] = bool(steps_var.get())

            self.save_state()
            win.destroy()

            if new_theme != old_theme or new_font != old_font:
                self.rebuild_ui_with_theme()
            else:
                self.team_mode_combo_var.set(TEAM_MODES[new_mode]["label"])
                self.token_saver_var.set(new_saver)
                self.update_token_badge()
                self.add_message_to_tab("Paramètres enregistrés", "✓ Tous les paramètres ont été mis à jour.", "system_msg")

        tk.Button(
            btn_bar, text="✓ Enregistrer & Appliquer", font=("Segoe UI", 10, "bold"),
            bg=t["success"], fg=t["accent_fg"], relief="flat", padx=18, pady=8, cursor="hand2",
            command=apply_settings
        ).pack(side="left", padx=6)

        tk.Button(
            btn_bar, text="Fermer", font=("Segoe UI", 9, "bold"),
            bg=t["elevated"], fg=t["text"], relief="flat", padx=14, pady=8, cursor="hand2",
            command=win.destroy
        ).pack(side="left", padx=6)

    # --- GLISSER-DÉPOSER & PIÈCES JOINTES ---
    def enable_drag_and_drop(self):
        if not HAS_DND:
            return
        for widget in (self.root, self.chat_display, self.prompt_entry, self.input_wrapper):
            try:
                widget.drop_target_register(DND_FILES)
                widget.dnd_bind("<<Drop>>", self.on_file_drop)
            except Exception:
                pass

    def _parse_dropped_paths(self, raw_data: str) -> list[str]:
        if not raw_data:
            return []
        tokens = re.findall(r"\{[^}]+\}|\S+", raw_data.strip())
        paths = []
        for tok in tokens:
            clean = tok.strip("{}").strip()
            if os.path.isfile(clean):
                paths.append(clean)
        return paths

    def on_file_drop(self, event):
        paths = self._parse_dropped_paths(getattr(event, "data", ""))
        if not paths:
            self.add_message_to_tab("Système", "⚠ Aucun fichier valide détecté lors du glisser-déposer.", "system_msg")
            return
        self.attach_files(paths)

    def attach_files_dialog(self):
        filepaths = filedialog.askopenfilenames(
            title="Choisir un ou plusieurs fichiers à envoyer à l'IA",
            filetypes=[
                ("Tous les fichiers", "*.*"),
                ("Code & Texte", "*.py *.js *.ts *.html *.css *.json *.md *.txt *.csv *.xml *.yaml *.yml"),
            ]
        )
        if filepaths:
            self.attach_files(list(filepaths))

    def attach_files(self, filepaths: list[str]):
        added = 0
        for path in filepaths:
            if not os.path.isfile(path):
                continue
            name = os.path.basename(path)
            if any(f["path"] == path for f in self.attached_files):
                continue
            try:
                size = os.path.getsize(path)
                if size > 500_000:
                    self.add_message_to_tab("Système", f"⚠ Fichier ignoré ({name} dépasse 500 Ko).", "error_msg")
                    continue
                with open(path, "r", encoding="utf-8", errors="replace") as f:
                    content = f.read()
                self.attached_files.append({"path": path, "name": name, "content": content})
                added += 1
            except Exception as exc:
                self.record_and_show_error(f"Lecture fichier ({name})", f"Impossible de lire {name}", traceback.format_exc())

        if added > 0:
            self.render_attachments_bar()
            self.add_message_to_tab(
                "Fichiers joints",
                f"📎 {added} fichier(s) ajouté(s). Écris ton message puis appuie sur Entrée.",
                "system_msg"
            )

    def remove_attached_file(self, path: str):
        self.attached_files = [f for f in self.attached_files if f["path"] != path]
        self.render_attachments_bar()

    def render_attachments_bar(self):
        t = self.theme
        for w in self.attachments_bar.winfo_children():
            w.destroy()
        if not self.attached_files:
            return
        for item in self.attached_files:
            chip = tk.Frame(self.attachments_bar, bg=t["elevated"], padx=8, pady=3)
            chip.pack(side="left", padx=(0, 6), pady=2)
            tk.Label(
                chip, text=f"📄 {item['name']}", bg=t["elevated"], fg=t["accent"], font=("Segoe UI", 8, "bold")
            ).pack(side="left")
            tk.Button(
                chip, text="×", bg=t["elevated"], fg=t["danger"], font=("Segoe UI", 8, "bold"),
                relief="flat", padx=4, cursor="hand2",
                command=lambda p=item["path"]: self.remove_attached_file(p)
            ).pack(side="left", padx=(4, 0))

    def _build_prompt_with_attachments(self, user_msg: str, files_snapshot: list[dict]) -> str:
        if not files_snapshot:
            return user_msg
        saver = bool(self.settings.get("token_saver", False))
        limit_per_file = 2500 if saver else 12000
        blocks = []
        for item in files_snapshot:
            ext = os.path.splitext(item["name"])[1].lstrip(".")
            snippet = item["content"][:limit_per_file]
            if saver:
                snippet = self._compress_for_token_saver(snippet, max_chars=2200)
            blocks.append(f"Fichier : {item['name']}\n```{ext}\n{snippet}\n```")
        return f"{user_msg}\n\n--- Fichiers joints ---\n" + "\n\n".join(blocks)

    def set_busy(self, delta: int):
        t = self.theme
        self._busy_requests = max(0, self._busy_requests + delta)
        if self._busy_requests > 0:
            self.status_indicator.config(text=f"⏳ En cours ({self._busy_requests})...", fg=t["warning"])
        else:
            self.status_indicator.config(text="● Prêt", fg=t["success"])

    def _load_saved_emails(self) -> list[str]:
        emails = [e for e in self.users_db.keys() if e]
        if self.current_user and self.current_user not in emails:
            emails.insert(0, self.current_user)
        return emails

    def open_google_3step_modal(self):
        t = self.theme
        modal = tk.Toplevel(self.root)
        modal.title("Connexion — Multi-Comptes Email (Illimité) — 3 Étapes")
        modal.geometry("560x580")
        modal.configure(bg=t["surface"])
        modal.transient(self.root)
        modal.grab_set()

        tk.Label(
            modal, text="🔵 Connexion — Multi-Comptes Email (Illimité)", font=("Segoe UI", 15, "bold"),
            bg=t["surface"], fg=t["text"]
        ).pack(pady=(16, 4))

        step_banner = tk.Label(
            modal, text="Étape 1 / 3 : Choisis une adresse enregistrée ou saisis-en une nouvelle",
            bg=t["surface"], fg=t["accent"], font=("Segoe UI", 10, "bold")
        )
        step_banner.pack(pady=(0, 10))

        saved_list = self._load_saved_emails()
        state = {
            "step": 1,
            "email": self.current_user or (saved_list[0] if saved_list else ""),
            "password": "",
            "code": ""
        }
        container = tk.Frame(modal, bg=t["card"], padx=20, pady=16, highlightbackground=t["border"], highlightthickness=1)
        container.pack(fill="x", padx=30)

        status_lbl = tk.Label(modal, text="", bg=t["surface"], fg=t["warning"], font=("Segoe UI", 9), wraplength=500)
        status_lbl.pack(pady=8)

        btn_bar = tk.Frame(modal, bg=t["surface"])
        btn_bar.pack(pady=6)

        def render_step():
            for w in container.winfo_children():
                w.destroy()
            for w in btn_bar.winfo_children():
                w.destroy()

            emails_now = self._load_saved_emails()

            if state["step"] == 1:
                step_banner.config(
                    text=f"Étape 1 / 3 : Adresse email ({len(emails_now)} enregistrée(s) • illimité)",
                    fg=t["accent"]
                )

                if emails_now:
                    tk.Label(
                        container, text="Comptes email déjà enregistrés :",
                        bg=t["card"], fg=t["subchief"], font=("Segoe UI", 9, "bold")
                    ).pack(anchor="w")

                    saved_var = tk.StringVar(
                        value=state["email"] if state["email"] in emails_now else emails_now[0]
                    )
                    saved_combo = ttk.Combobox(
                        container, textvariable=saved_var, values=emails_now,
                        state="readonly", font=("Segoe UI", 10)
                    )
                    saved_combo.pack(fill="x", pady=(4, 10))

                tk.Label(
                    container, text="Ou saisir une nouvelle adresse email (aucune limite) :",
                    bg=t["card"], fg=t["text"], font=("Segoe UI", 10, "bold")
                ).pack(anchor="w")

                email_entry = tk.Entry(
                    container, bg=t["elevated"], fg=t["text"], font=("Segoe UI", 11),
                    relief="flat", insertbackground=t["text"]
                )
                email_entry.pack(fill="x", pady=(6, 4), ipady=6)
                email_entry.insert(0, state["email"])
                email_entry.focus_set()

                if emails_now:
                    def on_pick_saved(event=None):
                        email_entry.delete(0, tk.END)
                        email_entry.insert(0, saved_var.get())

                    saved_combo.bind("<<ComboboxSelected>>", on_pick_saved)

                def next_to_step2(ev=None):
                    em = email_entry.get().strip().lower()
                    if not re.match(r"^[\w\.-]+@[\w\.-]+\.\w+$", em):
                        status_lbl.config(text="⚠ Entre une adresse email valide (ex: nom@gmail.com).", fg=t["danger"])
                        return
                    state["email"] = em
                    state["step"] = 2
                    status_lbl.config(text="")
                    render_step()

                email_entry.bind("<Return>", next_to_step2)
                tk.Button(
                    btn_bar, text="Suivant (Mot de passe) →", font=("Segoe UI", 10, "bold"),
                    bg=t["accent"], fg=t["accent_fg"], relief="flat", padx=18, pady=8, cursor="hand2",
                    command=next_to_step2
                ).pack(side="left", padx=5)

            elif state["step"] == 2:
                step_banner.config(text=f"Étape 2 / 3 : Mot de passe pour {state['email']}", fg=t["accent"])
                tk.Label(container, text=f"Compte : {state['email']}", bg=t["card"], fg=t["success"], font=("Segoe UI", 9, "bold")).pack(anchor="w", pady=(0, 6))
                tk.Label(container, text="2. Mot de passe :", bg=t["card"], fg=t["text"], font=("Segoe UI", 10, "bold")).pack(anchor="w")

                pass_entry = tk.Entry(container, bg=t["elevated"], fg=t["text"], font=("Segoe UI", 11), relief="flat", show="•", insertbackground=t["text"])
                pass_entry.pack(fill="x", pady=(6, 6), ipady=6)
                pass_entry.focus_set()

                show_var = tk.BooleanVar(value=False)
                tk.Checkbutton(
                    container, text="Afficher le mot de passe", variable=show_var,
                    command=lambda: pass_entry.config(show="" if show_var.get() else "•"),
                    bg=t["card"], fg=t["muted"], selectcolor=t["elevated"], activebackground=t["card"], font=("Segoe UI", 8)
                ).pack(anchor="w")

                def next_to_step3_and_send_code(ev=None):
                    pwd = pass_entry.get()
                    if len(pwd) < 6:
                        status_lbl.config(text="⚠ Le mot de passe doit contenir au moins 6 caractères.", fg=t["danger"])
                        return
                    if not check_internet_connection():
                        status_lbl.config(text="❌ Erreur : Pas de connexion Internet.", fg=t["danger"])
                        return

                    pw_hash = hash_password(pwd)
                    existing = self.users_db.get(state["email"])
                    if existing and existing.get("password_hash") and existing.get("password_hash") != pw_hash:
                        status_lbl.config(text="⛔ Mot de passe incorrect pour ce compte.", fg=t["danger"])
                        return

                    state["password"] = pwd
                    code = f"{random.randint(100000, 999999)}"
                    state["code"] = code
                    state["step"] = 3

                    _, info_msg = try_send_email_code(state["email"], code)
                    messagebox.showinfo(
                        "Code de validation envoyé par email",
                        f"Un code de validation a été envoyé à {state['email']}.\n\nCode de validation : {code}\n\nSaisis ce code à l'étape 3."
                    )
                    status_lbl.config(text=f"✉ {info_msg}", fg=t["success"])
                    render_step()

                pass_entry.bind("<Return>", next_to_step3_and_send_code)
                tk.Button(
                    btn_bar, text="← Retour Email", font=("Segoe UI", 9, "bold"),
                    bg=t["elevated"], fg=t["text"], relief="flat", padx=12, pady=8, cursor="hand2",
                    command=lambda: (state.update({"step": 1}), render_step())
                ).pack(side="left", padx=5)

                tk.Button(
                    btn_bar, text="Envoyer le code par email →", font=("Segoe UI", 10, "bold"),
                    bg=t["accent"], fg=t["accent_fg"], relief="flat", padx=16, pady=8, cursor="hand2",
                    command=next_to_step3_and_send_code
                ).pack(side="left", padx=5)

            elif state["step"] == 3:
                step_banner.config(text=f"Étape 3 / 3 : Code de validation envoyé à {state['email']}", fg=t["warning"])
                tk.Label(container, text="3. Entre le code de validation reçu par email :", bg=t["card"], fg=t["text"], font=("Segoe UI", 10, "bold")).pack(anchor="w")

                code_entry = tk.Entry(container, bg=t["elevated"], fg=t["success"], font=("Segoe UI", 13, "bold"), relief="flat", justify="center", insertbackground=t["text"])
                code_entry.pack(fill="x", pady=(8, 6), ipady=6)
                code_entry.focus_set()

                def resend_code():
                    if not check_internet_connection():
                        status_lbl.config(text="❌ Erreur : Pas de connexion Internet.", fg=t["danger"])
                        return
                    new_c = f"{random.randint(100000, 999999)}"
                    state["code"] = new_c
                    _, msg_r = try_send_email_code(state["email"], new_c)
                    messagebox.showinfo("Nouveau code envoyé", f"Nouveau code envoyé à {state['email']} : {new_c}")
                    status_lbl.config(text=f"✉ {msg_r}", fg=t["success"])

                tk.Button(
                    container, text="🔄 Renvoyer le code par email", font=("Segoe UI", 8, "bold"),
                    bg=t["elevated"], fg=t["accent"], relief="flat", padx=10, pady=4, cursor="hand2",
                    command=resend_code
                ).pack(anchor="w", pady=(4, 0))

                def validate_final(ev=None):
                    if not check_internet_connection():
                        status_lbl.config(text="❌ Erreur : Pas de connexion Internet.", fg=t["danger"])
                        return
                    entered = code_entry.get().strip()
                    if entered != state["code"]:
                        status_lbl.config(text="⚠ Code de validation incorrect.", fg=t["danger"])
                        return

                    self.users_db[state["email"]] = {
                        "password_hash": hash_password(state["password"]),
                        "provider": "Google",
                        "verified_at": int(time.time())
                    }
                    self.current_user = state["email"]

                    if os.path.exists(SAVE_FILE):
                        try:
                            with open(SAVE_FILE, "r", encoding="utf-8") as f:
                                saved = json.load(f).get("connected_ais", {})
                            self.connected_ais = {k: v for k, v in saved.items() if v.get("owner") == self.current_user}
                        except Exception:
                            pass

                    if not self.connected_ais:
                        default_m = next((m for m in AI_MODELS if m["pricing"] == "free"), AI_MODELS[0])
                        inst_id = self._make_instance_id(default_m["name"], self.current_user)
                        self.connected_ais[inst_id] = {
                            "instance_id": inst_id,
                            "model_name": default_m["name"],
                            "account_label": self.current_user,
                            "owner": self.current_user,
                            "api_key": "",
                            "tier": default_m["pricing"],
                            "category": default_m["category"],
                            "company": default_m["company"],
                            "role_in_team": "chief",
                            "agent_specialty": default_m["role"]
                        }
                        self.active_instance_id = inst_id

                    self.save_state()
                    self.refresh_all_views()
                    self.add_message_to_tab(
                        "Connexion validée",
                        f"✓ Connecté avec {self.current_user} ({len(self._load_saved_emails())} adresse(s) email enregistrée(s) • max illimité).",
                        "system_msg"
                    )
                    modal.destroy()

                code_entry.bind("<Return>", validate_final)
                tk.Button(
                    btn_bar, text="← Retour Mot de passe", font=("Segoe UI", 9, "bold"),
                    bg=t["elevated"], fg=t["text"], relief="flat", padx=12, pady=8, cursor="hand2",
                    command=lambda: (state.update({"step": 2}), render_step())
                ).pack(side="left", padx=5)

                tk.Button(
                    btn_bar, text="✓ Valider le code et se connecter", font=("Segoe UI", 10, "bold"),
                    bg=t["success"], fg=t["accent_fg"], relief="flat", padx=16, pady=8, cursor="hand2",
                    command=validate_final
                ).pack(side="left", padx=5)

            if self.current_user:
                tk.Button(
                    btn_bar, text="Déconnexion", font=("Segoe UI", 9, "bold"),
                    bg=t["elevated"], fg=t["danger"], relief="flat", padx=10, pady=8, cursor="hand2",
                    command=lambda: (self.logout_current_user(), modal.destroy())
                ).pack(side="left", padx=5)

        render_step()

    def logout_current_user(self):
        if not self.current_user:
            return
        old = self.current_user
        self.current_user = None
        self.connected_ais.clear()
        self.active_instance_id = ""
        self.team_mode_var.set(False)
        self.save_state()
        self.refresh_all_views()
        self.add_message_to_tab("Déconnexion", f"Déconnecté de {old}.", "error_msg")

    def ensure_logged_in_and_online(self) -> bool:
        if not self.current_user:
            messagebox.showwarning(
                "Connexion requise",
                "Connecte-toi d'abord avec ton email (1. Email → 2. Mot de passe → 3. Code par email)."
            )
            self.open_google_3step_modal()
            return False
        return True

    def disconnect_all_ais(self):
        if not self.connected_ais:
            messagebox.showinfo("Déconnexion", "Aucune IA n'est actuellement connectée.")
            return
        if messagebox.askyesno("Tout déconnecter", f"Déconnecter les {len(self.connected_ais)} instances IA actives ?"):
            self.connected_ais.clear()
            self.active_instance_id = ""
            self.team_mode_var.set(False)
            self.save_state()
            self.refresh_all_views()
            self.add_message_to_tab("Système", "Toutes les instances IA ont été déconnectées.", "error_msg")

    def refresh_all_views(self):
        t = self.theme
        if self.current_user:
            self.account_btn.config(text=f"🔵 {self.current_user}", bg=t["elevated"], fg=t["success"])
        else:
            self.account_btn.config(text="🔵 Connexion", bg=t["elevated"], fg=t["accent"])

        self.token_saver_var.set(bool(self.settings.get("token_saver", False)))
        self.team_mode_combo_var.set(TEAM_MODES.get(self.settings.get("team_mode", "hierarchy_4step"), TEAM_MODES["hierarchy_4step"])["label"])
        self.update_token_badge()
        self.render_tabs_bar()
        self.render_sidebar_instances()
        self.update_ai_dropdown()
        self.render_current_chat()

    def render_tabs_bar(self):
        t = self.theme
        for widget in self.tabs_container.winfo_children():
            widget.destroy()

        for tab in self.tabs_data:
            is_active = (tab["id"] == self.current_tab_id)
            bg_col = t["elevated"] if is_active else t["surface"]
            fg_col = t["text"] if is_active else t["muted"]

            tab_frame = tk.Frame(self.tabs_container, bg=bg_col)
            tab_frame.pack(side="left", padx=(0, 4), pady=4)

            btn = tk.Button(
                tab_frame, text=tab["title"], font=("Segoe UI", 8, "bold" if is_active else "normal"),
                bg=bg_col, fg=fg_col, relief="flat", padx=9, pady=2, cursor="hand2",
                command=lambda tid=tab["id"]: self.switch_tab(tid)
            )
            btn.pack(side="left")

            if len(self.tabs_data) > 1:
                close_btn = tk.Button(
                    tab_frame, text="×", font=("Segoe UI", 8, "bold"),
                    bg=bg_col, fg=t["danger"], relief="flat", padx=4, pady=2, cursor="hand2",
                    command=lambda tid=tab["id"]: self.close_tab(tid)
                )
                close_btn.pack(side="left")

    def on_add_tab(self):
        self.create_new_tab_data()
        self.refresh_all_views()

    def switch_tab(self, tab_id):
        self.current_tab_id = tab_id
        self.save_state()
        self.refresh_all_views()

    def close_tab(self, tab_id):
        if len(self.tabs_data) <= 1:
            return
        self.tabs_data = [t for t in self.tabs_data if t["id"] != tab_id]
        if self.current_tab_id == tab_id:
            self.current_tab_id = self.tabs_data[-1]["id"]
        self.save_state()
        self.refresh_all_views()

    def update_ai_dropdown(self):
        t = self.theme
        inst_ids = list(self.connected_ais.keys())
        count = len(inst_ids)
        self._combo_id_map = {}

        if count > 0:
            display_items = []
            for iid in inst_ids:
                label = self.format_instance_display(iid)
                self._combo_id_map[label] = iid
                display_items.append(label)

            self.ai_selector_combo["values"] = display_items
            if self.active_instance_id not in inst_ids:
                self.active_instance_id = inst_ids[0]
            self.active_ai_var.set(self.format_instance_display(self.active_instance_id))
        else:
            self.ai_selector_combo["values"] = ["Aucune IA connectée"]
            self.active_ai_var.set("Aucune IA connectée")

    def on_switch_active_ai(self, event=None):
        chosen_label = self.active_ai_var.get()
        iid = getattr(self, "_combo_id_map", {}).get(chosen_label)
        if iid and iid in self.connected_ais:
            self.active_instance_id = iid
            self.team_mode_var.set(False)
            self.save_state()
            self.render_sidebar_instances()
            self.add_message_to_tab("Système", f"IA active : {chosen_label}", "system_msg")

    def on_toggle_team_mode(self):
        if self.team_mode_var.get():
            if len(self.connected_ais) < 2:
                messagebox.showinfo(
                    "Mode Équipe",
                    "Ajoute au moins 2 instances IA (même modèle avec plusieurs comptes ou modèles différents), puis configure Chef, Sous-Chefs et Agents."
                )
            else:
                roles = [v.get("role_in_team") for v in self.connected_ais.values()]
                if "chief" not in roles:
                    self.open_team_hierarchy_modal()

    def render_current_chat(self):
        tab = self.get_current_tab()
        self.chat_display.configure(state="normal")
        self.chat_display.delete("1.0", tk.END)
        for msg in tab["messages"]:
            self._insert_formatted_text(msg["sender"], msg["text"], msg["tag"], msg.get("error_payload"))
        self.chat_display.configure(state="disabled")
        self.chat_display.see(tk.END)

    def add_message_to_tab(self, sender, text, tag="ai_name", error_payload=None):
        tab = self.get_current_tab()
        entry = {"sender": sender, "text": text, "tag": tag}
        if error_payload:
            entry["error_payload"] = error_payload
        tab["messages"].append(entry)

        if tag == "user_name" and tab["title"].startswith("Discussion "):
            short_title = text[:22] + ("..." if len(text) > 22 else "")
            tab["title"] = short_title
            self.render_tabs_bar()

        self.save_state()
        self.chat_display.configure(state="normal")
        self._insert_formatted_text(sender, text, tag, error_payload)
        self.chat_display.configure(state="disabled")
        self.chat_display.see(tk.END)

    def _insert_formatted_text(self, sender, text, tag, error_payload=None):
        t = self.theme
        self.chat_display.insert(tk.END, f"\n{sender}\n", tag)
        parts = text.split("```")
        for i, part in enumerate(parts):
            if i % 2 == 1:
                self.chat_display.insert(tk.END, f"\n{part.strip()}\n\n", "code_block")
            else:
                self.chat_display.insert(tk.END, part)

        if error_payload:
            self.chat_display.insert(tk.END, "\n")
            copy_btn = tk.Button(
                self.chat_display,
                text="📋 Copier cette erreur",
                font=("Segoe UI", 8, "bold"),
                bg=t["elevated"],
                fg=t["danger"],
                activebackground=t["border"],
                activeforeground=t["text"],
                relief="flat",
                padx=10,
                pady=3,
                cursor="hand2",
                command=lambda p=error_payload: self.copy_text_to_clipboard(p, notify=True)
            )
            self.chat_display.window_create(tk.END, window=copy_btn)
            self.chat_display.insert(tk.END, "  ")
            view_btn = tk.Button(
                self.chat_display,
                text="🔍 Ouvrir & Copier",
                font=("Segoe UI", 8, "bold"),
                bg=t["card"],
                fg=t["accent"],
                relief="flat",
                padx=10,
                pady=3,
                cursor="hand2",
                command=lambda s=sender, p=error_payload: self.open_copyable_error_modal(s, p)
            )
            self.chat_display.window_create(tk.END, window=view_btn)

        self.chat_display.insert(tk.END, "\n")

    def export_current_chat(self):
        tab = self.get_current_tab()
        filepath = filedialog.asksaveasfilename(
            defaultextension=".md",
            initialfile=f"{tab['title'].replace(' ', '_')}.md",
            filetypes=[("Fichier Markdown", "*.md"), ("Fichier Texte", "*.txt")]
        )
        if not filepath:
            return
        with open(filepath, "w", encoding="utf-8") as f:
            f.write(f"# {tab['title']}\n\n")
            for m in tab["messages"]:
                f.write(f"### {m['sender']}\n{m['text']}\n\n---\n\n")
        messagebox.showinfo("Enregistré", f"Conversation enregistrée dans :\n{filepath}")

    def clear_placeholder(self, event):
        if self.prompt_entry.get() == PLACEHOLDER_TEXT:
            self.prompt_entry.delete(0, tk.END)

    def restore_placeholder(self, event):
        if not self.prompt_entry.get().strip():
            self.prompt_entry.insert(0, PLACEHOLDER_TEXT)

    def resolve_route(self, model_name):
        if model_name in MODEL_ROUTES:
            return MODEL_ROUTES[model_name]
        cat = self.get_model_meta(model_name)["category"]
        return CATEGORY_DEFAULT_ROUTE.get(cat, (None, None))

    def _guard_reply(self, text, user_prompt):
        reply = str(text or "").strip()
        if not reply:
            raise RuntimeError("Réponse vide reçue du service IA.")
        if reply == user_prompt.strip():
            raise RuntimeError("Le service a renvoyé le message sans réponse.")
        return reply

    def _build_conversation_messages(self, system_hint, user_prompt):
        saver = bool(self.settings.get("token_saver", False))
        turns = 2 if saver else int(self.settings.get("history_turns", 6))
        msg_cap = 350 if saver else 1200

        if saver:
            system_hint = f"{system_hint} Réponds de façon très courte et concise pour économiser des tokens."

        tab = self.get_current_tab()
        recent = tab["messages"][-(turns * 2):]
        convo = [{"role": "system", "content": system_hint}]
        for m in recent:
            tag = m.get("tag", "")
            txt = str(m.get("text", "")).strip()
            if not txt:
                continue
            if saver:
                txt = self._compress_for_token_saver(txt, max_chars=msg_cap)
            else:
                txt = txt[:msg_cap]
            if tag == "user_name":
                convo.append({"role": "user", "content": txt})
            elif tag in ("ai_name", "team_name", "chief_name"):
                convo.append({"role": "assistant", "content": txt})

        final_prompt = self._compress_for_token_saver(user_prompt, max_chars=1400) if saver else user_prompt
        if not convo or convo[-1].get("content") != final_prompt:
            convo.append({"role": "user", "content": final_prompt})
        return convo

    def _pollinations_reply(self, system_hint, user_prompt):
        saver = bool(self.settings.get("token_saver", False))
        messages = self._build_conversation_messages(system_hint, user_prompt)
        errors = []

        compact_messages = [messages[0]]
        for m in messages[-3:]:
            c = str(m.get("content", ""))
            cap = 450 if saver else 900
            compact_messages.append({"role": m["role"], "content": c[:cap]})

        try:
            payload = json.dumps({
                "messages": compact_messages,
                "model": "openai",
                "private": True,
                "referrer": "ai-universal-hub"
            }).encode("utf-8")
            req = urllib.request.Request(
                POLLINATIONS_URL,
                data=payload,
                headers={"Content-Type": "application/json", "User-Agent": "AIUniversalHub/5.0"},
                method="POST"
            )
            with urllib.request.urlopen(req, timeout=25) as resp:
                text = resp.read().decode("utf-8").strip()
            if text and not text.lower().startswith(("error", "invalid", "too many", "rate limit", "unauthorized")):
                return self._guard_reply(text, user_prompt)
            errors.append(f"POST: {text[:180] or 'réponse vide'}")
        except Exception as exc:
            errors.append(f"POST Exception: {exc}")

        try:
            short_sys = system_hint[:180]
            short_usr = user_prompt[:650 if saver else 1100]
            compact_prompt = f"{short_sys}\n\nMessage : {short_usr}"
            encoded = urllib.parse.quote(compact_prompt)
            get_url = clean_url(f"{POLLINATIONS_URL}{encoded}?model=openai")
            get_req = urllib.request.Request(
                get_url,
                headers={"User-Agent": "AIUniversalHub/5.0"}
            )
            with urllib.request.urlopen(get_req, timeout=25) as resp:
                text = resp.read().decode("utf-8").strip()
            if text and not text.lower().startswith(("error", "invalid", "too many", "rate limit", "unauthorized")):
                return self._guard_reply(text, user_prompt)
            errors.append(f"GET: {text[:180] or 'réponse vide'}")
        except Exception as exc:
            errors.append(f"GET Exception: {exc}")

        raise RuntimeError("Passerelle gratuite indisponible ou saturée. Détails : " + " | ".join(errors))

    def _format_http_error(self, err: urllib.error.HTTPError, model_name: str, account_label: str) -> tuple[str, str]:
        provider_key, api_model = self.resolve_route(model_name)
        help_url = PROVIDERS[provider_key]["help"] if provider_key else ""
        try:
            raw_body = err.read().decode("utf-8", errors="replace")
        except Exception:
            raw_body = str(err)

        lower_body = raw_body.lower()
        if err.code == 402 or any(w in lower_body for w in ("insufficient_quota", "billing", "credit", "payment", "quota")):
            friendly = (
                f"💳 PAIEMENT / CRÉDIT REQUIS ({err.code}) sur [{model_name} — {account_label}]. "
                f"Ajoute un autre compte/clé API ou active la bascule automatique multi-comptes."
            )
        elif err.code in (401, 403):
            friendly = f"🔑 Clé API refusée ({err.code}) pour [{model_name} — {account_label}]. Vérifie sur : {help_url}"
        elif err.code == 413:
            friendly = f"📦 Requête trop volumineuse (413) sur [{model_name} — {account_label}]. Active la réduction de tokens ou réduis la taille du prompt."
        elif err.code == 404:
            friendly = f"❓ Modèle API introuvable ({api_model}) pour [{model_name} — {account_label}]."
        elif err.code == 429:
            friendly = f"⏳ Limite de débit atteinte (429) sur [{model_name} — {account_label}]."
        else:
            friendly = f"⚠ Erreur HTTP {err.code} sur [{model_name} — {account_label}]."

        raw_details = f"HTTP {err.code} ({err.reason}) | Modèle: {model_name} ({api_model}) | Compte: {account_label}\nRéponse serveur :\n{raw_body[:1500]}"
        return friendly, raw_details

    def _get_failover_candidates(self, inst_info: dict) -> list[dict]:
        candidates = [inst_info]
        if not self.settings.get("auto_failover_account", True):
            return candidates
        target_model = inst_info.get("model_name")
        for other in self.connected_ais.values():
            if other["instance_id"] != inst_info["instance_id"] and other.get("model_name") == target_model:
                candidates.append(other)
        return candidates

    def query_real_ai_backend(self, inst_info: dict, user_prompt: str, custom_system_prompt: str = None) -> str:
        saver = bool(self.settings.get("token_saver", False))
        max_tok = 350 if saver else int(self.settings.get("max_tokens", 1800))
        candidates = self._get_failover_candidates(inst_info)
        last_err = None

        for idx_c, cand in enumerate(candidates):
            model_name = cand["model_name"]
            category = cand["category"]
            account_label = cand.get("account_label", "Compte 1")
            key = str(cand.get("api_key") or "").strip()
            provider_key, api_model = self.resolve_route(model_name)
            system_hint = custom_system_prompt or f"Tu es {model_name} (gamme {category}, profil {account_label}). Réponds en français."

            try:
                if key and provider_key:
                    prov = PROVIDERS[provider_key]
                    if prov["type"] == "anthropic":
                        body = _post_json(prov["url"], {
                            "model": api_model,
                            "max_tokens": max_tok,
                            "system": system_hint,
                            "messages": [{"role": "user", "content": user_prompt}]
                        }, {
                            "x-api-key": key,
                            "anthropic-version": "2023-06-01",
                            "anthropic-dangerous-direct-browser-access": "true"
                        })
                        text = "".join(b.get("text", "") for b in body.get("content", []) if b.get("type") == "text")
                    elif prov["type"] == "gemini":
                        body = _post_json(prov["url"].format(model=api_model), {
                            "system_instruction": {"parts": [{"text": system_hint}]},
                            "contents": [{"parts": [{"text": user_prompt}]}]
                        }, {"x-goog-api-key": key})
                        text = "".join(p.get("text", "") for p in body["candidates"][0]["content"]["parts"])
                    else:
                        body = _post_json(prov["url"], {
                            "model": api_model,
                            "messages": self._build_conversation_messages(system_hint, user_prompt),
                            "max_tokens": max_tok
                        }, {"Authorization": f"Bearer {key}"})
                        text = body["choices"][0]["message"]["content"]
                    return self._guard_reply(text, user_prompt)

                return self._pollinations_reply(system_hint, user_prompt)
            except urllib.error.HTTPError as e:
                friendly, raw_details = self._format_http_error(e, model_name, account_label)
                last_err = RuntimeError(f"{friendly}||RAW||{raw_details}")
                if idx_c + 1 < len(candidates):
                    continue
                raise last_err
            except Exception as exc:
                last_err = exc
                if idx_c + 1 < len(candidates):
                    continue
                raise

        raise last_err

    def send_message(self, event=None):
        raw_msg = self.prompt_entry.get()
        msg = raw_msg.strip()
        if msg == PLACEHOLDER_TEXT:
            msg = ""

        if not msg and not self.attached_files:
            return

        if not self.ensure_logged_in_and_online():
            return

        if not self.connected_ais:
            messagebox.showwarning("Aucune IA connectée", "Ajoute au moins une IA avant d'envoyer un message.")
            return

        if not msg and self.attached_files:
            msg = "Analyse les fichiers joints ci-dessous."

        files_snapshot = list(self.attached_files)
        full_prompt = self._build_prompt_with_attachments(msg, files_snapshot)

        display_msg = msg
        if files_snapshot:
            names = ", ".join(f["name"] for f in files_snapshot)
            display_msg = f"{msg}\n[📎 Fichiers : {names}]"

        self.attached_files.clear()
        self.render_attachments_bar()

        self.prompt_entry.delete(0, tk.END)
        self.prompt_entry.focus_set()
        self.add_message_to_tab(f"Vous ({self.current_user})", display_msg, "user_name")

        if self.team_mode_var.get() and len(self.connected_ais) >= 2:
            self.run_team_by_mode(full_prompt)
        else:
            if self.active_instance_id not in self.connected_ais:
                self.active_instance_id = next(iter(self.connected_ais.keys()))
            self.run_single_ai(self.active_instance_id, full_prompt)

    def run_single_ai(self, inst_id: str, user_msg: str):
        info = self.connected_ais.get(inst_id)
        if not info:
            return
        label = f"[{info['category']}] {info['model_name']} ({info.get('account_label', 'Compte 1')})"
        self.set_busy(1)

        def worker():
            try:
                reply = self.query_real_ai_backend(info, user_msg)
                self.root.after(0, lambda r=reply: self.add_message_to_tab(label, r, "ai_name"))
            except Exception as exc:
                raw_str = str(exc)
                if "||RAW||" in raw_str:
                    friendly, raw_det = raw_str.split("||RAW||", 1)
                else:
                    friendly = f"Échec de la requête sur {label} : {raw_str}"
                    raw_det = traceback.format_exc()
                self.root.after(0, lambda f=friendly, d=raw_det: self.record_and_show_error(label, f, d, show_popup=False))
            finally:
                self.root.after(0, lambda: self.set_busy(-1))

        threading.Thread(target=worker, daemon=True).start()

    def _resolve_team_members(self):
        all_items = list(self.connected_ais.values())
        chief = next((x for x in all_items if x.get("role_in_team") == "chief"), None)
        subchief_1 = next((x for x in all_items if x.get("role_in_team") == "subchief_1"), None)
        subchief_2 = next((x for x in all_items if x.get("role_in_team") == "subchief_2"), None)
        agents = [x for x in all_items if x.get("role_in_team") == "agent"]

        remaining = [x for x in all_items if x.get("role_in_team") != "excluded"]
        if not chief and remaining:
            chief = remaining[0]
        if not subchief_1 and len(remaining) >= 2:
            subchief_1 = next((x for x in remaining if x["instance_id"] != chief["instance_id"]), None)
        if not subchief_2 and len(remaining) >= 3:
            used = {chief["instance_id"], subchief_1["instance_id"]}
            subchief_2 = next((x for x in remaining if x["instance_id"] not in used), None)
        used_leaders = {x["instance_id"] for x in (chief, subchief_1, subchief_2) if x}
        if not agents:
            agents = [x for x in remaining if x["instance_id"] not in used_leaders]

        subchiefs = [sc for sc in (subchief_1, subchief_2) if sc]
        return chief, subchief_1, subchief_2, subchiefs, agents

    def _emit_step(self, title: str, text: str, tag: str, force: bool = False):
        if force or bool(self.settings.get("show_intermediate_steps", True)):
            self.root.after(0, lambda ti=title, tx=text, tg=tag: self.add_message_to_tab(ti, tx, tg))

    def _flush_team_errors(self, errors_collected: list[tuple[str, str]]):
        if not errors_collected:
            return
        lines = []
        for src, raw_e in errors_collected:
            if "||RAW||" in raw_e:
                fr, rw = raw_e.split("||RAW||", 1)
                lines.append(f"[{src}] {fr}\n{rw}")
            else:
                lines.append(f"[{src}] {raw_e}")
        combined_raw = "\n\n----------------------------------------\n\n".join(lines)
        self.root.after(0, lambda cr=combined_raw, cnt=len(errors_collected): self.record_and_show_error(
            "Équipe IA (Erreurs détectées)",
            f"{cnt} membre(s) de l'équipe ont rencontré une erreur (paiement/crédit, quota, payload ou clé API).",
            cr,
            show_popup=False
        ))

    def run_team_by_mode(self, user_msg: str):
        chief, subchief_1, subchief_2, subchiefs, agents = self._resolve_team_members()
        if not chief:
            messagebox.showwarning("Équipe vide", "Active au moins un Chef via '👑 Équipe'.")
            return

        mode_key = self.settings.get("team_mode", "hierarchy_4step")
        mode_label = TEAM_MODES.get(mode_key, TEAM_MODES["hierarchy_4step"])["label"]
        saver = bool(self.settings.get("token_saver", False))
        saver_note = " | 🔻 Éco-tokens ACTIF" if saver else ""

        self.add_message_to_tab(
            "Système — Orchestration d'Équipe",
            f"⚡ Mode : {mode_label}{saver_note}\n👑 Chef : {chief['model_name']} ({chief.get('account_label')}) • 🥈 Sous-Chefs : {len(subchiefs)} • 🤖 Agents : {len(agents)}",
            "system_msg"
        )
        self.set_busy(1)

        def orchestrate():
            errors_collected = []
            chief_name = f"{chief['model_name']} ({chief.get('account_label')})"
            try:
                if mode_key == "parallel_council":
                    workers = list(agents) + list(subchiefs)
                    contrib_texts = []

                    def run_member(idx_m):
                        idx, m = idx_m
                        mlab = f"{m['model_name']} ({m.get('account_label')})"
                        spec = m.get("agent_specialty") or m.get("role") or "Expert"
                        sys_p = f"Tu es {mlab} ({spec}) au sein d'un conseil d'IA. Donne ta réponse directe et structurée."
                        try:
                            out = self.query_real_ai_backend(m, user_msg, sys_p)
                            return idx, mlab, spec, out, None
                        except Exception as exc:
                            return idx, mlab, spec, None, str(exc)

                    if workers:
                        with ThreadPoolExecutor(max_workers=min(6, len(workers))) as pool:
                            futs = [pool.submit(run_member, (i, m)) for i, m in enumerate(workers, 1)]
                            ordered = sorted([f.result() for f in as_completed(futs)], key=lambda x: x[0])

                        blocks = []
                        for idx, mlab, spec, out, err in ordered:
                            if err:
                                errors_collected.append((f"Membre #{idx} ({mlab})", err))
                                blocks.append(f"**#{idx} — {mlab}** [{spec}] : ⚠ {err.split('||RAW||')[0]}")
                            else:
                                blocks.append(f"**#{idx} — {mlab}** [{spec}] :\n{out}")
                                snippet = self._compress_for_token_saver(out, 600) if saver else out
                                contrib_texts.append(f"[{mlab}]: {snippet}")

                        self._emit_step(f"⚡ Conseil Parallèle ({len(workers)} IA)", "\n\n---\n\n".join(blocks), "ai_name")

                    synth_sys = f"Tu es le CHEF ({chief_name}). Synthétise les avis de ton conseil en une réponse finale claire et complète."
                    synth_prompt = f"Demande : {user_msg}\n\nContributions :\n" + ("\n\n".join(contrib_texts) or "(Aucune contribution)")
                    final_ans = self.query_real_ai_backend(chief, synth_prompt, synth_sys)
                    self._emit_step(f"👑 Synthèse Finale du Chef ({chief_name})", final_ans, "chief_name", force=True)

                elif mode_key == "relay_chain":
                    plan_sys = f"Tu es le CHEF ({chief_name}). Établis le cadrage initial de la demande en points clés."
                    current_work = self.query_real_ai_backend(chief, user_msg, plan_sys)
                    self._emit_step(f"👑 Relais 1 — Chef ({chief_name})", current_work, "chief_name")

                    if subchief_1:
                        sc1_lab = f"{subchief_1['model_name']} ({subchief_1.get('account_label')})"
                        sc1_sys = f"Tu es SOUS-CHEF 1 ({sc1_lab}). Enrichis et structure la proposition précédente."
                        current_work = self.query_real_ai_backend(subchief_1, f"Demande : {user_msg}\n\nÉtape précédente :\n{current_work}", sc1_sys)
                        self._emit_step(f"🥈 Relais 2 — Sous-Chef 1 ({sc1_lab})", current_work, "team_name")

                    for idx, ag in enumerate(agents, 1):
                        ag_lab = f"{ag['model_name']} ({ag.get('account_label')})"
                        spec = ag.get("agent_specialty") or ag.get("role") or "Exécution"
                        ag_sys = f"Tu es AGENT #{idx} ({ag_lab}, {spec}). Ajoute ta contribution concrète au relais."
                        try:
                            current_work = self.query_real_ai_backend(ag, f"Demande : {user_msg}\n\nÉtat actuel :\n{current_work}", ag_sys)
                            self._emit_step(f"🤖 Relais — Agent #{idx} ({ag_lab})", current_work, "ai_name")
                        except Exception as exc:
                            errors_collected.append((f"Agent #{idx} ({ag_lab})", str(exc)))

                    if subchief_2:
                        sc2_lab = f"{subchief_2['model_name']} ({subchief_2.get('account_label')})"
                        sc2_sys = f"Tu es SOUS-CHEF 2 ({sc2_lab}). Audite, corrige et polie le travail en chaîne."
                        current_work = self.query_real_ai_backend(subchief_2, f"Demande : {user_msg}\n\nTravail à auditer :\n{current_work}", sc2_sys)
                        self._emit_step(f"🥈 Relais — Sous-Chef 2 ({sc2_lab})", current_work, "team_name")

                    final_ans = self.query_real_ai_backend(
                        chief,
                        f"Demande : {user_msg}\n\nVersion finale de la chaîne :\n{current_work}\n\nLivre la réponse définitive :",
                        f"Tu es le CHEF ({chief_name}). Livre la réponse finale définitive."
                    )
                    self._emit_step(f"👑 Réponse Finale du Chef ({chief_name})", final_ans, "chief_name", force=True)

                elif mode_key == "debate_audit":
                    proposals = []
                    for idx, ag in enumerate(agents, 1):
                        ag_lab = f"{ag['model_name']} ({ag.get('account_label')})"
                        spec = ag.get("agent_specialty") or ag.get("role") or "Proposition"
                        try:
                            p = self.query_real_ai_backend(ag, f"Propose une solution complète pour : {user_msg}", f"Tu es AGENT #{idx} ({ag_lab}, {spec}).")
                            proposals.append(f"[Agent #{idx} - {ag_lab}]: {self._compress_for_token_saver(p, 650) if saver else p}")
                            self._emit_step(f"🤖 Proposition Agent #{idx} ({ag_lab})", p, "ai_name")
                        except Exception as exc:
                            errors_collected.append((f"Agent #{idx} ({ag_lab})", str(exc)))

                    critiques = []
                    for idx_sc, sc in enumerate(subchiefs, 1):
                        sc_lab = f"{sc['model_name']} ({sc.get('account_label')})"
                        try:
                            c = self.query_real_ai_backend(
                                sc,
                                f"Demande : {user_msg}\n\nPropositions des Agents :\n" + ("\n\n".join(proposals) or user_msg),
                                f"Tu es SOUS-CHEF #{idx_sc} ({sc_lab}, auditeur critique). Identifie les failles, risques et améliorations."
                            )
                            critiques.append(f"[Audit Sous-Chef #{idx_sc} - {sc_lab}]: {self._compress_for_token_saver(c, 650) if saver else c}")
                            self._emit_step(f"🥈 Audit Sous-Chef #{idx_sc} ({sc_lab})", c, "team_name")
                        except Exception as exc:
                            errors_collected.append((f"Sous-Chef #{idx_sc} ({sc_lab})", str(exc)))

                    verdict = self.query_real_ai_backend(
                        chief,
                        f"Demande : {user_msg}\n\nPropositions :\n" + ("\n".join(proposals) or "N/A") + "\n\nAudits :\n" + ("\n".join(critiques) or "N/A"),
                        f"Tu es le CHEF ({chief_name}). Tranche le débat et livre la meilleure solution finale."
                    )
                    self._emit_step(f"👑 Verdict Final du Chef ({chief_name})", verdict, "chief_name", force=True)

                else:
                    chief_plan_sys = (
                        f"Tu es le CHEF D'ORCHESTRE ({chief_name}). "
                        "Décompose la demande en 3 axes clairs : 1) Technique/Exécution, 2) Qualité/Vérification, 3) Critères finaux."
                    )
                    try:
                        chief_plan = self.query_real_ai_backend(chief, f"Demande utilisateur : {user_msg}", chief_plan_sys)
                    except Exception as exc:
                        err_s = str(exc)
                        errors_collected.append((f"👑 Chef ({chief_name})", err_s))
                        chief_plan = f"(Erreur Chef : {err_s.split('||RAW||')[0]})"

                    self._emit_step(f"👑 ÉTAPE 1 — Plan du Chef ({chief_name})", chief_plan, "chief_name")

                    agent_outputs = []
                    if agents:
                        def run_one_agent(idx_ag):
                            idx, ag = idx_ag
                            ag_label = f"{ag['model_name']} ({ag.get('account_label')})"
                            spec = ag.get("agent_specialty") or ag.get("role") or "Exécution spécialisée"
                            ag_sys = f"Tu es l'AGENT #{idx} ({ag_label}), spécialisé en : {spec}. Exécute ta mission avec précision."
                            ag_prompt = f"Demande : {user_msg}\n\nPlan du Chef :\n{chief_plan}\n\nContribution ({spec}) :"
                            try:
                                res = self.query_real_ai_backend(ag, ag_prompt, ag_sys)
                                return idx, ag_label, spec, res, None
                            except Exception as exc:
                                return idx, ag_label, spec, None, str(exc)

                        with ThreadPoolExecutor(max_workers=min(6, len(agents))) as pool:
                            futures = [pool.submit(run_one_agent, (i, ag)) for i, ag in enumerate(agents, 1)]
                            ordered = sorted([f.result() for f in as_completed(futures)], key=lambda x: x[0])

                        ag_blocks = []
                        for idx, ag_label, spec, res, err in ordered:
                            if err:
                                errors_collected.append((f"🤖 Agent #{idx} ({ag_label})", err))
                                ag_blocks.append(f"**🤖 Agent #{idx} — {ag_label}** [{spec}] :\n⚠ Erreur : {err.split('||RAW||')[0]}")
                            else:
                                ag_blocks.append(f"**🤖 Agent #{idx} — {ag_label}** [{spec}] :\n{res}")
                                snippet = self._compress_for_token_saver(res, 600) if saver else res
                                agent_outputs.append(f"[Agent #{idx} - {ag_label} ({spec})]:\n{snippet}")

                        self._emit_step(f"🤖 ÉTAPE 2 — Rapports des {len(agents)} Agent(s)", "\n\n---\n\n".join(ag_blocks), "ai_name")

                    subchief_outputs = []
                    if subchiefs:
                        agents_digest = "\n\n".join(agent_outputs) if agent_outputs else "(Aucun agent dédié)"

                        def run_one_subchief(idx_sc):
                            idx, sc = idx_sc
                            sc_label = f"{sc['model_name']} ({sc.get('account_label')})"
                            focus = "SOUS-CHEF 1 (Architecture & Code)" if idx == 1 else "SOUS-CHEF 2 (Qualité, Audit & Optimisation)"
                            sc_sys = f"Tu es le {focus} ({sc_label}). Consolide le travail des Agents et rends compte au Chef."
                            sc_prompt = f"Demande : {user_msg}\n\nPlan Chef :\n{chief_plan}\n\nAgents :\n{agents_digest}\n\nRapport {focus} :"
                            try:
                                res = self.query_real_ai_backend(sc, sc_prompt, sc_sys)
                                return idx, sc_label, focus, res, None
                            except Exception as exc:
                                return idx, sc_label, focus, None, str(exc)

                        with ThreadPoolExecutor(max_workers=2) as pool:
                            sc_futs = [pool.submit(run_one_subchief, (i, sc)) for i, sc in enumerate(subchiefs, 1)]
                            sc_ordered = sorted([f.result() for f in as_completed(sc_futs)], key=lambda x: x[0])

                        sc_blocks = []
                        for idx, sc_label, focus, res, err in sc_ordered:
                            if err:
                                errors_collected.append((f"🥈 Sous-Chef {idx} ({sc_label})", err))
                                sc_blocks.append(f"**🥈 {focus} — {sc_label}** :\n⚠ Erreur : {err.split('||RAW||')[0]}")
                            else:
                                sc_blocks.append(f"**🥈 {focus} — {sc_label}** :\n{res}")
                                snippet = self._compress_for_token_saver(res, 700) if saver else res
                                subchief_outputs.append(f"[{focus} - {sc_label}]:\n{snippet}")

                        self._emit_step(f"🥈 ÉTAPE 3 — Rapports des {len(subchiefs)} Sous-Chef(s)", "\n\n---\n\n".join(sc_blocks), "team_name")

                    consolidation_source = "\n\n".join(subchief_outputs) if subchief_outputs else "\n\n".join(agent_outputs)
                    final_sys = f"Tu es le CHEF ({chief_name}). Produis la RÉPONSE FINALE COMPLÈTE et unifiée pour l'utilisateur."
                    final_prompt = f"Demande : {user_msg}\n\nRapports équipe :\n{consolidation_source or chief_plan}\n\nRéponse finale :"
                    try:
                        final_answer = self.query_real_ai_backend(chief, final_prompt, final_sys)
                        self._emit_step(f"👑 ÉTAPE 4 — Décision & Synthèse Finale du Chef ({chief_name})", final_answer, "chief_name", force=True)
                    except Exception as exc:
                        errors_collected.append((f"👑 Synthèse Chef ({chief_name})", str(exc)))
                        self._emit_step(f"👑 Chef ({chief_name})", "⚠ Impossible de générer la synthèse finale (voir le rapport d'erreur).", "error_msg", force=True)

                self._flush_team_errors(errors_collected)
            finally:
                self.root.after(0, lambda: self.set_busy(-1))

        threading.Thread(target=orchestrate, daemon=True).start()

    def open_team_hierarchy_modal(self):
        t = self.theme
        if not self.connected_ais:
            messagebox.showinfo("Aucune IA", "Ajoute d'abord au moins 2 instances IA (avec les mêmes ou différents comptes).")
            return

        modal = tk.Toplevel(self.root)
        modal.title("Organisation de l'Équipe — Chef, 2 Sous-Chefs & Agents")
        modal.geometry("940x710")
        modal.configure(bg=t["surface"])
        modal.transient(self.root)
        modal.grab_set()

        tk.Label(
            modal, text="👑 Studio d'Équipe : Chef, 2 Sous-Chefs, Agents & Multi-Comptes",
            font=("Segoe UI", 14, "bold"), bg=t["surface"], fg=t["subchief"]
        ).pack(pady=(14, 2), padx=20, anchor="w")

        tk.Label(
            modal,
            text="Attribue les rôles, ajuste la spécialité de chaque agent ou ajoute un autre compte d'une IA existante sans quitter cette fenêtre.",
            font=("Segoe UI", 9), bg=t["surface"], fg=t["muted"]
        ).pack(pady=(0, 8), padx=20, anchor="w")

        role_labels = {
            "chief": "👑 Chef (1 max)",
            "subchief_1": "🥈 Sous-Chef 1",
            "subchief_2": "🥈 Sous-Chef 2",
            "agent": "🤖 Agent",
            "excluded": "⏸ Hors équipe",
        }
        label_to_role = {v: k for k, v in role_labels.items()}
        row_controls = {}

        toolbar = tk.Frame(modal, bg=t["card"], padx=12, pady=8, highlightbackground=t["border"], highlightthickness=1)
        toolbar.pack(fill="x", padx=20, pady=(0, 8))

        counter_lbl = tk.Label(toolbar, text="", bg=t["card"], fg=t["accent"], font=("Segoe UI", 9, "bold"))

        def update_role_counter():
            vals = [label_to_role[rv.get()] for rv, _ in row_controls.values()]
            c_n = sum(1 for r in vals if r == "chief")
            s_n = sum(1 for r in vals if r in ("subchief_1", "subchief_2"))
            a_n = sum(1 for r in vals if r == "agent")
            e_n = sum(1 for r in vals if r == "excluded")
            counter_lbl.config(text=f"Chef: {c_n}/1 | Sous-Chefs: {s_n}/2 | Agents: {a_n} | Pause: {e_n}")

        def apply_auto_distribution():
            ids = list(self.connected_ais.keys())
            for idx, iid in enumerate(ids):
                rv, _ = row_controls[iid]
                if idx == 0:
                    rv.set(role_labels["chief"])
                elif idx == 1:
                    rv.set(role_labels["subchief_1"])
                elif idx == 2:
                    rv.set(role_labels["subchief_2"])
                else:
                    rv.set(role_labels["agent"])
            update_role_counter()

        def enable_all_agents():
            for iid, (rv, _) in row_controls.items():
                if rv.get() == role_labels["excluded"]:
                    rv.set(role_labels["agent"])
            update_role_counter()

        def clone_selected_account():
            first_iid = next(iter(self.connected_ais.keys()), None)
            if not first_iid:
                return
            base = self.connected_ais[first_iid]
            new_acc = f"{base.get('account_label', 'Compte 1')} (Copie {len(self.connected_ais) + 1})"
            new_id = self._make_instance_id(base["model_name"], new_acc)
            self.connected_ais[new_id] = {
                **base,
                "instance_id": new_id,
                "account_label": new_acc,
                "role_in_team": "agent",
            }
            self.save_state()
            self.refresh_all_views()
            modal.destroy()
            self.open_team_hierarchy_modal()

        tk.Button(
            toolbar, text="⚡ Auto (1 Chef + 2 Sous-Chefs + Agents)",
            font=("Segoe UI", 8, "bold"), bg=t["accent"], fg=t["accent_fg"], relief="flat",
            padx=10, pady=4, cursor="hand2", command=apply_auto_distribution
        ).pack(side="left", padx=(0, 6))

        tk.Button(
            toolbar, text="🤖 Tous en Agents",
            font=("Segoe UI", 8, "bold"), bg=t["elevated"], fg=t["success"], relief="flat",
            padx=10, pady=4, cursor="hand2", command=enable_all_agents
        ).pack(side="left", padx=(0, 6))

        tk.Button(
            toolbar, text="➕ Dupliquer 1er modèle (nouveau compte)",
            font=("Segoe UI", 8, "bold"), bg=t["elevated"], fg=t["subchief"], relief="flat",
            padx=10, pady=4, cursor="hand2", command=clone_selected_account
        ).pack(side="left", padx=(0, 6))

        counter_lbl.pack(side="right")

        list_outer = tk.Frame(modal, bg=t["card"], highlightbackground=t["border"], highlightthickness=1)
        list_outer.pack(fill="both", expand=True, padx=20, pady=4)

        canvas = tk.Canvas(list_outer, bg=t["card"], highlightthickness=0)
        scrollbar = ttk.Scrollbar(list_outer, orient="vertical", command=canvas.yview)
        rows_frame = tk.Frame(canvas, bg=t["card"])

        rows_frame.bind("<Configure>", lambda e: canvas.configure(scrollregion=canvas.bbox("all")))
        canvas.create_window((0, 0), window=rows_frame, anchor="nw")
        canvas.configure(yscrollcommand=scrollbar.set)

        canvas.pack(side="left", fill="both", expand=True, padx=8, pady=8)
        scrollbar.pack(side="right", fill="y")

        hdr = tk.Frame(rows_frame, bg=t["elevated"], pady=6, padx=8)
        hdr.pack(fill="x", pady=(0, 6))
        tk.Label(hdr, text="IA & Compte", width=38, anchor="w", bg=t["elevated"], fg=t["accent"], font=("Segoe UI", 9, "bold")).pack(side="left")
        tk.Label(hdr, text="Rôle dans l'équipe", width=24, anchor="w", bg=t["elevated"], fg=t["subchief"], font=("Segoe UI", 9, "bold")).pack(side="left", padx=6)
        tk.Label(hdr, text="Mission / Spécialité d'Agent", width=30, anchor="w", bg=t["elevated"], fg=t["success"], font=("Segoe UI", 9, "bold")).pack(side="left")

        for iid, info in self.connected_ais.items():
            rframe = tk.Frame(rows_frame, bg=t["elevated"], pady=6, padx=8)
            rframe.pack(fill="x", pady=3)

            acc = info.get("account_label", "Compte 1")
            has_key = "🔑 Clé API" if info.get("api_key") else "🆓 Gratuit"
            nb_same = sum(1 for v in self.connected_ais.values() if v.get("model_name") == info["model_name"])
            multi_tag = f" • {nb_same} comptes" if nb_same > 1 else ""
            title_txt = f"[{info['category']}] {info['model_name']}\nCompte : {acc} ({has_key}{multi_tag})"

            tk.Label(
                rframe, text=title_txt, width=38, anchor="w", justify="left",
                bg=t["elevated"], fg=t["text"], font=("Segoe UI", 9, "bold")
            ).pack(side="left")

            cur_role = info.get("role_in_team", "agent")
            rv = tk.StringVar(value=role_labels.get(cur_role, role_labels["agent"]))
            role_cb = ttk.Combobox(
                rframe, textvariable=rv, values=list(role_labels.values()),
                state="readonly", width=23, font=("Segoe UI", 9)
            )
            role_cb.pack(side="left", padx=6)
            role_cb.bind("<<ComboboxSelected>>", lambda e: update_role_counter())

            sv = tk.StringVar(value=info.get("agent_specialty") or self.get_model_meta(info["model_name"])["role"])
            spec_entry = tk.Entry(
                rframe, textvariable=sv, bg=t["surface"], fg=t["text"],
                font=("Segoe UI", 9), relief="flat", width=30, insertbackground=t["text"]
            )
            spec_entry.pack(side="left", ipady=4, padx=(4, 6))

            def remove_instance(target_id=iid):
                if messagebox.askyesno("Supprimer instance", "Retirer ce compte/instance IA ?"):
                    del self.connected_ais[target_id]
                    if self.active_instance_id == target_id:
                        self.active_instance_id = next(iter(self.connected_ais.keys()), "")
                    self.save_state()
                    self.refresh_all_views()
                    modal.destroy()
                    if self.connected_ais:
                        self.open_team_hierarchy_modal()

            tk.Button(
                rframe, text="🗑", bg=t["card"], fg=t["danger"], relief="flat",
                padx=6, pady=2, cursor="hand2", command=remove_instance
            ).pack(side="right")

            row_controls[iid] = (rv, sv)

        update_role_counter()
        err_lbl = tk.Label(modal, text="", bg=t["surface"], fg=t["danger"], font=("Segoe UI", 9, "bold"))
        err_lbl.pack(pady=4)

        def save_hierarchy():
            chosen_roles = {iid: label_to_role[rv.get()] for iid, (rv, _) in row_controls.items()}
            chiefs = [k for k, r in chosen_roles.items() if r == "chief"]
            sc1 = [k for k, r in chosen_roles.items() if r == "subchief_1"]
            sc2 = [k for k, r in chosen_roles.items() if r == "subchief_2"]

            if len(chiefs) != 1:
                err_lbl.config(text=f"⚠ Il faut désigner exactement 1 Chef (actuellement : {len(chiefs)}).")
                return
            if len(sc1) > 1 or len(sc2) > 1:
                err_lbl.config(text="⚠ Tu ne peux mettre qu'1 seul Sous-Chef 1 et 1 seul Sous-Chef 2.")
                return

            for iid, (rv, sv) in row_controls.items():
                self.connected_ais[iid]["role_in_team"] = label_to_role[rv.get()]
                self.connected_ais[iid]["agent_specialty"] = sv.get().strip() or "Agent polyvalent"

            self.team_mode_var.set(True)
            self.save_state()
            self.refresh_all_views()

            agents_count = sum(1 for r in chosen_roles.values() if r == "agent")
            sub_count = len(sc1) + len(sc2)
            self.add_message_to_tab(
                "Équipe enregistrée",
                f"✓ Configuration validée : 1 Chef, {sub_count} Sous-Chef(s) et {agents_count} Agent(s).",
                "system_msg"
            )
            modal.destroy()

        btn_bar = tk.Frame(modal, bg=t["surface"])
        btn_bar.pack(pady=(4, 14))

        tk.Button(
            btn_bar, text="✓ Enregistrer la hiérarchie & Activer l'Équipe",
            font=("Segoe UI", 10, "bold"), bg=t["success"], fg=t["accent_fg"],
            relief="flat", padx=18, pady=8, cursor="hand2", command=save_hierarchy
        ).pack(side="left", padx=6)

        tk.Button(
            btn_bar, text="Annuler", font=("Segoe UI", 9, "bold"),
            bg=t["elevated"], fg=t["text"], relief="flat", padx=14, pady=8, cursor="hand2",
            command=modal.destroy
        ).pack(side="left", padx=6)

    def open_bulk_catalog_modal(self):
        if not self.ensure_logged_in_and_online():
            return
        t = self.theme

        modal = tk.Toplevel(self.root)
        modal.title("Catalogue des IA — Ajouter plusieurs IA & Comptes différents")
        modal.geometry("770x740")
        modal.configure(bg=t["surface"])
        modal.transient(self.root)
        modal.grab_set()

        tk.Label(
            modal, text="🌐 Catalogue Multi-IA (même IA possible avec un autre compte)",
            font=("Segoe UI", 13, "bold"), bg=t["surface"], fg=t["text"]
        ).pack(pady=(14, 4))

        acc_bar = tk.Frame(modal, bg=t["card"], padx=12, pady=8, highlightbackground=t["border"], highlightthickness=1)
        acc_bar.pack(fill="x", padx=25, pady=(0, 6))

        tk.Label(acc_bar, text="Nom / Libellé du compte :", bg=t["card"], fg=t["subchief"], font=("Segoe UI", 9, "bold")).pack(side="left", padx=(0, 8))
        acc_label_var = tk.StringVar(value=f"Compte {len(self.connected_ais) + 1}")
        tk.Entry(
            acc_bar, textvariable=acc_label_var, bg=t["elevated"], fg=t["text"],
            font=("Segoe UI", 9, "bold"), relief="flat", width=24, insertbackground=t["text"]
        ).pack(side="left", ipady=4, padx=(0, 10))
        tk.Label(acc_bar, text="(Change ce nom pour ajouter plusieurs comptes de la même IA)", bg=t["card"], fg=t["muted"], font=("Segoe UI", 8)).pack(side="left")

        company_bar = tk.Frame(modal, bg=t["card"], padx=12, pady=8, highlightbackground=t["border"], highlightthickness=1)
        company_bar.pack(fill="x", padx=25, pady=(0, 6))

        tk.Label(company_bar, text="Ajouter toutes les IA d'une entreprise :", bg=t["card"], fg=t["text"], font=("Segoe UI", 9, "bold")).pack(side="left", padx=(0, 8))
        company_var = tk.StringVar(value="Google")
        ttk.Combobox(company_bar, textvariable=company_var, values=AI_COMPANIES, state="readonly", width=16, font=("Segoe UI", 9, "bold")).pack(side="left", padx=(0, 8))

        check_vars = {m["name"]: tk.BooleanVar(value=False) for m in AI_MODELS}
        status_lbl = tk.Label(modal, text="", bg=t["surface"], fg=t["warning"], font=("Segoe UI", 9), wraplength=690)

        def add_all_from_company():
            comp = company_var.get()
            comp_models = [m for m in AI_MODELS if m["company"] == comp]
            if not comp_models:
                return
            acc_lbl = acc_label_var.get().strip() or f"Compte {len(self.connected_ais) + 1}"
            if not messagebox.askyesno("Confirmation", f"Ajouter les {len(comp_models)} modèles de {comp} sous '{acc_lbl}' ?"):
                return
            for m in comp_models:
                iid = self._make_instance_id(m["name"], acc_lbl)
                self.connected_ais[iid] = {
                    "instance_id": iid,
                    "model_name": m["name"],
                    "account_label": acc_lbl,
                    "owner": self.current_user,
                    "api_key": api_entry.get().strip(),
                    "tier": m["pricing"],
                    "category": m["category"],
                    "company": m["company"],
                    "role_in_team": self._assign_default_team_role(),
                    "agent_specialty": m["role"]
                }
            if not self.active_instance_id:
                self.active_instance_id = next(iter(self.connected_ais.keys()))
            self.save_state()
            self.refresh_all_views()
            rebuild_checkboxes()
            status_lbl.config(text=f"✓ {len(comp_models)} IA de {comp} ajoutées sous '{acc_lbl}' !", fg=t["success"])

        tk.Button(
            company_bar, text="⚡ Tout ajouter de cette entreprise", font=("Segoe UI", 9, "bold"),
            bg=t["accent"], fg=t["accent_fg"], relief="flat", padx=12, pady=4, cursor="hand2",
            command=add_all_from_company
        ).pack(side="left")

        top_filters = tk.Frame(modal, bg=t["card"], padx=12, pady=8, highlightbackground=t["border"], highlightthickness=1)
        top_filters.pack(fill="x", padx=25)

        cat_var = tk.StringVar(value="Toutes les gammes")
        cat_combo = ttk.Combobox(top_filters, textvariable=cat_var, values=AI_CATEGORIES, state="readonly", width=18, font=("Segoe UI", 9, "bold"))
        cat_combo.pack(side="left", padx=(0, 10))

        pricing_var = tk.StringVar(value="all")
        for lbl, val, col in [("Tous", "all", t["accent"]), ("Gratuit", "free", t["success"]), ("Payant", "paid", t["warning"])]:
            tk.Radiobutton(
                top_filters, text=lbl, variable=pricing_var, value=val,
                bg=t["card"], fg=col, selectcolor=t["elevated"],
                activebackground=t["card"], activeforeground=col, font=("Segoe UI", 9, "bold")
            ).pack(side="left", padx=(0, 8))

        search_var = tk.StringVar()
        tk.Entry(
            top_filters, textvariable=search_var, bg=t["elevated"], fg=t["text"],
            font=("Segoe UI", 9), relief="flat", insertbackground=t["text"]
        ).pack(side="left", fill="x", expand=True, padx=(6, 0), ipady=4)

        list_outer = tk.Frame(modal, bg=t["card"], highlightbackground=t["border"], highlightthickness=1)
        list_outer.pack(fill="both", expand=True, padx=25, pady=8)

        canvas = tk.Canvas(list_outer, bg=t["card"], highlightthickness=0)
        scrollbar = ttk.Scrollbar(list_outer, orient="vertical", command=canvas.yview)
        checks_frame = tk.Frame(canvas, bg=t["card"])

        checks_frame.bind("<Configure>", lambda e: canvas.configure(scrollregion=canvas.bbox("all")))
        canvas.create_window((0, 0), window=checks_frame, anchor="nw")
        canvas.configure(yscrollcommand=scrollbar.set)

        canvas.pack(side="left", fill="both", expand=True, padx=6, pady=6)
        scrollbar.pack(side="right", fill="y")

        def rebuild_checkboxes(*args):
            for w in checks_frame.winfo_children():
                w.destroy()
            q = search_var.get().lower().strip()
            p = pricing_var.get()
            c = cat_var.get()

            for m in AI_MODELS:
                if c != "Toutes les gammes" and m["category"] != c:
                    continue
                if p != "all" and m["pricing"] != p:
                    continue
                if q and (q not in m["name"].lower() and q not in m["category"].lower() and q not in m["company"].lower()):
                    continue

                name = m["name"]
                nb_instances = sum(1 for v in self.connected_ais.values() if v.get("model_name") == name)
                p_txt = "GRATUIT" if m["pricing"] == "free" else "PAYANT"
                status_txt = f"  •  ✓ {nb_instances} compte(s) actif(s)" if nb_instances > 0 else ""
                fg_col = t["success"] if nb_instances > 0 else t["text"]

                row = tk.Frame(checks_frame, bg=t["card"])
                row.pack(fill="x", pady=2)

                tk.Checkbutton(
                    row,
                    text=f"[{m['company']} • {m['category']}]  {name}  [{p_txt}]{status_txt}",
                    variable=check_vars[name],
                    bg=t["card"], fg=fg_col, selectcolor=t["elevated"],
                    activebackground=t["card"], activeforeground=t["text"],
                    font=("Segoe UI", 9, "bold" if nb_instances > 0 else "normal"),
                    anchor="w", cursor="hand2"
                ).pack(fill="x", anchor="w")

        cat_combo.bind("<<ComboboxSelected>>", rebuild_checkboxes)
        search_var.trace_add("write", rebuild_checkboxes)
        pricing_var.trace_add("write", rebuild_checkboxes)
        rebuild_checkboxes()

        api_box = tk.Frame(modal, bg=t["card"], padx=14, pady=8, highlightbackground=t["border"], highlightthickness=1)
        api_box.pack(fill="x", padx=25, pady=6)

        tk.Label(
            api_box, text="Clé API officielle pour ce compte (optionnel — vide = mode gratuit) :",
            bg=t["card"], fg=t["muted"], font=("Segoe UI", 8, "bold")
        ).pack(anchor="w")
        api_entry = tk.Entry(api_box, bg=t["elevated"], fg=t["text"], font=("Segoe UI", 9), relief="flat", show="*", insertbackground=t["text"])
        api_entry.pack(fill="x", pady=(4, 2), ipady=4)

        status_lbl.pack(in_=modal, pady=2)

        btn_bar = tk.Frame(modal, bg=t["surface"])
        btn_bar.pack(pady=(6, 14))

        def connect_checked():
            selected_models = [m for m in AI_MODELS if check_vars[m["name"]].get()]
            if not selected_models:
                status_lbl.config(text="⚠ Coche au moins une IA dans la liste.", fg=t["danger"])
                return

            acc_lbl = acc_label_var.get().strip() or f"Compte {len(self.connected_ais) + 1}"
            api_key = api_entry.get().strip()

            for m in selected_models:
                iid = self._make_instance_id(m["name"], acc_lbl)
                self.connected_ais[iid] = {
                    "instance_id": iid,
                    "model_name": m["name"],
                    "account_label": acc_lbl,
                    "owner": self.current_user,
                    "api_key": api_key,
                    "tier": m["pricing"],
                    "category": m["category"],
                    "company": m["company"],
                    "role_in_team": self._assign_default_team_role(),
                    "agent_specialty": m["role"]
                }

            if not self.active_instance_id:
                self.active_instance_id = next(iter(self.connected_ais.keys()))

            self.save_state()
            self.refresh_all_views()
            self.add_message_to_tab(
                "Nouvelles instances IA ajoutées",
                f"✓ {len(selected_models)} IA ajoutée(s) avec le compte '{acc_lbl}'.",
                "system_msg"
            )
            modal.destroy()

        tk.Button(
            btn_bar, text="✓ Ajouter la sélection avec ce compte", font=("Segoe UI", 9, "bold"),
            bg=t["success"], fg=t["accent_fg"], relief="flat", padx=16, pady=8, cursor="hand2",
            command=connect_checked
        ).pack(side="left", padx=5)

    def open_single_connection_modal(self):
        if not self.ensure_logged_in_and_online():
            return
        t = self.theme

        modal = tk.Toplevel(self.root)
        modal.title("Ajouter une IA (avec compte & rôle dans l'équipe)")
        modal.geometry("590x630")
        modal.configure(bg=t["surface"])
        modal.transient(self.root)
        modal.grab_set()

        tk.Label(
            modal, text="🔌 Ajouter une IA (même modèle autorisé avec un autre compte)",
            font=("Segoe UI", 12, "bold"), bg=t["surface"], fg=t["text"]
        ).pack(pady=(14, 4))

        filter_row = tk.Frame(modal, bg=t["card"], padx=10, pady=8, highlightbackground=t["border"], highlightthickness=1)
        filter_row.pack(fill="x", padx=25, pady=(0, 6))

        cat_var = tk.StringVar(value="Toutes les gammes")
        cat_combo = ttk.Combobox(filter_row, textvariable=cat_var, values=AI_CATEGORIES, state="readonly", width=18, font=("Segoe UI", 9, "bold"))
        cat_combo.pack(side="left", padx=(0, 10))

        search_var = tk.StringVar()
        tk.Entry(filter_row, textvariable=search_var, bg=t["elevated"], fg=t["text"], font=("Segoe UI", 9), relief="flat", insertbackground=t["text"]).pack(side="left", fill="x", expand=True, ipady=4)

        list_frame = tk.Frame(modal, bg=t["card"], highlightbackground=t["border"], highlightthickness=1)
        list_frame.pack(fill="both", expand=True, padx=25, pady=6)

        listbox = tk.Listbox(list_frame, bg=t["card"], fg=t["text"], selectbackground=t["accent"], selectforeground=t["accent_fg"], font=("Segoe UI", 10), relief="flat", borderwidth=0)
        listbox.pack(fill="both", expand=True, padx=5, pady=5)

        filtered = []

        def refresh_list(*args):
            q = search_var.get().lower().strip()
            c = cat_var.get()
            listbox.delete(0, tk.END)
            filtered.clear()
            for m in AI_MODELS:
                if c != "Toutes les gammes" and m["category"] != c:
                    continue
                if not q or q in m["name"].lower() or q in m["category"].lower() or q in m["company"].lower():
                    tag = "GRATUIT" if m["pricing"] == "free" else "PAYANT"
                    nb = sum(1 for v in self.connected_ais.values() if v.get("model_name") == m["name"])
                    conn = f" ({nb} compte(s))" if nb > 0 else ""
                    listbox.insert(tk.END, f"[{m['company']} • {m['category']}] {m['name']} [{tag}]{conn}")
                    filtered.append(m)

        cat_combo.bind("<<ComboboxSelected>>", refresh_list)
        search_var.trace_add("write", refresh_list)
        refresh_list()

        form = tk.Frame(modal, bg=t["card"], padx=14, pady=10, highlightbackground=t["border"], highlightthickness=1)
        form.pack(fill="x", padx=25, pady=6)

        tk.Label(form, text="1. Nom du compte / profil (ex: Compte Gmail 2, Clé Pro) :", bg=t["card"], fg=t["subchief"], font=("Segoe UI", 9, "bold")).pack(anchor="w")
        acc_entry = tk.Entry(form, bg=t["elevated"], fg=t["text"], font=("Segoe UI", 10), relief="flat", insertbackground=t["text"])
        acc_entry.pack(fill="x", pady=(4, 8), ipady=4)
        acc_entry.insert(0, f"Compte {len(self.connected_ais) + 1}")

        tk.Label(form, text="2. Clé API officielle pour ce compte (optionnel — vide = mode gratuit) :", bg=t["card"], fg=t["muted"], font=("Segoe UI", 9)).pack(anchor="w")
        api_entry = tk.Entry(form, bg=t["elevated"], fg=t["text"], font=("Segoe UI", 10), relief="flat", show="*", insertbackground=t["text"])
        api_entry.pack(fill="x", pady=(4, 8), ipady=4)

        tk.Label(form, text="3. Rôle initial dans l'équipe :", bg=t["card"], fg=t["accent"], font=("Segoe UI", 9, "bold")).pack(anchor="w")
        role_options = {
            "🤖 Agent (Exécutant)": "agent",
            "👑 Chef (1 seul)": "chief",
            "🥈 Sous-Chef 1": "subchief_1",
            "🥈 Sous-Chef 2": "subchief_2",
        }
        default_r = self._assign_default_team_role()
        default_lbl = next((k for k, v in role_options.items() if v == default_r), "🤖 Agent (Exécutant)")
        role_var = tk.StringVar(value=default_lbl)
        ttk.Combobox(form, textvariable=role_var, values=list(role_options.keys()), state="readonly", font=("Segoe UI", 9)).pack(fill="x", pady=(4, 2))

        err_lbl = tk.Label(modal, text="", bg=t["surface"], fg=t["danger"], font=("Segoe UI", 9))
        err_lbl.pack(pady=3)

        def do_connect():
            sel = listbox.curselection()
            if not sel:
                err_lbl.config(text="⚠ Sélectionne un modèle dans la liste.")
                return
            model_obj = filtered[sel[0]]
            acc_lbl = acc_entry.get().strip() or f"Compte {len(self.connected_ais) + 1}"
            chosen_role = role_options[role_var.get()]

            if chosen_role in ("chief", "subchief_1", "subchief_2"):
                for v in self.connected_ais.values():
                    if v.get("role_in_team") == chosen_role:
                        v["role_in_team"] = "agent"

            iid = self._make_instance_id(model_obj["name"], acc_lbl)
            self.connected_ais[iid] = {
                "instance_id": iid,
                "model_name": model_obj["name"],
                "account_label": acc_lbl,
                "owner": self.current_user,
                "api_key": api_entry.get().strip(),
                "tier": model_obj["pricing"],
                "category": model_obj["category"],
                "company": model_obj["company"],
                "role_in_team": chosen_role,
                "agent_specialty": model_obj["role"]
            }
            self.active_instance_id = iid
            self.save_state()
            self.refresh_all_views()
            self.add_message_to_tab(
                "Instance IA ajoutée",
                f"✓ {self.format_instance_display(iid)} activée.",
                "system_msg"
            )
            modal.destroy()

        tk.Button(
            modal, text="✓ Ajouter cette IA / ce Compte", font=("Segoe UI", 10, "bold"),
            bg=t["accent"], fg=t["accent_fg"], relief="flat", padx=18, pady=9, cursor="hand2", command=do_connect
        ).pack(pady=(4, 14))


if __name__ == "__main__":
    root = TkinterDnD.Tk() if HAS_DND else tk.Tk()
    app = AIStudioApp(root)
    app.enable_drag_and_drop()
    root.mainloop()
