# Azure-language-studio

Azure Language Studio (Análise de Sentimento)
Este código identifica se um texto é positivo, negativo ou neutro.
python
from azure.ai.textanalytics import TextAnalyticsClient
from azure.core.credentials import AzureKeyCredential

endpoint = "SEU_ENDPOINT_AZURE"
key = "SUA_CHAVE_AZURE"

def analisar_sentimento(texto):
    client = TextAnalyticsClient(endpoint=endpoint, credential=AzureKeyCredential(key))
    documentos = [texto]
    resultado = client.analyze_sentiment(documents=documentos)[0]
    
    print(f"Texto: {texto}")
    print(f"Sentimento Geral: {resultado.sentiment}")
    print(f"Scores: Positivo={resultado.confidence_scores.positive:.2f}, Neutro={resultado.confidence_scores.neutral:.2f}, Negativo={resultado.confidence_scores.negative:.2f}")

analisar_sentimento("O Azure Speech Studio é uma ferramenta incrível e muito fácil de usar!")
Use o código com cuidado.

2. Azure Speech Studio (Texto para Fala - TTS)
Este código converte um texto escrito em um arquivo de áudio ou reproduz diretamente nos alto-falantes.
python
import azure.cognitiveservices.speech as speechsdk

speech_key = "SUA_CHAVE_SPEECH"
service_region = "brazilsouth" # Ex: eastus, brazilsouth

def texto_para_fala(texto):
    speech_config = speechsdk.SpeechConfig(subscription=speech_key, region=service_region)
    # Define a voz (Ex: voz feminina em português)
    speech_config.speech_synthesis_voice_name = "pt-BR-FranciscaNeural"
    
    synthesizer = speechsdk.SpeechSynthesizer(speech_config=speech_config)
    resultado = synthesizer.speak_text_async(texto).get()

    if resultado.reason == speechsdk.ResultReason.SynthesizingAudioCompleted:
        print(f"Áudio gerado com sucesso para: [{texto}]")
    else:
        print(f"Erro: {resultado.reason}")

texto_para_fala("Bem-vindo ao laboratório de Inteligência Artificial da Microsoft Azure.")
Use o código com cuidado.

3. Azure Speech Studio (Fala para Texto - STT)
Este código ouve o microfone e transcreve o que foi dito.
python
import azure.cognitiveservices.speech as speechsdk

def fala_para_texto():
    speech_config = speechsdk.SpeechConfig(subscription=speech_key, region=service_region)
    speech_config.speech_recognition_language = "pt-BR"

    recognizer = speechsdk.SpeechRecognizer(speech_config=speech_config)
    print("Diga algo...")
    
    resultado = recognizer.recognize_once_async().get()
    
    if resultado.reason == speechsdk.ResultReason.RecognizedSpeech:
        print(f"Transcrição: {resultado.text}")
    else:
        print("Não foi possível reconhecer a fala.")

# fala_para_texto() # Descomente para testar com microfone
Use o código com cuidado.

Lembre-se: Você deve substituir SEU_ENDPOINT_AZURE e SUA_CHAVE_AZURE pelas credenciais que aparecem na aba "Keys and Endpoint" de cada recurso no Portal do Azure
