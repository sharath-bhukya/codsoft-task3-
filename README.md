# codsoft-task3-
import time

def get_bot_response(user_input):
    # Standardize input to lowercase and remove extra spaces
    text = user_input.lower().strip()
    
    # Predefined rules matrix
    if any(word in text for word in ["hello", "hi", "hey", "greetings"]):
        return "Hello! I am your rule-based AI assistant. How can I help you today?"
        
    elif "how are you" in text or "how's it going" in text:
        return "I'm doing great, thank you! Processing your queries at lightning speed."
        
    elif "your name" in text or "who are you" in text:
        return "I am TaskBot 1.0, created specifically for this AI internship assignment!"
        
    elif "python" in text:
        return "Python is fantastic! It's the definitive language for building AI and Machine Learning systems."
        
    elif "internship" in text or "task" in text:
        return "You're doing awesome! This is your 3rd task. Once you screenshot this, your submission bundle is complete!"
        
    elif "clear" in text or "help" in text:
        return "I can chat with you about Python, your internship tasks, or respond to basic greetings. Try typing 'tell me about python'!"
        
    elif any(word in text for word in ["bye", "exit", "quit", "goodbye"]):
        return "Goodbye! Congratulations on completing your internship tasks. Happy coding!"
        
    # Fallback default response if no keyword hits
    else:
        return "I'm a simple robot and didn't quite catch that. Try asking about 'python', 'tasks', or type 'bye' to exit."

# --- Main Program Execution Loop ---
print("==========================================================")
print("       RULE-BASED AI CHATBOT IS NOW LIVE & ONLINE         ")
print("          (Type 'bye', 'exit', or 'quit' to close)        ")
print("==========================================================")

while True:
    try:
        user_message = input("\nYou: ")
        
        # Immediate break pattern check
        if user_message.lower().strip() in ["bye", "exit", "quit", "goodbye"]:
            print(f"Chatbot: {get_bot_response(user_message)}")
            break
            
        print("Chatbot is typing...")
        time.sleep(0.4) # Simulates human typing delay slightly
        
        bot_reply = get_bot_response(user_message)
        print(f"Chatbot: {bot_reply}")
        
    except (KeyboardInterrupt, SystemExit):
        print("\nChatbot: Stream interrupted. Goodbye!")
        break