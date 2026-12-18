<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00c6ff,50:0072ff,100:7b2ff7&height=230&section=header&text=Exchange%20Rate%20GenAI&fontSize=56&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Ask%20in%20plain%20English.%20Get%20live%20currency%20rates.&descSize=21&descAlignY=62" alt="Exchange Rate GenAI banner" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=21&duration=2600&pause=800&color=00C6FF&center=true&vCenter=true&width=700&lines=%22What+is+10+dollars+in+Indian+rupees%3F%22;The+LLM+decides+to+call+a+tool;Live+rates+in%2C+a+human+answer+out;Tool+calling+with+LangChain+%2B+Gemini" alt="Typing animation"/>

<br/><br/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_2.5_Flash-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**A compact, hands-on demo of LLM tool calling: Gemini reads your question, picks a currency-conversion tool, and turns the live rate into a natural-language answer.**

</div>

---

## 🧠 How it works

```text
 "What is the value of 10 dollar in Indian rupees?"
                    │
                    ▼
        ┌─────────────────────┐
        │  Gemini 2.5 Flash   │  ← bound to the GetConvertion tool
        └─────────────────────┘
                    │  AIMessage with a tool call
                    │  {base: USD, target: INR, amount: 10}
                    ▼
        ┌─────────────────────┐
        │   GetConvertion()   │  → live call to the ExchangeRate-API
        └─────────────────────┘
                    │  ToolMessage with the converted amount
                    ▼
        ┌─────────────────────┐
        │  Gemini (2nd pass)  │  → "10 USD is about … INR"
        └─────────────────────┘
```

The notebook walks the whole loop one step at a time:

1. **Build the tool**: a `@tool`-decorated function that calls the ExchangeRate-API pair endpoint
2. **Bind the LLM to the tool** with `llm.bind_tools([...])`
3. **Generate the query** as a `HumanMessage`
4. **Inspect the `AIMessage`** and see the tool call the model chose
5. **Execute the tool** and capture the `ToolMessage`
6. **Send everything back** (`Human + AI + Tool`) so the model writes the final answer

## 🚀 Run it

```bash
git clone https://github.com/bluedorsey/exchange_rate_genai.git
cd exchange_rate_genai
pip install langchain-core requests langchain-google-genai jupyter
jupyter notebook currency.ipynb
```

You need two free keys:

| Key | Where to get it |
|---|---|
| `gemini_api_key` | [Google AI Studio](https://aistudio.google.com/apikey) |
| `exchange_api` | [ExchangeRate-API](https://www.exchangerate-api.com/) |

> 🔒 Paste keys into the notebook only on your own machine, and never commit them. Prefer environment variables or a `.env` file.

## 💡 Ideas to extend it

- Return a clean error message when the API call fails
- Add more tools, such as historical rates or crypto prices
- Wrap the loop in a LangChain agent so the tool round-trip is automatic
- Put it behind a small Streamlit or FastAPI front end

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7b2ff7,50:0072ff,100:00c6ff&height=100&section=footer" alt="footer" width="100%"/>

<sub>Money talks. Now it talks back. 💱</sub>

</div>
