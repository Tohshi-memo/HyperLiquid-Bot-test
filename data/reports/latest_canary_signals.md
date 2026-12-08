# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T13:52:29.465553+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.132` n `13`; crypto_alt avg `0.3256` n `240`; crypto_major avg `0.3783` n `8`; equity avg `-0.0913` n `169`; fx avg `0.017` n `6`; index avg `-0.0102` n `27`; metal avg `0.0443` n `21`; unknown avg `0.1251` n `1272`
- 1h: commodity avg `0.0955` n `13`; crypto_alt avg `0.0818` n `240`; crypto_major avg `-0.0794` n `8`; equity avg `-0.6008` n `169`; fx avg `0.0234` n `6`; index avg `-0.061` n `27`; metal avg `0.1018` n `21`; unknown avg `0.0855` n `1256`
- 4h: commodity avg `0.0721` n `13`; crypto_alt avg `-0.1178` n `240`; crypto_major avg `0.0504` n `8`; equity avg `-0.6603` n `169`; fx avg `-0.0037` n `6`; index avg `-0.0547` n `27`; metal avg `-0.1456` n `21`; unknown avg `40.778` n `1242`
- 24h: commodity avg `-0.4116` n `13`; crypto_alt avg `2.3484` n `240`; crypto_major avg `0.4078` n `8`; equity avg `4.0256` n `169`; fx avg `0.0726` n `6`; index avg `0.1095` n `27`; metal avg `-0.0662` n `21`; unknown avg `9.9256` n `1136`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1222`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1001`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0991`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0989`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0849`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0687`, n `668`, weak_sample_signal
