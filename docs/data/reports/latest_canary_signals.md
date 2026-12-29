# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T22:52:31.811614+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0022` n `13`; crypto_alt avg `-0.0112` n `240`; crypto_major avg `0.1092` n `8`; equity avg `-0.0692` n `206`; fx avg `-0.0002` n `6`; index avg `-0.006` n `27`; metal avg `0.0028` n `21`; unknown avg `2.5587` n `1506`
- 1h: commodity avg `0.0074` n `13`; crypto_alt avg `0.1048` n `240`; crypto_major avg `0.1434` n `8`; equity avg `-0.1626` n `206`; fx avg `0.0041` n `6`; index avg `-0.006` n `27`; metal avg `0.0164` n `21`; unknown avg `0.4559` n `1446`
- 4h: commodity avg `-0.0128` n `13`; crypto_alt avg `0.3964` n `240`; crypto_major avg `0.3523` n `8`; equity avg `-0.3599` n `206`; fx avg `-0.0061` n `6`; index avg `-0.0085` n `27`; metal avg `0.0145` n `21`; unknown avg `1.1378` n `1232`
- 24h: commodity avg `-0.2567` n `13`; crypto_alt avg `0.2247` n `240`; crypto_major avg `-1.7032` n `8`; equity avg `-1.2845` n `206`; fx avg `-0.2051` n `6`; index avg `-0.1023` n `27`; metal avg `-0.1973` n `21`; unknown avg `1.9088` n `1112`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1602`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.142`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1202`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1056`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0929`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0868`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.085`, n `668`, weak_sample_signal
