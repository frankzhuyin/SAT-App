# SAT Vocabulary Learning App

A comprehensive web application designed to help SAT students learn and memorize vocabulary words from local CSV word banks.

## Features

### 📚 Word Bank Management
- **3 Learning Stages**: Basic, Booster, and Advanced
- **7 Word Lists**: Organized into 3 main categories with sub-categories
  - **Basic Stage**: 1500 Basic Words, 3500 Basic Words
  - **Booster Stage**: 1000 Most Common SAT Words, SAT Test Words
  - **Advanced Stage**: SAT Test Words (2023-2024), Essential SAT Vocabulary, Digital SAT Words 2025

### 🎯 Learning Features
- **Batch Learning**: Choose how many words to study at a time (5, 10, 15, or 20)
- **Progressive Learning**: Navigate through words with Previous/Next buttons
- **Meaning Toggle**: Show/hide word meanings with a toggle button
- **Chinese Translation Control**: Optional display of Chinese translations
- **Pronunciation**: Text-to-speech pronunciation for each word

### 📖 Word Display
Each word card shows:
- **Word**: Large, prominent display
- **Part of Speech**: Grammatical classification
- **Chinese Meaning**: Optional translation (when enabled)
- **English Definitions**: Detailed meanings
- **Example Sentences**: Usage examples

### 💾 Memo System
- **Add to Memo**: Save words for later review
- **Memo Management**: View, organize, and remove saved words
- **Persistent Storage**: Words saved in browser's local storage

### 🧪 Testing System
- **Multiple Choice Tests**: 5 options per question
- **Flexible Test Sources**: Test from current word list or memo
- **Customizable Length**: 5, 10, or 20 questions
- **Immediate Feedback**: Correct/incorrect answers with explanations
- **Detailed Results**: Complete test summary with performance analysis

### 🐛 Feedback System
- **Issue Reporting**: Report problems with words, meanings, or examples
- **Categorized Issues**: Spelling mistakes, Chinese translation errors, meaning mistakes, example mistakes
- **Context Capture**: Automatically captures current word and word list
- **Email Integration**: Automatic email notifications to designated address
- **Local Fallback**: Stores feedback locally if email service unavailable

## File Structure

```
SAT Vocabulary App/
├── index.html              # Main application page
├── styles.css              # Styling and responsive design
├── script.js               # Application logic and functionality
├── feedback_server.py      # Backend server for feedback handling
├── requirements.txt        # Python dependencies
├── start_app.sh           # Simple frontend launcher
├── start_full_app.sh      # Full app launcher (frontend + backend)
├── README.md              # This documentation
└── CSV Files/             # Word bank files
    ├── 1-PDA-SAT Basic-1500.csv
    ├── 2-3500_Vocab_word_list.csv
    ├── 3-1000-most common sat.vocab（991_full）.csv
    ├── 4-SAT真题词汇_完善版.csv
    ├── 5.SAT机经词汇汇总 2023.3-2024.6.csv
    ├── 6.SAT考前救命单词-PalmDrive Academy.csv
    └── 7.digital SAT vocab list 2025.csv
```

## How to Start the App

### Quick Start (Recommended)

#### Option 1: Full App with Feedback System
1. **Install Python dependencies**:
   ```bash
   pip3 install -r requirements.txt
   ```
2. **Run the full app launcher**:
   - **macOS/Linux**: Run `./start_full_app.sh` in terminal
   - **Windows**: Run `python feedback_server.py` in one terminal, then `python -m http.server 8000` in another
3. **Open your browser** and go to `http://localhost:8000`
4. The SAT Vocabulary Learning App with feedback system will load automatically

#### Option 2: Frontend Only (No Feedback System)
1. **Run the simple launcher**:
   - **macOS/Linux**: Double-click `start_app.sh` or run `./start_app.sh` in terminal
   - **Windows**: Run `python -m http.server 8000` in terminal
2. **Open your browser** and go to `http://localhost:8000`

