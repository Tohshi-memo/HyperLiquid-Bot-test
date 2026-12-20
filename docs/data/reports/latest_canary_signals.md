# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T23:37:42.349720+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0839` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `-0.0667` n `240`; crypto_major avg `0.0359` n `8`; equity avg `0.0576` n `170`; fx avg `0.0085` n `6`; index avg `0.0082` n `27`; metal avg `0.0262` n `21`; unknown avg `0.084` n `1285`
- 1h: commodity avg `-0.0631` n `13`; crypto_alt avg `0.7306` n `240`; crypto_major avg `0.7184` n `8`; equity avg `0.4288` n `170`; fx avg `-0.0008` n `6`; index avg `0.0484` n `27`; metal avg `0.1928` n `21`; unknown avg `0.3671` n `1247`
- 4h: commodity avg `-0.0897` n `13`; crypto_alt avg `-1.2107` n `240`; crypto_major avg `-1.0654` n `8`; equity avg `-0.0215` n `170`; fx avg `-0.0466` n `6`; index avg `0.0185` n `27`; metal avg `0.1804` n `21`; unknown avg `221.9345` n `1089`
- 24h: commodity avg `-0.0951` n `13`; crypto_alt avg `-2.443` n `240`; crypto_major avg `-1.3608` n `8`; equity avg `-0.2735` n `170`; fx avg `-0.0452` n `6`; index avg `0.006` n `27`; metal avg `0.1794` n `21`; unknown avg `0.5413` n `1004`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1082`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0863`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0793`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0696`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0696`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.061`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.06`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0578`, n `668`, weak_sample_signal
