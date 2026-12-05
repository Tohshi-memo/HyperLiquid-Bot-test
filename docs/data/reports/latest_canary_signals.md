# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T16:22:23.403722+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.27` - Polymarket crypto volume is unusually high.
- 4h_crypto_metal_divergence: score `-2.0783` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `-2.0328` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_index_leads_crypto: score `2.0266` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_equity_divergence: score `-1.5661` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_index_leads_crypto: score `1.3603` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.009` n `13`; crypto_alt avg `-0.001` n `240`; crypto_major avg `0.3192` n `8`; equity avg `-0.0096` n `169`; fx avg `0.0023` n `6`; index avg `-0.0052` n `27`; metal avg `0.0107` n `21`; unknown avg `1.0544` n `1259`
- 1h: commodity avg `-0.0347` n `13`; crypto_alt avg `-1.3395` n `240`; crypto_major avg `-1.4078` n `8`; equity avg `-0.4597` n `169`; fx avg `0.0092` n `6`; index avg `-0.0475` n `27`; metal avg `-0.0101` n `21`; unknown avg `39.6164` n `1239`
- 4h: commodity avg `-0.0375` n `13`; crypto_alt avg `-2.0611` n `240`; crypto_major avg `-2.0703` n `8`; equity avg `-0.5042` n `169`; fx avg `0.0211` n `6`; index avg `-0.0437` n `27`; metal avg `0.008` n `21`; unknown avg `165.8118` n `1235`
- 24h: commodity avg `-0.1679` n `13`; crypto_alt avg `-13.0401` n `240`; crypto_major avg `-14.0268` n `8`; equity avg `-2.3681` n `169`; fx avg `-0.0291` n `6`; index avg `-0.241` n `27`; metal avg `0.0129` n `21`; unknown avg `233.1109` n `1071`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1131`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.105`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1033`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0996`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0932`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0915`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0912`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0887`, n `668`, weak_sample_signal
