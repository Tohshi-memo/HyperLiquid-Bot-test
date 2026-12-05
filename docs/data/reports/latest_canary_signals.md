# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T11:37:25.209310+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.57` - Polymarket crypto volume is unusually high.
- 4h_index_leads_crypto: score `1.4107` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0056` n `13`; crypto_alt avg `0.3612` n `240`; crypto_major avg `0.7918` n `8`; equity avg `0.2184` n `169`; fx avg `0.0049` n `6`; index avg `0.0173` n `27`; metal avg `0.0107` n `21`; unknown avg `19.2582` n `1269`
- 1h: commodity avg `-0.0035` n `13`; crypto_alt avg `-0.6779` n `240`; crypto_major avg `-0.6593` n `8`; equity avg `0.0566` n `169`; fx avg `0.0024` n `6`; index avg `0.0241` n `27`; metal avg `-0.0167` n `21`; unknown avg `162.1277` n `1231`
- 4h: commodity avg `0.0154` n `13`; crypto_alt avg `-1.374` n `240`; crypto_major avg `-1.4168` n `8`; equity avg `-0.261` n `169`; fx avg `-0.0211` n `6`; index avg `-0.0061` n `27`; metal avg `0.0039` n `21`; unknown avg `169.9957` n `1181`
- 24h: commodity avg `-0.3688` n `13`; crypto_alt avg `-10.8914` n `240`; crypto_major avg `-10.8679` n `8`; equity avg `-1.8008` n `169`; fx avg `0.0008` n `6`; index avg `-0.1729` n `27`; metal avg `0.9394` n `21`; unknown avg `190.052` n `1063`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.11`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1097`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.106`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0914`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0806`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0768`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
