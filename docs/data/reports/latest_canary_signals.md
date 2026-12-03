# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T00:22:44.526913+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.5978` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0165` n `13`; crypto_alt avg `0.09` n `240`; crypto_major avg `0.142` n `8`; equity avg `0.3466` n `168`; fx avg `-0.0327` n `6`; index avg `0.0447` n `27`; metal avg `0.0314` n `21`; unknown avg `0.0119` n `1255`
- 1h: commodity avg `-0.0204` n `13`; crypto_alt avg `0.2408` n `240`; crypto_major avg `0.2693` n `8`; equity avg `0.2588` n `168`; fx avg `-0.0363` n `6`; index avg `0.0464` n `27`; metal avg `-0.1035` n `21`; unknown avg `170.9305` n `1235`
- 4h: commodity avg `0.0163` n `13`; crypto_alt avg `-1.1718` n `240`; crypto_major avg `-1.6803` n `8`; equity avg `-1.0107` n `168`; fx avg `-0.0392` n `6`; index avg `-0.0825` n `27`; metal avg `-0.2183` n `21`; unknown avg `7.8973` n `1099`
- 24h: commodity avg `0.1749` n `13`; crypto_alt avg `-0.6815` n `240`; crypto_major avg `-1.6588` n `8`; equity avg `-0.2014` n `168`; fx avg `-0.0935` n `6`; index avg `-0.1001` n `27`; metal avg `0.7094` n `21`; unknown avg `228.6673` n `984`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0738`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0638`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0597`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0575`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0509`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0505`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0492`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0432`, n `668`, weak_sample_signal