### Alternative Methods
- **VS Code**: Use Live Server extension to open `index.html`
- **Node.js**: Run `npx http-server` in the project directory
- **Python**: Run `python3 -m http.server 8000` in the project directory
- **PHP**: Run `php -S localhost:8000` in the project directory

### Important Note
⚠️ **Do not open `index.html` directly in browser** - it won't work due to browser security restrictions. You must use a web server.

## How to Use

### Getting Started
1. **Launch the app** using one of the methods above
2. Select a learning stage (Basic, Booster, or Advanced)
3. Choose a specific word list from the sub-tabs
4. Set your preferred batch size
5. Click "Start Learning"

### Learning Words
1. **View Word**: The word appears prominently on screen
2. **Pronounce**: Click the speaker icon to hear pronunciation
3. **Show Meaning**: Click "Show Meaning" to reveal definitions
4. **Toggle Chinese**: Use "Show Chinese" button to display/hide Chinese translations
5. **Add to Memo**: Bookmark important words for later review
6. **Navigate**: Use Previous/Next buttons to move through words

### Taking Tests
1. Click "Take Test" button
2. Choose test source (current word list or memo)
3. Select number of questions (5, 10, or 20)
4. Click "Start Test"
5. Read each word and select the correct definition
6. Review results and performance feedback

### Managing Your Memo
1. Click "My Memo" button to view saved words
2. Browse through your collected vocabulary
3. Remove words you no longer need
4. Use memo words for focused testing

### Reporting Issues
1. **Click "Report Issue"** button in the header
2. **Select issue type**:
   - Spelling Mistake: Word spelling errors
   - 中文释义错误: Chinese translation errors
   - Meaning Mistake: English definition errors
   - Example Mistake: Example sentence errors
   - Other Issue: Any other problems
3. **Add description** (optional): Provide additional details
4. **Submit feedback**: The system will automatically capture:
   - Current word list name
   - Current word
   - Issue type and description
   - Timestamp
5. **Email notification**: Feedback is automatically sent to `peiyu_liu@palmdrive.cn`

## Technical Requirements

- **Modern Web Browser**: Chrome, Firefox, Safari, or Edge
- **JavaScript Enabled**: Required for all functionality
- **Local File Access**: CSV files must be accessible via HTTP/HTTPS
- **Speech Synthesis**: Optional for pronunciation feature

## CSV File Format

The application expects CSV files with the following columns:
- **Column 1**: Index number
- **Column 2**: Word
- **Column 3**: Part of Speech
- **Column 4**: Chinese Meaning (optional)
- **Column 5**: English Meanings
- **Column 6**: Example Sentences

Note: Some files may have variations in column structure, which the app handles gracefully.

## Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+

## Features in Detail

### Responsive Design
- Mobile-friendly interface
- Adaptive layout for different screen sizes
- Touch-friendly controls for mobile devices

### Data Persistence
- Memo words saved in browser's local storage
- Settings and preferences maintained between sessions
- No server required - fully client-side application

### Accessibility
- Keyboard navigation support
- High contrast color scheme
- Clear typography and spacing
- Screen reader friendly

## Troubleshooting

### Common Issues

**Words not loading**: Ensure CSV files are in the same directory and accessible via web server.

**Pronunciation not working**: Check browser permissions for speech synthesis and ensure audio is not muted.

**Memo not saving**: Verify that browser allows local storage and cookies are enabled.

**Test not starting**: Ensure you have words in your selected word list or memo.

## Future Enhancements

Potential features for future versions:
- Spaced repetition algorithm
- Progress tracking and statistics
- Export/import functionality
- Additional language support
- Offline mode with service workers

## Support

For issues or questions, please check:
1. Browser console for error messages
2. Network tab for file loading issues
3. Ensure all CSV files are properly formatted

---

**Designed for SAT students by PalmDrive Academy**  
*Clean, professional, and effective vocabulary learning*
