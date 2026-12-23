# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T18:52:57.756473+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.5594` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0986` n `13`; crypto_alt avg `0.1106` n `240`; crypto_major avg `0.0431` n `8`; equity avg `0.0165` n `196`; fx avg `-0.0069` n `6`; index avg `0.0021` n `27`; metal avg `0.0006` n `21`; unknown avg `1.2747` n `1366`
- 1h: commodity avg `-0.0688` n `13`; crypto_alt avg `0.4781` n `240`; crypto_major avg `0.5398` n `8`; equity avg `0.2423` n `196`; fx avg `0.0038` n `6`; index avg `0.0131` n `27`; metal avg `-0.0331` n `21`; unknown avg `3.2106` n `1344`
- 4h: commodity avg `-0.0347` n `13`; crypto_alt avg `1.2824` n `240`; crypto_major avg `1.8266` n `8`; equity avg `0.7367` n `196`; fx avg `-0.0062` n `6`; index avg `0.0497` n `27`; metal avg `0.2672` n `21`; unknown avg `2.6306` n `1326`
- 24h: commodity avg `-0.8502` n `13`; crypto_alt avg `3.2291` n `240`; crypto_major avg `3.4224` n `8`; equity avg `1.2516` n `194`; fx avg `-0.0825` n `6`; index avg `0.1211` n `27`; metal avg `0.317` n `21`; unknown avg `4.5556` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1561`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1035`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0989`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0947`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0881`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0844`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0707`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0654`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
