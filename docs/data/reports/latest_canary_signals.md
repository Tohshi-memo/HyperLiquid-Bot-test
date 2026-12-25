# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T11:37:27.535550+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0202` n `13`; crypto_alt avg `0.0397` n `240`; crypto_major avg `0.0455` n `8`; equity avg `0.0498` n `198`; fx avg `-0.0032` n `6`; index avg `0.0097` n `27`; metal avg `0.0035` n `21`; unknown avg `5.9942` n `1370`
- 1h: commodity avg `-0.0072` n `13`; crypto_alt avg `-0.5348` n `240`; crypto_major avg `-0.5604` n `8`; equity avg `0.0365` n `198`; fx avg `-0.0101` n `6`; index avg `0.0118` n `27`; metal avg `0.0006` n `21`; unknown avg `0.2967` n `1348`
- 4h: commodity avg `-0.0648` n `13`; crypto_alt avg `0.6341` n `240`; crypto_major avg `1.032` n `8`; equity avg `0.1728` n `198`; fx avg `-0.0128` n `6`; index avg `0.0225` n `27`; metal avg `0.021` n `21`; unknown avg `1.3977` n `1296`
- 24h: commodity avg `-0.3888` n `13`; crypto_alt avg `1.6315` n `240`; crypto_major avg `2.2872` n `8`; equity avg `0.1062` n `198`; fx avg `0.0209` n `6`; index avg `-0.0195` n `27`; metal avg `-0.0033` n `21`; unknown avg `1.037` n `1116`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1294`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0786`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0764`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0698`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0652`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0618`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0613`, n `668`, weak_sample_signal
