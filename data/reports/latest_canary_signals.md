# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T14:52:26.424818+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.45` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-1.9906` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.9732` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.9573` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.019` n `13`; crypto_alt avg `-0.7734` n `240`; crypto_major avg `-0.6495` n `8`; equity avg `-0.1544` n `169`; fx avg `0.0032` n `6`; index avg `-0.0133` n `27`; metal avg `0.0109` n `21`; unknown avg `3.5633` n `1269`
- 1h: commodity avg `0.033` n `13`; crypto_alt avg `0.4765` n `240`; crypto_major avg `1.0796` n `8`; equity avg `0.4731` n `169`; fx avg `0.0001` n `6`; index avg `0.0412` n `27`; metal avg `0.0519` n `21`; unknown avg `6.7576` n `1257`
- 4h: commodity avg `0.0001` n `13`; crypto_alt avg `-1.8931` n `240`; crypto_major avg `-1.9544` n `8`; equity avg `0.0362` n `169`; fx avg `-0.0136` n `6`; index avg `0.0188` n `27`; metal avg `0.0029` n `21`; unknown avg `194.4383` n `1241`
- 24h: commodity avg `-0.1988` n `13`; crypto_alt avg `-12.5975` n `240`; crypto_major avg `-13.1334` n `8`; equity avg `-1.7429` n `169`; fx avg `-0.0285` n `6`; index avg `-0.1758` n `27`; metal avg `0.1747` n `21`; unknown avg `187.7559` n `1071`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1073`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.105`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0997`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0846`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0811`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0759`, n `668`, weak_sample_signal
