# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T10:52:28.020225+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0024` n `13`; crypto_alt avg `0.1785` n `240`; crypto_major avg `0.3` n `8`; equity avg `0.0325` n `198`; fx avg `0.0` n `6`; index avg `0.0014` n `27`; metal avg `0.0022` n `21`; unknown avg `1.6857` n `1374`
- 1h: commodity avg `0.0189` n `13`; crypto_alt avg `-0.0178` n `240`; crypto_major avg `0.4472` n `8`; equity avg `0.0616` n `198`; fx avg `0.0042` n `6`; index avg `0.0028` n `27`; metal avg `0.0038` n `21`; unknown avg `2.3071` n `1354`
- 4h: commodity avg `-0.0311` n `13`; crypto_alt avg `-0.5296` n `240`; crypto_major avg `0.4095` n `8`; equity avg `0.0644` n `198`; fx avg `0.0017` n `6`; index avg `0.0071` n `27`; metal avg `0.0179` n `21`; unknown avg `137.5707` n `1276`
- 24h: commodity avg `0.0668` n `13`; crypto_alt avg `-1.9374` n `240`; crypto_major avg `-2.3578` n `8`; equity avg `-0.2525` n `198`; fx avg `0.0119` n `6`; index avg `-0.0201` n `27`; metal avg `0.0292` n `21`; unknown avg `162.8592` n `1040`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1175`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0892`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0831`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0708`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.066`, n `668`, weak_sample_signal
