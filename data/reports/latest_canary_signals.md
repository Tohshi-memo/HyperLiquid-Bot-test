# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T06:52:42.943704+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.007` n `13`; crypto_alt avg `-0.0716` n `240`; crypto_major avg `-0.0459` n `8`; equity avg `-0.0023` n `198`; fx avg `-0.0018` n `6`; index avg `0.0009` n `27`; metal avg `0.0011` n `21`; unknown avg `-0.1159` n `1374`
- 1h: commodity avg `-0.0063` n `13`; crypto_alt avg `0.0643` n `240`; crypto_major avg `-0.0432` n `8`; equity avg `0.0084` n `198`; fx avg `-0.0018` n `6`; index avg `-0.006` n `27`; metal avg `-0.0025` n `21`; unknown avg `0.9608` n `1338`
- 4h: commodity avg `0.0091` n `13`; crypto_alt avg `-0.4645` n `240`; crypto_major avg `-0.8917` n `8`; equity avg `-0.0671` n `198`; fx avg `-0.0086` n `6`; index avg `-0.0138` n `27`; metal avg `-0.0136` n `21`; unknown avg `-0.0672` n `1316`
- 24h: commodity avg `0.0823` n `13`; crypto_alt avg `-0.367` n `240`; crypto_major avg `-1.6093` n `8`; equity avg `-0.3171` n `198`; fx avg `0.0101` n `6`; index avg `-0.0394` n `27`; metal avg `0.0318` n `21`; unknown avg `7.6071` n `1064`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1184`, n `669`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0905`, n `669`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0891`, n `669`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0889`, n `669`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0852`, n `669`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0801`, n `669`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0746`, n `669`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0742`, n `669`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.073`, n `669`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0667`, n `669`, weak_sample_signal
