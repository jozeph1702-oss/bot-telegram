ate.message.reply_text("🔍 Запускаю проверку дней рождений...")
        
        # Run the birthday check
        await daily_birthday_check(context)
        
        if not BABIES:
            await update.message.reply_text("📝 Список малышей пуст. Добавьте детей с помощью /add_baby")
        else:
            await update.message.reply_text(f"✅ Проверка завершена! Проверено {len(BABIES)} детей.")
            
    except Exception as e:
        logger.error(f"❌ Error in test birthday check: {e}")
        await update.message.reply_text("❌ Ошибка при тестировании системы дней рождений")

async def send_motivation(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """
    Send a motivational message for moms.
    Triggered by commands /устала, /мне_плохо or detecting keywords in messages.
    """
    try:
        # Get random motivational message
        message = random.choice(MOTIVATIONAL_MESSAGES)
        
        # Send message with markdown formatting
        await update.message.reply_text(
            text=message,
            parse_mode='Markdown',
            reply_to_message_id=update.message.message_id
        )
        
        logger.info("💝 Motivational message sent")
        
    except Exception as e:
        logger.error(f"❌ Error sending motivation: {e}")
        await update.message.reply_text("💖 Держись, мам! Ты справишься с любыми трудностями!")

def contains_tired_keywords(text: str) -> bool:
    """
    Check if message contains keywords that indicate the person is tired or feeling bad.
    
    Args:
        text (str): Text to check
        
    Returns:
        bool: True if tired keywords found
    """
    if not text:
        return False
    
    text_lower = text.lower()
    
    # Check for tired keywords
    for keyword in TIRED_KEYWORDS:
        if keyword in text_lower:
            logger.info(f"💝 Tired keyword detected: {keyword}")
            return True
    
    return False

def contains_bf_keywords(text: str) -> str:
    """
    Check if message contains breastfeeding-related keywords.
    
    Args:
        text (str): Text to check
        
    Returns:
        str: Matched keyword or empty string
    """
    if not text:
        return ""
    
    text_lower = text.lower()
    
    # Check for breastfeeding keywords
    for keyword in BF_KEYWORDS.keys():
        if keyword in text_lower:
            logger.info(f"🤱 BF keyword detected: {keyword}")
            return keyword
    
    return ""

def should_send_bf_advice(user_id: int, keyword: str) -> bool:
    """
    Check if we should send BF advice based on cooldown (1 hour per keyword per user).
    
    Args:
        user_id (int): Telegram user ID
        keyword (str): BF keyword that was detected
        
    Returns:
        bool: True if we should send advice, False if in cooldown
    """
    import time
    
    current_time = time.time()
    cooldown_period = 3600  # 1 hour in seconds
    
    # Initialize user data if not exists
    if user_id not in bf_advice_cooldown:
        bf_advice_cooldown[user_id] = {}
    
    # Check if keyword advice was sent recently
    if keyword in bf_advice_cooldown[user_id]:
        time_since_last = current_time - bf_advice_cooldown[user_id][keyword]
        if time_since_last < cooldown_period:
            logger.info(f"🤱 BF advice cooldown active for user {user_id}, keyword: {keyword}")
            return False
    
    # Update timestamp for this user and keyword
    bf_advice_cooldown[user_id][keyword] = current_time
    return True

def calculate_age_months(birth_date_str: str) -> int:
    """
    Calculate age in months from birth date string.
    
    Args:
        birth_date_str (str): Birth date in DD.MM.YYYY format
        
    Returns:
        int: Age in months
    """
    try:
        birth_date = datetime.datetime.strptime(birth_date_str, "%d.%m.%Y").date()
        today = datetime.date.today()
        
        # Calculate months
        months = (today.year - birth_date.year) * 12 + (today.month - birth_date.month)
        
        # Adjust if day hasn't come yet this month
        if today.day < birth_date.day:
            months -= 1
            
        return max(0, months)
        
    except Exception as e:
        logger.error(f"❌ Error calculating age: {e}")
        return 0

async def baby_advice(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """
    Provide age-specific advice for baby development, breastfeeding, and psychology.
    Usage: /advice BabyName or /advice 6 (for 6 months old advice)
    """
    try:
        if not context.args:
            advice_text = """💡 **Получить совет по развитию малыша:**

**Команды:**
• `/advice ИмяРебенка` - совет по имени из списка
• `/advice 3` - совет для возраста 3 месяца
• `/advice 6` - совет для возраста 6 месяцев

**Доступные возрасты:** 0, 1, 3, 6, 12 месяцев

**Используйте** `/list_babies` **чтобы посмотреть всех детей**"""
            
            await update.message.reply_text(advice_text, parse_mode='Markdown')
            return
            
        query = context.args[0]
        
        # Check if it's a number (age in months)
        if query.isdigit():
            age_months = int(query)
            if age_months in BABY_ADVICE:
                advice = BABY_ADVICE[age_months]
                response = f"{advice['development']}\n\n{advice['breastfeeding']}\n\n{advice['psychology']}"
            else:
                available_ages = ", ".join(map(str, sorted(BABY_ADVICE.keys())))
                response = f"⚠️ Нет советов для {age_months} месяцев.\n\n**Доступные возрасты:** {available_ages}"
                
        else:
            # Check if it's a baby name
            baby_name = query.lower()
            found = False
            
            for name, birth_date in BABIES.items():
                if name.lower() == baby_name:
                    age_months = calculate_age_months(birth_date)
                    found = True
                    
                    # Find closest advice age
                    closest_age = min(BABY_ADVICE.keys(), key=lambda x: abs(x - age_months))
                    advice = BABY_ADVICE[closest_age]
                    
                    response = f"👶 **{name.title()} ({age_months} месяцев):**\n\n"
                    response += f"{advice['development']}\n\n{advice['breastfeeding']}\n\n{advice['psychology']}"
                    break
                    
            if not found:
                response = f"😔 Малыш '{query}' не найден в списке.\nИспользуйте `/list_babies` чтобы посмотреть всех детей."
        
        await update.message.reply_text(response, parse_mode='Markdown')
        logger.info(f"📚 Baby advice sent for: {query}")
        
    except Exception as e:
        logger.error(f"❌ Error in baby advice: {e}")
        await update.message.reply_text("❌ Ошибка при получении совета. Попробуйте еще раз.")

async def error_handler(update: object, context: ContextTypes.DEFAULT_TYPE):
    """
    Handle errors that occur during bot operation.
    
    Args:
        update (object): Update object that caused the error
        context (ContextTypes.DEFAULT_TYPE): Bot context with error info
    """
    error_msg = str(context.error).lower()
    
    if "conflict" in error_msg and "getupdates" in error_msg:
        logger.warning("⚠️ Bot conflict detected - another instance is running. Attempting to resolve...")
        # Try to stop other instances by making a direct API call
        try:
            import httpx
            async with httpx.AsyncClient() as client:
                # Clear webhook to stop other instances
                await client.post(f"https://api.telegram.org/bot{TOKEN}/deleteWebhook")
                logger.info("🔄 Webhook cleared, retrying...")
        except Exception as e:
            logger.error(f"❌ Failed to clear webhook: {e}")
    else:
        logger.error(f"❌ Bot error occurred: {context.error}")
        if update:
            logger.error(f"Update that caused error: {update}")

def main():
    """
    Main function to set up and run the Telegram bot.
    """
    logger.info("🤖 Initializing Telegram moderation bot...")
    
    try:
        # Create bot application
        app = Application.builder().token(TOKEN).build()
        
        # Add error handler
        app.add_error_handler(error_handler)
        
        # Add command handlers
        app.add_handler(CommandHandler("add_baby", add_baby))
        app.add_handler(CommandHandler("list_babies", list_babies))
        app.add_handler(CommandHandler("test_birthday", test_birthday_check))
        app.add_handler(CommandHandler("advice", baby_advice))
        
        # Add motivational command handlers
        app.add_handler(CommandHandler("ustala", send_motivation))
        app.add_handler(CommandHandler("tired", send_motivation))
        app.add_handler(CommandHandler("bad", send_motivation))
        app.add_handler(CommandHandler("support", send_motivation))
        
        # Add message handlers
        app.add_handler(MessageHandler(filters.StatusUpdate.NEW_CHAT_MEMBERS, greet_new_member))
        app.add_handler(MessageHandler(filters.TEXT | filters.CAPTION, check_message))
        
        # Add daily birthday check (runs every day at 09:00)
        if app.job_queue:
            app.job_queue.run_daily(
                daily_birthday_check,
                time=datetime.time(hour=9, minute=0),
                name="daily_birthday_check"
            )
        
        logger.info("✅ Bot handlers configured successfully")
        logger.info("🔄 Starting bot polling...")
        
        # Start the bot with better error handling
        app.run_polling(
            drop_pending_updates=True,
            allowed_updates=Update.ALL_TYPES,
            close_loop=False
        )
        
    except Exception as e:
        logger.error(f"❌ Failed to start bot: {e}")
        raise

if __name__ == '__main__':
    main()
