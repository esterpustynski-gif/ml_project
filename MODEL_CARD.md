# Pixel Harbor Steam Game Evaluator.
*USAGE*
# Pixel Harbor is using the model for early screening of upcoming PC game releases and pitches to decide which games deserve their attention and funding. The model is flagging the top 10% most promising candidates and estimates the positive review volume.
# What it must NOT be used for: making final decisions without human review, evaluating console and mobile gameds or judging post-release updates and DLCs.
*DATA*
# Source: Steam store catalog data; only games released between years 2006-2024 (included).
# Inputs: price, platforms, languages (and audio), genres, amount of screenshots and the short description on the store page presentation, required age
# The threshold of a "hit" is 10%
# Tested on test data:
# Accuracy: 0.78
# Precision: 0.65
# Recall: 0.25
# F1: 0.41
# Regression model:
# Test MAE:  1.6
# Test R2:  0.3
*ETHICS* 
# Unfairness: Small indie/solo teams with less localization, audio, or multi-platform support, plus non-English descriptions or unusual genres, can be scored lower.
# Decision maker: Human reviewers at Pixel Harbor make the final funding decision; the model only helps prioritize candidates.