# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T16:52:40.457036+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.04` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0123` n `13`; crypto_alt avg `0.0432` n `240`; crypto_major avg `0.0566` n `8`; equity avg `-0.187` n `196`; fx avg `-0.0101` n `6`; index avg `-0.016` n `27`; metal avg `0.0107` n `21`; unknown avg `-0.0708` n `1370`
- 1h: commodity avg `0.1468` n `13`; crypto_alt avg `0.1189` n `240`; crypto_major avg `0.3753` n `8`; equity avg `0.2305` n `196`; fx avg `0.009` n `6`; index avg `0.0061` n `27`; metal avg `0.1529` n `21`; unknown avg `0.4124` n `1330`
- 4h: commodity avg `-0.1272` n `13`; crypto_alt avg `-0.4562` n `240`; crypto_major avg `-0.5257` n `8`; equity avg `0.3199` n `196`; fx avg `-0.0167` n `6`; index avg `0.0057` n `27`; metal avg `-0.0047` n `21`; unknown avg `95.1749` n `1330`
- 24h: commodity avg `-0.7107` n `13`; crypto_alt avg `2.2005` n `240`; crypto_major avg `2.4459` n `8`; equity avg `0.7163` n `194`; fx avg `-0.046` n `6`; index avg `0.0839` n `27`; metal avg `0.1323` n `21`; unknown avg `2.8253` n `1112`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1455`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1207`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0822`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.071`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0705`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
