# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T10:22:31.490042+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.0658` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.0442` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6862` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0005` n `13`; crypto_alt avg `0.3754` n `240`; crypto_major avg `0.2061` n `8`; equity avg `0.0105` n `169`; fx avg `0.0055` n `6`; index avg `-0.0005` n `27`; metal avg `-0.0099` n `21`; unknown avg `157.2594` n `1271`
- 1h: commodity avg `0.0188` n `13`; crypto_alt avg `1.0228` n `240`; crypto_major avg `1.4737` n `8`; equity avg `0.217` n `169`; fx avg `-0.0037` n `6`; index avg `0.0135` n `27`; metal avg `0.0127` n `21`; unknown avg `3.1753` n `1197`
- 4h: commodity avg `0.014` n `13`; crypto_alt avg `2.2706` n `240`; crypto_major avg `2.0798` n `8`; equity avg `0.3936` n `169`; fx avg `0.0055` n `6`; index avg `0.0256` n `27`; metal avg `0.0356` n `21`; unknown avg `2.8966` n `1159`
- 24h: commodity avg `0.0445` n `13`; crypto_alt avg `2.039` n `240`; crypto_major avg `1.6092` n `8`; equity avg `0.3506` n `169`; fx avg `0.0714` n `6`; index avg `-0.0616` n `27`; metal avg `0.0152` n `21`; unknown avg `252.6986` n `1037`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1394`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.113`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0837`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0717`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0695`, n `668`, weak_sample_signal
