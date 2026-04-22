# Mossen 隐私政策 / Privacy Policy                                                                                        
                                                                                                                            
  **生效日期 · Effective**: 2026-04-22                                                                                      
  **适用版本 · Applies to**: Mossen Android v1.0.0+ (package: `com.haixu.mossen`)                                           
  **开发者 · Developer**: Allen Haixu                                                                                       
  **联系 · Contact**: wanghaixu1009@gmail.com                                                                                 
                                                                                                                            
  ---                                                                    
                                                                                                                            
  ## 中文版                                                                                                                 
                                                 
  ### 一、我们收集什么数据                                                                                                  
                                                                                                                            
  Mossen 是一款设计为**本地优先**的 AI 助手应用。大部分数据留在你的设备上,仅在你**主动**使用相应功能时才会离开设备。        
                                                                                                                            
  | 数据 | 是否收集到我们的服务器 | 去向 |                               
  |---|---|---|                                             
  | 你输入的对话文字 | 从不 | 直接从你的设备发往你配置的第三方 AI 服务商(如 OpenAI / Anthropic / DeepSeek) |
  | 语音录音 | 从不 | 在你的设备上用本地 Whisper 模型转为文字后立即销毁;音频永不离开设备 |                                  
  | 拍摄或选择的图片 | 从不 | 仅在你要求 AI 分析图片时,随对话一起发给你配置的 AI 服务商 |
  | 你添加到"知识库"的链接和内容 | 从不 | 仅保存在你设备的 app 私有存储里 |                                                 
  | AI 服务商的 API Key | 从不 | 用 Android Keystore 加密存在设备本地 |  
  | 设备标识符 / 广告 ID | 从不 | 我们不读取,也不上传 |                                                                     
  | 崩溃日志 / 使用分析 | 从不 | 本应用未集成任何分析 / Crash 上报 SDK | 
                                                                                                                            
  ### 二、第三方 AI 服务的数据处理                                                                                          
                                                                                                                            
  你可以在 Mossen 设置里配置以下第三方 AI 服务商作为对话后端:                                                               
                                                                                                                            
  - OpenAI (api.openai.com)                                                                                                 
  - Anthropic (api.anthropic.com)                                                                                           
  - DeepSeek (api.deepseek.com)                                                                                             
  - 其他你自行配置的 OpenAI 兼容接口                                                                                        
                                                                                                                            
  当你**发送一条消息**时,该消息**会**被发送到你选择的 AI 服务商以获取回复。这些服务商有自己的隐私政策,请阅读并确认你接受:   
                                                                         
  - OpenAI: https://openai.com/policies/privacy-policy                                                                      
  - Anthropic: https://www.anthropic.com/legal/privacy                   
  - DeepSeek: https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html                                          
                                                                         
  你也可以选择下载本地 GGUF 模型(如 Qwen、Gemma、Llama),在**完全离线**状态下对话,届时**无任何数据外发**。                   
                                                                                                                            
  ### 三、权限说明                                                                                                          
                                                                                                                            
  | 权限 | 为什么需要 |                                                  
  |---|---|                                      
  | `INTERNET` / `ACCESS_NETWORK_STATE` | 把你的消息发送给你配置的第三方 AI 服务商 |                                        
  | `RECORD_AUDIO` | 语音输入 — 本地 Whisper 模型转写,音频不外发 |                                                          
  | `CAMERA` | 工具箱的"手电筒"功能(仅 torch 模式,不开启相机预览,不拍照) |                                                  
  | `FOREGROUND_SERVICE` / `WAKE_LOCK` | 长时对话时保持后台运行,防止被系统中断 |                                            
  | `POST_NOTIFICATIONS` | 定时任务(cron)触发时通知你 |                  
  | `RECEIVE_BOOT_COMPLETED` | 开机后恢复你设置的定时任务 |                                                                 
                                                            
  ### 四、未成年人                                                                                                          
                                                                                                                            
  本应用不面向 13 岁以下儿童,我们不会故意收集任何未成年人的个人信息。                                                       
                                                                                                                            
  ### 五、数据删除                                                                                                          
                                                                                                                            
  所有数据都保存在设备本地。**卸载应用**即完全删除所有数据,包括对话历史、API                                                
  Key、知识库、本地模型。我们在服务器侧没有任何你的数据可删除(因为没有服务器)。                                             
                                                                                                                            
  ### 六、政策变更                                                                                                          
                                               
  本政策如有更新,我们会在应用内通知并更新上述"生效日期"。持续使用应用视为接受更新后的政策。                                 
                                                                         
  ### 七、联系我们                                                                                                          
                                                                         
  如有任何隐私相关问题,请联系:**wanghaixu1009@gmail.com**                                                                     
                                                                         
  ---                                          
                                                                                                                            
  ## English Version                
                                                                                                                            
  ### 1. What We Collect                                                 
                                                                                                                            
  Mossen is designed as a **local-first** AI assistant. Most data stays on your device and only leaves when you actively use
   specific features.                                                                                                       
                                                                         
  | Data | Sent to our servers? | Where it goes |           
  |---|---|---|                     
  | Chat text you type | Never | Sent directly from your device to the AI provider you configured (e.g. OpenAI / Anthropic /
   DeepSeek) |                              
  | Voice recordings | Never | Transcribed to text on-device via local Whisper, then immediately discarded. Audio never     
  leaves your device. |                                     
  | Photos taken or selected | Never | Only when you ask AI to analyze an image — then sent with the chat to your configured
   AI provider |                                                         
  | Links / content you save to "Knowledge Base" | Never | Stored only in the app's private storage on your device |
  | AI provider API keys | Never | Encrypted locally via Android Keystore |                                                 
  | Device identifiers / Advertising ID | Never | We do not read or transmit these |                                        
  | Crash logs / Analytics | Never | The app integrates no analytics or crash-reporting SDKs |                              
                                                                                                                            
  ### 2. Third-party AI Providers                                        
                                                                                                                            
  When you send a message, it is forwarded to the third-party AI provider you configured in Settings. Their privacy policies
   apply — please review and accept them before use.                                                                        
                                                                                                                            
  - OpenAI: https://openai.com/policies/privacy-policy                                                                      
  - Anthropic: https://www.anthropic.com/legal/privacy                                                                      
  - DeepSeek: https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html                                          
                                                                                                                            
  You may also download on-device GGUF models (Qwen, Gemma, Llama, etc.) for **fully offline** chat — no data leaves your   
  device in that mode.                           
                                                                                                                            
  ### 3. Permissions                                                                                                        
                                                 
  | Permission | Why |                                                                                                      
  |---|---|                                                                                                                 
  | `INTERNET` / `ACCESS_NETWORK_STATE` | Send messages to your configured AI provider |                                    
  | `RECORD_AUDIO` | Voice input — transcribed on-device by Whisper; audio never leaves the device |                        
  | `CAMERA` | Flashlight tool only (torch mode — no camera preview, no photos) |                                           
  | `FOREGROUND_SERVICE` / `WAKE_LOCK` | Keep long chats running in background without system interruption |
  | `POST_NOTIFICATIONS` | Notify you when scheduled tasks (cron) fire |
  | `RECEIVE_BOOT_COMPLETED` | Restore your scheduled tasks after device reboot |
                                                            
  ### 4. Children                                           
                                                                                                                            
  This app is not directed at children under 13. We do not knowingly collect any personal information from minors.          
                                                                                                                            
  ### 5. Data Deletion                                                                                                      
                                                                                                                            
  All data resides on your device. **Uninstalling the app** deletes everything — chat history, API keys, knowledge base,    
  local models. We have no server-side copy (because we have no servers).                                                   
                                                                                                                            
  ### 6. Changes                                                                                                            
                                                                         
  If this policy is updated, we will notify inside the app and update the effective date above. Continued use constitutes   
  acceptance.                                                            
                                                                                                                            
  ### 7. Contact                                            
                                                                                                                            
  For any privacy questions, reach us at: **wanghaixu1009@gmail.com**      
