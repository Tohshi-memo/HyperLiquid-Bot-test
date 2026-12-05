# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T10:52:32.478994+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-2.0611` - Commodity perps and crypto are moving differently; check macro-linked stress.
- polymarket_volume_spike: score `2.02` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `2.0164` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.9963` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_index_leads_crypto: score `1.3017` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0277` n `13`; crypto_alt avg `-0.9557` n `240`; crypto_major avg `-1.5083` n `8`; equity avg `-0.3133` n `169`; fx avg `0.0017` n `6`; index avg `-0.0137` n `27`; metal avg `-0.0536` n `21`; unknown avg `-0.1722` n `1247`
- 1h: commodity avg `-0.015` n `13`; crypto_alt avg `-1.021` n `240`; crypto_major avg `-1.3327` n `8`; equity avg `-0.412` n `169`; fx avg `0.0009` n `6`; index avg `-0.031` n `27`; metal avg `-0.0366` n `21`; unknown avg `164.9806` n `1221`
- 4h: commodity avg `0.0051` n `13`; crypto_alt avg `-1.503` n `240`; crypto_major avg `-2.056` n `8`; equity avg `-0.5978` n `169`; fx avg `-0.0236` n `6`; index avg `-0.0396` n `27`; metal avg `-0.0597` n `21`; unknown avg `2.7885` n `1183`
- 24h: commodity avg `-0.3851` n `13`; crypto_alt avg `-11.5215` n `240`; crypto_major avg `-11.6286` n `8`; equity avg `-1.9837` n `169`; fx avg `0.0166` n `6`; index avg `-0.1829` n `27`; metal avg `0.9964` n `21`; unknown avg `24.3824` n `1057`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1104`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.09`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.084`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0796`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0795`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0783`, n `668`, weak_sample_signal
