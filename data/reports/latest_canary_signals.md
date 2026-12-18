# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T23:22:29.739560+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0037` n `13`; crypto_alt avg `0.0427` n `240`; crypto_major avg `0.0768` n `8`; equity avg `-0.1074` n `170`; fx avg `-0.0018` n `6`; index avg `-0.0024` n `27`; metal avg `-0.0046` n `21`; unknown avg `-0.1163` n `1279`
- 1h: commodity avg `-0.0202` n `13`; crypto_alt avg `-0.2783` n `240`; crypto_major avg `-0.1484` n `8`; equity avg `0.0166` n `170`; fx avg `0.0107` n `6`; index avg `0.0078` n `27`; metal avg `-0.0145` n `21`; unknown avg `-0.143` n `1239`
- 4h: commodity avg `0.0306` n `13`; crypto_alt avg `0.1737` n `240`; crypto_major avg `0.4521` n `8`; equity avg `0.5589` n `170`; fx avg `0.0289` n `6`; index avg `-0.0028` n `27`; metal avg `0.0481` n `21`; unknown avg `182.7363` n `1059`
- 24h: commodity avg `-0.0388` n `13`; crypto_alt avg `1.2757` n `240`; crypto_major avg `1.9297` n `8`; equity avg `2.7137` n `170`; fx avg `-0.001` n `6`; index avg `0.1765` n `27`; metal avg `-0.1262` n `21`; unknown avg `198.2939` n `959`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0881`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.083`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.082`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0813`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.0764`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0744`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0714`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0713`, n `668`, weak_sample_signal
