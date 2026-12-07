async function askGeminiTutor(question) {
  let apiKey = AQ.Ab8RN6JIy8XIa0Ao7oDzHlnN66whlbFAq1uQxt8GrnG5qmg7wQlocalStorage.getItem('sciverse_gemini_key');
    localStorage.setItem('sciverse_gemini_key', apiKey);
  }

  const res = await fetch(
    `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=${encodeURIComponent(apiKey)}`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        contents: [{
          parts: [{
            text: `You are the SciVerse Science Tutor. Answer clearly for a student:\n\n${question}`
          }]
        }]
      })
    }
  );

  const data = await res.json();
  if (!res.ok) {
    if (res.status === 400 || res.status === 403) {
      localStorage.removeItem('sciverse_gemini_key');
    }
    throw new Error(data.error?.message || 'Could not reach Google Gemini.');
  }

  return data.candidates?.[0]?.content?.parts?.[0]?.text || 'No answer returned.';
}
