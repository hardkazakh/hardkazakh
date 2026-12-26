<img src="banner.svg" width="100%" alt="Сәлем! Мен Батырмын. (Hi! I'm Batyr.) Human, AI, or AI in disguise?">

I'm Batyr Sharimbayev, an AI researcher and data engineer at SDU University in Kazakhstan. I build models that guess who wrote a text, mostly in Kazakh and other languages that AI tools often overlook. Then I look for the places where those models fail.

## Your turn: who wrote it?

These three texts come from [my Kazakh dataset](https://huggingface.co/datasets/hardkazakh/kazakh-ai-text-detection). Each was written by a human, by an AI, or by an AI paraphrasing another text. I picked tricky ones. Guess first, then open the answer.

**1. On songs**

> Музыка дегеніміз - адамдарды бір-бірімен жақындастыратын, сезімдерін бөлісетіндей ететін керемет нәрсе. Әннің сөздері музыканы одан да әсерлі, мағыналы қылады. Сондықтан әннің сөздері жақсы, түсінікті болуы керек.

<details><summary>Show the answer</summary>
<br>

**AI.** It says that music brings people together and that good lyrics should be clear. The tone is casual, but my best model still caught it.
</details>

**2. On Kazakh jewellery**

> Қазақтың зергерлік бұйымдары - баға жетпес мұра. Қазіргі кезде осы қолөнерді қайта жаңғыртып, жаңаша дамыту - маңызды міндет. Шеберлердің ескі техникаларды үйреніп, заманауи трендтермен үйлестіруі - зергерлік өнердің келешегін жарқын етеді.

<details><summary>Show the answer</summary>
<br>

**Human.** It calls traditional jewellery a priceless heritage that craftspeople should bring up to date. My best model said AI, and it was wrong.
</details>

**3. On fashion**

> Бүгінгі сән индустриясы үшін экологиялық жауапкершілік пен әділ еңбек жағдайларын қамтамасыз ету өзекті мәселеге айналды. Сән дизайнерлері қоршаған ортаға зиянсыз шикізаттарды пайдалануға және өндірістегі адам құқықтарын сақтауға айрықша көңіл бөлуде. Бұл сән әлемінің дамуына ықпал ететін негізгі тенденциялардың бірі. Атақты сән үйлері өз жұмыстарында тұрақтылық принциптерін белсенді түрде қолдануда.

<details><summary>Show the answer</summary>
<br>

**AI in disguise.** It is an AI paraphrase about sustainable fashion. My best model said human, so it was fooled.
</details>

This is why a detector's score should never be the only evidence against a student.

## Questions I've worked on

**Can a model spot AI text in Kazakh?**<br>
Yes, until the AI changes. My best model reaches 0.917 macro F1 on three classes. On a simpler human-or-AI test, the score falls from 0.897 to 0.692 when the text comes from an AI model it never saw.<br>
[Code](https://github.com/hardkazakh/kazakh-ai-text-detection) · [Try the model](https://huggingface.co/hardkazakh/kazakh-ai-text-detector) · IEEE Access

**If a detector learns one language, does it work in its neighbours?**<br>
It depends on what the detector reads. Neural encoders carry over within a language family, while character-based models carry over within an alphabet. Tested on Kazakh, Kyrgyz, Uzbek, Turkish, Russian and English.<br>
[Code and data](https://github.com/hardkazakh/matd-turkic) · under review

**What if someone rewrites AI text to sound human?**<br>
I compared logistic regression, an LSTM and DeBERTa on humanized AI text.<br>
[Code](https://github.com/hardkazakh/humanized-ai-detector) · [Paper](https://doi.org/10.1109/ICCIKE67021.2025.11318272), ICCIKE 2025

**What do 7,360 teachers tell us about professional competence?**<br>
My co-authors and I grouped Kazakhstan's teachers from the OECD TALIS 2024 survey into profiles, and used explainable models to predict who reports a strong need for more training.<br>
[Code and data](https://github.com/hardkazakh/talis2024-kaz-teacher-profiles) · submitted

**Can a neural network beat a classical equation solver?**<br>
Not on the Poisson equations I tested: the finite difference method was more accurate. Neural networks were still useful for working backwards to an unknown source term.<br>
[Code](https://github.com/hardkazakh/pinn-vs-fdm) · [Paper](https://doi.org/10.47344/2ekq1942)

## Say сәлем

I'm happy to hear from people working on Kazakh or other Turkic languages, AI-text detection, or education data.

[LinkedIn](https://www.linkedin.com/in/hardkazakh) · [Telegram](https://t.me/hardkazakh) · [Hugging Face](https://huggingface.co/hardkazakh) · [ORCID](https://orcid.org/0009-0006-3323-231X)
